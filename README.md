# litellm

LiteLLM Proxy ที่รันด้วย Docker Compose เป็น gateway กลางที่รับ request แบบ OpenAI-compatible แล้วส่งต่อไปยัง provider (OpenAI, Anthropic, Gemini ฯลฯ) พร้อมระบบ virtual key, จำกัดงบ/อัตรา และ Admin UI repo นี้ไม่มีโค้ดของตัวเอง มีแค่ config สำหรับ deploy image ทางการของ LiteLLM

## Tech Stack

| ส่วน | เทคโนโลยี |
|------|-----------|
| Proxy | LiteLLM `ghcr.io/berriai/litellm:v1.83.14-stable.patch.3` ([docker-compose.yml](docker-compose.yml)) |
| Database | PostgreSQL (ภายนอก ไม่อยู่ใน compose นี้) database `litellm` |
| Reverse proxy / TLS | Traefik (ภายนอก) อ่าน Docker labels, certresolver `inhdy-public` |
| Infrastructure | Docker Compose, network ภายนอก `pgnet` และ `public` |
| CI/CD | GitHub Actions ([deploy.yml](.github/workflows/deploy.yml)) deploy ไป server Ubuntu ผ่าน SSH |

## Overview

สิ่งที่ต้องมีก่อน (compose นี้ประกาศ network ทั้งสองเป็น `external: true` จึงไม่สร้างให้):

- **Docker network `pgnet`** ที่มี PostgreSQL เข้าถึงได้ที่ host `postgres` port `5432`
- **Docker network `public`** ที่มี Traefik ซึ่งมี entrypoint `websecure` และ certresolver `inhdy-public`
- **DNS** ของ `litellm.app.inhdy.com` ชี้มาที่เครื่องที่รัน Traefik

สร้าง role และ database ให้ LiteLLM บน PostgreSQL (ทำครั้งเดียว ใช้ user ที่มีสิทธิ์สร้าง role):

```sql
CREATE USER litellm PASSWORD '<รหัสผ่าน>';
CREATE DATABASE litellm OWNER litellm;
```

ปกติ deploy ด้วย GitHub Actions: push ขึ้น `main` ที่แก้ `docker-compose.yml` หรือ `config.yaml` แล้ว job `deploy` จะ SSH ไปสั่ง compose บน server ให้เอง ค่าลับเก็บใน GitHub Secrets การตั้งค่าและการเตรียมเครื่องอยู่ใน [docs/ci-cd.md](docs/ci-cd.md)

ถ้าจะรันเองบน server (ทดสอบ หรือแก้ด่วน) ให้ใช้ `.env` เป็นแหล่งค่าลับ compose จะอ่าน `.env` มาแทนค่า `${VAR}` เอง และต้อง export เนื้อหาของ `config.yaml` กับ hash ของมันด้วย เพราะ config ถูก copy เข้า container ไม่ได้ mount:

```bash
cp .env.example .env
chmod 600 .env
# แก้ .env: DATABASE_URL, LITELLM_MASTER_KEY, LITELLM_SALT_KEY, UI_USERNAME, UI_PASSWORD
export LITELLM_CONFIG="$(cat config.yaml)"
export LITELLM_CONFIG_SHA="$(sha256sum config.yaml | cut -c1-12)"
docker compose up -d
docker compose ps          # รอจน STATUS เป็น (healthy) ใช้เวลาได้ถึง ~1 นาที (start_period 60s)
```

คำสั่ง `docker compose` ที่ต้องอ่านไฟล์ compose ทั้งหมด (`up`, `pull`, `restart`, `ps`, `logs`) ต้อง export สองค่านี้ใน shell นั้นก่อน ไม่งั้นจะ error ว่า `LITELLM_CONFIG ... is not set` หรือ `LITELLM_CONFIG_SHA is required`

ไม่ต้องสร้างตารางเอง LiteLLM รัน Prisma migration ลง database `litellm` ทุกครั้งที่เริ่ม container

| Service | ที่อยู่ |
|---------|-----|
| API (OpenAI-compatible) | `https://litellm.app.inhdy.com` |
| Admin UI | `https://litellm.app.inhdy.com/ui/` (login ด้วย `UI_USERNAME` / `UI_PASSWORD`) |
| จากเครื่องที่รัน | `http://127.0.0.1:4000` (bind localhost เท่านั้น) |
| Health | `/health/liveliness`, `/health/readiness` |

ตรวจหลัง deploy:

```bash
curl -s https://litellm.app.inhdy.com/health/liveliness     # ต้องได้ 200
```

## การทำงาน

```mermaid
sequenceDiagram
    participant C as Client
    participant T as Traefik (network public)
    participant L as litellm :4000
    participant D as PostgreSQL (network pgnet)
    participant P as Provider API
    C->>T: https://litellm.app.inhdy.com<br/>Authorization: Bearer <key>
    T->>L: ส่งต่อไปพอร์ต 4000
    L->>D: ตรวจ key / งบ / model ที่เก็บใน DB
    L->>P: เรียก provider ด้วย provider key
    P-->>L: response
    L->>D: บันทึกการใช้งาน (spend log)
    L-->>C: response รูปแบบ OpenAI
```

- **Routing:** Traefik route ตาม ``Host(`litellm.app.inhdy.com`)`` ผ่าน entrypoint `websecure` ใช้ใบรับรองจาก `inhdy-public` (labels ใน [docker-compose.yml](docker-compose.yml)) ชื่อ router/service คือ `litellm` ห้ามซ้ำกับแอปอื่นบน Traefik ตัวเดียวกัน
- **Database:** ต่อที่ host `postgres:5432` ผ่าน network `pgnet` ค่าอยู่ใน `DATABASE_URL`
- **Model เก็บใน DB:** ตั้ง `STORE_MODEL_IN_DB=True` ใน compose จึงเพิ่มหรือแก้ model จาก Admin UI ได้โดยไม่ต้อง restart ตอนนี้ `model_list` ใน [config.yaml](config.yaml) ว่าง model ทั้งหมดจึงมาจาก DB
- **`drop_params: true`:** ถ้า client ส่ง parameter ที่ provider ไม่รองรับ LiteLLM จะตัดทิ้งเองแทนการตอบ error
- **ไฟล์ config:** [config.yaml](config.yaml) ถูก copy เข้า `/app/config.yaml` ตอนสร้าง container (compose `configs:` อ่านจากตัวแปร `LITELLM_CONFIG`) ไม่ได้ bind mount เพื่อให้ deploy ผ่าน SSH ได้ แก้ไฟล์บน server แล้ว `restart` จะไม่เห็นค่าใหม่ ต้อง `up -d` ใหม่พร้อม export ค่าใหม่ เหตุผลอยู่ใน [docs/ci-cd.md](docs/ci-cd.md#ขั้นตอน-deploy)
- **เวลา:** `TZ=Asia/Bangkok`, `restart: unless-stopped`

### ตัวแปรลับ

ตอน deploy ด้วย GitHub Actions ค่าเหล่านี้มาจาก GitHub Secrets/Variables (ตารางชนิดอยู่ใน [docs/ci-cd.md](docs/ci-cd.md#ตัวแปรใน-github)) ตอนรันเองบน server มาจาก `.env` ซึ่งแม่แบบอยู่ใน [.env.example](.env.example) และ `.env` จริงถูก ignore ใน [.gitignore](.gitignore)

| ตัวแปร | ใช้ทำอะไร |
|---|---|
| `DATABASE_URL` | `postgresql://litellm:<รหัสผ่าน>@postgres:5432/litellm` |
| `LITELLM_MASTER_KEY` | admin key ใช้เป็น Bearer token เรียก API จัดการ เช่น `/key/generate` ควรขึ้นต้นด้วย `sk-` |
| `LITELLM_SALT_KEY` | ใช้เข้ารหัส provider key ที่เก็บใน DB **ห้ามเปลี่ยนหลังเริ่มใช้งาน** ถ้าเปลี่ยน key ที่เก็บไว้แล้วจะถอดรหัสไม่ได้ และต้องใส่ใหม่ทั้งหมด |
| `UI_USERNAME`, `UI_PASSWORD` | ใช้ login เข้า Admin UI |
| `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY` | provider key สำหรับ model ที่ประกาศใน `config.yaml` ด้วย `os.environ/...` ถ้าเพิ่ม model ผ่าน UI แล้วใส่ key ใน UI ตรงนั้น ก็ไม่ต้องตั้งค่าเหล่านี้ |

แก้ secret ใน GitHub แล้วต้องกด Run workflow ที่แท็บ Actions เอง ถ้าแก้ `.env` บน server ต้องใช้ `docker compose up -d` เพราะ `restart` ไม่อ่าน env ใหม่

## งานที่ทำบ่อย

### เพิ่ม model

- **ผ่าน Admin UI (แนะนำ):** เข้า `/ui/` แล้วไปที่เมนู Models เลือก provider ใส่ชื่อ model และ API key จากนั้นบันทึก model จะถูกเก็บใน DB (provider key ถูกเข้ารหัสด้วย `LITELLM_SALT_KEY`)
- **ผ่าน `config.yaml`:** เพิ่มรายการใน `model_list` (มีตัวอย่างที่ comment ไว้ในไฟล์) ถ้าต้องใช้ provider key ให้ตั้ง secret ใน GitHub ก่อน แล้ว push ขึ้น `main` job `deploy` จะสร้าง container ใหม่ให้เพราะ hash ของ config เปลี่ยน

### ออก virtual key ให้แอป

```bash
curl -s https://litellm.app.inhdy.com/key/generate \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{"key_alias": "my-app", "models": ["gpt-4o"]}'
```

ถ้าไม่ส่ง master key จะได้ 401 แอปเอา key ที่ได้ไปใช้กับ OpenAI SDK ได้เลย โดยตั้ง `base_url` เป็น `https://litellm.app.inhdy.com`

```bash
curl -s https://litellm.app.inhdy.com/v1/chat/completions \
  -H "Authorization: Bearer <virtual key>" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-4o", "messages": [{"role": "user", "content": "hello"}]}'
```

### คำสั่งที่ใช้บ่อย

รันบน server ในโฟลเดอร์ของ repo หลัง export `LITELLM_CONFIG` และ `LITELLM_CONFIG_SHA` ตามหัวข้อ Overview

```bash
docker compose ps                    # ดูสถานะและ health
docker compose logs -f litellm       # ดู log
docker compose restart litellm       # รีสตาร์ต (ไม่โหลด config.yaml หรือ env ใหม่)
docker compose up -d                 # สร้าง container ใหม่หลังแก้ .env, config.yaml หรือ docker-compose.yml
docker compose down                  # หยุดและลบ container (ข้อมูลอยู่ใน DB ไม่หาย)
```

### อัปเกรด LiteLLM

backup DB ก่อนทุกครั้ง (หัวข้อถัดไป) เพราะเวอร์ชันใหม่จะ migrate schema เองตอนเริ่ม แล้วแก้ tag ของ `image` ใน [docker-compose.yml](docker-compose.yml) เป็น tag ที่มีคำว่า `-stable` แล้ว push ขึ้น `main` job `deploy` จะ pull, สร้าง container ใหม่, รอ health และลบ image เก่าให้ ถ้า migration ไม่ผ่าน job จะล้มที่ขั้น `--wait` ดู log ด้วย `docker compose logs -f litellm` บน server

### Backup และ restore

ใช้ `pg_dump` กับ database ใน `DATABASE_URL` host `postgres` เข้าถึงได้เฉพาะใน network `pgnet` จึงรัน client ผ่าน container ที่ join network นั้น:

```bash
# backup
docker run --rm --network pgnet postgres:16 \
  pg_dump "postgresql://litellm:<รหัสผ่าน>@postgres:5432/litellm" > litellm-$(date +%F).sql

# restore ลง database ใหม่ที่ยังว่าง (สร้าง litellm_restore ด้วย OWNER litellm ก่อน)
docker run --rm -i --network pgnet postgres:16 \
  psql "postgresql://litellm:<รหัสผ่าน>@postgres:5432/litellm_restore" < litellm-YYYY-MM-DD.sql
```

backup นี้มี provider key ที่เข้ารหัสไว้ ถ้าจะ restore ไปใช้ที่อื่นต้องใช้ `LITELLM_SALT_KEY` ตัวเดิม และต้องเก็บไฟล์ backup เป็นความลับ

## โครงสร้างโปรเจค

```
├── .github/workflows/
│   └── deploy.yml       # job deploy: SSH ไปสั่ง docker compose บน server
├── docs/
│   └── ci-cd.md         # pipeline, ตัวแปรใน GitHub, เตรียมเครื่อง, rollback
├── docker-compose.yml   # service litellm: image, พอร์ต, network pgnet/public, Traefik labels, healthcheck
├── config.yaml          # model_list, litellm_settings, general_settings (master key, DB)
├── .env.example         # แม่แบบ .env สำหรับรันเองบน server และรายชื่อ secret
├── .env                 # 🔒 ค่าลับจริงตอนรันเอง (ไม่เข้า git)
└── .gitignore           # ignore .env
```

ไฟล์ที่มี 🔒 เป็นความลับ ห้ามแชร์ ห้าม commit และห้ามแนบในเอกสาร

## เอกสารประกอบ

| เอกสาร | เนื้อหา |
|---|---|
| [docs/ci-cd.md](docs/ci-cd.md) | pipeline และการ deploy |

Repo: https://github.com/INHDY/litellm
