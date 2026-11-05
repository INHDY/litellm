# litellm

LiteLLM Proxy ที่รันด้วย Docker Compose เป็น gateway กลางที่รับ request แบบ OpenAI-compatible แล้วส่งต่อไปยัง provider (OpenAI, Anthropic, Gemini ฯลฯ) พร้อมระบบ virtual key, จำกัดงบ/อัตรา และ Admin UI repo นี้ไม่มีโค้ดของตัวเอง มีแค่ config สำหรับ deploy image ทางการของ LiteLLM

## Tech Stack

| ส่วน | เทคโนโลยี |
|------|-----------|
| Proxy | LiteLLM `ghcr.io/berriai/litellm:v1.83.14-stable.patch.3` ([docker-compose.yml](docker-compose.yml)) |
| Database | PostgreSQL (ภายนอก ไม่อยู่ใน compose นี้) database `litellm` |
| Reverse proxy / TLS | Traefik (ภายนอก) อ่าน Docker labels, certresolver `inhdy-public` |
| Infrastructure | Docker Compose, network ภายนอก `pgnet` และ `public` |

## Overview

สิ่งที่ต้องมีก่อน (compose นี้ประกาศ network ทั้งสองเป็น `external: true` จึงไม่สร้างให้):

- **Docker network `pgnet`** ที่มี PostgreSQL เข้าถึงได้ที่ host `postgres` port `5432`
- **Docker network `public`** ที่มี Traefik ซึ่งมี entrypoint `websecure` และ certresolver `inhdy-public`
- **DNS** ของ `litellm.app.steamkid.ai` ชี้มาที่เครื่องที่รัน Traefik

สร้าง role และ database ให้ LiteLLM บน PostgreSQL (ทำครั้งเดียว ใช้ user ที่มีสิทธิ์สร้าง role):

```sql
CREATE USER litellm PASSWORD '<รหัสผ่าน>';
CREATE DATABASE litellm OWNER litellm;
```

จากนั้นตั้งค่าและเปิด LiteLLM:

```bash
cp .env.example .env
chmod 600 .env
# แก้ .env: DATABASE_URL, LITELLM_MASTER_KEY, LITELLM_SALT_KEY, UI_USERNAME, UI_PASSWORD
docker compose up -d
docker compose ps          # รอจน STATUS เป็น (healthy) ใช้เวลาได้ถึง ~1 นาที (start_period 60s)
```

ไม่ต้องสร้างตารางเอง LiteLLM รัน Prisma migration ลง database `litellm` ทุกครั้งที่เริ่ม container

| Service | ที่อยู่ |
|---------|-----|
| API (OpenAI-compatible) | `https://litellm.app.steamkid.ai` |
| Admin UI | `https://litellm.app.steamkid.ai/ui/` (login ด้วย `UI_USERNAME` / `UI_PASSWORD`) |
| จากเครื่องที่รัน | `http://127.0.0.1:4000` (bind localhost เท่านั้น) |
| Health | `/health/liveliness`, `/health/readiness` |

ตรวจหลัง deploy:

```bash
curl -s https://litellm.app.steamkid.ai/health/liveliness     # ต้องได้ 200
```

## การทำงาน

```mermaid
sequenceDiagram
    participant C as Client
    participant T as Traefik (network public)
    participant L as litellm :4000
    participant D as PostgreSQL (network pgnet)
    participant P as Provider API
    C->>T: https://litellm.app.steamkid.ai<br/>Authorization: Bearer <key>
    T->>L: ส่งต่อไปพอร์ต 4000
    L->>D: ตรวจ key / งบ / model ที่เก็บใน DB
    L->>P: เรียก provider ด้วย provider key
    P-->>L: response
    L->>D: บันทึกการใช้งาน (spend log)
    L-->>C: response รูปแบบ OpenAI
```

- **Routing:** Traefik route ตาม ``Host(`litellm.app.steamkid.ai`)`` ผ่าน entrypoint `websecure` ใช้ใบรับรองจาก `inhdy-public` (labels ใน [docker-compose.yml](docker-compose.yml)) ชื่อ router/service คือ `litellm` ห้ามซ้ำกับแอปอื่นบน Traefik ตัวเดียวกัน
- **Database:** ต่อที่ host `postgres:5432` ผ่าน network `pgnet` ค่าอยู่ใน `DATABASE_URL`
- **Model เก็บใน DB:** ตั้ง `STORE_MODEL_IN_DB=True` ใน compose จึงเพิ่มหรือแก้ model จาก Admin UI ได้โดยไม่ต้อง restart ตอนนี้ `model_list` ใน [config.yaml](config.yaml) ว่าง model ทั้งหมดจึงมาจาก DB
- **`drop_params: true`:** ถ้า client ส่ง parameter ที่ provider ไม่รองรับ LiteLLM จะตัดทิ้งเองแทนการตอบ error
- **ไฟล์ config:** mount [config.yaml](config.yaml) แบบ read-only เข้าไปที่ `/app/config.yaml`
- **เวลา:** `TZ=Asia/Bangkok`, `restart: unless-stopped`

### ตัวแปรใน `.env`

แม่แบบอยู่ใน [.env.example](.env.example) และ `.env` จริงถูก ignore ใน [.gitignore](.gitignore)

| ตัวแปร | ใช้ทำอะไร |
|---|---|
| `DATABASE_URL` | `postgresql://litellm:<รหัสผ่าน>@postgres:5432/litellm` |
| `LITELLM_MASTER_KEY` | admin key ใช้เป็น Bearer token เรียก API จัดการ เช่น `/key/generate` ควรขึ้นต้นด้วย `sk-` |
| `LITELLM_SALT_KEY` | ใช้เข้ารหัส provider key ที่เก็บใน DB **ห้ามเปลี่ยนหลังเริ่มใช้งาน** ถ้าเปลี่ยน key ที่เก็บไว้แล้วจะถอดรหัสไม่ได้ และต้องใส่ใหม่ทั้งหมด |
| `UI_USERNAME`, `UI_PASSWORD` | ใช้ login เข้า Admin UI |
| `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY` | provider key สำหรับ model ที่ประกาศใน `config.yaml` ด้วย `os.environ/...` ถ้าเพิ่ม model ผ่าน UI แล้วใส่ key ใน UI ตรงนั้น ก็ไม่ต้องตั้งค่าเหล่านี้ |

แก้ `.env` แล้วต้องใช้ `docker compose up -d` เพื่อสร้าง container ใหม่ เพราะ `restart` ไม่อ่าน env ใหม่

## งานที่ทำบ่อย

### เพิ่ม model

- **ผ่าน Admin UI (แนะนำ):** เข้า `/ui/` แล้วไปที่เมนู Models เลือก provider ใส่ชื่อ model และ API key จากนั้นบันทึก model จะถูกเก็บใน DB (provider key ถูกเข้ารหัสด้วย `LITELLM_SALT_KEY`)
- **ผ่าน `config.yaml`:** เพิ่มรายการใน `model_list` (มีตัวอย่างที่ comment ไว้ในไฟล์) ใส่ key ใน `.env` แล้วรัน `docker compose up -d` หรือ `docker compose restart litellm` ถ้าไม่ได้แก้ `.env`

### ออก virtual key ให้แอป

```bash
curl -s https://litellm.app.steamkid.ai/key/generate \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{"key_alias": "my-app", "models": ["gpt-4o"]}'
```

ถ้าไม่ส่ง master key จะได้ 401 แอปเอา key ที่ได้ไปใช้กับ OpenAI SDK ได้เลย โดยตั้ง `base_url` เป็น `https://litellm.app.steamkid.ai`

```bash
curl -s https://litellm.app.steamkid.ai/v1/chat/completions \
  -H "Authorization: Bearer <virtual key>" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-4o", "messages": [{"role": "user", "content": "hello"}]}'
```

### คำสั่งที่ใช้บ่อย

```bash
docker compose ps                    # ดูสถานะและ health
docker compose logs -f litellm       # ดู log
docker compose restart litellm       # รีสตาร์ต (โหลด config.yaml ใหม่)
docker compose up -d                 # สร้าง container ใหม่หลังแก้ .env หรือ docker-compose.yml
docker compose down                  # หยุดและลบ container (ข้อมูลอยู่ใน DB ไม่หาย)
```

### อัปเกรด LiteLLM

แก้ tag ของ `image` ใน [docker-compose.yml](docker-compose.yml) แล้วรันคำสั่งด้านล่าง ควรเลือก tag ที่มีคำว่า `-stable` และ backup DB ก่อนทุกครั้ง เพราะเวอร์ชันใหม่จะ migrate schema เองตอนเริ่ม

```bash
docker compose pull && docker compose up -d
docker compose logs -f litellm       # ดูว่า migration ผ่านและ health ขึ้น
docker image prune                   # ลบ image เวอร์ชันเก่า
```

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
├── docker-compose.yml   # service litellm: image, พอร์ต, network pgnet/public, Traefik labels, healthcheck
├── config.yaml          # model_list, litellm_settings, general_settings (master key, DB)
├── .env.example         # แม่แบบ config สำหรับ copy เป็น .env
├── .env                 # 🔒 config จริง มี key และรหัสผ่าน (ไม่เข้า git)
└── .gitignore           # ignore .env
```

ไฟล์ที่มี 🔒 เป็นความลับ ห้ามแชร์ ห้าม commit และห้ามแนบในเอกสาร

Repo: https://git.rmutsv.app/inhdy/litellm.git
