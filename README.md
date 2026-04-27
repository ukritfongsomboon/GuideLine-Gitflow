# GuideLine-Gitflow

คู่มือการตั้งค่าและใช้งาน GitHub Workflow สำหรับ Repository ที่ใช้ Branch หลัก 2 ตัว คือ `main` และ `develop`

## เป้าหมายของ Workflow

- `main` เป็น Default Branch และใช้เก็บ Source Code ที่พร้อม Release หรือ Deploy เท่านั้น
- `develop` เป็น Branch สำหรับรวมงานที่ผ่านการ Review แล้ว ก่อนส่งเข้า `main`
- ห้าม Push ตรงเข้า `main` และ `develop`
- การ Merge เข้า `main` ต้องมาจาก Pull Request (PR) ของ Branch `develop` เท่านั้น
- การ Merge เข้า `develop` ต้องผ่าน Review อย่างน้อย 2 คน
- ทุกงานต้องทำผ่าน Pull Request (PR)

## Branch Strategy

```text
feature/*  -> develop -> main
bugfix/*   -> develop -> main
hotfix/*   -> main หรือ develop ตามนโยบายทีม
```

### Branch หลัก

| Branch | หน้าที่ | Rule |
| --- | --- | --- |
| `main` | Code ที่พร้อม Release / Production | รับ PR จาก `develop` เท่านั้น |
| `develop` | Code รวมสำหรับรอบพัฒนา | รับ PR จาก `feature/*`, `bugfix/*`, หรือ Branch งานอื่น |

### Branch งาน

ตัวอย่างการตั้งชื่อ Branch:

```text
feature/login-page
feature/payment-api
bugfix/fix-login-error
hotfix/production-config
```

## การ Setting Repository บน GitHub

### 1. สร้าง Branch `develop`

หลังจากสร้าง Repository แล้ว ให้สร้าง Branch `develop` จาก `main`

```bash
git checkout main
git pull origin main
git checkout -b develop
git push origin develop
```

### 2. ตั้งค่า Default Branch เป็น `main`

ไปที่ GitHub Repository:

```text
Settings > General > Default branch
```

![Default branch setting](images/default_branch.png)

Default Branch คือ Branch หลักที่ GitHub จะเลือกเป็นค่าเริ่มต้นเมื่อเปิด Repository, สร้าง Pull Request หรือ Clone Project ไปใช้งาน ใน Workflow นี้ให้ใช้ `main` เป็น Default Branch เพราะ `main` คือ Branch ที่แทน Code ที่พร้อม Release หรือ Deploy

ตั้งค่าเป็น:

```text
Default branch: main
```

หลังจากตั้งค่าแล้ว เวลาเปิด Pull Request ใหม่ GitHub จะเลือก `main` เป็น Base Branch ให้อัตโนมัติ ดังนั้น Developer ต้องตรวจสอบทุกครั้งว่า PR งานปกติควรเข้า `develop` ไม่ใช่ `main`

### 3. ตั้งค่า Branch Protection Rule สำหรับ `main`

ไปที่:

```text
Settings > Branches > Branch protection rules > Add rule
```

![Branch protection rules](<images/banch protection rules.png>)

Branch Protection Rule คือการล็อก Branch สำคัญไม่ให้มีการ Push หรือ Merge โดยตรงโดยไม่ผ่านเงื่อนไขของทีม เช่น ต้องเปิด Pull Request, ต้องมีคน Review, ต้องให้ CI/CD ผ่าน และต้อง Resolve comment ให้ครบก่อน Merge

ตั้งค่า Branch name pattern:

```text
main
```

เปิดใช้งาน Rule ต่อไปนี้:

| Setting | Value | คำอธิบาย |
| --- | --- | --- |
| Require a pull request before merging | Enabled | บังคับให้ทุกการเปลี่ยนแปลงเข้า Branch นี้ผ่าน Pull Request เท่านั้น |
| Require approvals | Enabled | บังคับให้มี Reviewer กด Approve ก่อน Merge |
| Required number of approvals before merging | ตามนโยบายทีม | กำหนดจำนวน Approval ขั้นต่ำก่อน Merge เข้า `main` |
| Dismiss stale pull request approvals when new commits are pushed | Enabled | ถ้ามีการ Push commit ใหม่หลังจาก Approve แล้ว ระบบจะยกเลิก Approval เดิม เพื่อให้ Reviewer ตรวจ Code ล่าสุดอีกครั้ง |
| Require review from Code Owners | Enabled ถ้ามีไฟล์ `CODEOWNERS` | บังคับให้เจ้าของ Code ในส่วนที่แก้ไขต้อง Review ก่อน Merge |
| Require status checks to pass before merging | Enabled ถ้ามี CI/CD | บังคับให้ CI/CD หรือ Automated test ผ่านก่อน Merge |
| Require branches to be up to date before merging | Enabled | บังคับให้ Branch ใน PR อัปเดตกับ Base Branch ล่าสุดก่อน Merge |
| Require conversation resolution before merging | Enabled | บังคับให้แก้ไขหรือปิดทุก comment/conversation ใน PR ก่อน Merge |
| Require linear history | Optional | ใช้เมื่อต้องการให้ Git history เป็นเส้นตรงและอ่านง่าย |
| Do not allow bypassing the above settings | Enabled | ไม่ให้ Admin หรือผู้มีสิทธิ์สูงข้าม Rule ที่ตั้งไว้ |
| Restrict who can push to matching branches | Enabled และไม่เพิ่ม User/Team ที่ Push ตรง | จำกัดคนที่ Push เข้า Branch นี้ได้ โดยใน Workflow นี้ไม่ควรเพิ่มใครเพื่อป้องกันการ Push ตรง |
| Allow force pushes | Disabled | ต้องปิด เพื่อป้องกันการเขียนทับ Git history |
| Allow deletions | Disabled | ต้องปิด เพื่อป้องกันการลบ Branch สำคัญ |

ผลลัพธ์ที่ต้องการ:

- ไม่มีใคร Push ตรงเข้า `main` ได้
- เข้า `main` ได้ผ่าน Pull Request เท่านั้น
- PR เข้า `main` ต้องมาจาก `develop` เท่านั้นตาม Policy ของทีม

> หมายเหตุ: GitHub Branch protection บังคับได้ว่า Branch ปลายทางต้องผ่าน PR, Review และ Status checks แต่ไม่ได้มี Rule มาตรฐานในทุกแผนที่บังคับ Source Branch ว่าต้องเป็น `develop` เท่านั้น ดังนั้นทีมต้องบังคับผ่าน Policy, PR template, CODEOWNERS, GitHub Actions หรือ Repository Rulesets ถ้ามีให้ใช้งาน

### 4. ตั้งค่า Branch Protection Rule สำหรับ `develop`

ไปที่:

```text
Settings > Branches > Branch protection rules > Add rule
```

ตั้งค่า Branch name pattern:

```text
develop
```

เปิดใช้งาน Rule ต่อไปนี้:

| Setting | Value |
| --- | --- |
| Require a pull request before merging | Enabled |
| Require approvals | Enabled |
| Required number of approvals before merging | `2` |
| Dismiss stale pull request approvals when new commits are pushed | Enabled |
| Require review from Code Owners | Enabled ถ้ามีไฟล์ `CODEOWNERS` |
| Require status checks to pass before merging | Enabled ถ้ามี CI/CD |
| Require branches to be up to date before merging | Enabled |
| Require conversation resolution before merging | Enabled |
| Do not allow bypassing the above settings | Enabled |
| Restrict who can push to matching branches | Enabled และไม่เพิ่ม User/Team ที่ Push ตรง |
| Allow force pushes | Disabled |
| Allow deletions | Disabled |

ผลลัพธ์ที่ต้องการ:

- ไม่มีใคร Push ตรงเข้า `develop` ได้
- ทุกงานต้องเข้า `develop` ผ่าน Pull Request
- ต้องมี Reviewer approve อย่างน้อย 2 คนก่อน Merge

### 5. แนะนำให้ตั้งค่า Pull Request Review เพิ่มเติม

สำหรับ Branch `develop` ควรเปิด:

- Required number of approvals before merging: `2`
- Dismiss stale pull request approvals when new commits are pushed
- Require approval of the most recent reviewable push ถ้ามีให้เลือก
- Require review from Code Owners ถ้ามีไฟล์ `CODEOWNERS`
- Require conversation resolution before merging

### 6. ตั้งค่า Pull Request Merge Options

ไปที่:

```text
Settings > General > Pull Requests
```

แนะนำให้ตั้งค่า:

- Allow squash merging: เปิดถ้าต้องการให้ History อ่านง่าย
- Allow merge commits: เปิดหรือปิดตามมาตรฐานทีม
- Allow rebase merging: เปิดหรือปิดตามมาตรฐานทีม
- Always suggest updating pull request branches: Enabled
- Automatically delete head branches: Enabled

## Workflow การทำงาน

### 1. เริ่มงานใหม่จาก `develop`

```bash
git checkout develop
git pull origin develop
git checkout -b feature/my-task
```

### 2. Commit และ Push Branch งาน

```bash
git add .
git commit -m "feat: add my task"
git push origin feature/my-task
```

### 3. เปิด Pull Request เข้า `develop`

ตั้งค่า PR:

```text
Base branch: develop
Compare branch: feature/my-task
Reviewer: อย่างน้อย 2 คน
```

เงื่อนไขก่อน Merge:

- Reviewer approve อย่างน้อย 2 คน
- CI/CD หรือ Status checks ผ่าน
- Resolve conversation ครบ
- ไม่มี Conflict

### 4. Merge `develop` เข้า `main`

เมื่อ Code ใน `develop` พร้อม Release ให้เปิด PR:

```text
Base branch: main
Compare branch: develop
```

เงื่อนไขก่อน Merge:

- ต้องเป็น PR จาก `develop` เท่านั้น
- CI/CD หรือ Status checks ผ่าน
- Resolve conversation ครบ
- ผู้มีสิทธิ์ Merge เป็นคน Merge เท่านั้น

## ตัวอย่าง Flow มาตรฐาน

```text
1. Developer สร้าง feature/login จาก develop
2. Developer ทำงานและ Push feature/login
3. เปิด PR: feature/login -> develop
4. Reviewer อย่างน้อย 2 คน Approve
5. Merge เข้า develop
6. เมื่อพร้อม Release เปิด PR: develop -> main
7. Merge เข้า main
8. Deploy จาก main
```

## ข้อกำหนดของทีม

- ห้าม Push ตรงเข้า `main`
- ห้าม Push ตรงเข้า `develop`
- ห้าม Merge Branch งานเข้า `main` โดยตรง
- PR เข้า `main` ต้องมาจาก `develop` เท่านั้น
- PR เข้า `develop` ต้องมี Reviewer อย่างน้อย 2 คน
- ทุก PR ควรมี Description ที่ชัดเจน
- ทุก PR ต้องผ่าน CI/CD หรือ Status checks ก่อน Merge
- หลัง Merge แล้วควรลบ Source Branch

## Checklist ก่อน Merge

- [ ] Base Branch ถูกต้อง
- [ ] Compare Branch ถูกต้อง
- [ ] Commit message อ่านเข้าใจ
- [ ] CI/CD หรือ Status checks ผ่าน
- [ ] Reviewer Approve ครบ
- [ ] Resolve comment/conversation ครบ
- [ ] ไม่มี Merge Conflict
- [ ] ไม่มี Secret, Token, Password หรือ Config สำคัญหลุดเข้า Repository

## ตัวอย่าง Pull Request Title

```text
feat: add login page
fix: handle payment timeout
refactor: cleanup user service
docs: update deployment guide
```

## สรุป Policy สำคัญ

```text
feature/* -> develop: ต้องผ่าน PR และ Review 2 คน
develop -> main: ต้องผ่าน PR เท่านั้น
main: ห้าม Push ตรง
develop: ห้าม Push ตรง
```

## อ้างอิง

- GitHub Docs: About protected branches - https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
- GitHub Docs: Managing a branch protection rule - https://docs.github.com/github/administering-a-repository/enabling-force-pushes-to-a-protected-branch
