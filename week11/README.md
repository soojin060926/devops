# Week11 - ConfigMap, Secret, probe

사용한 도구: minikube (docker driver), 이미지: ghcr.io/soojin060926/guestbook:v1, Redis: redis:7-alpine

## 1. Secret을 base64 -d로 읽은 화면
- `kubectl get secret guestbook-secret -o yaml`로 보면 `REDIS_PASSWORD: ZGV2b3BzMTIzNA==`처럼 이상한 글자로 보임
- `kubectl get secret guestbook-secret -o jsonpath='{.data.REDIS_PASSWORD}' | base64 -d` 를 실행하면 `devops1234`가 그대로 출력됨
- 안전하지 않은 이유: Secret의 data는 암호화가 아니라 base64 인코딩이라 누구나 풀 수 있음. 화면에 바로 안 보일 뿐 잠긴 것이 아님
- 그래서 `secret.yaml`은 git에 올리지 않고(.gitignore), 비밀번호를 `CHANGE_ME`로 바꾼 `secret.yaml.example`만 올림

![Secret base64](images/secret-base64.png)

## 2. ConfigMap/Secret/Redis 연결
- ConfigMap `guestbook-config`(APP_TITLE, THEME_COLOR, REDIS_HOST, REDIS_PORT)와 Secret `guestbook-secret`(REDIS_PASSWORD)을 만들고 `envFrom`으로 Deployment에 주입
- Redis Deployment와 ClusterIP Service(`redis`)를 만들고 비밀번호는 Secret에서 `secretKeyRef`로 받음
- 로그에 `[INFO] Redis 연결 성공: redis:6379`가 나오고 화면에 "저장소: Redis"가 표시됨
- 따옴표를 빼면 `#16a34a`는 주석으로 읽혀 값이 사라지고 `6379`는 숫자로 읽혀서 에러가 나므로 문자열은 따옴표로 감쌈

![초록색 방명록](images/configmap-green.png)

## 3. ConfigMap만 바꿔서 제목과 색이 바뀐 화면
- `kubectl edit configmap guestbook-config`로 `APP_TITLE`을 "New 방명록 (k8s)", `THEME_COLOR`를 `#e11d48`로 바꾸고 `kubectl rollout restart deployment guestbook` 실행
- 이미지를 다시 빌드하지 않았고 코드도 고치지 않았는데 제목과 색이 바뀜 (같은 이미지, 다른 ConfigMap)
- 방명록 글(양수진 / 안녕하세용)이 그대로 남아 있음 -> 글이 Pod가 아니라 Redis에 있어서 Pod가 새로 떠도 사라지지 않음 (10주차에는 Pod마다 글이 따로였음)
- restart가 필요한 이유: 환경 변수는 컨테이너가 시작할 때만 읽혀서, ConfigMap을 고쳐도 떠 있는 Pod는 옛 값을 씀

![설정만 바꾼 화면](images/configmap-changed.png)

## 4. readiness 실패 (READY 0/1)
- `kubectl scale deployment redis --replicas=0`으로 Redis를 내리자 guestbook Pod 2개가 `Running 0/1`이 됨 (RESTARTS는 0)
- 앱은 살아 있지만 Redis에 연결이 안 되어 `/readyz`가 503을 주고, 서비스가 이 Pod들에게 요청을 보내지 않음 (재시작은 하지 않음)
- 이후 redis를 `--replicas=1`로 되살렸는데도 guestbook이 계속 `0/1`이었음
  - 확인: `describe pod`의 Events에 `Readiness probe failed: HTTP probe failed with statuscode: 503`이 x63번 쌓임, `kubectl logs`에는 `GET /healthz 200`과 `GET /readyz 503`이 번갈아 찍힘
  - 원인: liveness(`/healthz`)는 통과해서 재시작되지 않았고, 앱이 Redis가 죽었을 때 끊긴 연결을 다시 잡지 못함
  - 조치: `kubectl rollout restart deployment guestbook` 으로 Pod를 새로 띄우자 `1/1`로 복구됨

## 5. liveness 실패 (RESTARTS 증가)
- `kubectl patch`로 livenessProbe 경로를 일부러 `/devops`로 바꿈 (periodSeconds 5, failureThreshold 2)
- `kubectl get pods -w`에서 새 Pod의 RESTARTS가 1, 2로 계속 올라감
- `describe pod` Events: `Liveness probe failed: HTTP probe failed with statuscode: 404` (x16), `Container web failed liveness probe, will be restarted` (x6), `Back-off restarting failed container web`
- 앱은 멀쩡한데 probe 경로만 틀려도 쿠버네티스가 계속 죽였다 살림 -> probe 경로를 잘못 쓰면 정상 앱도 재시작됨
- 원복: `kubectl apply -f k8s/deployment.yaml`로 `/healthz`로 되돌리자 새 Pod 2개가 `1/1 Running`, RESTARTS 0

![liveness Events](images/liveness-events.png)

## 6. 트러블슈팅 3단 루틴 (내 말로)
1. `kubectl get pods`로 상태부터 봄 (STATUS, READY, RESTARTS)
2. `kubectl describe pod <이름>`의 맨 아래 Events를 봄 (대부분 답이 여기 있음)
3. `kubectl logs <이름>`으로 앱 자체의 에러를 봄. 계속 죽는 CrashLoopBackOff일 때는 `--previous`로 죽기 전 로그를 봄

- 이번에 겪은 예: Running인데 READY 0/1이면 readiness 실패를 의심 -> describe에서 503 확인 -> logs에서 `/readyz 503` 확인 -> Redis 연결 문제로 판단해 Pod 재시작

## 7. 막혔던 것과 해결
- `cat > k8s/configmap.yaml` 실행 시 `No such file or directory` -> 현재 위치가 `~/devops`였음. `cd ~/devops/guestbook`으로 이동 후 다시 실행
- `kubectl applt`로 오타 -> kubectl이 "Did you mean apply?"라고 알려줌. 다시 입력
- `kubectl get pods -w`를 실험용 터미널이 아닌 곳에서 실행 -> 그 창을 관찰용 터미널로 쓰고 새 탭에서 scale 실행
- 컴퓨터가 꺼진 뒤 Docker Desktop과 `minikube start`로 클러스터를 다시 켬. Redis를 되살린 뒤에도 guestbook이 0/1 -> rollout restart로 해결 (4번 참고)
