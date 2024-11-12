# 1. 서버에 Self-hosted Runner 설치
GitHub 저장소의 Settings > Actions > Runners로 이동하여 “New self-hosted runner”를 선택하고, 지침에 따라 서버에 Runner를 설치합니다.


## GitHub에서 제공하는 스크립트를 다운로드하여 설치
```
mkdir actions-runner && cd actions-runner
```

```
curl -o actions-runner-linux-x64-2.283.3.tar.gz -L 
```

```
https://github.com/actions/runner/releases/download/v2.283.3/actions-runner-linux-x64-2.283.3.tar.gz
```

```
tar xzf ./actions-runner-linux-x64-2.283.3.tar.gz
```
## GitHub에서 Runner 등록 토큰을 받아 아래 명령 실행

```
./config.sh --url https://github.com/yourusername/your-repo --token YOUR_RUNNER_TOKEN
```

## 등록 후 Runner를 실행

```
./run.sh
```