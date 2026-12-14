---
inclusion: fileMatch
fileMatchPattern: 'argocd-apps/{helm/amazon-cloudwatch,terraform}/**'
---
# EKS 신규 생성 시 CloudWatch Observability 점검 목록
EKS 클러스터를 새로 만들고 `amazon-cloudwatch-observability`(Container Insights, Fluent Bit)를 올릴 때 확인할 항목이다. 2026-12-14 `aidea-aws-k8s-2026` 클러스터 점검 결과를 바탕으로 한다. 새 클러스터 작업이 시작되면 이 목록을 사용자에게 먼저 알려준다.

## 1. 설치 방식과 버전
- 현재 `aidea-aws-k8s-2026`은 EKS 애드온이 아니라 **Argo CD가 Helm 차트로 설치**했다 (`list-addons` 결과 비어 있음). 정의는 `argocd-apps/helm/amazon-cloudwatch/` (`application.yaml`, `aidea.yaml`, `ax.yaml`, `values.yaml.origin`).
- `application.yaml`의 `targetRevision`이 **4.10.3**에 고정되어 있다. 2026-06-02 설치 당시 최신은 5.4.0이었고, 2026-11-27 기준 최신은 **8.0.1**이다.
- 새 클러스터는 오래된 고정 버전을 복사하지 말고, 설치 시점의 최신 차트(또는 EKS 애드온 최신 버전)를 확인해서 정한다. 애드온 버전도 같은 번호 체계다 (`v8.0.1-eksbuild.1`이 k8s 1.36 기본 버전).
  ```bash
  aws eks describe-addon-versions --addon-name amazon-cloudwatch-observability \
    --kubernetes-version <k8s버전> --query 'addons[0].addonVersions[0:5].[addonVersion,compatibilities[0].defaultVersion]' --output text
  ```
- 설치 방식은 하나만 쓴다. EKS 애드온과 Helm/Argo 설치를 섞으면 리소스가 충돌한다.
- 4.x에서 8.x로 올릴 때의 변경점은 차트 `UPGRADING.md`(8.0.0 항목: Target Allocator 셀렉터 형식, OTLP 호스트 포트 4317/4318 기본 활성화, CRD 업데이트 Job)를 먼저 읽는다. 새 클러스터는 이 영향이 없으므로 처음부터 최신으로 설치하는 편이 낫다.

## 2. Fluent Bit 이미지
- 기본 값은 `aws-for-fluent-bit:3.2.4`(차트 4.10.3)다. 최신 차트의 기본값은 3.5.9, 최신 이미지는 3.5.12(2026-12-10)다.
- 이미지를 따로 고정하지 않는 한 차트 버전을 올리면 같이 바뀐다.

## 3. kubelet 연결 에러
- 증상: Fluent Bit 로그에 `[filter:kubernetes] kubelet upstream connection error`, `[tls] error: unexpected EOF`가 반복된다.
- 기본 설정은 `Use_Kubelet On`, `Kubelet_Port 10250`이다 (`values.yaml.origin`의 Linux `application-log.conf`). `Kube_URL`은 API 서버를 가리키지만 kubelet 조회를 같이 켜 둔 상태다. DaemonSet에는 `HOST_IP` 환경변수가 없다.
- **원인은 확정하지 못했다.** 이미지 버전 차이가 원인이라는 근거도 찾지 못했다. 로그 유실로 이어지는지도 확인하지 못했다.
- 대응 후보: `application-log.conf`에서 `Use_Kubelet`, `Kubelet_Port` 두 줄을 제거해 API 서버 방식으로 바꾼다. 단점은 두 가지다.
  - `extraFiles`는 키 단위로 통째로 교체되므로 `application-log.conf` 전체를 `aidea.yaml`에 넣어야 한다.
  - `Use_Pod_Association On`이 kubelet 없이 동작하는지 확인하지 못했다.
- 2026-12-14에 시도했다가 변경 범위가 크다는 이유로 되돌렸다. 새 클러스터라면 처음부터 적용해 보고, 로그 스트림에 Pod 메타데이터가 붙는지 확인한다.
- 먼저 로그 유실 여부를 확인한다.
  ```bash
  kubectl -n amazon-cloudwatch logs -l k8s-app=fluent-bit --tail=2000 --prefix | grep -c "kubelet upstream connection error"
  ```

## 4. Argo CD에서 인증서가 계속 바뀌는 문제
- 차트는 `admissionWebhooks.autoGenerateCert.enabled: true`, `recreate: true`가 기본이고, 렌더링할 때 Helm `genCA`/`genSignedCert`로 인증서를 만든다. Argo CD는 `helm template`으로 렌더링하므로 `lookup`(기존 Secret 재사용)이 빈 값이 된다. 그래서 렌더링마다 인증서가 새로 생성되는 것으로 **추정**한다. 실제로 Secret 값이 바뀌는지는 확인하지 못했다.
- 대상 리소스:
  - Secret(`amazon-cloudwatch` 네임스페이스): `amazon-cloudwatch-observability-agent-cert`, `-agent-client-cert`, `-agent-server-cert`, `-agent-ta-client-cert`, `-controller-manager-service-cert`
  - `amazon-cloudwatch-observability-mutating-webhook-configuration`, `amazon-cloudwatch-observability-validating-webhook-configuration`의 `caBundle`
- 대응 방법
  1. **Application `spec.ignoreDifferences`**: Secret은 `jsonPointers: [/data]`, webhook은 `jqPathExpressions: [.webhooks[].clientConfig.caBundle]`로 무시한다. `RespectIgnoreDifferences=true`가 있어야 sync 때 덮어쓰지 않는다 (`application.yaml`에는 이미 있음, `ignoreDifferences` 항목은 없음). 변경 범위가 작아 권장한다.
  2. **cert-manager**: `admissionWebhooks.certManager.enabled: true`. 클러스터에 cert-manager 설치와 운영이 따로 필요하다. 2026-12-14 기준 이 클러스터는 cert-manager를 쓰지 않는다.
- 적용 전에 Argo CD UI에서 해당 리소스가 실제로 OutOfSync로 뜨는지부터 확인한다.
- 인증서는 10년짜리 자체 서명이라 만료 문제는 없다.

## 5. 새 클러스터 설정 체크
- `aidea.yaml`/`ax.yaml`에 클러스터별 값을 넣는다: `clusterName`, `region`, 필요하면 `manager.nodeSelector`/`tolerations`. `aidea.yaml`은 `aidea.io/node-role: system` 노드와 `CriticalAddonsOnly` toleration을 쓴다.
- aidea용 Application 정의는 `argocd-apps` 저장소에서 찾지 못했다 (`application.yaml`은 `ax-amazon-cloudwatch-observability`용). 새 클러스터용 Application이 어디에 정의되는지, `valueFiles`에 클러스터별 파일이 들어가는지 확인한다.
- 노드 보안그룹에서 Pod 대역 -> 노드 10250 포트 인바운드가 막혀 있지 않은지 확인한다 (kubelet 방식을 유지할 때).
- OTLP 기본 활성화(8.x)로 노드의 4317/4318 포트를 쓰는 다른 수집기가 있으면 충돌한다. 필요 없으면 `otlp.enabled: false`.
- IRSA/Pod Identity로 CloudWatch Agent 서비스 계정 권한(`CloudWatchAgentServerPolicy`)이 연결되었는지 확인한다.
