# Week12 - 깃허브 액션 (CI)

저장소: soojin060926/devops, 이미지: ghcr.io/soojin060926/guestbook

## 1. 첫 워크플로 (push만으로 이미지가 생기는 과정)
- `.github/workflows/build.yml`을 만들어 PR이 열리면 검사와 테스트, main에 머지되면 검사, 테스트, 이미지 빌드, ghcr.io 푸시가 실행되게 함
- 순서는 빠른 것부터: 코드 검사(ruff) -> 앱 동작 테스트(unittest) -> 이미지 빌드 및 푸시. 앞 단계가 실패하면 뒤 단계는 건너뜀
- 푸시 전에 같은 검사를 내 컴퓨터에서 먼저 돌려 봄

![로컬 검사](images/01-local-test.png)

- 로컬에서 돌리자 ruff가 `guestbook/cache_test.py`에서 `F821 Undefined name v3`를 잡음. 예전에 캐시 확인용으로 만든 임시 파일(내용이 `v3-1791710941` 한 줄)이 파이썬 코드로 읽혀서 생긴 문제였고, 어디에서도 쓰지 않아 삭제하고 커밋함 (CI에서 빨간 X가 날 뻔한 것을 미리 발견)
- PR #4가 초록 체크로 통과(1m3s) -> 머지 -> main에서 빌드와 푸시까지 성공

![PR 통과](images/02-pr-success.png)
![main 빌드 성공](images/03-main-build.png)

## 2. CI가 만든 이미지를 쿠버네티스에 반영
- 내가 `docker build`, `docker push`를 한 번도 치지 않았는데 이미지가 ghcr.io에 올라감 (태그는 커밋 해시 `1e053d1`)
- `kubectl set image deployment/guestbook web=ghcr.io/soojin060926/guestbook:1e053d1` -> `rollout status` 성공
- 제목에 확인용 문구(`new`)가 보임. 아직은 set image를 내가 직접 입력함 (이 부분이 자동화되면 CD)

![새 이미지 반영](images/05-k8s-new.png)

## 3. 일부러 빨간 X 만들기 (feature/ci-errors, PR #5)
### 3-1 문법 오류
- `def broken(:`을 넣고 push하자 7초 만에 빨간 X
- 로그를 맨 아래부터 읽음: `exit code 1`(결과) <- `app.py:137:12`(위치) <- `invalid-syntax`(원인)
- 검사 단계에서 멈춰서 이미지 빌드와 푸시는 실행되지 않음 = 오류 있는 이미지가 만들어지지 않음

![빨간 X](images/06-red-x.png)
![실패 로그](images/07-fail-log.png)

- 마지막 줄을 지우고 push하자 초록 체크

![초록 체크](images/08-green.png)

### 3-2 린트가 잡는 오타
- index() 안에 `print(APP_TITL)`(APP_TITLE 오타)를 넣음
- `python3 -m compileall`은 통과(종료 코드 0). 문법은 맞기 때문
- 그런데 CI의 ruff는 `F821 Undefined name APP_TITL`로 실패(app.py:89:11). 코드를 실행하지 않고도 찾아냄

![compileall 통과](images/09-compileall.png)
![린트 실패](images/10-lint-fail.png)

### 3-3 테스트가 잡는 버그
- 오타 커밋은 `git revert`로 되돌리고, `/healthz`의 응답 코드를 200에서 500으로 바꿈
- 문법도 맞고 린트도 통과하지만 `test_health`에서 `AssertionError: 500 != 200`으로 앱 동작 테스트가 실패
- 이대로 배포됐다면 liveness probe가 계속 실패해 컨테이너가 재시작을 반복했을 것 (11주차에서 겪은 상황)
- 되돌리고 push하자 초록 체크, PR #5 머지

![테스트 실패](images/11-test-fail.png)
![수정 후 초록](images/12-test-green.png)

### 정리
| | 문법 검사 | 린트 | 테스트 |
|---|---|---|---|
| 묻는 것 | 파이썬이 읽을 수 있나 | 읽히는데 버그 가능성이 있나 | 의도대로 동작하나 |
| 코드 실행 | X | X | O |
| 이번 예 | `def broken(:` | `print(APP_TITL)` | `/healthz`가 500 |

## 4. main 브랜치 보호 (룰셋)
- Settings > Rules > Rulesets에서 `main-protector`를 만듦 (Active, 기본 브랜치 대상)
- Require a pull request before merging (승인 0명, 혼자라서) + Require status checks to pass(`build`)
- 확인: `gh api .../rules/branches/main`에서 deletion, non_fast_forward, pull_request, required_status_checks가 나옴
- main에 바로 push하면 `GH013: Repository rule violations`, `Changes must be made through a pull request`, `Required status check "build" is expected`로 거부됨 (시험용 커밋은 `git reset --hard origin/main`으로 되돌림)

![룰셋](images/13-ruleset.png)
![룰셋 Active](images/14-ruleset-active.png)
![push 거부](images/16-push-rejected.png)

## 5. 깨진 코드로 PR (feature/broken-test, PR #6)
- `def broken2(:`로 PR을 올리자 `All checks have failed`, **Squash and merge 버튼이 회색**으로 막힘 (build에 Required 표시)
- 마지막 줄을 지우고 push하자 `All checks have passed`, 버튼이 초록색으로 바뀌어 머지 가능
- CI의 진짜 가치는 빌드 자체보다 깨진 코드가 main에 합쳐지지 않게 지키는 것

![머지 차단](images/17-merge-blocked.png)
![머지 가능](images/18-merge-ok.png)

## 6. 막혔던 것과 해결
- Package settings가 안 보임 -> GitHub에 로그인이 안 된 브라우저였음. 로그인 후 Manage Actions access에 `devops`를 추가하고 Role을 Write로 바꿈 (6주차에 CLI로 만든 패키지라 저장소와 연결이 안 되어 있어 push 때 403이 나는 것을 미리 막음)
- Manage Codespaces access와 헷갈림 -> 쓸 것은 Manage Actions access
- 로컬 ruff가 임시 파일 `cache_test.py`를 잡음 -> 삭제 (위 1번)
- `gh pr checks --watch`가 `no checks reported` -> push 직후라 아직 검사가 등록 전이었음. 15초 기다리면 됨
- `gh pr view --web`이 WSL에서 브라우저를 못 열음 -> 주소를 직접 입력
- 컴퓨터를 다시 켠 뒤 minikube가 꺼져 있었음 -> `minikube start --driver=docker`
