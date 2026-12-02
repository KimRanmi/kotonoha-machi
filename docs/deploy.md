# 배포 절차 (GCP VM 한 대 + docker compose)

구성과 선택 이유는 `docs/decisions/0042-gcp-vm-docker-compose-deploy.md`. 값(키·비밀번호)은 이 문서에 적지 않는다.

지금 운영 중인 구성(2026-12-02 GCP 미국 Always Free 리전으로 이전 완료): 인스턴스 `kotonoha-us`, zone `us-west1-b`(오리건), `e2-micro`(2 vCPU 공유, RAM 1GB) + 스왑 2GB, `pd-standard` 30GB, Ubuntu 24.04 LTS, **유동(ephemeral) 외부 IP + VM 안의 DuckDNS 자동 갱신**. 아래 절차는 이 구성을 다시 세울 때의 순서다.

## 0. 준비물

- 도메인 또는 무료 서브도메인. 이 구성은 DuckDNS 서브도메인과 유동 IP 자동 갱신을 쓴다(1-1절). 인증서 자동 발급에 필요하다. 아직 없으면 먼저 로컬(`DOMAIN=localhost`)로 확인한다.
- `backend/.env`에 넣을 키들(아래 3번).

## 1. VM 만들기

1. GCP 콘솔 → Compute Engine → VM 인스턴스 만들기. Always Free 대상은 **미국 세 리전뿐**이다: `us-west1`(오리건), `us-central1`(아이오와), `us-east1`(사우스캐롤라이나). 그중 한 곳에 머신 유형 `e2-micro`(2 vCPU 공유, RAM 1GB), 부팅 디스크 `pd-standard` 30GB, Ubuntu 24.04 LTS로 만든다. (무료 한도: `e2-micro` 1대를 한 달 시간 기준으로, 표준 디스크 30GB, 북미→외부 전송 1GB/월. GPU·TPU는 무료가 아니다. 디스크를 30GB 넘게 잡거나 `pd-balanced`를 쓰면 그만큼 과금된다.)
2. **고정 외부 IP를 예약하지 않는다.** 2024-02-01부터 VM에 붙은 정적·유동 IPv4 모두 시간당 $0.005(한 달 약 $3.65)이고, 무료 한도는 계정당 월 1시간뿐이다. "Always Free"라도 IP 요금은 나간다. 정적 IP를 예약만 하고 안 붙이면 더 비싸다($0.01/시간). 그래서 유동 IP를 그대로 쓰고, DNS는 VM 안의 DuckDNS 타이머(1-1절)가 따라가게 한다.
3. **스왑 2GB를 잡는다.** RAM 1GB로는 Docker 빌드(자바 컴파일 + 프런트 빌드) 중 OOM으로 프로세스가 죽는다(2절에서 SSH 접속 후 바로 실행).
4. 방화벽: 인바운드 **22, 80, 443만** 허용한다(VM 만들 때 "HTTP/HTTPS 트래픽 허용" 체크). **5432, 8080은 열지 않는다.** 22는 가능하면 내 IP로 제한한다.
5. DNS: DuckDNS에서 서브도메인을 만들고 A 레코드를 VM의 지금 IP로 둔다. 이후 IP가 바뀌면 1-1절 타이머가 알아서 고친다. 전파 확인: `dig +short 내도메인`.

### 1-1. 유동 IP + DuckDNS 자동 갱신 (VM에서 한 번)

유동 IP는 VM을 멈추거나 재시작하면 바뀐다. DuckDNS API를 주기적으로 불러 A 레코드를 지금 IP로 맞춰 두면 도메인은 그대로 쓸 수 있다(부팅 30초 후, 이후 15분마다).

**(a) 토큰 파일** — DuckDNS 로그인 후 토큰을 확인한다. 루트만 읽게 한다.

```bash
sudo install -d -m 700 /etc/duckdns
sudo tee /etc/duckdns/duckdns.conf >/dev/null <<'EOT'
DOMAIN=내서브도메인
TOKEN=내토큰
EOT
sudo chmod 600 /etc/duckdns/duckdns.conf
```

`DOMAIN`에는 `.duckdns.org`를 뺀 이름만 적는다. 이 파일은 비밀이라 git·채팅·문서에 올리지 않는다.

**(b) 갱신 스크립트** — `ip`를 비우면 요청이 나간 곳의 IP로 갱신된다.

```bash
sudo tee /usr/local/bin/duckdns-update.sh >/dev/null <<'EOT'
#!/bin/sh
# DuckDNS A record 를 이 VM 의 현재 외부 IP 로 맞춘다(ip 생략 시 요청 출발지 IP 사용).
set -eu
. /etc/duckdns/duckdns.conf
resp=$(curl -fsS --max-time 20 "https://www.duckdns.org/update?domains=${DOMAIN}&token=${TOKEN}&ip=")
echo "$(date -Is) ${resp}"
[ "$resp" = "OK" ]
EOT
sudo chmod 755 /usr/local/bin/duckdns-update.sh
```

**(c) systemd 유닛과 타이머**

```bash
sudo tee /etc/systemd/system/duckdns.service >/dev/null <<'EOT'
[Unit]
Description=DuckDNS dynamic IP update
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/duckdns-update.sh
EOT

sudo tee /etc/systemd/system/duckdns.timer >/dev/null <<'EOT'
[Unit]
Description=Run DuckDNS update periodically

[Timer]
OnBootSec=30s
OnUnitActiveSec=15min
AccuracySec=1min
Unit=duckdns.service

[Install]
WantedBy=timers.target
EOT

sudo systemctl daemon-reload
sudo systemctl enable --now duckdns.timer
systemctl list-timers duckdns.timer
sudo journalctl -u duckdns.service -n 5   # OK 가 찍혀야 한다
```

VM을 새로 만들었거나 IP가 바뀐 직후에는 DuckDNS 갱신과 DNS 전파 전까지 HTTPS 발급·접속이 잠깐 실패할 수 있다. 타이머 로그에서 `OK`를 확인하고 `dig +short 내도메인`이 지금 IP를 가리키는지 본 뒤 다시 접속한다.

## 2. 스왑·Docker 설치와 클론

VM에 SSH 접속 후:

**(a) 스왑 2GB** (`e2-micro`에서는 필수)

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab   # 재부팅 후에도 유지
free -h
```

**(b) Docker와 저장소**

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER   # 적용하려면 로그아웃 후 재접속
git clone <저장소 주소> kotonoha-machi && cd kotonoha-machi
```

## 3. 환경 파일 두 개

**(a) 루트 `.env`** — compose가 읽는다. 키 이름만:

- `DOMAIN` — 사이트 주소(예: `kotonohabachi.duckdns.org`, 스킴·슬래시 없이)
- `DB_PASSWORD` — DB 비밀번호(새로 정한 긴 값)

**(b) `backend/.env`** — `cp backend/.env.example backend/.env` 후 값을 채운다(`.env.example`의 주석 참고). 운영에서 필요한 것:

- `GEMINI_API_KEY`, `GEMINI_MODEL` (비우면 기본 `gemini-3.5-flash-lite`)
- `GOOGLE_TTS_API_KEY` (비우면 브라우저 음성으로 대체)
- 소셜 로그인을 쓸 때만: `GOOGLE_*`, `KAKAO_*`, `NAVER_*` — 각 콘솔의 리디렉션 URI에 `https://내도메인/login/oauth2/code/{google|kakao|naver}`를 등록한다.

`DB_*`, `FRONTEND_ORIGIN`, `SESSION_COOKIE_SECURE`는 `docker-compose.prod.yml`이 운영 값으로 덮어쓰므로 `backend/.env`에 적어도 무시된다. 두 파일 모두 git에 올리지 않는다(`.gitignore`).

## 4. 실행

```bash
docker compose -f docker-compose.prod.yml up -d --build
docker compose -f docker-compose.prod.yml ps
docker compose -f docker-compose.prod.yml logs -f web      # 인증서 발급 로그
```

`e2-micro`(RAM 1GB + 스왑 2GB)에서 **캐시가 빈 첫 전체 빌드는 약 47분**(Gradle 의존성 받는 데 28분, 프런트 빌드 18분), **백엔드 기동에 약 4분**이 걸렸다. 그동안 메모리 여유가 300MB 안팎이라 사이트가 느려지거나 잠깐 끊길 수 있다. 그래서 **처음에는 VM에 직접 들어가 위 명령으로 한 번 끝내 두고**, 그다음부터 자동 배포(4-1절)를 쓴다(워크플로 타임아웃이 30분이라 콜드 빌드가 그 안에 못 끝날 수 있다). 도커 레이어 캐시가 쌓이면 이후 빌드는 훨씬 짧다. 코드를 갱신할 때는 `git pull` 후 같은 `up -d --build`를 다시 실행한다. DB·인증서는 볼륨에 남는다.

### Flyway 확인 (V52까지)

```bash
docker compose -f docker-compose.prod.yml logs backend | grep -i "migrat"
docker compose -f docker-compose.prod.yml exec db psql -U kotonoha_machi -d kotonoha_machi \
  -c "select max(version::int) from flyway_schema_history"
```

로그에 `now at version v52`가, 쿼리 결과에 `52`가 나와야 한다(이후 마이그레이션이 늘면 그 번호).

## 4-1. 자동 배포 설정 (GitHub Actions, 한 번만)

master에 머지되고 CI가 통과하면 `.github/workflows/deploy.yml`이 VM에 SSH로 접속해 `git pull`과 `docker compose up -d --build`를 대신 실행한다(결정 문서 `0043`). 아래 설정을 해야 동작한다.

**1) VM에서 배포 전용 SSH 키 만들기** (SSH 창에서 한 줄씩)

```bash
ssh-keygen -t ed25519 -f ~/.ssh/gha_deploy -N "" -C "github-actions-deploy"
```

```bash
cat ~/.ssh/gha_deploy.pub >> ~/.ssh/authorized_keys
```

```bash
cat ~/.ssh/gha_deploy
```

마지막 명령이 **개인 키**(`-----BEGIN OPENSSH PRIVATE KEY-----`부터 `-----END ...-----`까지 전부)를 출력한다. 줄 끝까지 통째로 복사해 둔다. 이 값은 비밀이라 채팅·문서에 붙이지 않는다. GitHub에 등록한 뒤에는 VM에서 지운다.

```bash
rm ~/.ssh/gha_deploy
```

GCP에서는 프로젝트 메타데이터의 SSH 키가 모든 VM에 자동으로 들어가므로, 이미 쓰던 배포 키가 있으면 새 VM에 `authorized_keys`를 따로 넣지 않아도 된다.

**2) GitHub 저장소 Secrets 등록** (저장소 Settings → Secrets and variables → Actions → New repository secret)

| 이름 | 값 |
|---|---|
| `DEPLOY_HOST` | VM 주소. **도메인(`kotonohabachi.duckdns.org`)을 넣는 쪽을 권장**한다. 유동 IP라 IP를 넣었다면 VM 재시작으로 IP가 바뀔 때 시크릿도 같이 고쳐야 하는데, 도메인이면 DuckDNS 타이머가 따라가므로 그대로 둔다 |
| `DEPLOY_USER` | VM 사용자 이름(SSH 프롬프트의 `@` 앞) |
| `DEPLOY_SSH_KEY` | 위 개인 키 전체 |

**3) 동작 확인**
- master에 머지하면 Actions 탭에 CI → Deploy 순서로 돈다. Deploy가 초록이면 VM에 반영된 것이다.
- 수동으로 다시 돌리려면 Actions → Deploy가 아니라, CI를 다시 실행(Re-run)하거나 빈 커밋을 머지한다.
- 접속이 거부되면(`Permission denied`) VM 인스턴스 → 수정 → SSH 키(메타데이터)에 공개 키(`gha_deploy.pub` 내용)를 추가해 본다. `authorized_keys` 직접 수정이 지워지는 환경이 있다.

**주의**
- `e2-micro`에서 빌드는 30분 넘게 걸릴 수 있고(4절), 그동안 사이트가 느려진다. 빌드가 실패하면 서비스가 멈출 수 있다(`docker compose ps`·`logs`로 확인).
- `.env` 파일은 git에 없으므로 자동 배포로 바뀌지 않는다. 키를 바꾸면 VM에서 직접 고치고 `docker compose -f docker-compose.prod.yml up -d --force-recreate backend`를 실행한다.
- 방화벽 22번 포트가 인터넷에 열려 있으니 비밀번호 로그인은 쓰지 않는다(GCP 기본은 키 로그인만).
- 유동 IP를 쓰므로 `DEPLOY_HOST`에 IP를 넣었다면 VM을 멈출 때마다 값이 어긋난다. 자동 배포가 `Connection timed out`으로 실패하면 VM의 지금 IP와 시크릿 값을 먼저 비교한다.

## 5. DB 백업·복원

백업(날짜별 파일):

```bash
docker compose -f docker-compose.prod.yml exec -T db \
  pg_dump -U kotonoha_machi kotonoha_machi | gzip > backup-$(date +%F).sql.gz
```

복원(빈 DB에):

```bash
gunzip -c backup-YYYY-MM-DD.sql.gz | docker compose -f docker-compose.prod.yml exec -T db \
  psql -U kotonoha_machi -d kotonoha_machi
```

백업 파일은 VM 밖(내 PC, 구글 드라이브 등)에도 복사해 둔다. `docker compose ... down -v`는 볼륨(DB)을 지우므로 쓰지 않는다(`down`만).

## 6. 배포 후 체크리스트

`https://내도메인`에서 확인한다. (마이크는 HTTPS에서만 동작한다.)

- [ ] HTTP로 접속하면 HTTPS로 넘어가고 인증서 경고가 없다
- [ ] 소셜 로그인 → 새로고침해도 로그인 유지(쿠키 `Secure`)
- [ ] 마을 3D 화면, 건물 입장
- [ ] 오늘의 학습: 지문·문제 표시, 완료 처리
- [ ] 학습을 끝낸 뒤 주민과 대화(Gemini 응답, 한국어 번역)
- [ ] 대화 중 일본어 드래그 → 단어장 저장
- [ ] TTS 음성 재생(키가 없으면 브라우저 음성)
- [ ] 마이크 입력 허용 팝업이 뜨고 음성 인식이 된다
- [ ] 소셜 로그인(설정한 경우)
- [ ] 외부에서 `http://VM_IP:8080`, `VM_IP:5432`가 열리지 않는다
- [ ] `free -h`에 스왑 2GB가 잡혀 있고, `docker compose ps`에서 재시작을 반복하는 컨테이너가 없다

## 문제 해결

- 인증서가 안 나온다: DNS A 레코드가 VM IP인지(`dig +short 내도메인`), 80·443 방화벽이 열렸는지, `logs web` 확인. 유동 IP 구성이면 1-1절 타이머가 `OK`를 찍었는지도 본다.
- 백엔드가 계속 재시작한다: `logs backend` 확인(DB 비밀번호 불일치는 `DB_PASSWORD`를 바꾼 경우다. 기존 볼륨은 처음 만든 비밀번호를 유지한다).
- 빌드·기동 중 프로세스가 `Killed`로 죽는다: RAM 1GB라 OOM이다. `free -h`·`swapon --show`로 2GB 스왑이 잡혀 있는지 확인하고, 없으면 2절 (a)를 실행한다.
- 도메인이 옛 IP를 가리킨다: 유동 IP라 VM 재시작 때 바뀐다. `systemctl list-timers duckdns.timer`가 돌고 있는지, `sudo journalctl -u duckdns.service -n 20`에 `OK`가 있는지 확인한다.
- 배포 직후 옛 탭에서 흰 화면이 난다(콘솔에 "Failed to load module script ... MIME type of text/html"): 강력 새로고침(Cmd/Ctrl+Shift+R). 옛 `index.html`을 캐시한 탭이 배포로 사라진 옛 해시 JS를 요청해서 생긴다. `frontend/Caddyfile`이 이를 막는다: `index.html`·SPA 경로는 `Cache-Control: no-cache`(매번 최신 확인), `/assets/*`는 있으면 `immutable` 1년 캐시(파일명에 내용 해시가 있다), 없으면 index.html 대신 404(HTML이 200으로 오지 않게).
