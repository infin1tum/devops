# 12주차 - GitHub Actions (CI)

## 1. 실습 목표

- GitHub Actions를 이용한 CI 파이프라인 구축
- 코드 검사, 단위 테스트 및 Docker 이미지 빌드 자동화
- GHCR 이미지 게시 및 Kubernetes 배포
- CI 실패 원인 분석과 main 브랜치 보호

## 2. CI 파이프라인 구성

`.github/workflows/build.yml` 파일을 작성하였다.

- Checkout: 소스 코드 가져오기
- Python 3.12: 실행 환경 준비
- Ruff: 문법 및 코드 검사
- unittest: 애플리케이션 동작 테스트
- QEMU / Buildx: 멀티플랫폼 이미지 빌드
- GHCR: Docker 이미지 게시

PR에서는 코드 검사, 테스트, 이미지 빌드를 수행하고,
main 브랜치에서는 이미지 게시까지 수행한다.

이미지는 linux/amd64와 linux/arm64를 지원한다.

## 3. 로컬 테스트 및 PR

Docker 환경에서 Ruff 검사와 unittest를 실행하였다.

- Ruff: All checks passed
- unittest: 2개 테스트 통과
- test_add_and_read: OK
- test_health: OK

feature/ci-setup 브랜치에서 PR을 생성하고
CI 검사 통과 후 main 브랜치에 병합하였다.

PR: https://github.com/infin1tum/devops/pull/4

## 4. GHCR 게시 오류 및 해결

### 증상

PR 검사는 성공했지만 main 브랜치에서
Docker 이미지 게시에 실패하였다.

    denied: permission_denied: write_package

### 원인

GITHUB_TOKEN에 packages: write 권한이 있었지만,
기존 GHCR 패키지에 대한 저장소의 쓰기 권한이 부족하였다.

### 해결

Package settings의 Manage Actions access에서
devops 저장소를 추가하고 Write 권한을 설정하였다.

실패한 워크플로를 다시 실행한 결과 성공하였다.

## 5. Kubernetes 배포

게시된 이미지:

    ghcr.io/infin1tum/guestbook:7052eb3

다음 명령어로 새 이미지를 배포하였다.

    kubectl set image deployment/guestbook web=ghcr.io/infin1tum/guestbook:7052eb3
    kubectl rollout status deployment/guestbook
    kubectl get pods

롤링 업데이트가 성공하였으며,
Guestbook Pod 2개와 Redis Pod 1개가 정상 실행되었다.

## 6. CI 오류 검출 실험

### 6.1 문법 오류

    def broken(:

Ruff에서 invalid-syntax 오류를 발견하였다.
오류를 수정한 후 다시 검사하였다.

### 6.2 변수 이름 오타

    print(APP_TITL)

compileall 문법 검사에서는 통과하였지만
Ruff에서 F821 Undefined name 오류가 발생하였다.

### 6.3 애플리케이션 동작 오류

healthz 함수의 HTTP 응답 코드를 200에서 500으로 변경하였다.

코드 검사에서는 발견하지 못했지만
unittest에서 다음 오류가 발생하였다.

    FAIL: test_health
    AssertionError: 500 != 200

git revert를 사용하여 정상 코드로 복구하였다.

실험 PR: https://github.com/infin1tum/devops/pull/5

## 7. main 브랜치 보호

main-protector Ruleset을 설정하였다.

- Enforcement status: Active
- Target: Default branch
- Require a pull request before merging
- Required approvals: 0
- Require status checks to pass: build
- Block force pushes
- Restrict deletions

GitHub API를 통해 보호 규칙이 적용된 것을 확인하였다.

CI 검사를 통과하지 못한 PR이 main 브랜치에
병합되는 것을 방지하도록 설정하였다.

## 8. 추가 트러블슈팅: Redis 연결 문제

### 증상

Guestbook Pod가 Running 상태였지만 READY는 0/1이었고,
브라우저에서 서비스에 접속할 수 없었다.

### 확인

- kubectl get pods
- kubectl describe pod
- kubectl logs
- kubectl get endpointslices
- Redis PING 테스트

/healthz는 HTTP 200을 반환했지만
/readyz는 HTTP 503을 반환하였다.

### 원인

애플리케이션 시작 시 Redis 연결 과정에서
일시적인 DNS 이름 해석 오류가 발생하였다.

Redis 연결 초기화에 실패한 후 재연결이 이루어지지 않아
Readiness Probe가 계속 실패하였다.

### 해결

Redis가 정상적으로 동작하는 것을 확인한 후
Deployment를 재시작하였다.

    kubectl rollout restart deployment/guestbook
    kubectl rollout status deployment/guestbook

### 결과

Guestbook Pod 2개가 모두 READY 1/1 상태로 복구되었으며,
브라우저 접속과 Redis 연결이 정상적으로 이루어졌다.

## 9. 느낀 점

문법 검사, 린트 검사, 단위 테스트는
각각 다른 종류의 오류를 발견한다는 것을 배웠다.

또한 CI 테스트에 성공하더라도 실제 배포 환경에서
애플리케이션이 정상적으로 동작한다는 보장은 없다는 것을
Redis 연결 문제를 통해 경험하였다.

현재 테스트는 메모리 모드에서 실행되므로
실제 Redis 연결 문제까지 검증하지는 못한다.

CI와 Kubernetes 상태 점검을 함께 활용하는 것이 중요하며,
오류가 발생했을 때 로그를 바탕으로 원인을 분석하는 과정이
필요하다는 것을 알게 되었다.

## 10. 실습 결과 화면


### actions-success.png

![actions-success.png](images/actions-success.png)

### branch-protection-checks.png

![branch-protection-checks.png](images/branch-protection-checks.png)

### branch-protection-pr.png

![branch-protection-pr.png](images/branch-protection-pr.png)

### browser-recovered.png

![browser-recovered.png](images/browser-recovered.png)

### ci-all-fixed.png

![ci-all-fixed.png](images/ci-all-fixed.png)

### ci-browser-new.png

![ci-browser-new.png](images/ci-browser-new.png)

### ci-image-rollout.png

![ci-image-rollout.png](images/ci-image-rollout.png)

### ci-lint-error.png

![ci-lint-error.png](images/ci-lint-error.png)

### ci-main-error-extra.png

![ci-main-error-extra.png](images/ci-main-error-extra.png)

### ci-main-error.png

![ci-main-error.png](images/ci-main-error.png)

### ci-main-failed.png

![ci-main-failed.png](images/ci-main-failed.png)

### ci-main-success.png

![ci-main-success.png](images/ci-main-success.png)

### ci-merge-blocked.png

![ci-merge-blocked.png](images/ci-merge-blocked.png)

### ci-pr-success.png

![ci-pr-success.png](images/ci-pr-success.png)

### ci-syntax-error.png

![ci-syntax-error.png](images/ci-syntax-error.png)

### ci-syntax-fixed.png

![ci-syntax-fixed.png](images/ci-syntax-fixed.png)

### ci-unittest-error.png

![ci-unittest-error.png](images/ci-unittest-error.png)

### dns-error.png

![dns-error.png](images/dns-error.png)

### ghcr-new-image.png

![ghcr-new-image.png](images/ghcr-new-image.png)

### ghcr-permissions.png

![ghcr-permissions.png](images/ghcr-permissions.png)

### pods-not-ready-initial.png

![pods-not-ready-initial.png](images/pods-not-ready-initial.png)

### pods-not-ready.png

![pods-not-ready.png](images/pods-not-ready.png)

### pods-recovered.png

![pods-recovered.png](images/pods-recovered.png)

### readiness-success.png

![readiness-success.png](images/readiness-success.png)

### redis-recovered.png

![redis-recovered.png](images/redis-recovered.png)

### redis-unavailable.png

![redis-unavailable.png](images/redis-unavailable.png)
