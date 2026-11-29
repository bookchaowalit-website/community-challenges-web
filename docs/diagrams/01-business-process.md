# 01 — Business process (As-Is / To-Be)

Challenges คือเดโมคิวชาเลนจ์โค้ดส่วนตัวที่เก็บใน localStorage ของเบราว์เซอร์: เพิ่ม เปลี่ยนสถานะ ลบ ค้นหา และกรองตามสถานะ เริ่มจากตัวอย่าง 2 รายการ ไม่มีบัญชี การจัดอันดับ หรือ server และ `/api/mcp` ตอบได้เฉพาะ initialize กับรายการ tool ที่ว่าง

Last reviewed: 2026-11-28 · commit `8d220f6`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  PUSH["push to main"] --> CI["CI: shared Node workflow + security scan"]
  PUSH -->|"Vercel Git link builds main, production updates when the build succeeds, verified 2026-11-28"| VERCEL["Vercel project"]
  VERCEL -->|"production = main HEAD 1f96cbf, latest deploy a Vercel CLI redeploy of main, verified 2026-11-28"| SITE["live site"]
  SITE --> PAGE["app/page.tsx client page, as in main"]
  PAGE --> LOAD{"localStorage challenges-v2 readable and valid?"}
  LOAD -->|"nothing saved, bad JSON, not a list"| SEED["2 sample challenges"]
  LOAD -->|yes| LIST["saved list via parseChallenges, malformed records dropped"]
  SEED --> VIEW["search and filter All, Draft, Active, Done, Planned, counts"]
  LIST --> VIEW
  VIEW --> ADD{"title filled?"}
  ADD -->|no| NOOP["createChallenge returns null, nothing written"]
  ADD -->|yes| WRITE["challengeStore.set: update list"]
  VIEW --> ST["change a challenge state: setStatus"]
  ST --> WRITE
  VIEW --> RM["Remove, toast with Undo: restoreChallenge"]
  RM --> WRITE
  WRITE -->|"localStorage write ok"| TABS["storage event refreshes other tabs"]
  WRITE -->|"storage blocked or full"| MEM["kept in memory for this tab only, no storage event"]
  SRV["server request error: instrumentation onRequestError"] -. "only if DSN set, same scrub" .-> SENTRY
  PAGE -. "error, only if NEXT_PUBLIC_SENTRY_DSN set" .-> SENTRY["Sentry, errors only: beforeSend drops request, user, breadcrumbs, extra, stack vars and URL queries"]
  MCPCALL["MCP client POST /api/mcp"] --> MCP{"method"}
  MCP -->|"initialize, tools/list"| EMPTY["answers, tool list is empty"]
  MCP -->|"tools/call, unknown method, bad JSON"| RPCERR["JSON-RPC error, HTTP 400"]
```

Sources: `app/page.tsx`, `lib/challenges.ts`, `app/api/mcp/route.ts`, `lib/sentry.ts`, `PRODUCT.md`

ข้อเท็จจริงสำคัญจากโค้ด:

- ไม่มีแคตตาล็อกโจทย์ การส่งคำตอบ หรือ community voting (`PRODUCT.md`)
- known limit: Undo ข้ามแท็บอาจวางผิดตำแหน่งหรือคืนสำเนาเก่า; สถานะ frozen 2026-11-20 บันทึกแล้วไม่แก้ (`PRODUCT.md` §Known limits)
- ข้อยกเว้นของ "อยู่ในเบราว์เซอร์เท่านั้น": ถ้าตั้ง `NEXT_PUBLIC_SENTRY_DSN` รายงานข้อผิดพลาดที่ผ่าน `scrubEvent` ใน `lib/sentry.ts` จะถูกส่งไป Sentry; ไม่ส่ง tracing หรือ replay

## To-Be

ไม่มี To-Be ที่เขียนไว้ สำหรับกระบวนการของแอป (`PRODUCT.md` ระบุเฉพาะสิ่งที่ไม่ทำ และเป้าหมาย deploy ผ่าน Vercel Git ซึ่งทำแล้ว ดูตาราง Gap)

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | push ไป main ไม่ deploy (Vercel link ชี้ repo เดิม deploy ด้วย CLI) → Vercel Git เชื่อม repo นี้ push แล้ว deploy | done | owner | `PRODUCT.md` §Live URL and deploy state (owner action D9, เขียนไว้ 2026-10-23); Vercel API 2026-11-28: project `bookchaowalit-challenges-frontend` Git link → `bookchaowalit-website/community-challenges-web`, production branch `main` |
| G2 | ไม่มี To-Be ของกระบวนการ (ฟีเจอร์ใหม่ เช่น เก็บข้อมูลฝั่ง server) → owner กำหนดหรือยืนยันว่าคงเป็นเดโมในเบราว์เซอร์ | decide | owner | ไม่มีใน `PRODUCT.md` ส่วน What does not work |

## Open questions

- เรื่อง deploy ไม่มีคำถามค้าง: Vercel Git link ชี้ repo นี้ branch `main` (ตรวจ 2026-11-28) production = main HEAD 1f96cbf
- ข้อจำกัดข้ามแท็บที่บันทึกไว้ใน `PRODUCT.md` §Known limits ยังไม่มี To-Be ว่าจะแก้หรือไม่
