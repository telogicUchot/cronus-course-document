# Branching Strategy — Rationalization Project

> Git workflow, versioning, และ deploy flow สำหรับทุก repo

---

## Repo Strategy Matrix

| Repo | Strategy | Version Format | Deploy |
|------|----------|---------------|--------|
| `common-lib` | **Single Branch** | Semver `1.0.0` | GitLab Packages |
| `template-service` | **Multi Branch** | `yyyymmdd.N` | DEV → SIT → UAT → PROD |

---

## Strategy A: Single Branch (Libraries)

> ใช้กับ `common-lib` — library ที่ service อ้าง version

### หลักการ

```
main ── feat A ── feat B ── fix C ──►
                    │           │
                 tag 1.1.0   tag 1.1.1
```

- Branch เดียว (`main`) — ทุก feature merge เข้า main ผ่าน PR
- ไม่ต้อง develop/release branch เพราะ **service เป็นคนเลือก version**
- ถ้า `1.1.0` มี feature ยังไม่เสถียร → service แค่ยังไม่ upgrade

### Versioning: Semver

| Bump | เมื่อไหร่ | ตัวอย่าง |
|------|----------|---------|
| **patch** | bug fix, backward compatible | `1.0.0` → `1.0.1` |
| **minor** | feature ใหม่, backward compatible | `1.0.0` → `1.1.0` |
| **major** | ⚠️ breaking change | `1.0.0` → `2.0.0` |

### Publishing: GitHub Packages

Library publish ผ่าน **GitHub Packages** (private npm registry):

```
tag push → CI/CD → npm publish → GitHub Packages
                                      ↓
                              Service npm install
```

#### Library Setup (ทำครั้งเดียว)

```json
// package.json
{
  "name": "@rationalization/common-lib",
  "publishConfig": {
    "registry": "https://npm.pkg.github.com"
  }
}
```

```ini
# .npmrc (ใน repo lib)
registry=https://npm.pkg.github.com/@rationalization
```

#### Service Setup (ทำครั้งเดียว)

```ini
# .npmrc (ใน repo service)
@rationalization:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${GITHUB_TOKEN}
```

```json
// package.json
{
  "dependencies": {
    "@rationalization/common-lib": "^1.2.0"
  }
}
```

### Workflow

```bash
# 1. แตก feature branch จาก main
git checkout -b feature/add-cache main

# 2. ทำงาน + commit
git commit -m "feat(cache): add base cache service"

# 3. เปิด PR → review → squash merge เข้า main

# 4. Tag version → CI/CD auto publish to GitHub Packages
git tag 1.2.0 && git push origin 1.2.0

# 5. Service อัพเดท dependency เมื่อพร้อม
npm install @rationalization/common-lib@^1.2.0
```

### Hotfix (bug ใน version เก่า)

```bash
# main ไปถึง 1.3.0 แล้ว แต่ service ยังใช้ 1.1.0 → มี bug
git checkout -b hotfix/1.1 1.1.0
# fix bug
git commit -m "fix: null check in repository"
git tag 1.1.1 && git push origin 1.1.1
# cherry-pick กลับ main
git checkout main && git cherry-pick <hash>
git branch -d hotfix/1.1
```

---

## Strategy B: Multi Branch (Services)

> ใช้กับ `template-service` และทุก service ที่ clone จาก template

### Branch Overview

```
               PR         PR         PR (รอ Lead)    release + tag
  feature/* ───► develop ───► sit ───► uat ──────────► PROD
  (จาก main)     (DEV)       (SIT)    (UAT)             ↓
                                                   merge uat → main
```

| Branch | ประเภท | Deploy ไป | ใครควบคุม |
|--------|--------|-----------|-----------|
| `feature/*` | short-lived | — | Dev |
| `develop` | long-lived | **DEV** | auto deploy ทุก merge |
| `sit` | long-lived | **SIT** | auto deploy ทุก merge |
| `uat` | long-lived | **UAT** | Dev เปิด PR, **Lead accept** วัน deploy |
| `main` | long-lived | **PROD** | merge จาก uat หลัง deploy สำเร็จ |

### Branch Naming

```
feature/add-payment-endpoint       # feature ใหม่
enhance/improve-balance-caching    # ปรับปรุง code เดิม
fix/null-pointer-in-report         # bug fix
release/20260224.1                 # release (ตัดจาก uat → tag → ปิดทันที)
hotfix/crash-on-login              # PROD bug (branch จาก main)
```

### Versioning: `yyyymmdd.N`

```
20260224.1     # release แรกของวัน
20260224.2     # hotfix ของวันเดียวกัน
20260225.1     # วันถัดไป
```

### Workflow — Full Lifecycle

```
Step 1: Dev ทำงาน → develop (DEV)
═══════════════════════════════════════════

  # แตก feature จาก main (stable code)
  git checkout -b feature/add-payment main

  # ทำงาน + commit
  git commit -m "feat(payment): add payment endpoint"

  # เปิด PR → feature/add-payment → develop
  # ทุกคนใน squad approve → merge
  # → CI/CD auto deploy DEV
  # → QA test DEV ✅


Step 2: Feature ผ่าน DEV → PR เข้า sit (SIT)
═══════════════════════════════════════════

  # เปิด PR → feature/add-payment → sit
  # ทุกคนใน squad approve → merge
  # → CI/CD auto deploy SIT
  # → QA test SIT ✅


Step 3: Feature ผ่าน SIT → PR เข้า uat (รอ deploy)
═══════════════════════════════════════════

  # Dev เปิด PR → feature/add-payment → uat
  # PR รออยู่จนถึงวัน deploy
  # → feature branch ลบได้หลัง merge เข้า uat


Step 4: วัน Deploy — Lead ปิด release (PROD)
═══════════════════════════════════════════

  # Lead accept PR ที่รออยู่ใน uat
  # ตัด release จาก uat → ติด tag → ปิด release ทันที
  git checkout -b release/20260224.1 uat
  git tag 20260224.1
  git push origin 20260224.1
  git branch -d release/20260224.1
      ↓
  CI/CD deploy PROD ด้วย tag 🎉


Step 5: Deploy สำเร็จ → sync กลับทุก branch
═══════════════════════════════════════════

  # merge uat กลับ main (PROD code ตรงกับ uat)
  git checkout main && git merge uat

  # sync develop + sit ให้ตรงกับ main
  git checkout develop && git merge main
  git checkout sit && git merge main
```

### Workflow — Hotfix (PROD Bug)

```
PROD มี bug! ต้อง fix ด่วน
═══════════════════════════════════════════

  # branch จาก main (PROD code)
  git checkout -b hotfix/fix-crash main
  git commit -m "fix: resolve crash on login"

  # merge กลับ main + tag
  git checkout main
  git merge hotfix/fix-crash
  git tag 20260224.2
  git push origin 20260224.2
      ↓
  CI/CD deploy PROD

  # sync กลับทุก branch
  git checkout develop && git merge main
  git checkout sit && git merge main
  git checkout uat && git merge main
  git branch -d hotfix/fix-crash
```

---

## PR Rules (ทุก Repo)

| Rule | ค่า |
|------|-----|
| **Approve** | ทุกคนใน squad ต้องกด approve |
| **CI ต้องผ่าน** | lint + test + build |
| **Merge strategy** | Merge commit (ห้าม squash — เพราะ feature ต้อง PR ต่อไป sit/uat) |
| **Protected branches** | `main`, `develop`, `sit`, `uat` — ต้องผ่าน PR |
| **Feature branch ลบเมื่อ** | deploy PROD สำเร็จแล้ว — เผื่อต้อง fix ระหว่างทาง |
| **⛔ ห้าม merge develop → feature** | develop มี feature อื่นที่ยังไม่ test ปนอยู่ — merge กลับจะทำให้ branch ไม่ clean |
| **⚠️ sit/uat → feature ตามพิจารณา** | ผ่าน QA แล้ว — merge ได้ถ้า feature ต้องพึ่ง code ที่ขึ้นไปแล้ว |

---

## Visual Summary

```
Library (common-lib)
════════════════════════════════
main ── feat ── feat ── fix ──►
         │             │
       1.1.0        1.1.1


Service (template-service)
════════════════════════════════
               PR         PR        PR (รอ Lead)    tag
  feature/* ───► develop ───► sit ───► uat ─────────► PROD
  (จาก main)     (DEV)       (SIT)    (UAT)            ↓
                                                  merge uat → main
```

---

## Quick Reference

```
Dev ทำงาน     → feature/* (จาก main) → PR → develop   → auto deploy DEV
QA ผ่าน DEV   → feature/* → PR → sit                  → auto deploy SIT
QA ผ่าน SIT   → feature/* → PR → uat                  → รอ Lead accept
วัน Deploy    → Lead accept PR + ตัด release จาก uat   → tag → deploy PROD
Deploy สำเร็จ → merge uat → main, develop, sit
PROD bug      → hotfix/* จาก main → merge main         → tag .2 → deploy PROD
```

---

**Last Updated**: February 26, 2026
