# 개발자 문서

Inception 프로젝트의 개발자를 위한 기술 문서입니다.

## 환경 설정

### 사전 요구사항

1. **가상 머신**
   - Linux (Debian 12 권장)
   - 최소 4GB RAM, 20GB 디스크

2. **Docker 설치**
```bash
# Docker 공식 설치 스크립트
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# 사용자 권한 추가
sudo usermod -aG docker $USER
newgrp docker

# 설치 확인
docker --version
docker compose version
```

### 프로젝트 구조

```
inception/
├── Makefile              # 빌드 자동화
├── README.md             # 프로젝트 개요
├── USER_DOC.md          # 사용자 문서
├── DEV_DOC.md           # 개발자 문서
└── srcs/
    ├── docker-compose.yml
    ├── .env             # 환경 변수 (Git 제외)
    └── requirements/
        ├── nginx/
        │   ├── Dockerfile
        │   ├── conf/
        │   │   └── nginx.conf
        │   └── tools/
        │       └── generate_ssl.sh
        ├── mariadb/
        │   ├── Dockerfile
        │   ├── conf/
        │   │   └── 50-server.cnf
        │   └── tools/
        │       └── init_db.sh
        └── wordpress/
            ├── Dockerfile
            ├── conf/
            │   └── www.conf
            └── tools/
                └── setup_wordpress.sh
```

### 초기 설정

```bash
# 1. 도메인 설정
echo "127.0.0.1 djang.42.fr" | sudo tee -a /etc/hosts

# 2. 데이터 디렉토리
mkdir -p ~/data/wordpress ~/data/mariadb

# 3. .env 파일 생성
cd srcs
cat > .env << 'EOF'
DOMAIN_NAME=djang.42.fr
MYSQL_ROOT_PASSWORD=root_password_here
MYSQL_DATABASE=wordpress
MYSQL_USER=wpuser
MYSQL_PASSWORD=db_password_here
WORDPRESS_DB_HOST=mariadb:3306
WORDPRESS_DB_NAME=wordpress
WORDPRESS_DB_USER=wpuser
WORDPRESS_DB_PASSWORD=db_password_here
WORDPRESS_ADMIN_USER=wpadmin
WORDPRESS_ADMIN_PASSWORD=admin_password_here
WORDPRESS_ADMIN_EMAIL=admin@example.com
WORDPRESS_TITLE="My Site"
WORDPRESS_URL=https://djang.42.fr
WORDPRESS_USER=editor
WORDPRESS_USER_PASSWORD=editor_password_here
WORDPRESS_USER_EMAIL=editor@example.com
EOF

# 4. .gitignore 설정
cat > ../.gitignore << 'EOF'
srcs/.env
.DS_Store
EOF
```

## 빌드 및 실행

### Makefile 명령어

```bash
make        # 빌드 및 시작
make up     # 시작만
make down   # 중지
make logs   # 로그 보기
make re     # 재시작
make fclean # 완전 삭제
```

### Docker Compose 명령어

```bash
cd srcs

# 빌드
docker compose build
docker compose build --no-cache  # 캐시 없이

# 실행
docker compose up -d
docker compose up  # 포그라운드

# 중지
docker compose down
docker compose down -v  # 볼륨 포함

# 로그
docker compose logs
docker compose logs -f  # 실시간
docker compose logs nginx  # 특정 서비스
```

## 컨테이너 관리

### 컨테이너 접근

```bash
# Bash 실행
docker exec -it nginx bash
docker exec -it wordpress bash
docker exec -it mariadb bash

# 특정 명령 실행
docker exec nginx nginx -t
docker exec wordpress wp --info --allow-root
docker exec mariadb mysql -u root -p
```

### 컨테이너 정보

```bash
# 상태 확인
docker ps
docker ps -a  # 중지된 것 포함

# 상세 정보
docker inspect nginx
docker inspect mariadb | grep IPAddress

# 리소스 사용량
docker stats
docker stats --no-stream
```

### 로그 분석

```bash
# 전체 로그
docker logs nginx
docker logs wordpress
docker logs mariadb

# 실시간 로그
docker logs -f nginx

# 최근 N줄
docker logs --tail 50 nginx

# 타임스탬프 포함
docker logs -t mariadb

# 에러만 필터
docker logs nginx 2>&1 | grep -i error
docker logs mariadb 2>&1 | grep -i error
```

### 네트워크 관리

```bash
# 네트워크 목록
docker network ls

# 네트워크 상세 정보
docker network inspect inception

# 컨테이너 IP 확인
docker inspect -f '{{.Name}} - {{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' $(docker ps -q)

# 연결 테스트
docker exec wordpress ping -c 3 mariadb
docker exec wordpress nc -zv mariadb 3306
```

## 볼륨 관리

### 볼륨 명령어

```bash
# 볼륨 목록
docker volume ls

# 볼륨 상세 정보
docker volume inspect inception_wordpress_data
docker volume inspect inception_mariadb_data

# 볼륨 위치 확인
ls -la ~/data/wordpress/
sudo ls -la ~/data/mariadb/
```

### 데이터 영속성

볼륨은 호스트의 다음 경로에 마운트됩니다:
- WordPress: `~/data/wordpress/`
- MariaDB: `~/data/mariadb/`

```bash
# WordPress 파일 확인
ls -la ~/data/wordpress/
cat ~/data/wordpress/wp-config.php

# MariaDB 데이터 확인 (root 권한 필요)
sudo ls -la ~/data/mariadb/
```

### 볼륨 초기화

```bash
# 주의: 모든 데이터 삭제됨
make down
rm -rf ~/data/wordpress/* ~/data/mariadb/*
make up
```

## 서비스별 상세 정보

### NGINX

**설정 파일**: `requirements/nginx/conf/nginx.conf`

```bash
# 설정 테스트
docker exec nginx nginx -t

# 설정 리로드
docker exec nginx nginx -s reload

# SSL 인증서 확인
docker exec nginx ls -la /etc/nginx/ssl/
docker exec nginx openssl x509 -in /etc/nginx/ssl/nginx.crt -text -noout

# TLS 버전 테스트
openssl s_client -connect djang.42.fr:443 -tls1_2
openssl s_client -connect djang.42.fr:443 -tls1_3
```

### WordPress

**설정 파일**: `requirements/wordpress/conf/www.conf`

```bash
# PHP-FPM 상태
docker exec wordpress php-fpm8.2 -t
docker exec wordpress php-fpm8.2 -v

# WP-CLI 명령어
docker exec wordpress wp --info --allow-root
docker exec wordpress wp user list --allow-root
docker exec wordpress wp plugin list --allow-root
docker exec wordpress wp theme list --allow-root

# 사용자 관리
docker exec wordpress wp user create testuser test@test.com --role=author --allow-root

# DB 연결 테스트
docker exec wordpress wp db check --allow-root
```

### MariaDB

**설정 파일**: `requirements/mariadb/conf/50-server.cnf`

```bash
# 상태 확인
docker exec mariadb mysqladmin ping -u root -p

# DB 접속
docker exec -it mariadb mysql -u root -p

# 사용자 확인
docker exec mariadb mysql -u root -p -e "SELECT user, host FROM mysql.user;"

# DB 목록
docker exec mariadb mysql -u root -p -e "SHOW DATABASES;"

# 테이블 확인
docker exec mariadb mysql -u root -p -e "USE wordpress; SHOW TABLES;"

# DB 백업
docker exec mariadb mysqldump -u root -p wordpress > backup.sql

# DB 복원
cat backup.sql | docker exec -i mariadb mysql -u root -p wordpress
```

## 문제 해결

### 빌드 실패

```bash
# Docker 캐시 정리
docker builder prune -a
docker system prune -a

# 캐시 없이 재빌드
docker compose build --no-cache

# 설정 검증
docker compose config
```

### 컨테이너 시작 실패

```bash
# 로그 확인
docker logs --tail 100 nginx
docker logs --tail 100 wordpress
docker logs --tail 100 mariadb

# 종료 코드 확인
docker ps -a

# 상세 정보
docker inspect mariadb
```

### 네트워크 문제

```bash
# 네트워크 재생성
docker compose down
docker network rm inception
docker compose up -d

# DNS 확인
docker exec wordpress getent hosts mariadb
docker exec wordpress ping -c 3 mariadb
```

### 권한 문제

```bash
# 호스트 권한 수정
sudo chown -R $USER:$USER ~/data/

# 컨테이너 내부 권한
docker exec wordpress chown -R www-data:www-data /var/www/html
docker exec mariadb chown -R mysql:mysql /var/lib/mysql
```

## 개발 워크플로우

### 설정 변경 절차

1. 설정 파일 수정
```bash
nano srcs/requirements/nginx/conf/nginx.conf
```

2. 해당 서비스 재빌드
```bash
docker compose build nginx
docker compose up -d nginx
```

3. 로그 확인
```bash
docker logs -f nginx
```

4. 테스트
```bash
docker exec nginx nginx -t
curl -k https://djang.42.fr
```

### 디버깅 팁

```bash
# 컨테이너 내부 확인
docker exec -it wordpress bash
ps aux
netstat -tulpn
env | grep WORDPRESS

# 프로세스 확인
docker top nginx
docker top wordpress
docker top mariadb

# 이벤트 모니터링
docker events

# 시스템 정보
docker system df
docker system info
```

## 성능 최적화

### 이미지 크기 줄이기

- 불필요한 패키지 제거
- Multi-stage builds 사용
- .dockerignore 활용

### 빌드 시간 단축

- 레이어 캐싱 최적화
- 자주 변경되는 명령을 마지막에 배치
- apt-get update와 install을 한 줄로

### 리소스 제한

docker-compose.yml에 추가:
```yaml
services:
  wordpress:
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 512M
```

## 테스트 체크리스트

### 기능 테스트
```bash
# 컨테이너 실행
docker ps | wc -l  # 4줄 (헤더 포함)

# 웹사이트 접속
curl -k -I https://djang.42.fr | grep "200 OK"

# WP 사용자 확인
docker exec wordpress wp user list --allow-root | wc -l  # 3줄 이상

# DB 연결
docker exec wordpress wp db check --allow-root

# 재시작 테스트
docker kill nginx && sleep 5 && docker ps | grep nginx
```

### 보안 테스트
```bash
# Dockerfile에 비밀번호 없는지
grep -r "PASSWORD=" srcs/requirements/*/Dockerfile

# .env가 Git에 없는지
git log --all -- "srcs/.env"

# TLS 버전 확인
openssl s_client -connect djang.42.fr:443 -tls1_1 2>&1 | grep "handshake failure"
```

## 유용한 명령어 모음

```bash
# 전체 재시작
make re

# 특정 서비스 재시작
docker compose restart nginx

# 이미지 재빌드
docker compose build --no-cache nginx

# 컨테이너 리소스 제한 확인
docker inspect nginx | grep -A 10 "Resources"

# 전체 로그 저장
docker compose logs > logs_$(date +%Y%m%d).txt

# 볼륨 백업
sudo tar -czf backup_$(date +%Y%m%d).tar.gz ~/data/

# 설정 검증
docker compose config --quiet && echo "OK" || echo "Error"
```

## 참고 자료

- Docker Compose: https://docs.docker.com/compose/
- NGINX: https://nginx.org/en/docs/
- PHP-FPM: https://www.php.net/manual/en/install.fpm.php
- MariaDB: https://mariadb.com/kb/en/
- WordPress: https://wordpress.org/support/
- WP-CLI: https://wp-cli.org/
