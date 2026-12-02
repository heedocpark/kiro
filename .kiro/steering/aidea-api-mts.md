---
inclusion: fileMatch
fileMatchPattern: 'aidea-api-mts/**'
---
# AIDEA-API-MTS
MTS 게시판의 변경 데이터를 수집해 S3에 저장하고, 첨부파일을 텍스트(PDF·이미지는 spinx로 마크다운)로 바꿔 호출자(aidea, readyset)에게 **게시판 단위 콜백**과 결과 조회로 전달하는 **비동기 크롤링 서비스**. 기존에 `aidea-api/router/crawler`와 `aidea-crawler/fetch`에 나뉘어 있던 MTS 수집을 공통화했다. 청킹·임베딩·색인(RAG)은 각 솔루션이 한다.

- **모듈 경로**: `github.com/mz-team-ax/aidea-api-mts`
- **Go 버전**: 1.26.3
- **경로**: `/Users/phddy/Projects/dx/aidea-api-mts`
- **프로세스 두 개**: API 서버 `main.go`(`:5006`, 하드코딩)와 SQS 워커 `cmd/worker/main.go`. 같은 `service` 패키지를 쓴다.
- **API·설계 상세**: 레포 `README.md`가 1차 소스(엔드포인트, 요청/응답, 콜백 본문, S3 레이아웃, DynamoDB 스키마, 첨부 마크다운 형식, 미결정 항목). `openapi.yaml`이 외부 공개용 명세다. 이 문서는 **코드 구조와 바꾸면 깨지는 규칙, 작업 시 컨벤션**에 집중한다.
- **현재 상태**: API와 워커 모두 구현됨. DRM 게이트웨이의 성공 응답 형식만 미확인(`service/drm.go`의 `[가정]`).

> 공통 Go 컨벤션은 `go-conventions.md`를 따른다. 이 레포가 다르게 가는 부분은 아래 "컨벤션과의 차이"에 정리했다.

## 동작 요약

```
POST /mts/requests {search_date, service_code, board_codes, callback_url?, force?}
  1. MTS 호출 (날짜+게시판 → 변경된 글 전체)         service.MTS.Changes
  2. 글을 S3에 저장  {request_id}/{board}/{post}.json  service.Blob.Put   (MTS 원본 그대로, camelCase)
  3. 게시물마다 DynamoDB 키 선점 → crawl / replay      service.Dedupe.Claim  (mts:{board}:{post}, TTL 24h)
  4. 요청 진행 기록 pending (+search_date, service_code) service.Tracker.Start
  5. 게시물마다 SQS 메시지                            service.Queue.SendPosts
  → 202 {request_id, boards:[{board_code, post_nos, replay_post_nos}]}

Worker (cmd/worker, 메시지 하나 = 게시물 하나)          service.Consumer → service.PostWorker
  1. SetStatus(processing)
  2. 원본 글 읽기 → 첨부를 DRM 다운로드 → Parser 로 텍스트 (crawl/single 만. replay·삭제글은 건너뜀)
  3. snake_case 로 바꾸고 file_path/file_seq 를 빼서 {request_id}/{board}_output.json 에 반영
  4. Tracker.Record (상태는 안 바꿈)
  5. 게시판이 끝났으면 callback_url 로 게시판 콜백 (실패하면 에러 → SQS 재전달)
  6. 요청이 끝났으면(마지막 게시판) 콜백 성공 뒤 SetStatus(completed)

GET /mts/requests/{id}          completed 만 200+데이터, pending/processing 202, failed 409
PUT /mts/requests/{id}/status   processing/completed/failed 를 HTTP 로 기록
GET /mts/changes                변경 목록만 조회 (저장·큐 없음)
POST /mts/posts                 한 게시판의 특정 게시물들 (중복 판정 없음, mode=single)
```

## 레이어 구조

SQL이 없어서 `store/`와 `database/`는 없다. 흐름은 `router → service → AWS/MTS/spinx/DRM` 이다.

- **`router/`** — Fiber 핸들러. `index.go`가 인증(JWT+Redis 세션)과 의존성을 조립하고, `requests.go`가 AWS 리소스로 `service.Requests`를 만든다. `router/mts/`가 핸들러.
- **`cmd/worker/`** — 워커 진입점. `Tracker`, `Blob`, `DRM`, `Parser(Spinx)`, `Callback`으로 `PostWorker`를 만들고 `Consumer.Run`으로 큐를 읽는다.
- **`service/`** — 전부 여기다. 외부 시스템마다 **작은 인터페이스**를 두고 구현체와 분리한다.
  - `mts.go` `MTS` — MTS 게시판 API 클라이언트 (`api.mts`의 `board` 엔드포인트)
  - `dedupe.go` `Dedupe` — DynamoDB 중복 키 (`Exists`/`Claim`/`Overwrite`/`Release`)
  - `tracker.go` `Tracker` — DynamoDB 요청 진행 기록 (`Start`/`Done`/`Record`/`SetStatus`/`Get`/`Delete`). `RequestMeta`(search_date, service_code)를 함께 기록
  - `blob.go` `Blob` — S3 (`Put`/`Get`/`List`). `ErrNotFound`는 `NoSuchKey`를 변환한 값
  - `queue.go` `Queue` — SQS 배치 전송
  - `requests.go` `Requests` — API 쪽 오케스트레이션. 핸들러가 부르는 유일한 서비스. 결과 조회(`Result`)도 여기
  - `consumer.go` `Consumer` — SQS 수신 루프. `ErrSkip`이면 메시지를 지우고, 그 밖의 에러는 남겨 재전달. 마지막 전달(`max_receive`)에서도 실패하면 `failed` 기록
  - `worker.go` `PostWorker` — 게시물 하나 처리 (위 Worker 1~6)
  - `attachments.go` — 본문·댓글 첨부를 타입 모델과 원본 트리에서 같은 순서로 모은다
  - `drm.go` `DRM` — 첨부 복호화 다운로드. `marshalJSON`(HTML 이스케이프 없는 JSON)도 여기 있다
  - `parser.go` `Parser`/`ParseFile` — 형식별 텍스트 추출(PDF 텍스트 레이어, xlsx, 텍스트). spinx가 있으면 PDF·이미지는 spinx로
  - `spinx.go` `Spinx` — PDF(구간 분할)와 이미지를 spinx(LLM)로 마크다운 변환. 프롬프트(`PDFPrompt`, `ImagePrompt`)도 여기
  - `callback.go` `Callback` — 게시판 콜백 POST
  - `snake.go` — MTS 원본(camelCase)을 내보내는 snake_case로 변환 (`snakePost`)
  - `keys.go` — 중복 키, S3 경로 규칙과 파서. **키 형식은 여기서만 만든다**
  - `parallel.go` — `forEach`(동시 실행 헬퍼, 최대 10)
- **`types/`** — 요청·응답·메시지 모델과 검증(`Validate`). `mts.go`는 MTS 형식(`MtsPost`, camelCase, `Raw` 보존), `request.go`는 API·콜백·메시지 모델.
- 각 AWS 구현체(`dynamoDedupe`, `dynamoTracker`, `s3Blob`, `sqsQueue`)는 SDK 클라이언트 전체가 아니라 **쓰는 메서드만 모은 인터페이스**(`dynamoAPI`, `s3API`, `sqsAPI`, `sqsReceiver`)를 받는다. 테스트에서 가짜로 바꾸기 위해서다. 새 AWS 호출을 쓰면 이 인터페이스에 메서드를 추가한다.

## 바꾸면 깨지는 규칙

### 처리 순서 (`Requests.Submit`)
**MTS → S3 저장 → 키 선점 → `Tracker.Start` → SQS 적재** 순서를 바꾸지 않는다.
- S3 저장을 키 선점보다 먼저 해서, 저장이 실패하면 선점한 키가 없다.
- `Tracker.Start`를 SQS보다 먼저 해서, 워커가 상태를 바꿀 때 요청이 이미 있다.
- 3~5단계가 실패하면 **이 요청이 새로 선점한 키만** 되돌리고(`release`), 시작한 진행 기록을 지운다(`forget`). 이전 요청이 선점한 키는 건드리지 않는다. 정리에는 `context.WithoutCancel`을 쓴다(요청이 취소돼도 되돌려야 한다).
- 메시지에는 글 본문도 S3 키도 담지 않는다. 글 위치는 `PostKey(request_id, board_code, post_no)`로 계산한다.
- **요청 ID는 본문의 `request_id`와 메시지 속성 `request_id`에 모두 싣는다**(`queue.go`, `RequestIDAttribute`). SQS가 붙이는 `MessageId`(콘솔의 `ID` 열)는 정할 수 없는 값이라 요청 ID와 다르다. 이를 "ID가 바뀐다"고 오해하기 쉬우니 요청 추적은 속성이나 본문으로 한다.

### 워커 순서 (`PostWorker.finish`)
**`Record` → 게시판 콜백 → (마지막이면) `SetStatus(completed)`** 순서를 바꾸지 않는다.
- 콜백이 성공한 뒤에만 `completed`가 된다. 콜백이 실패하면 에러를 돌려 메시지가 재전달되고, 다시 `Record`해도 같은 결과(게시판 끝, 요청 끝)가 나와 콜백과 완료를 이어서 다시 시도한다. 그래서 **같은 게시판 콜백이 여러 번 갈 수 있다**(호출자가 멱등 처리).
- `ErrSkip`은 "다시 시도해도 소용없음"이다(요청이 없음·끝 상태). 소비자는 메시지를 지운다. 원인은 `er.Wrap(ErrSkip, er.WithMessage("%v", err), er.WithKeyValue("cause", err))`로 남긴다. `errors.Join`은 쓰지 않는다(아래 에러 처리 참고).
- 실패를 언제 `failed`로 기록할지: `Consumer`가 **마지막 전달에서만** 기록한다(중간에 기록하면 끝 상태라 재시도가 막힌다). 횟수는 `mts.max_receive`이고 큐의 DLQ `maxReceiveCount`와 같아야 한다.
- `{board}_output.json`은 읽고-합치고-쓰기라서 **같은 요청을 동시에 처리하지 않는 것**을 전제로 한다.
- **종료(graceful shutdown)는 `Consumer.Run(ctx, grace)`가 맡는다.** 신호(ctx 취소)로는 수신만 멈추고, 처리용 ctx는 `context.WithoutCancel` 기반이라 grace(`shutdown_timeout`-15초)가 지나야 취소된다. 취소로 끊긴 메시지(`handle`의 `ctx.Err() != nil`)는 실패가 아니므로 `markFailedIfLast`를 타지 않고 `release`(가시성 0)로 돌려놓는다. 처리 성공 뒤의 `DeleteMessage`도 취소와 분리한 ctx로 한다. 이 분기를 지우면 종료 때 마지막 전달이던 요청이 `failed`가 된다.

### DynamoDB (테이블 하나, 항목 두 종류)
같은 테이블(`aws.ap-northeast-2.dynamodb.mts`, 파티션 키 `id` String, TTL `expires_at`, 온디맨드)에 둔다.
- **중복 키** `mts:{board_code}:{post_no}` — 날짜도 수정 시각도 넣지 않는다. 같은 글은 하루(`mts.dedupe_ttl`)에 한 번만 `crawl`, 나머지는 `replay`. 선점은 `attribute_not_exists(id) OR expires_at < :now` 조건부 쓰기.
- **요청 기록** `{request_id}`(UUID) — `status`, `posts`(String Set), `done`(String Set), `error`, `search_date`, `service_code`, TTL(`mts.request_ttl`, 7일). 두 종류는 키가 겹치지 않는다(`mts:` 접두사).
  - `search_date`, `service_code`는 결과 조회가 콜백과 같은 필드를 돌려주려고 기록한다. 이 필드가 생기기 전 기록에는 없으므로 응답에서 `omitempty`로 빠진다.
- **TTL 삭제는 지연된다.** 만료 여부를 읽는 쪽이 직접 판단한다(`Exists`, `Get`, 조건식). TTL만 믿지 않는다.
- **DynamoDB Set은 빈 Set과 중복 값을 허용하지 않는다.** `Start`가 정렬·중복 제거하고, 게시물이 없으면 `posts` 속성을 쓰지 않는다.
- 선점·기록은 `forEach`로 동시에 실행한다. `forEach`는 **시작한 호출이 모두 끝난 뒤에** 반환하므로, 호출자가 쌓은 `claimed` 목록이 완전하다. 이 성질을 깨지 않는다.
- 코드는 키 단건 작업(`PutItem`/`GetItem`/`UpdateItem`/`DeleteItem`)만 쓴다. `Scan`/`Query`를 넣지 않는다(온디맨드 비용).

### 상태 전이 (`tracker.go`의 `transitions` 맵이 유일한 규칙)
`pending → processing → completed | failed`. `completed`·`failed`는 끝 상태이고 서로 바꾸거나 되돌릴 수 없다(`ErrConflict` → 409). 같은 상태로 다시 바꾸는 것은 성공(SQS 중복 전달 대비).
- 워커는 `Record`(상태 안 바꿈) 뒤 콜백을 보내고 `SetStatus(completed)`로 완료한다. `Done`(마지막 게시물이면 자동 `completed`)은 남아 있지만 워커 경로는 `Record`를 쓴다.
- **`RequestState.Completed()`는 `status`뿐 아니라 `done >= total`도 본다**(상태를 바꾸기 직전에 워커가 죽어도 완료로 보이게). 단 `failed`는 개수가 같아도 완료가 아니다.
- `SetStatus`는 조건 실패 때 기존 항목을 함께 받아(`ReturnValuesOnConditionCheckFailure: ALL_OLD`) **없는 요청(404)과 허용되지 않는 전이(409)를 구분**한다.
- 전이 규칙을 바꾸면 `transitions`, 테스트 가짜 `memTracker`(`requests_test.go`), README 전이 표를 함께 고친다.

### 조회 게이트
`GET /mts/requests/{id}`는 `completed`일 때만 S3를 읽어 데이터를 준다. `pending`/`processing`은 202, `failed`는 409(성공한 게시물이 있어도 데이터 없음). 완료 전에는 S3를 읽지 않는다. 변경이 없는 요청은 처음부터 `completed`(200, `posts: []`)라서 없는 요청(404)과 구분된다.
- 결과는 `{request_id}/` 아래에서 `{board}_output.json`만 골라(`ParseOutputKey`) 게시판 번호의 **숫자 순**으로 이어 평평한 `posts`로 준다. 별도 manifest는 없다. 요청마다 경로가 달라 나중 요청이 앞 요청의 결과를 바꾸지 못한다.
- **`request_id`는 URL에서 오므로 `uuid.Parse`로 검증한 뒤에만 S3 키에 쓴다.** 검증 없이 키를 만들면 임의 경로를 읽는다.

### 데이터 표현 (콜백과 결과 조회는 같은 형식)
- S3의 `{board}/{post}.json`에는 **MTS 응답 원본(camelCase, 알 수 없는 필드 포함)** 을 그대로 저장한다. `MtsPost`는 `Raw`에 원본을 보존하고 `MarshalJSON`이 `Raw`를 내보낸다. 워커는 첨부 다운로드에 이 원본의 `filePath`를 쓴다.
- 호출자에게 나가는 `{board}_output.json`은 워커가 원본 트리를 `snakePost`로 바꾼 것이다. `boardNo`→`post_no`, 댓글 `no`→`comment_no`, 나머지는 이름만 snake_case(알 수 없는 필드도 이름만 바꿔 나간다). 첨부마다 `content`가 붙는다.
- **서버 내부 정보 `file_path`, `file_seq`는 저장할 때 뺀다**(`stripInternal`, `internalFields`). 콜백과 결과 조회가 같은 파일을 내보내므로 한 곳에서 처리된다. 결과 조회는 예전 데이터를 위해 한 번 더 뺀다.
- **`output.json`과 콜백 본문은 `marshalJSON`으로 만든다**(`SetEscapeHTML(false)`). `json.Marshal`은 `<`, `>`, `&`를 `\u003c`로 바꿔서 콜백과 Fiber 응답의 글자가 달라진다. 첨부 마크다운에 `<figure>`, `<!-- page -->`가 들어 있다.
- 콜백 최상위는 `request_id`, `search_date`, `service_code`, `post_nos`, `last`, `posts`. **`board_code`는 최상위에 두지 않는다**(게시물마다 있다). 결과 조회 최상위는 `request_id`, `search_date`, `service_code`, `status`, `total`, `done`, `posts`.
- 빈 배열은 `null`이 아니라 `[]`로 내보낸다(`posts`, `post_nos`, `replay_post_nos`, `boards`).

### 첨부 파싱 (spinx)
- **PDF·이미지만 spinx로 보낸다**(`Parser`). 모델 `claude-sonnet-5-5`, 엔드포인트 `POST /spinx/anthropic`(설정 `api.spinx.endpoint.chat`). 그 밖의 형식은 `ParseFile`.
- **PDF는 5페이지 구간**(`DefaultSpinxChunkPages`)으로 잘라 동시 5개(`DefaultSpinxConcurrency`)까지 보낸다. 이유: spinx 앞단 게이트웨이가 **60초에 끊는다(504)**. 우리 읽기 타임아웃(180s)보다 먼저 끊으니 타임아웃 설정으로는 해결되지 않는다. 이미지가 많은 10페이지는 Gemini Pro로 60초를 넘겼고, Sonnet 5페이지는 10~18초였다.
- **`spinxMaxToken`은 16000.** anthropic은 비스트리밍 요청에 큰 `max_tokens`(60000)를 주면 "streaming is required"로 거절한다.
- **시스템 프롬프트 캐시**: `system` 다음에 `{"role":"cache","content":[{"type":"cache"}]}`를 두고 바뀌는 내용(파일, 페이지 안내)은 그 뒤 `user`에 둔다. 캐시는 앞부분이 완전히 같아야 적중하므로 **시스템 프롬프트에 구간별 값을 넣지 않는다**. 구간 시작 페이지는 `pdfPageNote(from)`로 user 메시지에 붙인다. 프롬프트는 약 1,300토큰으로 최소(약 1,024) 이상이다. 동시에 보낸 첫 호출들은 모두 캐시를 새로 쓰고, 5분 안의 다음 호출부터 적중한다(`usage.cache_read_tokens`로 확인).
- **페이지 마커** `<!-- page: N -->`는 원본 기준 번호다(파일 몇 쪽에서 찾았는지 표시용). 구간마다 1부터 다시 세지 않도록 시작 페이지를 알려준다.
- **구간 호출이 실패하면 에러 없이 텍스트 레이어(`ledongthuc/pdf`)로 대신**하고 `Warn`(`spinx failed, using text layer`)만 남긴다. `aidea-api-common/logs` 설정상 **`Warn`은 error 로그 파일에 안 남고 stdout으로만 나간다.** 결과가 이상하면 먼저 이 경로를 탔는지 본다(텍스트 레이어 결과는 탭·쪼개진 단어·뒤집힌 글자가 있고 `<figure>`가 없다). 대체 경로도 같은 페이지 마커를 붙인다.
- 프롬프트 규칙: 원문 번역 금지, 이미지마다 `<figure>`(`text:` 큰 글자, `desc:` 한국어 설명), 스크린샷 속 작은 글자(게시물 본문·댓글) 옮기지 않음, `[판독 불가]`. **프롬프트 예시 문장에 실제 샘플 문서의 내용을 쓰지 않는다**(모델이 예시를 그대로 베낀다).
- 모델 비교 결과(샘플: 이미지 위주 슬라이드 PDF): Gemini Pro는 느리고(504 빈발) 추론 토큰이 많았고, 이미지 입력에서 작은 글자를 지어냈다. Gemini Flash는 PDF 입력이 불안정했다. Sonnet이 빠르고 사실 위주였다. 이미지로 변환해 보내는 방식은 토큰이 2배(PDF 쪽당 ~560 vs 이미지 ~1,120, Gemini)이고 텍스트 레이어 이점을 잃어 쓰지 않는다. PDF에서 사진 설명이 빈약했던 원인은 입력 형식이 아니라 프롬프트 규칙이었다.

## 에러 처리 (hexim `er`)

- `errors` 대신 `er "github.com/mz-team-ax/hexim/errors"`를 쓴다(`er.Is`/`er.As`/`er.New`/`er.Wrap`). 표준 `errors` import는 없다.
- **센티널은 `er.New("...", er.WithoutStack())`로 만들고, 쓰는 지점에서 `er.Wrap(센티널, 옵션...)`으로 감싼다**(`ErrNotFound`, `ErrConflict`, `ErrSkip`, `ErrUnsupported`). `WithoutStack` 없이 만들면 init 시점 스택이 붙고, `Wrap`은 체인에 스택이 이미 있으면 새로 캡처하지 않아 호출 지점 스택이 남지 않는다.
- **`er.Wrap(센티널)`을 옵션 없이 부르면 센티널을 그대로 돌려준다**(스택도 안 생김). 그래서 `er.Wrap(ErrNotFound, er.WithKeyValue("request_id", id))`처럼 옵션을 하나 이상 준다.
- `fmt.Errorf("%w: ...", ErrX)` 대신 `er.Wrap(ErrX, er.WithMessage(...))`. 에러 문자열은 `"{message}: {원인}"` 순서가 된다.
- **`errors.Join`을 쓰지 않는다.** `er.As`가 첫 `er.Error`만 잡아 나머지의 스택·코드·키값이 사라진다. 원인을 함께 남겨야 하면 `WithKeyValue("cause", err)`.
- `er.WithError(err)`는 deprecated다. 쓰지 않는다.
- HTTP 코드는 `er.WithCode`로 붙이고 미들웨어(`middleware/exception.go`)가 응답 코드로 쓴다. `Code()`는 안쪽에서 상속되므로 업스트림 에러를 감쌀 때는 코드를 명시한다(`upstreamCode(err)` 또는 502).

## 외부 시스템

- **MTS** (`api.mts`, 엔드포인트 `board`): `POST` 본문 `{searchDate, serviceCodes, boardCodes}`로 **그 날짜에 변경된 글 전체**(본문·첨부·댓글 포함)를 돌려준다. 게시물 번호로 단건 조회하는 API는 없어서, 번호 지정 요청(`/mts/posts`)도 날짜로 조회한 뒤 거른다. 응답 `code`는 문자열 `"200"`이고 이게 아니면 502. 타임아웃은 504. `api.mts.timeout`을 안 두면 읽기 3초(+1초)가 기본이다.
- **spinx** (`api.spinx`, 헤더 `x-api-key: ${SPINX_API_KEY}`): 위 "첨부 파싱" 참고. **`config/local.yaml`에만 있고 `dev.yaml`, `live.yaml`에는 아직 없다.** 배포 전에 `/spinx/anthropic`으로 추가해야 한다. 사용 가능 모델은 `GET /spinx/models`(openai는 hexim이 PDF를 막는다).
- **DRM** (`api.drm`, `endpoint.decrypt`): `POST {"filePath": "/data/..."}`. HTTP 200으로 오류 본문(`{"code":401,"result":false,...}`)을 돌려줄 수 있어 `drmFailure`로 거른다. 토큰은 환경변수(`DRM_API_KEY`)로만 받는다. **코드·git·로그에 넣지 않는다**(Python 원본 `aidea-crawler` master의 `file.py`에는 하드코딩된 토큰이 있다. 옮기지 않는다).
- **콜백**: `callback_url`은 선택이고 `http`/`https` 형식만 검사한다. **호스트 허용 목록은 없다**(내부 호출. 예전 `mts.callback_hosts`는 제거됨). 서명도 없다. 2xx가 아니면 실패.
- **AWS** (`aws.ap-northeast-2`, 계정 `897722678530`, 로컬은 `profile: aidea`):

  | 리소스 | dev | live |
  |---|---|---|
  | DynamoDB | `aidea-mts-dedupe-dev` | `aidea-mts-dedupe` (온디맨드, TTL `expires_at`. 삭제 방지·PITR 꺼짐) |
  | S3 | `aidea-mts`, prefix `dev` | 같은 버킷, prefix `live` |
  | SQS | `aidea-mts-dev-queue` | `aidea-mts-queue` |

  리소스 이름은 설정에서 읽고, **API·워커 모두 기동 시 `dynamodb.mts`/`s3.bucket.mts`/`sqs.url.mts`가 없으면 중단**한다. S3는 목록 조회와 `NoSuchKey` 판별에 `s3:ListBucket` 권한이 필요하다(없으면 `AccessDenied`).

## 컨벤션과의 차이 (레거시)

- `router/mts`는 패키지 전역 var(`mtsService`, `requestsService`)를 `Router()`에서 세팅하고 핸들러가 이를 읽는다. `go-conventions.md`의 `api` 구조체 방식이 아니다. 핸들러를 크게 고치면 `api` 구조체로 전환한다.
- `config/index.go`는 `cfg.Get()` 싱글톤 + `init()` 로드 방식(다른 서비스와 같은 레거시). `init()`이 `.env`를 읽는다. `AIDEA_ACCESS_ROLE`이 비면 부팅 시 panic한다.
- **S3는 `aidea-api-common/aws`의 `S3Client`를 쓰지 않고** SDK 클라이언트를 `region.Config()`로 직접 만든다. 공통 클라이언트에 `List`가 없어서다. 버킷 설정의 `suffix`는 지원하지 않는다.
- 설계는 라이브러리가 아니라 **서비스**다.

## 알려진 주의점

- **요청 한 번이 MTS 호출 + S3 저장 + 게시물 수만큼의 DynamoDB 쓰기 + SQS 적재를 동기로 기다린다.** 서버 `timeout.write`(5초)와 MTS 타임아웃(3초)이 짧다. 하루 변경이 수백 건이면 부족할 수 있다.
- `failed`가 되면 성공한 게시물도 조회할 수 없다(README 미결정 6).
- 같은 게시물이 하루 안에 다시 수정돼도 키에 수정 시각이 없어 `replay`로 처리된다(첨부를 다시 받지 않음). 바로 반영하려면 `force`. `replay`는 지금 첨부 `content`를 채우지 않는다(README 미결정 7).
- `GET /mts/changes`의 `replay_post_nos` 예측은 미구현이다. `Dedupe.Exists`가 이 용도로 남아 있다.
- 여러 페이지에 걸친 표는 PDF 구간 경계(5페이지)에서 나뉜다. 프롬프트로는 막을 수 없다.
- **이미지 하나에 바이너리 두 개**: `Dockerfile`이 `/app/aidea`(API, 기본 `CMD`)와 `/app/worker`를 빌드한다. ENTRYPOINT는 `dumb-init`이라 워커 컨테이너는 `command`가 아니라 **`args: ["/app/worker"]`**로 띄운다(지정하지 않으면 API가 한 번 더 뜬다).
- **배포 매니페스트**(`argocd-apps/aidea/aidea-api-mts`)는 작성 중이다. 확인할 것: 서버는 `:5006`을 하드코딩하는데 매니페스트 포트·프로브·Service가 5003이다. 워커에는 `preStop: sleep`을 두지 않는다(preStop 시간도 `terminationGracePeriodSeconds` 300초에 포함돼 graceful shutdown 시간을 깎는다). 워커는 I/O 대기 위주라 CPU 기준 HPA로는 늘지 않는다.

## 테스트

- 표준 `testing`. 외부 시스템은 전부 **가짜 구현**(`memDedupe`, `memTracker`, `memBlob`, `memQueue`, `stubMTS`, `fakeDynamo`, `fakeS3`, `fakeSQS`, `echoCall`·`fakeSpinx` 등)으로 대체해 외부 의존 없이 돈다. MTS 클라이언트는 `httptest` 서버로 시험한다.
- **실행**: `go test ./... -race`. `-race`는 동시 선점·저장·PDF 구간 경로 때문에 항상 켠다(가짜 구현도 잠금을 가져야 한다). `aidea-api-common/types`가 `HASH_KEY`를 요구하는데 `.env`에 있다.
- 요청 처리 로직은 `fixture`(`requests_test.go`)로 조립한다. 상태 흐름은 `f.finish(t, reqID)`로 "워커가 게시물을 모두 끝냄"을 흉내낸다.
- spinx 요청 메시지는 `system`, `cache`, `user` 순이다. 테스트에서 user 메시지는 `userMessage(req)`로 꺼낸다(인덱스로 꺼내지 않는다).
- **실제 AWS·spinx 검증은 저장소에 남기지 않는다.** 필요하면 임시 `service/zz_*_test.go`를 만들어 확인하고 **끝나면 파일과 테스트 데이터를 지운다**.
  - AWS: `aidea` 프로필, dev 리소스. 운영 데이터와 겹치지 않게 `99xxxx` 같은 게시판 코드와 새 UUID를 쓴다. 정리: `aws s3 rm s3://aidea-mts/dev/{request_id}/ --recursive`, DynamoDB는 `Release`/`Delete`. 다른 사람의 키·객체는 건드리지 않는다.
  - spinx: `.env`의 `SPINX_API_KEY`를 `config` import로 읽는다(값을 출력하지 않는다). 샘플은 `sample/`에 있다. 결과 JSON을 프로젝트 루트에 남겼다면(`spinx_*.json`) **샘플 문서 내용이 들어 있으니 커밋하지 않는다.** 호출 수를 보고한다.
  - zsh에서 `$VAR`에 담은 인자 여러 개는 단어로 쪼개지지 않으니 명령 인자를 변수에 모아 쓰지 않는다.

## 빌드 / 실행

```bash
go run .                       # API, ENV=local 기본, :5006
go run ./cmd/worker            # 워커
go build ./... && go vet ./... && gofmt -l .
go test ./... -race
```

- 필수 환경: `AIDEA_ACCESS_ROLE`, `JWT_SECRET_KEY`, `SPINX_API_KEY`, `DRM_API_KEY`(yaml `${...}` 치환, 로컬은 `.env`), 로컬은 AWS 프로필 `aidea`.

## 자주 건드리는 지점

- **새 엔드포인트** → `router/mts`에 핸들러, `Router()`에 등록, `service.Requests` 인터페이스에 메서드, 테스트 가짜(`fakeRequests`), README와 `openapi.yaml` 갱신.
- **응답·콜백 필드** → `types/request.go`(`ResultResponse`, `ResultProgress`, `BoardCallback`). 콜백과 결과 조회 형식을 같이 맞추고 README·`openapi.yaml`을 함께 고친다. 요청 조건처럼 진행 기록에서 와야 하는 값은 `RequestMeta`와 `dynamoTracker`(속성 상수, `Start`, `parseRequestState`), `memTracker`까지 고친다.
- **게시물 필드 이름** → `service/snake.go`. 원본 필드는 자동으로 이름만 바뀌어 나간다. 내보내면 안 되는 필드는 `internalFields`.
- **첨부 파싱·프롬프트** → `service/spinx.go`(`PDFPrompt`, `ImagePrompt`, 상수), 형식 추가는 `service/parser.go`의 `parsers`. 프롬프트를 바꾸면 실제 샘플로 spinx를 호출해 확인한다(단위 테스트는 내용을 검사하지 않는다).
- **중복 키·S3 경로 형식** → `service/keys.go`만 고친다(`DedupeKey`, `PostKey`, `OutputKey`, `ParseOutputKey`). 키 형식을 바꾸면 기존 키·객체는 TTL/수명으로 사라질 때까지 남는다.
- **상태 전이** → `service/tracker.go`의 `transitions`, 테스트 가짜 `memTracker`, README 전이 표.
- **새 AWS 호출** → 해당 구현체의 좁은 인터페이스에 메서드 추가 → 가짜에도 추가.
- **새 설정** → `config.Config`/`MTSConfig` 필드와 환경별 yaml 세 개(`local`/`dev`/`live`)를 함께 고친다.
