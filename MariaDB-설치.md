
# Ubuntu 22.04에서 MariaDB 10.11.10 설치 및 기본 설정

MariaDB 10.11.10 버전을 Ubuntu 22.04에서 설치하는 방법을 안내해 드리겠습니다. 이 설치 방법은 MariaDB 공식 저장소를 추가하고, 최신 LTS 버전 바로 이전 LTS(Long term support)버전을 설치하는 방식입니다.

---

## MariaDB 10.11.10 설치 방법 (Ubuntu 22.04 기준)

### Step 1. MariaDB 저장소 추가
MariaDB 10.11.10 버전은 Ubuntu 22.04의 기본 저장소에는 포함되지 않으므로 MariaDB 공식 저장소를 추가해야 합니다.

```bash
# MariaDB 저장소 키 추가
sudo apt-get install -y software-properties-common gnupg
sudo apt-key adv --fetch-keys 'https://mariadb.org/mariadb_release_signing_key.asc'

# MariaDB 10.11 저장소 추가
sudo add-apt-repository 'deb [arch=amd64,arm64,ppc64el] https://mirror.yongbok.net/mariadb/repo/10.11/ubuntu jammy main'
```

### Step 2. MariaDB 설치
```bash
# 패키지 목록 업데이트
sudo apt update

# MariaDB 10.11.10 서버 설치
sudo apt install mariadb-server -y
```

### Step 3. MariaDB 서비스 시작 및 부팅 시 자동 시작 설정
MariaDB 설치가 완료되면 MariaDB 서비스를 시작하고, 시스템 부팅 시 자동으로 시작되도록 설정합니다.

```bash
# MariaDB 서비스 시작
sudo systemctl start mariadb

# MariaDB 부팅 시 자동 시작 설정
sudo systemctl enable mariadb
```

---

## 4. MariaDB 초기 설정 (보안 설정)

MariaDB 설치 후 기본 보안 설정을 통해 불필요한 기능을 비활성화하고 root 비밀번호를 설정합니다.

```bash
# 보안 설정 스크립트 실행
sudo mysql_secure_installation
```

보안 설정을 진행하면서 다음과 같은 항목들이 나타납니다. 보통 각 항목에 대해 "Y"를 선택하는 것이 일반적입니다:
- **루트 비밀번호 설정**: MariaDB root 사용자의 비밀번호 설정.
- **익명 사용자 제거**: 외부에서 익명 사용자가 MariaDB에 접속하지 못하도록 제한.
- **루트 사용자 원격 접속 차단**: root 사용자가 로컬에서만 접속할 수 있도록 설정.
- **테스트 데이터베이스 삭제**: 기본 테스트 데이터베이스와 접근 권한을 제거하여 보안 강화.
- **권한 테이블 다시 로드**: 변경 사항을 즉시 반영.

---

## 5. MariaDB 접속 및 테스트

보안 설정이 완료되면 MariaDB에 접속하여 설치가 제대로 되었는지 확인합니다.

```bash
# MariaDB 접속
sudo mysql -u root -p
# 비밀번호를 입력하여 접속
```

접속 후 다음 SQL 명령어로 MariaDB가 정상 작동하는지 테스트합니다.
```sql
-- 버전 확인
SELECT VERSION();

-- 데이터베이스 목록 확인
SHOW DATABASES;
```

---

## MariaDB 기본 설정 (`my.cnf`)

MariaDB의 주요 설정 파일은 **`/etc/mysql/mariadb.conf.d/50-server.cnf`**에 위치합니다. 필요한 설정을 간단히 추가하여 MariaDB를 최적화할 수 있습니다.

### 예제 설정
다음은 일반적으로 사용하는 기본 설정 예시입니다.

```ini
[mysqld]
# 포트 설정
port = 3306

# 최대 접속 수
max_connections = 150

# 기본 문자셋 설정
character-set-server = utf8mb4
collation-server = utf8mb4_general_ci

# 쿼리 로그 설정
general_log = ON
general_log_file = /var/log/mysql/query.log
```

설정을 변경한 후에는 MariaDB 서비스를 재시작하여 변경 사항을 적용합니다.

```bash
# MariaDB 재시작
sudo systemctl restart mariadb
```

---

이제 Ubuntu 22.04에서 MariaDB 10.11.10 설치와 기본 설정이 완료되었습니다.
