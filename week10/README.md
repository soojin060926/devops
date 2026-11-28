# Week10 - Deployment와 Service

사용한 도구: minikube (docker driver), 이미지: ghcr.io/soojin060926/guestbook:v1 / v2

## 1. replicas를 5로 늘린 get pods
- `kubectl scale deployment guestbook --replicas=5` 실행 후 Pod 5개가 Running이 됨
- 기존 Pod(65nfl, 6ptch)는 그대로이고 새 Pod 3개가 몇 초 만에 추가됨 (재시작 없음)
- 다시 replicas=2로 줄이면 새로 만든 Pod 3개가 Terminating 후 사라짐

![replicas 5](images/replicas5.png)

## 2. Service를 통과한 요청에서 서로 다른 Pod hostname
- `kubectl run lb-check ... wget http://guestbook/healthz`로 Service 이름으로 요청함
- hostname이 65nfl, wbn5v, 65nfl, 6ptch, 8jrj5, 6ptch 순으로 바뀌며 응답함 (Pod 4개가 모두 응답)
- 로드밸런서를 따로 설정하지 않았는데 Service가 selector(app=guestbook)로 찾은 Pod들에게 알아서 나눠 줌
- 브라우저에서도 새로고침할 때마다 Pod/Host 이름이 바뀌고, 글은 글을 받은 Pod에서만 보임 (저장소: Memory)

![lb-check](images/lb-check.png)
![Pod/Host 배지](images/hostname-browser.png)

## 3. Pod 하나를 강제로 삭제 -> 자동 복구
- `kubectl delete pod guestbook-57fb684cdb-kndtp` 후 `kubectl get pods`에서 n4jlj가 새로 생김
- 남아 있던 Pod(wvw7q)는 AGE가 그대로 -> 지운 것만 새로 만들어짐
- `kubectl delete pods -l app=guestbook`으로 전부 지워도 17초 만에 2개가 다시 생김 (replicas: 2를 맞추려는 ReplicaSet)
- 같은 Pod가 살아난 것이 아니라 끝 5글자가 다른 새 Pod가 만들어진 것

![self healing](images/self-healing.png)

## 4. v1 -> v2 롤링 업데이트 후 rollout history
- templates/index.html의 `{{ title }}`을 `{{ title }} v2`로 바꾸고 v2 이미지 빌드, push
- `kubectl set image deployment/guestbook web=ghcr.io/soojin060926/guestbook:v2`
- 새 ReplicaSet(69dd8f959)이 생기고 Pod가 하나씩 교체됨 (ContainerCreating -> Running -> 옛 Pod Terminating)
- 교체되는 동안 rollout-check는 계속 200 OK를 받음 -> 서비스가 멈추지 않음
- 옛 ReplicaSet(57fb684cdb)은 0개로 남음

![rolling update](images/rolling-update.png)
![v2 화면](images/v2-browser.png)

## 5. 롤백
- 롤백 전 history: 1, 2 / `kubectl rollout undo deployment/guestbook` 후: 2, 3 (기록이 지워지지 않고 쌓임)
- 0개였던 옛 ReplicaSet(57fb684cdb)이 다시 2개가 되고 v2 ReplicaSet은 0개가 됨. 코드를 되돌리거나 다시 빌드하지 않았음
- `kubectl annotate`로 `v1: 롤백 완료`를 남기자 history의 CHANGE-CAUSE에 표시됨
- undo 때 "previously managed with kubectl apply" 경고가 나옴. 오류가 아니라, undo는 last-applied 기록을 갱신하지 않으니 실무에서는 파일로 apply하라는 안내

![rollback](images/rollback.png)

## 6. 막혔던 것과 해결
- 글을 남기자 `localhost:8080/add`에서 ERR_CONNECTION_REFUSED -> 9주차 port-forward 주소가 남아 있었고 이번에는 minikube service가 준 127.0.0.1:40261로 접속해야 했음 -> 현재 터널 주소로 접속
- `get pods`처럼 `kubectl`을 빼고 입력해 `Command 'get' not found` -> `kubectl get pods`로 수정
- 롤링 업데이트 후 127.0.0.1:40261 접속이 ERR_CONNECTION_REFUSED -> `minikube service`를 실행한 터미널이 닫혀 터널이 끊긴 것. 새 터미널에서 다시 실행하고 새 포트로 접속
- sed는 두 번 실행하면 `v2 v2`가 되므로 한 번만 실행하고 grep으로 확인
