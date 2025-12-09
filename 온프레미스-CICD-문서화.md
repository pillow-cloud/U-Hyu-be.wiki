# **온프레미스 CI/CD 전체 구축 문서**

(Self-Hosted Runner + Reusable Workflow + Private Registry + Docker Compose Deploy)

---

## **1. 목표**

- 온프레미스 서버에서 GitHub Actions의 빌드 작업을 Self-Hosted Runner로 처리
- Docker Private Registry에 이미지를 저장
- 서버에서 docker-compose를 사용해 최신 이미지를 자동 반영
- 여러 프로젝트에서 공용으로 사용할 CI 템플릿 구성
- 실제 운영환경(production) .env 는 GitHub 또는 Repo와 분리하여 로컬 서버에서만 유지

---

## **2. 전체 아키텍처 개요**

- 개발자가 GitHub Repository의 develop/main 브랜치에 push
- GitHub Actions가 실행되어 Self-Hosted Runner로 작업 전달
- Spring Boot 프로젝트 빌드 → Docker Image 생성
- 온프레미스 Docker Registry(Localhost:5000)로 push
- 배포 서버에서 docker-compose pull → up -d 실행
- 서버의 .env 파일을 그대로 유지한 채 최신 컨테이너 구동

이 방식은 클라우드 없이 100% 로컬 인프라로 완전한 자동 배포 파이프라인을 만든다.

---

## **3. Self-Hosted Runner 설치 및 구성**

### **3-1. Runner 설치 디렉터리 생성**

```
mkdir -p /home/pillow/srv/github-runner
cd /home/pillow/srv/github-runner
```

### **3-2. Runner 파일 다운로드**

```
curl -o actions-runner-linux-x64-2.329.0.tar.gz \
  -L https://github.com/actions/runner/releases/download/v2.329.0/actions-runner-linux-x64-2.329.0.tar.gz

tar xzf actions-runner-linux-x64-2.329.0.tar.gz
```

### **3-3. GitHub Organization Runner 등록**

GitHub → Organization → Settings → Actions → Runners → New Runner

토큰 발급받은 후:

```
./config.sh --url https://github.com/pillow-cloud --token <TOKEN>
```

Runner group 기본값(default) 그대로 등록.

### **3-4. 서비스로 등록**

```
sudo ./svc.sh install
sudo ./svc.sh start
sudo ./svc.sh status
```

### **3-5. 정상 상태 확인**

```
systemctl status actions.runner.pillow-cloud-<runner>.service
```

정상일 경우 GitHub에서 idle 표시됨.

---

## **4. Private Registry(Localhost:5000) 구성**

### **4-1. 레지스트리 실행**

```
docker run -d \
  --restart=always \
  --name private-registry \
  -p 5000:5000 \
  registry:2
```

### **4-2. Docker 로그인용 계정 생성**

```
docker run --entrypoint htpasswd registry:2 -Bbn pillow-reg <비밀번호> > auth.htpasswd
```

서버 secrets에 저장할 값:

```
DOCKER_REGISTRY_USERNAME=pillow-reg
DOCKER_REGISTRY_PASSWORD=<비밀번호>
```

### **4-3. Registry 접근 테스트**

```
docker login localhost:5000
```

---

## **5. Organization 공용 CI Repository(infra-ci) 구성**

위치:

```
pillow-cloud/infra-ci/.github/workflows/spring-boot-ci.yml
```

내용:

- Spring Boot 빌드(JDK17)
- Docker Build
- Private Registry push
- 서버 docker-compose pull / up -d 실행
- 이미지 정리

코드 구조는 동찬이 현재 사용 중인 버전 그대로 유지.

---

## **6. 프로젝트별 deploy.yml 구성**

각 서비스 레포 내부:

```
.github/workflows/deploy.yml
```

예시:

```
name: Deploy U-Hyu Backend

on:
  push:
    branches:
      - develop
  workflow_dispatch:

jobs:
  deploy:
    uses: pillow-cloud/infra-ci/.github/workflows/spring-boot-ci.yml@main
    with:
      service_name: "u-hyu-be"
      registry_url: "localhost:5000"
      dockerfile: "./Dockerfile"
      image_tag: "latest"
      compose_file: "./docker-compose.yml"
    secrets:
      DOCKER_REGISTRY_USERNAME: ${{ secrets.DOCKER_REGISTRY_USERNAME }}
      DOCKER_REGISTRY_PASSWORD: ${{ secrets.DOCKER_REGISTRY_PASSWORD }}
```

---

## **7. Docker Compose 기반 서버 배포 구조**

### **7-1. docker-compose.yml (레포 안에서 관리)**

```
version: '3'

services:
  uhyu-backend:
    image: localhost:5000/u-hyu-be:latest
    container_name: uhyu-backend
    ports:
      - "8080:8080"
    env_file:
      - /home/pillow/srv/U-Hyu-be/.env
    environment:
      FASTAPI_RECOMMEND_HOST: http://uhyu-recommender:8000
    restart: always
    extra_hosts:
      - "host.docker.internal:host-gateway"
    networks:
      - uhyu-net

networks:
  uhyu-net:
    external: true
```

핵심 포인트:

- 빌드는 GitHub Actions에서 하므로 build: 제거
- image 는 반드시 레지스트리 주소로 지정
- .env 는 서버 절대경로로 지정해서GitHub에 노출되지 않게 유지

### **7-2. 서버 디렉터리 구조**

```
/home/pillow/srv/U-Hyu-be/
  ├─ docker-compose.yml        # 레포에서 가져온 파일 사용
  └─ .env                      # 운영환경 실제 비밀값
```

.env 는 절대 GitHub에 올리지 않으며 .gitignore 처리.

---

## **8. 배포 동작 방식 전체 흐름**

### **8-1. 개발자가 develop에 push**

GitHub Action 트리거됨

### **8-2. Self-Hosted Runner에서 빌드**

- 레포 checkout
- JDK 설치
- Spring Boot Gradle 빌드
- Docker 이미지 빌드

### **8-3. Private Registry(localhost:5000) 로 push**

### **8-4. 서버 compose 사용해 최신 배포**

```
docker compose -f docker-compose.yml pull
docker compose -f docker-compose.yml up -d
```

### **8-5. 기존**

### **.env**

### **내용 유지**

컨테이너만 새 이미지 기반으로 재생성됨

### **8-6. 서버에서 최신 컨테이너 확인**

```
docker ps
docker inspect uhyu-backend | grep Image
```

---

## **9. 자주 발생하는 문제와 해결**

### **9-1. Runner가 job을 안 잡음**

조직 Runner 등록이 아니라 User Runner 등록한 것

→ Runner를 Organization으로 등록해야 모든 레포에서 사용 가능

### **9-2. 이미지 push 실패 (413 Payload Too Large)**

Cloudflare proxy 문제

→ Private Registry는 Cloudflare Proxy Off

→ 또는 localhost 기반으로 전환하는 것으로 해결함

### **9-3. compose에서 .env not found**

Runner 작업 디렉토리에는 .env가 없음

→ compose env_file을 절대경로로 변경하여 해결

### **9-4. 최신 이미지가 반영되지 않고 3일 전 컨테이너가 뜨는 문제**

compose.yml에서 build: 와 image: 를 같이 쓴 문제

→ build 제거 후 image: localhost:5000/... 로 고정하여 해결

---

## **10. 이 문서로 다음 프로젝트에 적용하는 절차**

1. infra-ci 공용 repo 복사
2. 해당 프로젝트에 deploy.yml 생성 후 variables 설정
3. 서버에 프로젝트 폴더 생성
4. docker-compose.yml 복사
5. .env 생성
6. develop/main push
7. 자동 배포 검사
8. 컨테이너 로그/health 체크

---

## **11. 현재 온프레미스 CI/CD 상태 요약**

- GitHub Actions → Self-Hosted Runner 완전 정상
- Private Registry(localhost:5000) 업로드 정상
- docker-compose pull / up -d 자동 반영 정상
- .env 파일 서버에서 안전하게 유지
- develop push 시 자동 배포 성공
- Infra 구조 모든 프로젝트 확장 가능 상태