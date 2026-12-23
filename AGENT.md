# 에이전트 설치 (원격 학습)

NVIDIA GPU가 있는 컴퓨터에 에이전트를 띄우고, KeyFlow Vision Craft 앱에서 그 컴퓨터로 학습을 보내는 방법입니다.

> 아직 실제 NVIDIA 장비에서 해 보지 않은 안내입니다. 공유 메모리 8g도 시작값입니다. 해 보지 못한 절차에는 **확인 못 함**이라고 적었습니다.

## 1. 준비물

| 무엇 | 조건 |
|---|---|
| GPU | NVIDIA, compute capability 7.5 이상 (예: T4, RTX 20 시리즈 이후) |
| NVIDIA 드라이버 | 580 이상 |
| CPU | x86_64 (일반 PC와 서버. ARM은 안 됨) |
| 운영체제 | Linux, 또는 Windows 11 + WSL2 |
| 디스크 | 이미지 약 10 GB + 빈 공간 10 GB + 학습 데이터 크기 |

드라이버와 compute capability는 이 명령으로 봅니다.

```
nvidia-smi --query-gpu=name,driver_version,compute_cap --format=csv
```

## 2. Docker 준비

### Linux (확인 못 함)
1. Docker Engine을 설치합니다: https://docs.docker.com/engine/install/
2. NVIDIA Container Toolkit을 설치하고 Docker에 연결합니다: https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html
3. 3번의 명령을 실행합니다. 권한 오류가 나면 앞에 `sudo`를 붙입니다.

### Windows (확인 못 함)
1. Windows용 NVIDIA 드라이버를 설치합니다. WSL 안에는 드라이버를 설치하지 않습니다.
2. 관리자 PowerShell에서 `wsl --install`을 실행하고 다시 시작합니다.
3. Docker Desktop을 설치하고, 설정에서 WSL 2 엔진을 켭니다.
4. 다른 컴퓨터에서 접속하려면 포트를 엽니다(관리자 PowerShell). **주의:** 같은 개인 네트워크의 모든 기기에 열립니다. 공유기에서 이 포트를 밖으로 열지 마세요.
   ```
   New-NetFirewallRule -DisplayName "KeyFlow Vision Craft Agent" -Direction Inbound -Protocol TCP -LocalPort 8443 -Action Allow -Profile Private
   ```
5. 전원 설정에서 절전을 끕니다. 컴퓨터가 자면 학습도 멈춥니다.
6. Docker Desktop이 로그인할 때 자동으로 켜지게 합니다.
7. 3번부터의 명령은 보통 PowerShell에서 칩니다. 관리자일 필요도, WSL 안에서 칠 필요도 없습니다.

### EC2 (확인 못 함)
1. NVIDIA GPU가 있는 x86_64 인스턴스를 고릅니다(예: g4dn, g5, g6).
2. 드라이버 580 이상이 든 이미지(AMI)를 고르거나 직접 설치합니다.
3. 보안 그룹에서 TCP 8443을 **내 IP에만** 엽니다.
4. 그 뒤는 Linux와 같습니다.

켜 둔 시간만큼 돈이 듭니다. 앱은 EC2를 끄지 않습니다. 학습이 끝나면 직접 멈추거나 6번의 **자동 정지**를 켭니다. 멈춰도 디스크 비용은 남습니다.

### GPU 대여 서비스 (확인 못 함)
**주의:** 열린 포트는 인터넷의 누구나 두드릴 수 있습니다. 서비스 운영자는 올린 학습 데이터와 접속 키를 볼 수 있습니다. 보이면 안 되는 데이터는 보내지 마세요.

다음이 모두 되는 서비스여야 합니다.
- 직접 정한 Docker 이미지 사용
- 컨테이너 포트 443(TCP)을 밖으로 열기
- 컨테이너를 root로 실행
- `/data`에 남는 저장 공간 연결

이미지 주소는 `ghcr.io/malgn/keyflow-vision-craft-agent:0.1.3`입니다.

## 3. 띄우기

이미지를 받습니다. 약 3.4 GB를 내려받습니다.

```
docker pull --platform linux/amd64 ghcr.io/malgn/keyflow-vision-craft-agent:0.1.3
```

공개 이미지라 로그인 없이 받습니다.

띄웁니다. **주의:** 8443 포트가 이 컴퓨터의 모든 네트워크 주소에 열립니다. 좁히려면 먼저 5번을 보세요. `--gpus`와 `--restart`는 **확인 못 함**입니다.

```
docker run -d --name visioncraft --restart unless-stopped --gpus all -p 8443:443 -v visioncraft:/data --shm-size 8g --cap-drop ALL --cap-add SETUID --cap-add SETGID --cap-add CHOWN --cap-add KILL --cap-add DAC_OVERRIDE --cap-add FOWNER --cap-add NET_BIND_SERVICE --security-opt no-new-privileges ghcr.io/malgn/keyflow-vision-craft-agent:0.1.3
```

| 부분 | 뜻 |
|---|---|
| `-p 8443:443` | 앞의 8443이 앱에 적을 포트입니다. 다른 번호로 바꿔도 됩니다. 뒤의 443은 바꾸지 않습니다 |
| `-v visioncraft:/data` | 접속 키, 인증서, 학습이 저장되는 곳입니다. 지우면 모두 사라집니다 |
| `--shm-size 8g` | 이미지를 읽는 프로세스들이 함께 쓰는 메모리입니다 |
| `--cap-drop` ~ `no-new-privileges` | 서버에 꼭 필요한 권한만 줍니다 |

## 4. 앱에 연결

접속 키를 봅니다.

```
docker exec visioncraft relay key
```

앱의 **설정 › 원격 장비**에서 장비를 추가하고 주소(예: `192.168.0.10:8443`)와 접속 키를 넣습니다. 포트를 빼면 443으로 접속하므로, 위 명령처럼 8443을 썼다면 `:8443`까지 적습니다.

접속 키를 아는 사람은 누구나 이 장비로 학습을 보낼 수 있습니다.

## 5. 인터넷에 열지 않기 (권장)

- **같은 네트워크:** 공유기에서 포트를 열지 않습니다. 내부 주소로만 접속합니다.
- **VPN:** 장비와 앱을 같은 VPN에 넣고, VPN 주소에만 엽니다: `-p 100.64.0.5:8443:443` (주소는 예시)

Linux에서 Docker가 연 포트는 `ufw` 규칙을 거치지 않습니다. 막으려면 위처럼 `-p`에 주소를 적습니다.

## 6. 관리

| 할 일 | 방법 |
|---|---|
| 로그 보기 | `docker logs visioncraft` |
| 멈추기 | `docker stop visioncraft` (돌던 학습은 중단됨) |
| 다시 켜기 | `docker start visioncraft` |
| 자동 키 바꾸기 | `docker exec visioncraft rm /data/key` → `docker restart visioncraft` → **로그에 새 `listening` 줄이 나온 뒤** `docker exec visioncraft relay key`. 다시 뜨는 중에는 키를 보지 마세요. 돌던 학습은 중단되고, 앱에도 새 키를 넣어야 합니다 |

**키를 직접 정하기:** 22~256자의 영어·숫자·기호(빈칸 없음)여야 합니다. `VC_ACCESS_KEY=…` 한 줄을 적은 파일을 만들고, 띄우는 명령에 `--env-file <파일>`을 더합니다. `docker inspect`를 볼 수 있는 사람에게는 이 키가 보입니다. 자동 키는 그렇지 않습니다.

### 자동 정지 (EC2, 확인 못 함)

일이 없는 채로 정한 시간이 지나면 에이전트가 자기 EC2 인스턴스를 멈춥니다(종료가 아니라 정지라 디스크는 남습니다). 기본은 꺼져 있습니다.

- **일로 보는 것:** 학습의 검사·대기·진행, 5분 안에 받은 업로드, 결과·가중치 내려받기, GPU 사용률 10% 이상(누가 쓰든). 앱을 켜 두기만 한 것은 일이 아닙니다. 일이 있는지 알 수 없으면 일로 봅니다.
- 쉬는 시간은 에이전트가 켜질 때부터 셉니다. 멈추기에 실패하면 1분 뒤에 다시 합니다.

켜기: 띄우는 명령의 `--env-file` 파일에 두 줄을 넣습니다(분은 `m`, 시간은 `h`).

```
VC_IDLE_STOP=30m
VC_IDLE_ACTION=aws
```

인스턴스에 필요한 것:
1. IAM 역할을 붙이고, 그 역할에 자기 인스턴스를 멈추는 권한만 줍니다. `<리전>`, `<계정 ID>`, `<인스턴스 ID>`를 채웁니다.
   ```
   {"Version": "2012-10-17", "Statement": [{"Effect": "Allow", "Action": "ec2:StopInstances",
     "Resource": "arn:aws:ec2:<리전>:<계정 ID>:instance/<인스턴스 ID>"}]}
   ```
2. 컨테이너가 인스턴스 메타데이터에 닿도록 hop limit을 2로 합니다.
   ```
   aws ec2 modify-instance-metadata-options --instance-id <인스턴스 ID> --http-endpoint enabled --http-tokens required --http-put-response-hop-limit 2
   ```

**주의:** hop limit이 2이면 컨테이너 안의 학습 프로그램도 이 역할의 권한을 쓸 수 있습니다. 역할에 다른 권한을 넓게 주지 마세요.

확인: `docker logs visioncraft`에 `idle stop: on` 줄이 나오면 켜진 것입니다. `MAY NOT STOP BY ITSELF` 줄이 나오면 그 줄의 이유대로 역할과 hop limit을 봅니다. 접속 키나 AWS 키는 로그에 나오지 않습니다.

### 백업과 되살리기

볼륨에는 접속 키와 학습 데이터가 들어 있습니다. 백업 파일을 남에게 주지 마세요.

백업합니다. 만든 파일은 지금 폴더에 생기고, Linux에서는 root만 읽을 수 있습니다. Windows에서는 확인 못 함입니다.

```
docker stop visioncraft
docker run --rm -v visioncraft:/data -v "${PWD}:/backup" --entrypoint sh ghcr.io/malgn/keyflow-vision-craft-agent:0.1.3 -c "umask 077 && tar -czf /backup/visioncraft-backup.tgz -C /data ."
docker start visioncraft
```

되살릴 때는 **새 볼륨**에 풉니다. 쓰던 볼륨 위에 풀지 않습니다.

```
docker run --rm -v visioncraft-restored:/data -v "${PWD}:/backup" --entrypoint tar ghcr.io/malgn/keyflow-vision-craft-agent:0.1.3 -xzpf /backup/visioncraft-backup.tgz -C /data
```

그다음 3번의 띄우는 명령에서 `-v visioncraft:/data`를 `-v visioncraft-restored:/data`로 바꿔 띄웁니다. 원래 컨테이너는 먼저 멈추고 이름을 바꿉니다.

### 업데이트 (전체 순서는 확인 못 함)

돌고 있거나 대기하는 학습이 없을 때 합니다. 먼저 백업합니다.

1. 3번의 받는 명령을 **새 버전 번호**로 실행합니다(예: 주소 끝의 `0.1.3`을 `0.1.4`로).
2. 지난번 업데이트 때의 옛 컨테이너가 있으면 치웁니다. 없으면 오류가 나도 괜찮습니다. **`docker volume rm`과 `docker volume prune`은 쓰지 마세요.** 키와 학습이 지워집니다.
   ```
   docker rm visioncraft-old
   ```
3. 지금 컨테이너를 멈추고 옛것으로 둡니다.
   ```
   docker stop visioncraft
   docker update --restart no visioncraft
   docker rename visioncraft visioncraft-old
   ```
4. 3번의 띄우는 명령을 새 버전 번호로 실행합니다. 볼륨은 그대로 씁니다.

### 되돌리기 (확인 못 함)

새 컨테이너를 치우고 옛것을 다시 켭니다. 볼륨은 그대로 남습니다.

```
docker stop visioncraft
docker rm visioncraft
docker rename visioncraft-old visioncraft
docker update --restart unless-stopped visioncraft
docker start visioncraft
```

새 버전이 볼륨의 내용을 바꿨다면 옛 버전이 읽지 못할 수 있습니다. 그때는 업데이트 전에 만든 백업을 새 볼륨에 되살립니다.

## 7. 연결이 안 될 때

| 보이는 것 | 볼 곳 |
|---|---|
| 접속 실패 | `docker ps`에 있는지, 주소와 포트, 방화벽·보안 그룹·공유기 |
| 컨테이너가 꺼졌다 켜지기를 되풀이함 | `docker logs visioncraft`. 직접 정한 키가 짧거나 빈칸이 있으면 뜨지 않습니다 |
| 키가 틀림 | 앱의 키와 `docker exec visioncraft relay key`의 값. 5번 틀리면 30초부터 막힙니다 |
| 인증서가 바뀜 | 볼륨을 새로 만들었는지. 그런 적이 없으면 신뢰하지 말고 주소부터 확인합니다 |
| GPU 없음 | `--gpus all`을 넣었는지. `docker exec visioncraft nvidia-smi`가 되는지 |
| 드라이버가 낮음 | 드라이버를 580 이상으로 올립니다 |
| 디스크 부족 | 빈 공간이 10 GB 이상이어야 합니다 |
| 이미지 업데이트 필요 | 6번의 업데이트 |
| EC2가 저절로 멈추지 않음 | `docker logs visioncraft`의 `idle stop:` 줄. 6번의 자동 정지 |
| 학습이 공유 메모리 오류로 실패 | 업데이트와 같은 방법으로 `--shm-size`를 키워 다시 띄웁니다 |
