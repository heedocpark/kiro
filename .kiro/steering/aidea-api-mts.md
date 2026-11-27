---
inclusion: fileMatch
fileMatchPattern: 'aidea-api-mts/**'
---
# AIDEA-API-MTS
MTS 게시판의 변경 데이터를 수집해 S3에 저장하고, 호출자(aidea, readyset)에게 결과를 전달하는 **비동기 크롤링 서비스**. 기존에 `aidea-api/router/crawler`와 `aidea-crawler/fetch`에 나뉘어 있던 MTS 수집을 공통화했다. 이 서비스는 **수집까지만** 한다. 청킹·임베딩·색인(RAG)과 파일 파싱은 각 솔루션이 한다.

- **모듈 경로**: `github.com/mz-team-ax/aidea-api-mts`
- **Go 버전**: 1.26.3
- **경로**: `/Users/phddy/Projects/dx/aidea-api-mts`
- **HTTP 포트**: `:5006` (`main.go`에 하드코딩)
- **API·설계 상세**: 레포 `README.md`가 1차 소스(엔드포인트, 요청/응답, S3 레이아웃, DynamoDB 스키마, 미결정 항목). 이 문서는 **코드 구조와 바꾸면 깨지는 규칙, 작업 시 컨벤션**에 집중한다.
- **현재 상태**: API(`changes`, `requests`, `posts`, 결과 조회, 상태 변경)는 구현됨. **워커(SQS 소비, 첨부 DRM 다운로드, 콜백)는 아직 없다.** 메시지는 큐에 쌓이기만 하고, 상태는 `pending`에서 움직이지 않는다.

> 공통 Go 컨벤션은 `go-conventions.md`를 따른다. 이 레포가 다르게 가는 부분은 아래 "컨벤션과의 차이"에 정리했다.

## 동작 요약

```
POST /mts/requests {search_date, service_code, board_codes, callback_url?, force?}
  1. MTS 호출 (날짜+게시판 → 변경된 글 전체)         service.MTS.Changes
  2. 글을 S3에 저장  {request_id}/{board}/{post}.json  service.Blob.Put   (MTS 원본 그대로)
  3. 게시물마다 DynamoDB 키 선점 → crawl / replay      service.Dedupe.Claim  (mts:{board}:{post}, TTL 24h)
  4. 요청 진행 기록 pending                          service.Tracker.Start
  5. 게시물마다 SQS 메시지                            service.Queue.SendPosts
  → 202 {request_id, boards:[{board_code, post_nos, replay_post_nos}]}

GET /mts/requests/{id}          completed 만 200+데이터, pending/processing 202, failed 409
PUT /mts/requests/{id}/status   워커가 processing/completed/failed 를 알림
GET /mts/changes                변경 목록만 조회 (저장·큐 없음)
POST /mts/posts                 한 게시판의 특정 게시물들 (중복 판정 없음)
```

## 레이어 구조

SQL이 없어서 `store/`와 `database/`는 없다. 흐름은 `router → service → AWS/MTS` 이다.

- **`router/`** — Fiber 핸들러. `index.go`가 인증(JWT+Redis 세션)과 의존성을 조립하고, `requests.go`가 AWS 리소스로 `service.Requests`를 만든다. `router/mts/`가 핸들러.
- **`service/`** — 전부 여기다. 외부 시스템마다 **작은 인터페이스**를 두고 구현체와 분리한다.
  - `mts.go` `MTS` — MTS 게시판 API 클라이언트 (`config.Api.Get("mts")`의 `board` 엔드포인트)
  - `dedupe.go` `Dedupe` — DynamoDB 중복 키 (`Exists`/`Claim`/`Overwrite`/`Release`)
  - `tracker.go` `Tracker` — DynamoDB 요청 진행 기록 (`Start`/`Done`/`SetStatus`/`Get`/`Delete`)
  - `blob.go` `Blob` — S3 (`Put`/`Get`/`List`). `ErrNotFound`는 `NoSuchKey`를 변환한 값
  - `queue.go` `Queue` — SQS 배치 전송
  - `requests.go` `Requests` — 위를 조합하는 오케스트레이션. 핸들러가 부르는 유일한 서비스
  - `keys.go` — 중복 키, S3 경로 규칙과 파서. **키 형식은 여기서만 만든다**
  - `parallel.go` — `forEach`(동시 실행 헬퍼, 최대 10)
- **`types/`** — 요청·응답·메시지 모델과 검증(`Validate`). MTS 형식(`MtsPost`, camelCase)과 내보내는 형식(`Post`, snake_case)을 분리한다.
- 각 AWS 구현체(`dynamoDedupe`, `dynamoTracker`, `s3Blob`, `sqsQueue`)는 SDK 클라이언트 전체가 아니라 **쓰는 메서드만 모은 인터페이스**(`dynamoAPI`, `s3API`, `sqsAPI`)를 받는다. 테스트에서 가짜로 바꾸기 위해서다. 새 AWS 호출을 쓰면 이 인터페이스에 메서드를 추가한다.

## 바꾸면 깨지는 규칙

### 처리 순서 (`Requests.Submit`)
**MTS → S3 저장 → 키 선점 → `Tracker.Start` → SQS 적재** 순서를 바꾸지 않는다.
- S3 저장을 키 선점보다 먼저 해서, 저장이 실패하면 선점한 키가 없다.
- `Tracker.Start`를 SQS보다 먼저 해서, 워커가 상태를 바꿀 때 요청이 이미 있다.
- 3~5단계가 실패하면 **이 요청이 새로 선점한 키만** 되돌리고(`release`), 시작한 진행 기록을 지운다(`forget`). 이전 요청이 선점한 키는 건드리지 않는다. 정리에는 `context.WithoutCancel`을 쓴다(요청이 취소돼도 되돌려야 한다).
- 메시지에는 글 본문도 S3 키도 담지 않는다. 글 위치는 `PostKey(request_id, board_code, post_no)`로 계산한다.
- **요청 ID는 본문의 `request_id`와 메시지 속성 `request_id`에 모두 싣는다**(`queue.go`, `RequestIDAttribute`). SQS가 붙이는 `MessageId`(콘솔의 `ID` 열)는 정할 수 없는 값이라 요청 ID와 다르다. 이를 "ID가 바뀐다"고 오해하기 쉬우니 요청 추적은 속성이나 본문으로 한다.

### DynamoDB (테이블 하나, 항목 두 종류)
같은 테이블(`aws.ap-northeast-2.dynamodb.mts`, 파티션 키 `id` String, TTL `expires_at`)에 둔다.
- **중복 키** `mts:{board_code}:{post_no}` — 날짜도 수정 시각도 넣지 않는다. 같은 글은 하루(`mts.dedupe_ttl`)에 한 번만 `crawl`, 나머지는 `replay`. 선점은 `attribute_not_exists(id) OR expires_at < :now` 조건부 쓰기.
- **요청 기록** `{request_id}`(UUID) — `status`, `posts`(String Set), `done`(String Set), `error`, TTL(`mts.request_ttl`, 7일). 두 종류는 키가 겹치지 않는다(`mts:` 접두사).
- **TTL 삭제는 지연된다.** 만료 여부를 읽는 쪽이 직접 판단한다(`Exists`, `Get`, 조건식). TTL만 믿지 않는다.
- **DynamoDB Set은 빈 Set과 중복 값을 허용하지 않는다.** `Start`가 정렬·중복 제거하고, 게시물이 없으면 `posts` 속성을 쓰지 않는다.
- 선점·기록은 `forEach`로 동시에 실행한다. `forEach`는 **시작한 호출이 모두 끝난 뒤에** 반환하므로, 호출자가 쌓은 `claimed` 목록이 완전하다. 이 성질을 깨지 않는다.

### 상태 전이 (`tracker.go`의 `transitions` 맵이 유일한 규칙)
`pending → processing → completed | failed`. `completed`·`failed`는 끝 상태이고 서로 바꾸거나 되돌릴 수 없다(`ErrConflict` → 409). 같은 상태로 다시 바꾸는 것은 성공(SQS 중복 전달 대비).
- **마지막 게시물이 끝나면 `Tracker.Done`이 자동으로 `completed`로 바꾼다.** 조건부 쓰기(`status IN (pending, processing)`)라서 완료를 알리는 호출은 요청당 하나이고 `failed`는 덮어쓰지 않는다. `ADD done`은 Set이라 중복 호출에 안전하다.
- **`RequestState.Completed()`는 `status`뿐 아니라 `done >= total`도 본다**(상태를 바꾸기 직전에 워커가 죽어도 완료로 보이게). 단 `failed`는 개수가 같아도 완료가 아니다.
- `SetStatus`는 조건 실패 때 기존 항목을 함께 받아(`ReturnValuesOnConditionCheckFailure: ALL_OLD`) **없는 요청(404)과 허용되지 않는 전이(409)를 구분**한다.
- 전이 규칙을 바꾸면 `transitions`, 테스트 가짜 `memTracker`(`requests_test.go`), README 전이 표를 함께 고친다.

### 조회 게이트
`GET /mts/requests/{id}`는 `completed`일 때만 S3를 읽어 데이터를 준다. `pending`/`processing`은 202, `failed`는 409(성공한 게시물이 있어도 데이터 없음). 완료 전에는 S3를 읽지 않는다. 변경이 없는 요청은 처음부터 `completed`(200, 빈 `boards`)라서 없는 요청(404)과 구분된다.
- 결과는 `{request_id}/` 아래를 목록 조회해 읽는다. 별도 manifest는 없다. 요청마다 경로가 달라 나중 요청이 앞 요청의 결과를 바꾸지 못한다.
- **`request_id`는 URL에서 오므로 `uuid.Parse`로 검증한 뒤에만 S3 키에 쓴다.** 검증 없이 키를 만들면 임의 경로를 읽는다.

### 데이터 표현
- S3에는 **MTS 응답 원본(camelCase, 알 수 없는 필드 포함)** 을 그대로 저장한다. `MtsPost`는 `Raw`에 원본을 보존하고 `MarshalJSON`이 `Raw`를 내보낸다.
- 호출자에게는 `MtsPost.Post()`로 변환한 **snake_case 모델**만 나간다. MTS의 `boardNo`는 `post_no`, 댓글의 `no`는 `comment_no`. 모델에 없는 필드는 응답에서 빠진다(원본은 S3에 남는다). 변환은 이 한 곳에서만 한다. 콜백도 같은 `Post`를 쓴다.
- 빈 배열은 `null`이 아니라 `[]`로 내보낸다(`files`, `comments`, `post_nos`, `replay_post_nos`, `boards`).

## 외부 시스템

- **MTS** (`api.mts`, 엔드포인트 `board`): `POST` 본문 `{searchDate, serviceCodes, boardCodes}`로 **그 날짜에 변경된 글 전체**(본문·첨부·댓글 포함)를 돌려준다. 게시물 번호로 단건 조회하는 API는 없어서, 번호 지정 요청(`/mts/posts`)도 날짜로 조회한 뒤 거른다. 응답 `code`는 문자열 `"200"`이고 이게 아니면 502. 타임아웃은 504. `api.mts.timeout`을 안 두면 읽기 3초(+1초)가 기본이다.
- **AWS** (`aws.ap-northeast-2`, 로컬은 `profile: aidea`):

  | 리소스 | dev | live |
  |---|---|---|
  | DynamoDB | `aidea-mts-dedupe-dev` (생성됨) | `aidea-mts-dedupe` **(없음)** |
  | S3 | `aidea-mts`, prefix `dev` (생성됨) | 같은 버킷, prefix `live` |
  | SQS | `aidea-mts-dev-queue` (생성됨) | `aidea-mts-queue` **(없음)** |

  리소스 이름은 설정에서 읽고, **서비스 기동 시 `dynamodb.mts`/`s3.bucket.mts`/`sqs.url.mts`가 없으면 중단**한다. S3는 목록 조회와 `NoSuchKey` 판별에 `s3:ListBucket` 권한이 필요하다(없으면 `AccessDenied`).
- **콜백 허용 호스트** (`mts.callback_hosts`): 비어 있으면 **모든 콜백 요청을 거부**한다(SSRF 방지). `callback_url`은 선택이고, 있으면 호스트명만 비교한다(`http`/`https`만). 환경별 yaml에서 채워야 콜백 요청이 통과한다.
- DRM 토큰은 설정/환경변수로만 받는다. **코드·git·로그에 넣지 않는다**(Python 원본 `aidea-crawler` master의 `file.py`에는 하드코딩된 토큰이 있다. 옮기지 않는다).

## 컨벤션과의 차이 (레거시)

- `router/mts`는 패키지 전역 var(`mtsService`, `requestsService`)를 `Router()`에서 세팅하고 핸들러가 이를 읽는다. `go-conventions.md`의 `api` 구조체 방식이 아니다. 핸들러를 크게 고치면 `api` 구조체로 전환한다(테스트도 `&api{...}` 주입으로 단순해진다).
- `config/index.go`는 `cfg.Get()` 싱글톤 + `init()` 로드 방식(다른 서비스와 같은 레거시). `AIDEA_ACCESS_ROLE`이 비면 부팅 시 panic한다.
- **S3는 `aidea-api-common/aws`의 `S3Client`를 쓰지 않고** SDK 클라이언트를 `region.Config()`로 직접 만든다. 공통 클라이언트에 `List`가 없어서다. 버킷 설정의 `suffix`는 지원하지 않는다.
- 설계는 라이브러리가 아니라 **서비스**다(`aidea-api-common`처럼 import해서 쓰는 모듈이 아님).

## 알려진 주의점

- **`middleware/usage.go`는 스켈레톤에서 딸려온 `aidea-api-spinx` 복사본**이다. 라우터가 쓰지 않는데도 `aidea-api-spinx`를 `go.mod`에 끌어온다. 새 코드에서 쓰지 않고, 정리할 때 삭제한다.
- **요청 한 번이 MTS 호출 + S3 저장 + 게시물 수만큼의 DynamoDB 쓰기 + SQS 적재를 동기로 기다린다.** 서버 `timeout.write`(5초)와 MTS 타임아웃(3초)이 짧다. 하루 변경이 수백 건이면 부족할 수 있다.
- **워커가 없는 동안 모든 요청이 `pending`이라 조회가 202만 준다.** 직접 열어 보려면 `PUT /mts/requests/{id}/status`로 `completed`를 보낸다(게시물이 남아 있어도 열리므로 운영 용도로 쓰지 않는다).
- `failed`가 되면 성공한 게시물도 조회할 수 없다. 언제 요청 전체를 `failed`로 보낼지는 워커를 만들 때 정한다(README 미결정 6).
- 같은 게시물이 하루 안에 다시 수정돼도 키에 수정 시각이 없어 `replay`로 처리된다(첨부를 다시 받지 않음). 바로 반영하려면 `force`.
- 첨부파일 저장 위치와 replay 때 이전 첨부를 재사용하는 방법은 미정이다(게시물 JSON이 요청별 경로라서 첨부를 요청별로 두면 재사용이 안 된다).
- `GET /mts/changes`의 `replay_post_nos` 예측은 미구현이다. `Dedupe.Exists`가 이 용도로 남아 있다.
- **`er.WithError(err)`는 쓰지 않는다.** 원인은 `er.WithKeyValue("cause", err.Error())`로 남긴다(`go-conventions`/auth 스티어링 참고).

## 테스트

- 표준 `testing`. 외부 시스템은 전부 **가짜 구현**(`memDedupe`, `memTracker`, `memBlob`, `memQueue`, `stubMTS`, `fakeDynamo`, `fakeS3`, `fakeSQS`)으로 대체해 외부 의존 없이 돈다. MTS 클라이언트는 `httptest` 서버로 시험한다.
- **실행**: `HASH_KEY=test go test ./... -race`. `aidea-api-common/types`가 import 시점에 `HASH_KEY`를 요구해서 임시 값이 필요하다. `-race`는 동시 선점·저장 경로 때문에 항상 켠다(가짜 구현도 잠금을 가져야 한다).
- 요청 처리 로직은 `fixture`(`requests_test.go`)로 조립한다. 상태 흐름은 `f.finish(t, reqID)`로 "워커가 게시물을 모두 끝냄"을 흉내낸다(완료 전에는 조회가 막혀 있다).
- **실제 AWS 검증은 저장소에 남기지 않는다.** 필요하면 임시 `_test.go`를 만들어(`aidea` 프로필, dev 리소스) 확인하고 **끝나면 파일과 테스트 데이터를 지운다**.
  - 운영 데이터와 겹치지 않게 `99xxxx` 같은 게시판 코드와 새 UUID를 쓴다.
  - 정리: `aws s3 rm s3://aidea-mts/dev/{request_id}/ --recursive`, DynamoDB는 `Release`/`Delete`. 로컬에서 직접 만든 다른 사람의 키·객체는 건드리지 않는다.
  - zsh에서 `$VAR`에 담은 인자 여러 개는 단어로 쪼개지지 않으니 `aws` 명령 인자를 변수에 모아 쓰지 않는다.

## 빌드 / 실행

```bash
go run .                       # ENV=local 기본, :5006
go build ./... && go vet ./... && gofmt -l .
HASH_KEY=test go test ./... -race
```

- 필수 환경: `AIDEA_ACCESS_ROLE`, `JWT_SECRET_KEY`(yaml `${...}` 치환), 로컬은 AWS 프로필 `aidea`.
- **Dockerfile / Jenkinsfile / `argocd-apps`는 아직 없다.** 배포 구성은 워커 설계(같은 프로세스 vs 별도 프로세스)가 정해진 뒤에 만든다.

## 자주 건드리는 지점

- **새 엔드포인트** → `router/mts`에 핸들러, `Router()`에 등록, `service.Requests` 인터페이스에 메서드, 테스트 가짜(`fakeRequests`)와 README 갱신.
- **중복 키·S3 경로 형식** → `service/keys.go`만 고친다(`DedupeKey`, `PostKey`, `ParsePostKey`). 키 형식을 바꾸면 기존 키·객체는 TTL/수명으로 사라질 때까지 남는다. README, 워커가 계산하는 경로를 함께 확인한다.
- **상태 전이** → `service/tracker.go`의 `transitions`, 테스트 가짜 `memTracker`, README 전이 표.
- **응답 필드 추가** → MTS 필드는 `types/mts.go`(`MtsPost` 등), 내보내는 필드는 `types/post.go`의 `Post`와 `MtsPost.Post()`. 둘을 따로 고쳐야 한다.
- **새 AWS 호출** → 해당 구현체의 좁은 인터페이스(`dynamoAPI`/`s3API`/`sqsAPI`)에 메서드 추가 → 가짜(`fakeDynamo`/`fakeS3`/`fakeSQS`)에도 추가.
- **새 설정** → `config.Config`/`MTSConfig` 필드와 환경별 yaml 세 개(`local`/`dev`/`live`)를 함께 고친다.
- **워커를 만들 때** → `Blob`, `PostKey`, `Tracker`, `types.PostMessage`를 재사용한다. 메시지를 받으면 `SetStatus(processing)`, 게시물마다 `Done`, 영구 실패는 `SetStatus(failed, 사유)`. `crawl`/`single`은 첨부를 받고 `replay`는 콜백만 보낸다.
