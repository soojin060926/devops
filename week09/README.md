# Week09 - 쿠버네티스 첫 배포

사용한 도구: minikube (docker driver)

## 1. kubectl get nodes
- minikube 노드가 Ready 상태로 확인됨
- 처음에는 NotReady였다가 1~2분 뒤 Ready로 바뀜

![get nodes](images/get-nodes.png)

## 2. Pod를 지운 뒤 새 Pod가 생긴 get pods -w
- kubectl run으로 만든 Pod는 지우면 그대로 사라졌다
- Deployment(replicas=3)의 Pod는 지워도 새로 만들어졌다
- 지운 Pod: mynginx-668c4f948b-45tdc, 새로 생긴 Pod: mynginx-668c4f948b-mflqd (끝 이름이 다름 = 되살린 것이 아니라 새로 만든 것)
- kubectl delete pods --all 후에도 Pod 3개로 복구됨

![self healing](images/self-healing.png)

## 3. 내 방명록이 쿠버네티스에서 뜬 화면
- 이미지: ghcr.io/soojin060926/guestbook:v1
- Pod/Host: guestbook-6c466dc75-dvmw2, 저장소: Memory

![guestbook before](images/guestbook-before.png)

- Pod를 지우면 새 Pod(guestbook-6c466dc75-pgjxz)가 생기지만, port-forward 연결은 끊기고(lost connection to pod) 남긴 글도 사라진다

![guestbook after](images/guestbook-after.png)

## 4. 선언형을 내 말로
- 선언형은 "어떻게 하라"가 아니라 "이런 상태이길 원한다"고 말하는 것이다. 에어컨을 26도로 맞춰 두면 알아서 켜지고 꺼지는 것처럼, replicas=3이라고 적어 두면 Pod가 지워져도 쿠버네티스가 3개를 맞춘다.

## 5. 막혔던 것과 해결
- minikube start --driver=docker를 -driver로 하이픈 하나만 입력해서 invalid argument 오류 발생 -> 하이픈 두 개(--)로 수정
- minikube start가 PROVIDER_DOCKER_VERSION_EXIT_1로 종료됨 -> Docker Desktop 실행과 WSL Integration 확인 후 해결
- localhost:8080에서 방명록 대신 nginx 페이지가 보임 -> 브라우저 캐시였고, 강력 새로고침으로 해결. port-forward 터미널의 Handling connection 로그로 서버는 정상임을 확인
