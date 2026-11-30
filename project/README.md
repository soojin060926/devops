# DevOps 프로젝트 발표

- 이름: 양수진 (202544087)
- 과목: DevOps
- 발표자료: 이 폴더의 PPT 파일

## 결과

방명록의 제목, 색, 포트를 서버에서 직접 바꾸지 않고 **Git에 올려서** 바꿨고, Argo CD가 자동으로 반영했습니다.

- 제목: `수진의 방명록 CI/CD`
- 색: 초록 -> 분홍 (`#ec4899`)
- 포트(NodePort): 30080 -> 30926
- Argo CD: Healthy, Synced (커밋 `c80fb9a`)
- Grafana로 Pod의 CPU 사용량 모니터링 확인

자세한 실습 과정은 [13주차 README](../week13/README.md)에 있습니다.

## 느낀 점

### 1. 증상
실습 중 노트북이 꺼졌다가 다시 켠 뒤, Argo CD에서 Pod 두 개에 빨간 하트(Degraded)가 떴고, `kubectl get pods`에서 Pod가 `Running`인데 `READY`가 `0/1`이었습니다.

### 2. 확인
`kubectl logs deploy/guestbook --tail=20`으로 로그를 봤더니 `/healthz`는 200인데 `/readyz`는 계속 503이었습니다.

### 3. 원인
`/healthz`는 앱이 살아 있는지, `/readyz`는 요청을 받을 준비가 됐는지를 보는 주소입니다. 살아는 있지만 준비가 안 된 상태라 503이 나왔고, 그래서 Running인데 READY 0/1이었습니다. (로그에서 정확한 이유까지는 확인하지 못했고, 재부팅 뒤 앱이 아직 준비되지 못한 것으로 판단했습니다.)

### 4. 조치
`kubectl delete pod -l app=guestbook`으로 Pod를 지웠고, Deployment가 새 Pod를 만들어 `1/1 Running`이 되었습니다. Argo CD도 Healthy로 돌아왔습니다.

### 5. 배운 점
- Running이어도 Ready가 아닐 수 있다. (살아 있다 != 준비됐다)
- 에러가 나면 추측하기 전에 로그부터 본다.
