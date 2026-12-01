# 13주차 - GitOps (Argo CD)

## 1. 실습 목표

- Argo CD를 이용한 GitOps 환경 구축
- Git과 Kubernetes 클러스터의 상태 동기화
- SelfHeal, Rollback, Prune 기능 확인
- CI/CD 파이프라인 완성
- CPU 및 메모리 사용량 모니터링

## 2. Argo CD 설치 및 애플리케이션 등록

Minikube 환경에 Argo CD를 설치하고
7개의 Argo CD Pod가 정상적으로 실행되는 것을 확인하였다.

argocd-application.yaml 설정:

- Repository: https://github.com/infin1tum/devops.git
- Target revision: main
- Path: guestbook/k8s
- Destination namespace: default
- Automated sync 활성화
- Prune: true
- SelfHeal: true

Argo CD에서 Healthy, Synced 상태를 확인하였다.

PR: https://github.com/infin1tum/devops/pull/6

## 3. GitOps 스케일링

deployment.yaml의 replicas를 2에서 4로 변경하였다.

PR 병합 후 Argo CD가 Git의 변경 사항을 감지하여
Guestbook Pod 개수를 자동으로 4개로 증가시켰다.

PR: https://github.com/infin1tum/devops/pull/7

## 4. SelfHeal

    kubectl scale deployment guestbook --replicas=10

클러스터의 상태를 직접 변경하였지만
Git에 선언된 replicas 값은 4였다.

Argo CD가 drift를 감지하고
자동으로 Pod 개수를 4개로 복구하였다.

## 5. Rollback

    git revert b902ceb --no-edit

스케일링 커밋을 되돌리고 PR을 병합하였다.
Argo CD가 이전 설정을 반영하여 Pod 개수가
4개에서 2개로 감소하였다.

PR: https://github.com/infin1tum/devops/pull/8

## 6. Prune

Git에 hello.yaml 파일을 추가한 후
ConfigMap이 자동으로 생성되는 것을 확인하였다.

    kubectl get cm hello

이후 Git에서 hello.yaml을 삭제하고 PR을 병합하였다.

    Error from server (NotFound): configmaps "hello" not found

prune 설정으로 인해 Kubernetes에서도
ConfigMap이 자동으로 삭제되었다.

삭제 PR: https://github.com/infin1tum/devops/pull/10

## 7. CI/CD 자동 배포

Guestbook 제목에 CI/CD 문구를 추가하였다.

코드 변경 PR:
https://github.com/infin1tum/devops/pull/11

GitHub Actions에서 새 이미지를 빌드하고 GHCR에 게시하였다.

    ghcr.io/infin1tum/guestbook:726a45a

deployment.yaml의 이미지 태그를 변경하고
별도의 배포 PR을 생성하였다.

배포 PR:
https://github.com/infin1tum/devops/pull/12

Argo CD가 변경 사항을 감지하여 자동으로
Rolling Update를 수행하였다.

kubectl rollout status 명령어로 배포 성공을 확인하였다.
새 Guestbook Pod 2개가 모두 1/1 Running 상태가 되었다.

kubectl set image를 사용하지 않고
Git의 설정 변경을 통해 배포하였다.

## 8. 모니터링

    minikube addons enable metrics-server
    kubectl top nodes
    kubectl top pods

측정 결과:

| 리소스 | CPU | Memory |
|---|---:|---:|
| Minikube | 216m (2%) | 1992Mi (25%) |
| Guestbook Pod 1 | 2m | 26Mi |
| Guestbook Pod 2 | 1m | 37Mi |
| Redis Pod | 8m | 9Mi |

m은 CPU 밀리코어 단위이며,
Mi는 메비바이트 단위이다.

Metrics Server를 이용하여 실제 리소스 사용량을 확인하였다.

## 9. 느낀 점

GitOps 실습을 통해 Git이 단순한 코드 저장소가 아니라
배포 환경의 원하는 상태를 관리하는 기준이라는 것을 배웠다.

SelfHeal과 Prune을 통해 Git의 설정과 클러스터의
실제 상태를 자동으로 일치시킬 수 있었다.

또한 GitHub Actions의 CI 과정과
Argo CD의 CD 과정의 차이를 이해하였다.

Git의 변경 이력을 통해 배포 과정을 추적하고
문제가 발생했을 때 이전 상태로 복구할 수 있다는 점이
인상적이었다.

## 10. 실습 결과 화면

### argocd-healthy-synced.png

![argocd-healthy-synced.png](<images/argocd-healthy-synced.png>)

### argocd-pods.png

![argocd-pods.png](<images/argocd-pods.png>)

### gitops-cicd-browser.png

![gitops-cicd-browser.png](<images/gitops-cicd-browser.png>)

### gitops-final-result.png

![gitops-final-result.png](<images/gitops-final-result.png>)

### gitops-metrics.png

![gitops-metrics.png](<images/gitops-metrics.png>)

### gitops-prune-created.png

![gitops-prune-created.png](<images/gitops-prune-created.png>)

### gitops-prune-deleted.png

![gitops-prune-deleted.png](<images/gitops-prune-deleted.png>)

### gitops-rollback.png

![gitops-rollback.png](<images/gitops-rollback.png>)

### gitops-scale-four.png

![gitops-scale-four.png](<images/gitops-scale-four.png>)

### gitops-selfheal-after.png

![gitops-selfheal-after.png](<images/gitops-selfheal-after.png>)

### gitops-selfheal-before.png

![gitops-selfheal-before.png](<images/gitops-selfheal-before.png>)
