# CI/CD

[← README](../README.md)

หน้านี้อธิบายว่า LiteLLM ถูก deploy ขึ้น server ด้วย GitHub Actions อย่างไร ต้องตั้งค่าอะไร และจะ redeploy หรือ rollback อย่างไร

## สิ่งที่ deploy

| อะไร | deploy โดย | ต้องมีให้ก่อน |
|---|---|---|
| service `litellm` (image ทางการ `ghcr.io/berriai/litellm`) | job `deploy` ใน [deploy.yml](../.github/workflows/deploy.yml) สั่ง `docker compose` บน server ผ่าน SSH | Docker, network `pgnet` (มี PostgreSQL ที่ `postgres:5432`), network `public` (มี Traefik) |

- **ไม่มี job build:** repo นี้ไม่มีโค้ดของตัวเอง ใช้ image ทางการที่ล็อก tag ไว้ใน [docker-compose.yml](../docker-compose.yml) `[โค้ด]`
- **ชื่อ project:** compose ตั้ง `name: litellm` ไว้ จะสั่งจาก CI หรือจากบน server ก็ได้ container ชุดเดียวกัน `[โค้ด]`
- **domain:** `https://litellm.app.inhdy.com` route ด้วย Traefik ผ่าน entrypoint `websecure` และ certresolver `inhdy-public` (labels ใน compose) `[โค้ด]`

## Pipeline

```mermaid
flowchart LR
    P[push main] --> F{แก้ docker-compose.yml<br/>config.yaml หรือ deploy.yml?}
    F -- ใช่ --> D[job deploy]
    F -- ไม่ --> S[ไม่รัน]
    M[กด Run workflow<br/>ในแท็บ Actions] --> D
```

| job | รันเมื่อ | อัตโนมัติไหม |
|---|---|---|
| `deploy` | push ขึ้น `main` ที่แก้ `docker-compose.yml`, `config.yaml` หรือ `.github/workflows/deploy.yml` และกดรันเอง (`workflow_dispatch`) | อัตโนมัติ ไม่ต้องอนุมัติ |

- **กันรันซ้อน:** `concurrency: deploy` แบบไม่ยกเลิกตัวที่กำลังรัน ถ้า push ติดกันจะรอคิว `[โค้ด]`
- **environment:** `production` url `https://litellm.app.inhdy.com` แสดงในหน้า Deployments ของ GitHub `[โค้ด]`
- **แก้ README หรือ docs:** ไม่ทำให้ deploy เพราะไม่อยู่ใน `paths` `[โค้ด]`

## ขั้นตอน deploy

```mermaid
sequenceDiagram
    participant J as job deploy (ubuntu-latest)
    participant S as server (ผ่าน SSH)
    participant R as ghcr.io
    J->>J: เขียน SSH key / known_hosts จาก secrets
    J->>J: LITELLM_CONFIG = เนื้อหา config.yaml<br/>LITELLM_CONFIG_SHA = sha256 12 ตัวแรก
    J->>S: docker compose pull
    S->>R: ดึง image ตาม tag ใน compose
    J->>S: docker compose up -d --wait --remove-orphans
    S-->>J: รอจน healthcheck ผ่าน (สูงสุด 300 วินาที)
    J->>S: docker image prune -f
```

- **ต่อเครื่องอย่างไร:** ตั้ง `DOCKER_HOST=ssh://$DEPLOY_HOST` คำสั่ง `docker compose` รันบน runner แต่ Docker ที่ถูกสั่งคือของ server `[โค้ด]`
- **config.yaml ไม่ใช่ bind mount:** ถ้า mount `./config.yaml` จะไปหา path บน server ซึ่งไม่มีไฟล์ compose จึงใช้ `configs:` แบบ `environment: LITELLM_CONFIG` แล้ว copy เนื้อหาเข้า `/app/config.yaml` ตอนสร้าง container `[วัดจริง]`
- **ทำไมต้องมี `LITELLM_CONFIG_SHA`:** แก้แค่เนื้อหา config compose จะไม่สร้าง container ใหม่ hash นี้อยู่ใน label `litellm.config-sha` พอ config เปลี่ยน label ก็เปลี่ยน แล้ว compose จะสร้าง container ใหม่ `[วัดจริง]`
- **migration:** LiteLLM รัน Prisma migration เองตอนเริ่ม container ไม่มีขั้น migrate แยก `[โค้ด]`
- **ถ้า health ไม่ผ่าน:** `--wait` ทำให้ job ล้ม แต่ container ใหม่ยังค้างอยู่ ไม่ rollback ให้เอง ดูหัวข้อ rollback `[โค้ด]`

## ตัวแปรใน GitHub

ตั้งที่ Settings → Secrets and variables → Actions ห้ามเขียนค่าจริงลงไฟล์ใน repo

| ชื่อ | ชนิด | ใช้ทำอะไร |
|---|---|---|
| `DEPLOY_HOST` | Variable | `<user>@<host>` ของ server (port อื่นที่ไม่ใช่ 22 ใช้ `<user>@<host>:<port>`) |
| `SSH_PRIVATE_KEY` | Secret | private key ของ deploy key |
| `SSH_KNOWN_HOSTS` | Secret | ผลของ `ssh-keyscan <host>` กัน MITM |
| `DATABASE_URL` | Secret | `postgresql://litellm:<รหัสผ่าน>@postgres:5432/litellm` |
| `LITELLM_MASTER_KEY` | Secret | admin key ขึ้นต้นด้วย `sk-` |
| `LITELLM_SALT_KEY` | Secret | เข้ารหัส provider key ใน DB **ต้องเป็นค่าเดิมกับที่ใช้อยู่** ถ้าเปลี่ยน key ที่เก็บไว้จะถอดรหัสไม่ได้ |
| `UI_USERNAME` | Variable | user ของ Admin UI |
| `UI_PASSWORD` | Secret | รหัสผ่าน Admin UI |
| `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY` | Secret | ไม่ตั้งก็ได้ ใช้เฉพาะ model ใน `config.yaml` ที่อ้าง `os.environ/...` |

- **ค่าที่เขียนตายตัวใน compose:** image tag, `STORE_MODEL_IN_DB=True`, `TZ=Asia/Bangkok`, domain และ labels ของ Traefik `[โค้ด]`
- **ค่าที่ต้องมี:** ตัวแปรใน compose ที่เขียนเป็น `${VAR:?}` ถ้าว่าง compose จะหยุดพร้อมบอกชื่อตัวแปร ส่วน provider key เขียนเป็น `${VAR:-}` ว่างได้ `[วัดจริง]`
- **แก้ secret แล้ว:** ไม่ deploy เอง ต้องกด Run workflow ที่แท็บ Actions

## ต้องเตรียมครั้งเดียว

เครื่องปลายทางเป็น Ubuntu x86_64 ที่มี Docker, Traefik และ PostgreSQL อยู่แล้ว ขั้นที่เหลือคือให้ GitHub เข้าเครื่องได้

1. สร้าง deploy key บนเครื่องตัวเอง: `ssh-keygen -t ed25519 -N '' -f litellm_deploy`
2. บน server ใส่ `litellm_deploy.pub` ลง `~<user>/.ssh/authorized_keys` ของ user ที่จะใช้ deploy
3. ให้ user นั้นสั่ง Docker ได้: `sudo usermod -aG docker <user>` แล้ว logout/login ใหม่
4. ให้ GitHub runner เข้า port SSH ของ server ได้ (firewall ของ cloud หรือ `ufw`)
5. เก็บ host key: `ssh-keyscan <host>` แล้วใส่ผลลัพธ์ใน secret `SSH_KNOWN_HOSTS` ใส่ `litellm_deploy` ใน `SSH_PRIVATE_KEY` แล้วตั้งค่าที่เหลือตามตารางข้างบน (ค่าลับคัดลอกจาก `.env` ที่ใช้อยู่บน server)
6. ทดสอบจากเครื่องตัวเอง: `DOCKER_HOST=ssh://<user>@<host> docker ps` ต้องเห็น container
7. ถ้า container `litellm` ตัวเดิมถูกเปิดจากโฟลเดอร์ที่ชื่อไม่ใช่ `litellm` (ชื่อ project ต่างกัน) ให้สั่ง `docker compose down` ที่ตัวเดิมก่อน ไม่งั้นชื่อ container จะชนกัน
8. ไปที่แท็บ Actions → `deploy` → Run workflow แล้วดูว่า job ผ่านและ `https://litellm.app.inhdy.com/health/liveliness` ได้ 200

## แก้ pipeline

### เพิ่มตัวแปร

1. เพิ่มใน `environment:` ของ [docker-compose.yml](../docker-compose.yml) เป็น `VAR: ${VAR:?...}` (ต้องมี) หรือ `${VAR:-}` (ว่างได้)
2. เพิ่มใน `env:` ของ job `deploy` ใน [deploy.yml](../.github/workflows/deploy.yml) จาก `secrets.` หรือ `vars.` ตัวแปรของ GitHub ไม่เข้า step เอง ถ้าลืมข้อนี้ compose จะได้ค่าว่าง
3. ตั้งค่าใน GitHub แล้วเพิ่มแถวในตารางข้างบนและใน [.env.example](../.env.example)

### อัปเกรด LiteLLM

แก้ tag ของ `image` ใน compose แล้ว push ขึ้น `main` job จะ pull tag ใหม่แล้วสร้าง container ใหม่ backup DB ก่อนเสมอ (คำสั่งอยู่ใน [README](../README.md#backup-และ-restore)) เพราะเวอร์ชันใหม่จะ migrate schema เอง

### debug

- **`required variable ... is missing a value`:** ยังไม่ได้ตั้ง secret/variable ตัวนั้น หรือไม่ได้ใส่ใน `env:` ของ job
- **`environment variable "LITELLM_CONFIG" ... is not set`:** สั่ง compose โดยไม่ได้ export เนื้อหา config (ดูวิธีรันเองใน README)
- **`Host key verification failed`:** `SSH_KNOWN_HOSTS` ไม่ตรงกับ host ใน `DEPLOY_HOST`
- **`permission denied ... docker.sock`:** user ของ deploy ยังไม่อยู่ในกลุ่ม `docker`
- **job ค้างที่ `--wait` แล้วล้ม:** ดู log บน server ด้วย `docker compose logs litellm` ส่วนใหญ่เป็น `DATABASE_URL` ผิดหรือ migration ไม่ผ่าน

## Redeploy และ rollback

- **redeploy:** แท็บ Actions → `deploy` → Run workflow
- **rollback:** revert commit ที่เปลี่ยน tag หรือ config แล้ว push ขึ้น `main` job จะ deploy ค่าก่อนหน้า ถ้าเวอร์ชันใหม่ migrate schema ไปแล้ว อาจต้อง restore DB จาก backup ด้วย
- **ด่วนบน server:** แก้ tag ใน compose บนเครื่องแล้วรันเองตามวิธีใน README ภายหลังต้องแก้ใน repo ให้ตรงด้วย ไม่งั้น deploy รอบถัดไปจะทับค่านั้น

## ก่อน merge เข้า main

- [ ] `docker compose config -q` ผ่าน (ตั้งตัวแปรตาม `.env.example` และ `LITELLM_CONFIG_SHA` ก่อน)
- [ ] ทุก `${VAR}` ใน compose อยู่ใน `env:` ของ job `deploy` และในตารางข้างบน
- [ ] image tag ล็อกเวอร์ชันและเป็น `-stable`
- [ ] ถ้าเปลี่ยน tag ได้ backup DB แล้ว
