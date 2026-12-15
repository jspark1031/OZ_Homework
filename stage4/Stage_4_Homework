# Docker 정리: 모델 서빙 동시성 문제 해결

> 수업 내용: `.dockerignore` → Worker 컨테이너 추가 → api 코드 분리 → Redis 컨테이너 추가 → Worker 컨테이너 수정

---

## 0. 큰 그림: 왜 이렇게 나누는가?

모델 추론은 **느리고 무거운 작업**입니다. API 서버가 요청을 받자마자 직접 추론을 하면:

- 추론하는 동안 다른 요청이 줄을 서서 기다리거나 타임아웃이 남
- 요청이 몰리면 메모리(모델 여러 번 로드) / CPU·GPU가 터짐
- API 서버를 늘리면 모델도 같이 복제되어 자원 낭비

그래서 역할을 나눕니다.

```
[Client] ──요청──▶ [api] ──작업 넣기──▶ [Redis (큐)] ──작업 꺼내기──▶ [worker] ──추론──▶ 결과 저장
                     ▲                                                        │
                     └──────────────── 결과 조회 (Redis / DB) ◀───────────────┘
```

| 구성 요소 | 역할 |
|---|---|
| **api** | 요청을 빠르게 받고, 작업을 큐에 넣고, 작업 ID를 바로 돌려줌 |
| **Redis** | api와 worker 사이의 **메시지 큐(작업 대기열)** + 결과 임시 저장소 |
| **worker** | 큐에서 작업을 하나씩 꺼내 모델 추론을 수행 |
| **db** | 영구 저장이 필요한 데이터(요청 기록, 결과 등) |

핵심 아이디어: **"받는 일"과 "처리하는 일"을 분리**하면, 각각 독립적으로 늘리거나(scale) 고칠 수 있습니다.

---

## 1. `.dockerignore`

### 기본 개념
이미지를 빌드할 때 **빌드 컨텍스트(build context)** 에서 제외할 파일/폴더를 지정하는 파일입니다. `.gitignore`와 문법이 거의 같습니다.

```bash
echo "models/" >> .dockerignore
```

모델 파일은 수백 MB~수 GB라서 이미지에 넣으면:
- 빌드가 느려지고 (컨텍스트 전송 자체가 오래 걸림)
- 이미지가 거대해지고
- 모델만 바꿔도 이미지를 다시 빌드해야 함

→ 그래서 **이미지에는 넣지 않고 볼륨으로 연결**합니다.

### 더 알면 좋은 것

**① `.dockerignore`는 "빌드 컨텍스트의 루트"에 있어야 적용됩니다** ⚠️

```yaml
api:
  build: ./api      # ← 빌드 컨텍스트 = ./api 폴더
```

이 경우 Docker가 읽는 건 `./api/.dockerignore` 입니다. 프로젝트 루트의 `.dockerignore`는 **무시**됩니다. api, worker를 분리했다면 각 폴더에 따로 만들어야 합니다.

```
project/
├── docker-compose.yml
├── models/              ← 볼륨으로 연결할 모델
├── api/
│   ├── .dockerignore    ← api 빌드용
│   └── Dockerfile
└── worker/
    ├── .dockerignore    ← worker 빌드용
    └── Dockerfile
```

**② 자주 넣는 항목**

```gitignore
models/
*.pt
*.pth
*.onnx
*.safetensors
__pycache__/
*.pyc
.venv/
venv/
.git/
.env
*.log
.DS_Store
```

> `.env`를 제외하는 건 보안상 중요합니다. 비밀번호/API 키가 이미지에 박혀서 유출될 수 있어요.

**③ 모델은 볼륨으로 worker에 연결**

추론은 worker가 하니까, 모델 폴더는 worker에 마운트해야 합니다.

```yaml
worker:
  volumes:
    - ./worker:/app
    - ./models:/models:ro   # :ro = 읽기 전용 (모델을 실수로 덮어쓰지 않게)
```

---

## 2. Worker 컨테이너 추가

### 기본 개념

```yaml
worker:
  build: ./worker
  volumes:
    - ./worker:/app
```

| 키 | 의미 |
|---|---|
| `build: ./worker` | `./worker/Dockerfile`로 이미지를 빌드 |
| `volumes: - ./worker:/app` | 내 컴퓨터의 `./worker` 폴더를 컨테이너의 `/app`에 연결 (**바인드 마운트**) |

### 더 알면 좋은 것

**① 바인드 마운트는 "개발용"입니다**
- 장점: 코드를 고치면 재빌드 없이 컨테이너에 바로 반영
- 주의: 이미지 안에 `COPY`해 둔 `/app` 내용을 **덮어씁니다**. 배포(운영) 환경에서는 보통 마운트 없이 이미지에 들어간 코드를 그대로 씁니다.
- 코드가 반영되더라도 **이미 실행 중인 파이썬 프로세스는 재시작해야** 바뀐 코드가 적용됩니다 → `docker compose restart worker`

**② worker에는 `ports`가 없어도 됩니다**
worker는 외부 요청을 받지 않고, Redis에서 작업을 **꺼내 가는(pull)** 쪽이라 포트를 열 필요가 없습니다.

**③ 모델은 worker 시작 시 한 번만 로드**
작업마다 모델을 로드하면 매우 느립니다. 프로세스 시작 시 전역으로 한 번 로드하세요.

---

## 3. api 코드 분리

### 기본 개념
기존 코드를 `/api` 폴더로 옮기고, compose에서 서비스별로 빌드 경로를 나눕니다.

```yaml
services:
  api:
    build: ./api
    ...
    volumes:
      - ./api:/app
```

### 더 알면 좋은 것

**① 서비스마다 Dockerfile과 requirements를 따로**
- api: `fastapi`, `uvicorn`, `redis` 정도 → 가볍게
- worker: `torch`, `transformers` 등 무거운 추론 라이브러리
- 분리해 두면 api 이미지가 작고 빌드가 빨라집니다.

**② 공통 코드가 생기면?**
api와 worker가 같이 쓰는 코드(작업 스키마, 설정 등)가 생기면 `common/` 폴더를 만들고, 빌드 컨텍스트를 루트로 잡는 방법이 있습니다.

```yaml
api:
  build:
    context: .               # 컨텍스트는 루트
    dockerfile: api/Dockerfile
```
이때 `.dockerignore`는 **루트**에 있는 게 적용된다는 점 기억하세요 (1번 참고).

**③ requirements를 바꿨다면 재빌드 필수**
바인드 마운트는 코드만 반영해 줄 뿐, 패키지 설치는 이미지 빌드 단계에서 일어납니다.
```bash
docker compose up -d --build api
```

---

## 4. Redis 컨테이너 추가

### 기본 개념

```yaml
api:
  ...
  depends_on:
    - db
    - redis

redis:
  image: redis:8
  ports:
    - "6379:6379"
```

| 키 | 의미 |
|---|---|
| `image: redis:8` | 직접 빌드하지 않고 Docker Hub의 공식 Redis 8 이미지를 사용 |
| `ports: "6379:6379"` | `호스트포트:컨테이너포트` — 내 컴퓨터의 6379로 Redis에 접속 가능 |
| `depends_on` | api보다 db, redis를 **먼저 시작**시킴 |

### 더 알면 좋은 것

**① 컨테이너끼리는 서비스 이름으로 통신합니다** ⭐
Compose는 같은 네트워크 안에서 **서비스 이름을 호스트명(DNS)** 으로 쓸 수 있게 해 줍니다.

```python
# ❌ 컨테이너 안에서 localhost는 "자기 자신"
redis.Redis(host="localhost", port=6379)

# ✅ 서비스 이름 사용
redis.Redis(host="redis", port=6379)
```

이건 초보자가 가장 많이 막히는 부분이에요. `localhost`는 내 컴퓨터에서 접속할 때만 씁니다.

**② `ports`는 "내 컴퓨터 → 컨테이너" 접속용**
컨테이너끼리 통신할 때는 `ports`가 필요 없습니다. `6379:6379`는 로컬에서 `redis-cli`로 들여다보는 등 디버깅용입니다. 운영 환경에서는 Redis 포트를 외부에 열지 않는 게 안전합니다 (인증 없는 Redis가 인터넷에 노출되면 공격 대상이 됩니다).

**③ `depends_on`은 "준비 완료"까지 기다려 주지 않습니다** ⚠️
`depends_on`은 **시작 순서**만 보장합니다. Redis 프로세스가 아직 접속을 받을 준비가 안 됐는데 api가 먼저 연결을 시도하면 에러가 날 수 있어요. 해결법은 `healthcheck` + `condition`:

```yaml
redis:
  image: redis:8
  healthcheck:
    test: ["CMD", "redis-cli", "ping"]
    interval: 5s
    timeout: 3s
    retries: 5

api:
  depends_on:
    redis:
      condition: service_healthy
```

**④ Redis 데이터는 기본적으로 컨테이너와 함께 사라질 수 있음**
큐에 쌓인 작업이나 결과를 보존하려면 볼륨 + 영속화 옵션을 줍니다.

```yaml
redis:
  image: redis:8
  command: ["redis-server", "--appendonly", "yes"]
  volumes:
    - redis-data:/data

volumes:
  redis-data:
```

**⑤ 왜 하필 Redis?**
- 메모리 기반이라 매우 빠름
- `LPUSH` / `BRPOP` 같은 리스트 명령으로 간단한 큐를 바로 만들 수 있음
- Celery, RQ 같은 작업 큐 라이브러리의 브로커로 널리 쓰임

---

## 5. Worker 컨테이너 수정

### 기본 개념

```yaml
worker:
  build: ./worker
  depends_on:
    - redis
  volumes:
    - ./worker:/app
```

worker는 Redis에서 작업을 꺼내야 하므로 **Redis가 먼저 떠 있어야** 합니다 → `depends_on: redis` 추가.

### 더 알면 좋은 것

**① worker 기본 구조 (Redis 리스트를 큐로 사용하는 예)**

```python
# worker/main.py
import json, redis

r = redis.Redis(host="redis", port=6379, decode_responses=True)
model = load_model("/models/my_model")   # 시작할 때 한 번만 로드

while True:
    _, raw = r.brpop("jobs")             # 작업이 올 때까지 블로킹 대기
    job = json.loads(raw)
    result = model.predict(job["input"])
    r.set(f"result:{job['id']}", json.dumps(result), ex=3600)  # 1시간 후 만료
```

api 쪽은 이렇게 작업을 넣고 ID를 돌려줍니다.

```python
# api/main.py (FastAPI 예)
import json, uuid, redis
from fastapi import FastAPI

app = FastAPI()
r = redis.Redis(host="redis", port=6379, decode_responses=True)

@app.post("/predict")
def predict(payload: dict):
    job_id = str(uuid.uuid4())
    r.lpush("jobs", json.dumps({"id": job_id, "input": payload}))
    return {"job_id": job_id}

@app.get("/result/{job_id}")
def result(job_id: str):
    data = r.get(f"result:{job_id}")
    return {"status": "done", "result": json.loads(data)} if data else {"status": "pending"}
```

**② worker 늘리기 (scale) — 이 구조의 핵심 장점** ⭐

```bash
docker compose up -d --scale worker=3
```

worker 3개가 같은 큐에서 작업을 나눠 가져가서 처리량이 늘어납니다. 단, **worker에 `container_name`이나 `ports`를 고정**하면 이름/포트가 충돌해서 scale이 안 됩니다.

**③ 환경 변수로 설정 분리**
호스트명을 코드에 박지 말고 환경 변수로 넘기면 환경(로컬/운영)이 바뀌어도 코드를 안 고쳐도 됩니다.

```yaml
worker:
  environment:
    - REDIS_HOST=redis
    - MODEL_PATH=/models/my_model
```
```python
import os
r = redis.Redis(host=os.getenv("REDIS_HOST", "localhost"))
```

**④ 죽으면 다시 살리기**
```yaml
worker:
  restart: unless-stopped
```

**⑤ 실무에서는 작업 큐 라이브러리도 고려**
직접 `BRPOP` 루프를 짜면 재시도, 실패 처리, 작업 유실 방지 등을 전부 직접 구현해야 합니다. 다음 단계로 이런 라이브러리를 알아 두면 좋아요.

| 라이브러리 | 특징 |
|---|---|
| **Celery** | 가장 유명, 기능 많음 (재시도, 스케줄링, 모니터링 Flower) |
| **RQ (Redis Queue)** | 단순하고 배우기 쉬움 |
| **arq** | asyncio 기반, FastAPI와 궁합 좋음 |

**⑥ GPU를 쓴다면**
```yaml
worker:
  deploy:
    resources:
      reservations:
        devices:
          - driver: nvidia
            count: 1
            capabilities: [gpu]
```
(호스트에 NVIDIA Container Toolkit 설치 필요)

---

## 6. 전체 `docker-compose.yml` 예시

수업 내용 + 위 팁들을 합친 버전입니다.

```yaml
services:
  api:
    build: ./api
    ports:
      - "8000:8000"
    environment:
      - REDIS_HOST=redis
    depends_on:
      db:
        condition: service_started
      redis:
        condition: service_healthy
    volumes:
      - ./api:/app

  worker:
    build: ./worker
    environment:
      - REDIS_HOST=redis
      - MODEL_PATH=/models/my_model
    depends_on:
      redis:
        condition: service_healthy
    volumes:
      - ./worker:/app
      - ./models:/models:ro
    restart: unless-stopped

  redis:
    image: redis:8
    command: ["redis-server", "--appendonly", "yes"]
    ports:
      - "6379:6379"        # 개발 중 디버깅용, 운영에선 제거 권장
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

  db:
    image: postgres:16
    # ... (수업에서 쓰던 설정 그대로)

volumes:
  redis-data:
```

---

## 7. 자주 쓰는 명령어

```bash
docker compose up -d --build          # 빌드 후 백그라운드 실행
docker compose up -d --build worker   # worker만 다시 빌드/실행
docker compose ps                     # 실행 중인 서비스 확인
docker compose logs -f worker         # worker 로그 실시간 보기
docker compose restart worker         # 코드 수정 후 worker 재시작
docker compose up -d --scale worker=3 # worker 3개로 늘리기
docker compose exec redis redis-cli   # Redis 안으로 접속
docker compose down                   # 전체 종료 (볼륨은 유지)
docker compose down -v                # 볼륨까지 삭제 (데이터 날아감 주의!)
```

Redis 큐 상태 확인 (`redis-cli` 안에서):
```
LLEN jobs          # 대기 중인 작업 수
KEYS result:*      # 저장된 결과 목록 (운영에선 SCAN 사용)
```

---

## 8. 핵심 요약 체크리스트

- [ ] 모델 파일은 이미지에 넣지 말고 **`.dockerignore` + 볼륨**으로
- [ ] `.dockerignore`는 **각 빌드 컨텍스트 폴더**(`./api`, `./worker`)에 위치
- [ ] api = 받기, Redis = 줄 세우기, worker = 처리하기
- [ ] 컨테이너 간 통신은 `localhost`가 아니라 **서비스 이름**(`redis`)
- [ ] `depends_on`은 시작 순서만 보장 → 준비 상태는 **healthcheck**
- [ ] 바인드 마운트(`./worker:/app`)는 개발용, 코드 수정 후 **restart**
- [ ] 패키지 변경 시 **`--build`** 로 재빌드
- [ ] 처리량이 부족하면 **`--scale worker=N`**
