# Jenkins · Argo CD 실습

Spring Boot 애플리케이션을 빌드하고 Docker 이미지로 패키징하여 배포하는 CI/CD 흐름을 학습한 실습 저장소입니다.

## 실습 내용
- Java 21, Spring Boot 3.5.9, Gradle을 이용한 웹 애플리케이션 구성
- Dockerfile에서 빌드된 JAR 파일을 Java 21 런타임 이미지에 포함하고 실행하도록 구성
- Argo CD 배포 실습에 맞춰 WebConfig 수정

## 관련 기록
- 2026.01.15: 초기 프로젝트 구성, Dockerfile 추가, WebConfig 수정
- [Kubernetes 배포 매니페스트](https://github.com/danielhw99/k8s-manifests)
