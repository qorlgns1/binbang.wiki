# Accommodation Monitor 운영/배포 기록 (OCI 전환)

## 1. 개요
- EC2 프리티어 종료가 임박했고, 프리티어 인스턴스 성능이 너무 낮아 운영 안정성이 떨어짐
- 무료이면서 더 높은 성능을 제공하는 대안을 찾던 중, Oracle Cloud(OCI) Always Free 인스턴스로 이전 결정
- 운영/개발을 동일 인스턴스에서 분리 운영
- 도메인
- monitor.moodybeard.com (prod)
- monitor-dev.moodybeard.com (dev)

## 2. EC2 → OCI 이전 배경 (무료 정책 + 성능 근거)
- 비용: 월 비용 0원 유지 가능한 무료 인스턴스
- 성능: EC2 프리티어 대비 CPU/메모리 여유가 큼
- 운영 안정성: 로컬(Mac)과 서버가 같은 ARM64 아키텍처라 빌드/배포 호환성이 높아 더 안정적으로 운영 가능
- 네트워크: Public IP, DNS 설정 가능
- 운영 효율: CI/CD 구조 단순화 가능

## 3. 성능 비교 (측정 시점: 2026-02-03, 오늘)

측정 도구: sysbench 1.0.20, dd(1GiB 순차 읽기/쓰기), docker info/stats
대상: AWS EC2 (x86_64) vs OCI (ARM64)

### 핵심 수치 요약
| 항목 | AWS EC2 | OCI | 비교 |
|---|---:|---:|---|
| CPU 코어 | 1 | 3 | OCI 3x |
| RAM | 0.94GiB | 15.58GiB | OCI 약 16.3x |
| CPU 성능 (sysbench events/sec) | 2,268.95 | 10,070.38 | OCI 약 4.4x |
| 메모리 대역폭 (MiB/sec) | 519.40 | 4,395.37 | OCI 약 8.5x |
| 디스크 쓰기 (MB/sec) | 149 | 56.1 | OCI 약 0.38x |
| 디스크 읽기 (MB/sec) | 131 | 51.2 | OCI 약 0.39x |
| Swap 사용 | 728MiB / 999MiB | 0 | EC2 메모리 압박 |

### 해석
- CPU/메모리: OCI가 EC2 대비 압도적으로 여유 있음
- EC2는 swap 사용(728MiB) 상태로 메모리 압박이 심했음
- 디스크: 순차 읽기/쓰기는 EC2가 더 빠름
- 현재 아키텍처는 DB를 외부(RDS)로 사용하므로 디스크 I/O 병목 영향은 제한적
- 결론: 운영 안정성/성능 관점에서 OCI 이전이 합리적

## 4. 리버스 프록시를 쓴 이유
- 도메인 분리: monitor(prod) / monitor-dev(dev) 트래픽 분리
- HTTPS 처리: certbot으로 인증서 자동 발급/갱신
- 포트 은닉: 내부 컨테이너 포트(4000/3200) 노출 방지
- 배포 단순화: 앱 컨테이너 변경과 외부 라우팅 분리

## 5. 리버스 프록시 + SSL
### 구조
- nginx + certbot 컨테이너
- Let’s Encrypt 자동 갱신
- HTTP(80) → HTTPS(443) 리다이렉트

### 폴더 구조
```
~/workspace/reverse-proxy/
├─ docker-compose.yml
├─ nginx/conf.d/
│  ├─ monitor.moodybeard.com.conf
│  └─ monitor-dev.moodybeard.com.conf
└─ certbot/www/
```

### SSL 발급
```bash
sudo docker exec -it certbot certbot certonly \
  --webroot -w /var/www/certbot \
  -d monitor.moodybeard.com \
  -d monitor-dev.moodybeard.com \
  --agree-tos --no-eff-email --email ***@gmail.com
```

## 6. 앱 배포 구조
### 환경 분리
- .env.production (prod)
- .env.develop (dev)

### 포트
- prod → 4000
- dev → 3200

### docker-compose
- docker-compose.production.yml
- image + digest 고정 (필수)
- docker-compose.develop.yml
- tag 기반 (web-develop, worker-develop)

## 7. CI/CD (GitHub Actions)
### 단일 워크플로우: deploy.yml
- develop push → dev 배포
- main push → prod 배포
- ARM64 전용 빌드

### 주요 동작
- dev
- web-develop, worker-develop 태그로 push
- 서버에서 docker-compose.develop.yml pull + up
- prod
- web-main, worker-main 태그로 push
- 이미지 digest를 .env.production에 기록
- DEPLOY_SHA, DEPLOYED_AT 기록
- docker-compose.production.yml pull + up

## 8. 롤백 방법
### Prod
1) 서버에서 이전 digest 확인
```bash
docker images --digests kihoonbae/accommodation-monitor
```

2) .env.production에서 digest 변경
```
IMAGE_WEB_DIGEST=sha256:...
IMAGE_WORKER_DIGEST=sha256:...
```

3) 재배포
```bash
docker compose -f docker-compose.production.yml --env-file .env.production up -d
```

### Dev
- develop 브랜치에 원하는 커밋으로 revert/cherry-pick 후 push

## 9. 트러블슈팅 기록
### 1) ARM 이미지 오류
- no matching manifest for linux/arm64
- ARM64 전용 빌드로 해결

### 2) certbot 404
- nginx conf 반영 안 됨
- 컨테이너 재시작 / reload 필요

### 3) 80/443 접근 불가
- NSG/보안 목록 포트 미오픈
- TCP 80/443 인바운드 추가

## 10. 시크릿 관리
- GitHub Secrets 사용
- DOCKERHUB_USERNAME, DOCKERHUB_TOKEN
- OCI_HOST, OCI_USER, OCI_PORT, OCI_SSH_KEY
- 환경 변수는 서버의 .env.production/.env.develop에서 관리
- 레포에 시크릿 절대 커밋하지 않음

## 11. 다음 TODO
- 배포 안정화 확인 후
- 태그/릴리즈 자동화 검토
- PR 본문을 Release 노트로 반영
