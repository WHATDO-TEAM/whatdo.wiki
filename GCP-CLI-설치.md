> 시작하기 전에
gcloud CLI를 설치하기 전 운영체제가 다음 요구사항을 충족하는지 확인합니다.

- [지원 종료](https://wiki.ubuntu.com/Releases)에 도달하지 않은 Ubuntu 출시 버전 또는 [지원 종료](https://wiki.debian.org/DebianReleases)에 도달하지 않은 Debian 안정적인 출시 버전

- 패키지가 최근에 업데이트되었습니다.
- [apt-transport-https](https://packages.debian.org/bullseye/apt-transport-https), curl 설치
```
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates gnupg curl
```

## 설치
### 1. Google Cloud 공개 키를 가져옵니다.
- 최신 배포판(Debian 9+ 또는 Ubuntu 18.04+)의 경우 다음 명령어를 실행합니다.

```
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg
```
### 2. 패키지 소스로 gcloud CLI 배포 URI를 추가합니다.
- 최신 배포판(Debian 9+ 또는 Ubuntu 18.04+)의 경우 다음 명령어를 실행합니다

```
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
```

### 3. gcloud CLI를 업데이트하고 설치합니다

```
sudo apt-get update && sudo apt-get install google-cloud-cli
```

### 4. 시작하려면 [gcloud init](https://cloud.google.com/sdk/gcloud/reference/init?hl=ko)을 실행합니다

```
gcloud init
```

[참고링크 GCP DOCs](https://cloud.google.com/sdk/docs/install?hl=ko#deb)