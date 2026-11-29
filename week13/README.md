# 13주차 – GitOps(Argo CD)와 모니터링

GitHub ID: soojin060926 / 저장소: https://github.com/soojin060926/devops

## 0. 이번 주 한 줄 요약
"Git이 곧 진실." 클러스터에 직접 명령하지 않고 Git만 바꿨더니 Argo CD가 클러스터를 Git에 맞춰 주었다.

## 1. Argo CD 설치와 애플리케이션 등록
- `argocd` 네임스페이스를 만들고 stable 매니페스트를 `--server-side --force-conflicts`로 적용했다. Pod 7개가 모두 `1/1 Running`이 되었다.
- `kubectl port-forward svc/argocd-server -n argocd 8443:443`으로 `https://localhost:8443`에 접속하고, 초기 비밀번호는 `argocd-initial-admin-secret`을 `base64 -d`로 확인했다.
- `argocd-application.yaml`(저장소 루트)로 `guestbook` Application을 등록했다. `path: guestbook/k8s`, `automated: prune, selfHeal`.
- 등록 설정도 PR #8(`ops/argocd-app`)로 Git에 기록했다.

![Argo CD guestbook Synced/Healthy](images/01-argo-synced.png)

## 2. 실습 1 – Git만 바꿔서 replicas 2 → 4
`deployment.yaml`의 `replicas: 2`를 `4`로 바꾸는 PR #9를 머지했다. `kubectl scale`은 입력하지 않았는데 Pod가 4개가 되었다.

![변경 전 Pod 2개](images/02-before-pod2.png)
![kubectl get pods (Pod 4개)](images/03-scale4-terminal.png)
![Argo 그래프 Pod 4개](images/04-argo-pod4.png)

## 3. 실습 2 – 손으로 바꾸면 되돌린다 (selfHeal)
`kubectl scale deployment guestbook --replicas=10`으로 10개까지 늘렸더니 Argo CD가 곧 Git 기준인 4개로 되돌렸다. Git에 없는 변경은 인정하지 않는다.

![selfHeal](images/05-selfheal.png)

## 4. 실습 3 – 롤백은 git revert
`git revert abb95f9 --no-edit`로 PR #10을 머지하자 Argo CD가 replicas 2로 복구했다. 되돌린 기록도 커밋으로 남는다.

![롤백](images/06-rollback.png)

## 5. 실습 4 – prune
`guestbook/k8s/hello.yaml`(ConfigMap)을 추가한 PR #11을 머지하자 클러스터에 `hello`가 생겼다. 파일을 지운 PR #12를 머지하자 클러스터에서도 `hello`가 삭제되었다(`NotFound`). 지울 때도 `kubectl delete`가 아니라 Git에서 지운다.

![hello 생성](images/07-prune-hello-created.png)
![Argo에서 hello 사라짐](images/08-argo-hello-gone.png)
![kubectl get cm hello → NotFound](images/09-notfound.png)

## 6. 실습 5 – 이미지 배포 (CI → Git → Argo CD)
1. 코드 수정(제목 `new` → `CI/CD`) PR #13 머지 → GitHub Actions가 `ghcr.io/soojin060926/guestbook:b3fda34` 이미지 게시 (태그 = 머지 커밋 해시)
2. `deployment.yaml`의 `image:`를 `:v1` → `:b3fda34`로 바꾸는 PR #14 머지 (배포 기록이 Git에 남음)
3. Argo CD가 변경을 감지해 롤링 업데이트(새 Pod 2개가 Running이 된 뒤 옛 Pod가 Terminating)

`kubectl`로 배포하지 않았고, 코드 PR과 태그 PR만 진행했다. 방명록 제목이 "방명록 (k8s) CI/CD"로 바뀌었다.

![gh run list와 TAG](images/10-ghrunlist-tag.png)
![방명록 화면](images/11-guestbook-cicd.png)
![Argo 그래프 (새 ReplicaSet)](images/12-argo-graph-after.png)
![kubectl get pods](images/13-kubectl-get-pods.png)

## 7. 모니터링
- `minikube addons enable metrics-server` 후 `kubectl top`으로 사용량 확인
  - 노드: CPU 1467m (9%), 메모리 2671Mi (35%)
  - guestbook Pod: CPU 1m, 메모리 27~28Mi / redis: CPU 5m, 메모리 9Mi
  - `1m`은 1밀리코어(CPU 1개의 0.1%), `28Mi`는 약 30MB
- `kubectl logs -l app=guestbook --tail=20`으로 `/healthz`, `/readyz` 200 확인, `grep -i error`는 결과 없음
- Helm으로 kube-prometheus-stack을 설치하고 Grafana(`localhost:3000`)에서 `Kubernetes / Compute Resources / Pod` 대시보드를 확인했다. CPU 사용량(약 0.002)이 requests(0.1), limits(0.5)보다 훨씬 낮아 여유가 있다.

![kubectl top](images/14-top.png)
![kubectl logs](images/15-logs.png)
![Grafana Pod 대시보드](images/16-grafana.png)

## 8. 개념 정리
| 구분 | 푸시(CI가 배포) | 풀(Argo CD) |
|---|---|---|
| 클러스터를 바꾸는 주체 | 바깥의 CI | 클러스터 안의 Argo CD |
| 필요한 권한 | CI에 클러스터 접속 권한 | 바깥에 줄 권한 없음 |
| 되돌리기 | 파이프라인 재실행 | git revert |

- drift: 클러스터 상태가 Git의 선언에서 벗어난 것. selfHeal이 Git 값으로 되돌린다.
- prune: Git에서 지운 리소스를 클러스터에서도 삭제.
- Synced + Degraded: Git대로 배포했지만 내용이 틀린 경우(예: 없는 이미지 태그 → ImagePullBackOff).
- 배포 전략: Recreate(전부 내리고 새로), Rolling(점진 교체, 기본값), Blue/Green(미리 띄우고 한 번에 전환), Canary(일부에게만 먼저). A/B 테스트는 배포 전략이 아니라 "어느 쪽이 더 좋은가"를 묻는 실험.
- 메트릭(숫자) / 로그(텍스트) / 트레이스(요청의 여정). Prometheus가 /metrics를 Pull로 수집하고 Grafana가 시각화한다.

## 9. 막혔던 것 (증상 → 확인 → 원인 → 조치 → 결과)
**(1) Argo CD 설치 명령 오류**
- 증상: `error: flag needs an argument: 'f' in -f`
- 확인: 긴 명령의 `\` 줄바꿈이 터미널에서 끊겨 URL이 별도 명령으로 실행됨
- 조치: 한 줄로 붙여 넣어 다시 실행 → 결과: 설치 성공

**(2) 노트북 재부팅 후 guestbook Pod가 0/1, Argo CD Degraded**
- 증상: `kubectl get pods`에서 guestbook `0/1 Running`, Argo CD에서 빨간 하트
- 확인: `kubectl logs deploy/guestbook`에서 `/healthz`는 200인데 `/readyz`만 계속 503
- 원인: 재부팅으로 Redis가 먼저 끊기면서 앱이 Redis 연결을 다시 맺지 못함 (살아는 있으나 준비 안 됨)
- 조치: `kubectl delete pod -l app=guestbook` (Git 설정은 건드리지 않아 selfHeal과 충돌 없음)
- 결과: 새 Pod 2개가 `1/1 Running`, Argo CD Healthy
- 배운 점: `rollout restart`는 Pod 템플릿을 바꿔서 selfHeal이 되돌릴 수 있으므로 Pod 삭제가 안전하다.

**(3) argocd-redis Pod가 Unknown**
- 확인: 재부팅 후 `kubectl get pods -n argocd`에서 `Unknown`
- 조치: `kubectl delete pod -n argocd -l app.kubernetes.io/name=argocd-redis` → 새 Pod `1/1 Running`

**(4) `kubectl top`이 Metrics API not available**
- 원인: metrics-server Pod가 아직 ContainerCreating
- 조치: 1~2분 기다린 뒤 재실행 → 숫자 표시

**(5) Grafana 그래프가 No data**
- 확인: pod 선택값이 이미 사라진 옛 Pod(`548c8df448-…`)였음
- 조치: 현재 Pod(`658db44674-…`)로 변경 → 그래프 표시
