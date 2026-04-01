# 🧠 ai-brain

คลัง **Skills** สำหรับ AI assistant (Antigravity / Claude) — ขยายความสามารถของ AI ด้วย workflow อัตโนมัติที่ใช้ซ้ำได้

---

## 📁 โครงสร้างโปรเจกต์

```
ai-brain/
└── .claude/
    └── skills/
        └── git-deploy-workflow/    ← skill สำหรับ deploy
            ├── SKILL.md            ← คำสั่งหลักของ skill
            ├── evals/
            │   └── evals.json      ← test cases สำหรับ skill
            ├── references/
            │   └── conflict-guide.md   ← คู่มือแก้ conflict
            └── scripts/            ← bash scripts (ถ้ามี)
```

---

## 🚀 วิธี Install Skill

### วิธีที่ 1 — Clone repo นี้แล้ว symlink

```bash
# 1. Clone repo
git clone https://github.com/<your-username>/ai-brain.git ~/projects/ai-brain

# 2. สร้าง symlink ไปยัง project ที่ต้องการใช้ (ทำครั้งเดียวต่อ project)
ln -s ~/projects/ai-brain/.claude/skills/<skill-name> \
      ~/projects/<your-project>/.claude/skills/<skill-name>
```

### วิธีที่ 2 — Copy โฟลเดอร์ skill เข้า project โดยตรง

```bash
# Copy skill เข้า project
cp -r ~/projects/ai-brain/.claude/skills/git-deploy-workflow \
      ~/projects/<your-project>/.claude/skills/

# ตรวจสอบว่า path ถูกต้อง
ls ~/projects/<your-project>/.claude/skills/git-deploy-workflow/
# ควรเห็น: SKILL.md  evals/  references/  scripts/
```

### วิธีที่ 3 — ใช้ `ai-brain` เป็น global skills directory

เพิ่ม path ของ `ai-brain` ใน Antigravity settings เพื่อให้ทุก project เข้าถึง skills ได้โดยอัตโนมัติ (ถ้า AI client รองรับ global skills path)

---

## 📖 Skills ที่มีอยู่

### `git-deploy-workflow`

> **Deploy อัตโนมัติแบบ multi-step** — sync branches, merge feature branches, จัดการ conflicts, และสร้าง SCP upload list

| ขั้นตอน | สิ่งที่ทำ |
|---------|-----------|
| **SYNC** | `git fetch --all` + pull ทุก branch ในคราวเดียว |
| **BRANCH SELECT** | แสดงรายการ branch พร้อมสถานะ รอ confirm ก่อนเสมอ |
| **MERGE** | merge ทีละ branch, หยุดทันทีเมื่อ conflict |
| **CONFLICTS** | แสดงทุก conflict file พร้อม recommendation รอ `resume` |
| **SCP LIST** | สร้าง `scp` commands สำหรับ file ที่เปลี่ยนทั้งหมด |

---

## 💬 ตัวอย่างการใช้งาน

### ▶ ตัวอย่างที่ 1 — Deploy พื้นฐาน (Happy Path)

**พิมพ์:**
```
deploy: merge feature/login into staging to user@172.x.x.1:/home/user/frontend
```

**AI จะทำ:**
```
━━ SYNC ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
↑ updated : main staging feature/login
✓ current : fix-noti

━━ BRANCH SELECT ━━━━━━━━━━━━━━━━━━━━━
🔀 MERGE PLAN — confirm before proceeding
Target : staging
  1. feature/login

Type 'ok' to proceed, or edit the list.

[user พิมพ์: ok]

━━ MERGE ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✓ feature/login → staging (fast-forward)

━━ SCP LIST ━━━━━━━━━━━━━━━━━━━━━━━━━━
📦 SCP UPLOAD LIST — 3 files
scp src/login.php user@172.x.x.1:/home/user/frontend/src/login.php
scp assets/style.css user@172.x.x.1:/home/user/frontend/assets/style.css
scp src/auth.js user@172.x.x.1:/home/user/frontend/src/auth.js
⚠ NOT run automatically — copy and run manually.
```

---

### ▶ ตัวอย่างที่ 2 — Merge หลาย branch พร้อมกัน

**พิมพ์:**
```
deploy: merge feature/payment, fix-noti, update-preview into staging
```

**AI จะทำ:**
```
━━ BRANCH SELECT ━━━━━━━━━━━━━━━━━━━━━
🔀 MERGE PLAN — confirm before proceeding
Target : staging
  1. feature/payment
  2. fix-noti
  3. update-preview

Type 'ok' to proceed, or edit the list.
```

---

### ▶ ตัวอย่างที่ 3 — มี Conflict ระหว่าง merge

**พิมพ์:**
```
deploy: merge feature/payment into main
```

**เมื่อเกิด conflict AI จะแสดง:**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⛔ MERGE CONFLICT — Paused
Merging: feature/payment → main
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Conflicted files: 2

📄 src/payment/gateway.php
   Ours   (main):   Updated API endpoint URL to production
   Theirs (feature/payment): Added new payment method handler
   💡 Recommendation: Keep THEIRS — adds new capability; OURS only changed a URL.

📄 config/app.php
   Ours   (main):   DB_HOST = prod-db-01
   Theirs (feature/payment): DB_HOST = dev-db-local
   💡 Recommendation: Keep OURS — config values must not come from feature branch.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Resolve in your editor, then type: resume
(or 'abort' to cancel remaining merges)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**หลังแก้ conflict แล้วพิมพ์:**
```
resume
```

AI จะ commit merge และสร้าง SCP list ต่อ

---

### ▶ ตัวอย่างที่ 4 — ดึง Remote Branch ที่ยังไม่มีในเครื่อง

**พิมพ์:**
```
deploy: there's a new branch on origin called feature/onboarding I haven't pulled yet
```

**AI จะถาม:**
```
🔍 New remote: origin/feature/onboarding. Track locally? [y/n]
```

พิมพ์ `y` เพื่อ track branch นั้น แล้ว workflow จะดำเนินต่อตามปกติ

---

### ▶ ตัวอย่างที่ 5 — Sync Branch เฉยๆ ไม่ merge

**พิมพ์:**
```
sync all branches
```

หรือ

```
pull all branches
```

---

### ▶ ตัวอย่างที่ 6 — ใช้ `.deploy-config` เก็บข้อมูล server

สร้างไฟล์ `.deploy-config` ใน root ของ project เพื่อไม่ต้องพิมพ์ host ทุกครั้ง:

```
REMOTE_USER=nc-user
REMOTE_HOST=172.0.11.10
REMOTE_BASE=/home/nc-user/frontend
```

> ⚠️ ควร add `.deploy-config` ใน `.gitignore` เพื่อไม่ให้ข้อมูล server หลุดไปใน repo

จากนั้นพิมพ์ได้สั้นลง:
```
deploy: merge feature/ui-fix into staging
```

AI จะอ่านค่าจาก `.deploy-config` โดยอัตโนมัติ

---

## 🔑 Trigger Keywords

Skill จะถูกเปิดใช้งานเมื่อพิมพ์คำพวกนี้:

| คำที่ใช้ | ความหมาย |
|---------|-----------|
| `deploy:` | เริ่ม full deploy workflow |
| `merge feature/xxx into staging` | merge branch เข้า staging |
| `merge feature/xxx into main` | merge branch เข้า main |
| `sync all branches` | sync ทุก branch |
| `pull all branches` | pull ทุก branch |
| `generate scp list` | สร้าง scp upload list |
| `push to staging` | trigger deploy workflow |
| `let's deploy` | trigger deploy workflow |

---

## ⚙️ โครงสร้าง Skill

```
SKILL.md                ← คำอธิบาย skill + workflow ทุก step
evals/evals.json        ← test case สำหรับ validate behavior
references/             ← เอกสารอ้างอิง เช่น conflict-guide.md
scripts/                ← bash scripts (optional)
```

### เพิ่ม Skill ใหม่

```bash
mkdir -p .claude/skills/<skill-name>/evals
mkdir -p .claude/skills/<skill-name>/references
mkdir -p .claude/skills/<skill-name>/scripts

touch .claude/skills/<skill-name>/SKILL.md
```

โครงสร้าง `SKILL.md` ขั้นต่ำ:

```markdown
---
name: my-skill-name
description: >
  อธิบายว่า skill นี้ทำอะไร และควร trigger เมื่อไร
---

# My Skill

## Step 1 — ...
## Step 2 — ...
```

---

## 📝 License

MIT
