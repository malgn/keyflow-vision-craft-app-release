# VisionCraft

객체 탐지(YOLO) 모델을 만드는 데스크톱 앱입니다. 이미지를 모으고 박스 라벨을 단 뒤, 그 데이터로 모델을 학습하고 점수를 보고 추론해 보는 데까지 앱 하나에서 합니다.

Malgn Technology가 만들고 배포합니다. 이 저장소에는 설치 파일과 업데이트만 있습니다.

## 설치

[Releases](https://github.com/malgn/keyflow-vision-craft-app-release/releases/latest)에서 최신 `VisionCraft_<버전>_aarch64.dmg`를 받아 엽니다.

| 조건 | |
|---|---|
| macOS | 15 이상, Apple Silicon (Intel Mac은 지원하지 않음) |
| Windows | 아직 배포하지 않음 |

- 설치한 뒤에는 앱이 새 버전을 알려 주고 직접 업데이트합니다.
- 학습 엔진(Python, PyTorch, Ultralytics)과 ffmpeg는 처음 쓸 때 앱이 설정 › 구성 요소에서 받도록 안내합니다.

## 원격 학습 (에이전트)

NVIDIA GPU가 있는 다른 컴퓨터에 **에이전트**를 띄우면, 앱에서 그 컴퓨터로 학습을 보낼 수 있습니다. 에이전트는 Docker 이미지로 배포합니다.

```
docker pull --platform linux/amd64 ghcr.io/malgn/keyflow-vision-craft-agent:<버전>
```

설치와 업데이트 방법은 [AGENT.md](AGENT.md)에 있습니다. 앱 버전마다 필요한 에이전트 버전은 [CHANGELOG.md](CHANGELOG.md)에 적습니다.

## 변경 기록

[CHANGELOG.md](CHANGELOG.md)
