# DevOps

2026-2 DevOps 실습

## 주차별 내용

- [1주차 - 오리엔테이션](없음)
- [2주차 - 실습 환경 구축과 버전 관리 기초](./week02/)

---

# 방명록 DevOps 프로젝트

## 1. 프로젝트 소개

Flask 기반 방명록 애플리케이션을 개발하고,
Docker, Kubernetes, GitHub Actions, Argo CD를 활용하여
CI/CD 및 GitOps 배포 환경을 구축하였다.

## 2. 시스템 아키텍처

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Pull Request]
    B --> C[GitHub Actions]
    C --> D[Ruff and unittest]
    D --> E[Docker Build]
    E --> F[GHCR]
    F --> G[Image Tag Update PR]
    G --> H[Git main]
    H --> I[Argo CD]
    I --> J[Kubernetes Deployment]
    K[User Browser] --> L[Guestbook Service]
    L --> M[Guestbook Pod 1]
    L --> N[Guestbook Pod 2]
    J --> M
    J --> N
    M --> O[Redis Service]
    N --> O
    O --> P[Redis Pod]
    Q[ConfigMap and Secret] --> M
    Q --> N
```

## 3. 기술 스택

| 구분 | 기술 |
|---|---|
| Application | Python, Flask |
| Data Storage | Redis |
| Container | Docker, Docker Compose |
| Web Server | Nginx |
| Version Control | Git, GitHub |
| CI | GitHub Actions |
| Code Quality | Ruff, unittest |
| Image Registry | GitHub Container Registry |
| Orchestration | Kubernetes, Minikube |
| CD / GitOps | Argo CD |
| Monitoring | Metrics Server |

## 4. 실행 방법

### 사전 준비

- Git
- Docker
- Minikube
- kubectl

### 저장소 복제 및 클러스터 실행

```bash
git clone https://github.com/infin1tum/devops.git
cd devops
minikube start --driver=docker
```

### Secret 생성

보안을 위해 실제 Redis 비밀번호는 Git에 저장하지 않는다.

새로운 실습 환경에서 다음 명령어로 Secret을 생성한다.

```bash
kubectl create secret generic guestbook-secret \
  --from-literal=REDIS_PASSWORD="$(openssl rand -hex 16)"
```

### Kubernetes 배포

```bash
kubectl apply -f guestbook/k8s
kubectl rollout status deployment/redis
kubectl rollout status deployment/guestbook
kubectl get pods
minikube service guestbook
```

정상 실행 시 Guestbook Pod 2개와 Redis Pod 1개를
확인할 수 있다.

### Argo CD 설치 및 GitOps 설정

```bash
kubectl create namespace argocd

kubectl apply -n argocd --server-side --force-conflicts -f \
https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

kubectl get pods -n argocd
```

Argo CD의 Pod가 준비된 후 Application을 등록한다.

```bash
kubectl apply -f argocd-application.yaml
kubectl get application -n argocd
```

Argo CD 웹 인터페이스 연결:

```bash
kubectl port-forward svc/argocd-server -n argocd 8443:443
```

접속 주소: https://localhost:8443

## 5. CI/CD 배포 절차

1. 소스 코드 수정 및 feature 브랜치 생성
2. Commit, Push 및 Pull Request 생성
3. GitHub Actions에서 Ruff 검사 및 unittest 실행
4. CI 검사 통과 후 main 브랜치에 병합
5. Docker 멀티플랫폼 이미지 빌드 및 GHCR 게시
6. deployment.yaml의 이미지 태그 변경
7. 배포 PR 생성 및 병합
8. Argo CD 자동 동기화
9. Kubernetes Rolling Update
10. 배포 상태 및 서비스 모니터링

최종 배포 이미지:

`ghcr.io/infin1tum/guestbook:726a45a`

## 6. Kubernetes 설정

| 설정 | 역할 |
|---|---|
| Deployment | Pod 관리 및 복제본 유지 |
| Service | 네트워크 연결 및 로드 밸런싱 |
| ConfigMap | 애플리케이션 설정 관리 |
| Secret | Redis 비밀번호 관리 |
| Readiness Probe | 요청 처리 가능 여부 확인 |
| Liveness Probe | 애플리케이션 생존 상태 확인 |

Guestbook은 replicas 2로 운영하며,
Service의 NodePort는 30080이다.

## 7. GitOps

Argo CD는 Git에 선언된 상태와
Kubernetes 클러스터의 실제 상태를 비교한다.

- Auto Sync: Git 변경 사항 자동 반영
- SelfHeal: 수동 변경 사항을 Git의 상태로 복구
- Prune: Git에서 삭제된 리소스를 클러스터에서도 삭제
- Rollback: git revert를 통한 이전 상태 복구

## 8. 트러블슈팅

### GHCR 이미지 게시 실패

- 증상: permission_denied: write_package
- 확인: GitHub Actions 실패 로그 확인
- 원인: 기존 GHCR 패키지에 대한 저장소의 쓰기 권한 부족
- 조치: Manage Actions access에서 Write 권한 부여
- 결과: 워크플로 재실행 및 이미지 게시 성공

### Redis 연결 및 Readiness 오류

- 증상: Pod가 Running이지만 READY 0/1 상태
- 확인: kubectl describe, logs, endpointslices 확인
- 원인: 시작 시 DNS 이름 해석 오류 및 Redis 연결 초기화 실패
- 조치: Redis 연결 상태 확인 후 Deployment 재시작
- 결과: READY 1/1 복구 및 서비스 정상 접속

일시적인 DNS 오류의 근본적인 발생 원인까지는 확인하지
못하였다. 향후 Redis 연결 재시도 로직을 개선할 수 있다.

### CI 오류 검출 실험

- 문법 오류: Ruff invalid-syntax
- 변수 이름 오타: Ruff F821
- HTTP 응답 오류: unittest AssertionError

Branch Protection을 적용하여 CI 검사를 통과하지 못한
PR이 main 브랜치에 병합되는 것을 방지하였다.

## 9. 실습 기록

- [9주차 - Kubernetes](week09/)
- [10주차 - Deployment and Service](week10/)
- [11주차 - ConfigMap, Secret, Probe](week11/)
- [12주차 - GitHub Actions](week12/)
- [13주차 - GitOps](week13/)

## 10. 프로젝트를 통해 배운 점

자동화된 CI/CD 환경을 구축하는 것뿐만 아니라
배포 이후의 서비스 상태를 확인하는 과정도 중요하다는
것을 배웠다.

특히 CI 테스트가 성공하더라도 실제 운영 환경에서는
다른 문제가 발생할 수 있다는 것을 경험하였다.

GitOps를 활용하면 배포 변경 이력을 관리하고,
문제가 발생했을 때 이전 상태로 복구할 수 있다.
