# 사용자 문서

이 문서는 Inception 프로젝트의 최종 사용자 및 시스템 관리자를 위한 가이드입니다.

## 제공 서비스

### 1. WordPress 웹사이트
- **주소**: https://djang.42.fr
- **설명**: 블로그 및 웹사이트 관리 시스템
- **기능**: 게시물 작성, 페이지 생성, 미디어 업로드, 테마/플러그인 관리

### 2. WordPress 관리자 패널
- **주소**: https://djang.42.fr/wp-admin
- **권한**: 
  - 관리자 계정: 모든 설정 및 콘텐츠 관리
  - 편집자 계정: 게시물 작성 및 편집

### 3. MariaDB 데이터베이스
- **접근**: Docker 네트워크 내부에서만 접근 가능
- **용도**: WordPress 데이터 저장
- **관리**: WordPress에서 자동 관리

## 프로젝트 시작 및 중지

### 처음 시작

```bash
# 프로젝트 디렉토리로 이동
cd ~/inception

# 빌드 및 시작
make

# 30초 대기 후 접속
```

### 재시작
```bash
make up
```

### 중지
```bash
# 데이터 유지하며 중지
make down

# 완전 삭제 (주의!)
make fclean
```

### 로그 확인
```bash
make logs
docker logs nginx
docker logs wordpress
docker logs mariadb
```

## 웹사이트 접속

1. 브라우저에서 https://djang.42.fr 접속
2. 보안 경고 시 "고급" → "계속 진행"
3. 관리자 패널: https://djang.42.fr/wp-admin

## 자격 증명 관리

모든 계정 정보는 `srcs/.env` 파일에 저장됩니다.

```bash
cat srcs/.env
```

### 주요 계정

- **관리자**: WORDPRESS_ADMIN_USER / WORDPRESS_ADMIN_PASSWORD
- **편집자**: WORDPRESS_USER / WORDPRESS_USER_PASSWORD
- **DB Root**: MYSQL_ROOT_PASSWORD
- **DB 사용자**: MYSQL_USER / MYSQL_PASSWORD

### 비밀번호 변경

```bash
make down
nano srcs/.env  # 수정
make fclean     # 기존 데이터 삭제
mkdir -p ~/data/wordpress ~/data/mariadb
make
```

## 서비스 상태 확인

### 컨테이너 확인
```bash
docker ps
```

3개 컨테이너 실행 중이어야 함: nginx, wordpress, mariadb

### 웹사이트 응답 확인
```bash
curl -k -I https://djang.42.fr
```

### DB 연결 확인
```bash
docker exec wordpress wp db check --allow-root
```

## 문제 해결

### 웹사이트 접속 안됨
```bash
docker ps | grep nginx
cat /etc/hosts | grep djang.42.fr
docker logs nginx
```

### DB 연결 오류
```bash
docker ps | grep mariadb
docker logs mariadb
docker exec wordpress wp db check --allow-root
```

### 포트 충돌
```bash
sudo lsof -i :443
sudo systemctl stop nginx
```

## 백업

```bash
mkdir -p ~/backups
sudo tar -czf ~/backups/wordpress_$(date +%Y%m%d).tar.gz ~/data/wordpress/
sudo tar -czf ~/backups/mariadb_$(date +%Y%m%d).tar.gz ~/data/mariadb/
```

## 성능 모니터링

```bash
docker stats
docker system df
du -sh ~/data/*
```
