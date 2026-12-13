# Ticker

Ticker is a social platform for movie enthusiasts. It provides ticket-style movie logging, ratings, social feeds, profiles, chats, watch collections, chains, notifications, badges, and a Progressive Web App experience.

## Features

- Create and manage movie tickets with ratings and captions
- Follow users and interact through posts and bookmarks
- Build and explore movie chains
- Profile, follower, notification, and chat systems
- Badge, XP, party, and collection systems
- Search for movies, characters, people, and wiki content
- Progressive Web App and push notification support
- Content reporting, page verification, and administration tools

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite 7, TypeScript, Tailwind CSS |
| Backend | Node.js, Express 5, TypeScript |
| Database | PostgreSQL, Supabase, and Drizzle ORM |
| Authentication | Session-based authentication, Google OAuth, and Supabase auth integration |
| Media / Data | TMDB, Supabase Storage, and supporting integrations |
| Deployment | Vercel and Render |

## Production

| Service | URL |
|---|---|
| Frontend | https://ticker-tickets.vercel.app |
| API | https://ticker-api-server.onrender.com |

## Repository Structure

```text
artifacts/
  ticker-web/       # React + Vite frontend
  api-server/       # Express REST API
lib/
  api-client-react/ # React API client
  api-spec/         # OpenAPI specification
  api-zod/          # Generated Zod schemas
  db/               # Drizzle schema and database utilities
db-migrations/      # SQL migrations
scripts/            # Repository scripts
```

## Card Rank System

Tickets receive rank tiers based on movie data, popularity signals, and community activity.

| Tier | Abbreviation | Visual |
|---|---|---|
| Common | C | Default |
| Uncommon | U | Silver shimmer |
| Rare | R | Silver shimmer |
| Super Rare | SR | Silver shimmer |
| Ultra Rare | UR | Silver shimmer |
| Legendary | LEGENDARY | Silver shimmer |
| Cult Classic | CULT CLASSIC | Rose shimmer |

Posted tickets with a 5-star rating may receive the additional gold holo shimmer through `ticket-shimmer-holo`.

## Environment Configuration

Environment variables are kept outside the source code and are configured locally through `.env` files or deployment platform settings.

See [`.env.example`](.env.example) for the variable names and placeholders. Do not commit real credentials or secrets.

## Author & Developer

- **Nolthawat Namsaengwanit** — Creator & Full-Stack Developer
  - Personal GitHub: [@Nolthawat13](https://github.com/Nolthawat13)
  - This repository is hosted under a dedicated project account for deployment and infrastructure management.

## Copyright and Usage Restrictions

**Copyright © 2026 Nolthawat Namsaengwanit. All Rights Reserved.**

The source code in this repository is publicly visible solely for portfolio presentation and code evaluation purposes. It is not open source. No permission is granted to copy, modify, fork for reuse, redistribute, publish, sell, commercially exploit, create derivative works from, or use any part of this repository without explicit written permission from the author.

Viewing or downloading this repository does not grant a license or ownership rights. No rights are granted by implication or estoppel.

---

# Ticker

Ticker เป็นแพลตฟอร์มสังคมสำหรับผู้รักภาพยนตร์ ใช้ระบบ Ticket เพื่อบันทึกหนังที่รับชม ให้คะแนน โพสต์ในฟีด จัดการโปรไฟล์ แชต รวมหนังเป็น Chain รับการแจ้งเตือน สะสม Badge และใช้งานผ่าน Progressive Web App

## ฟีเจอร์

- สร้างและจัดการ Movie Ticket พร้อมคะแนนและคำบรรยาย
- ติดตามผู้ใช้ โพสต์ และบันทึกเนื้อหาเป็นบุ๊คมาร์ก
- สร้างและสำรวจ Movie Chain
- ระบบโปรไฟล์ ผู้ติดตาม การแจ้งเตือน และแชต
- ระบบ Badge, XP, Party และรายการสะสม
- ค้นหาผู้สร้าง ตัวละคร ภาพยนตร์ และเนื้อหา Wiki
- รองรับ Progressive Web App และ Push Notification
- ระบบรายงานเนื้อหา การยืนยันหน้า และเครื่องมือผู้ดูแลระบบ

## เทคโนโลยี

| ชั้น | เทคโนโลยี |
|---|---|
| Frontend | React 19, Vite 7, TypeScript, Tailwind CSS |
| Backend | Node.js, Express 5, TypeScript |
| Database | PostgreSQL, Supabase และ Drizzle ORM |
| Authentication | Session-based Authentication, Google OAuth และ Supabase Auth |
| Media / Data | TMDB, Supabase Storage และบริการข้อมูลเสริม |
| Deployment | Vercel และ Render |

## Production

| Service | URL |
|---|---|
| Frontend | https://ticker-tickets.vercel.app |
| API | https://ticker-api-server.onrender.com |

## โครงสร้าง Repository

```text
artifacts/
  ticker-web/       # React + Vite frontend
  api-server/       # Express REST API
lib/
  api-client-react/ # React API client
  api-spec/         # OpenAPI specification
  api-zod/          # Generated Zod schemas
  db/               # Drizzle schema และ database utilities
db-migrations/      # SQL migrations
scripts/            # Repository scripts
```

## ระบบ Card Rank

Ticket จะได้รับระดับจากข้อมูลภาพยนตร์ สัญญาณความนิยม และกิจกรรมในชุมชน

| Tier | Abbreviation | Visual |
|---|---|---|
| Common | C | Default |
| Uncommon | U | Silver shimmer |
| Rare | R | Silver shimmer |
| Super Rare | SR | Silver shimmer |
| Ultra Rare | UR | Silver shimmer |
| Legendary | LEGENDARY | Silver shimmer |
| Cult Classic | CULT CLASSIC | Rose shimmer |

Ticket ที่โพสต์และได้รับคะแนน 5 ดาวอาจมี gold holo shimmer เพิ่มเติมผ่านคลาส `ticket-shimmer-holo`

## การตั้งค่า Environment

ตัวแปร Environment ถูกเก็บนอกซอร์สโค้ดและตั้งค่าผ่านไฟล์ `.env` ในเครื่องหรือระบบตั้งค่าของผู้ให้บริการ

ดูชื่อตัวแปรและตัวอย่าง placeholder ได้ใน [`.env.example`](.env.example) ห้าม commit credential หรือ secret จริง

## ผู้สร้างและนักพัฒนา

- **Nolthawat Namsaengwanit** — Creator & Full-Stack Developer
  - GitHub ส่วนตัว: [@Nolthawat13](https://github.com/Nolthawat13)
  - Repository นี้เผยแพร่ภายใต้บัญชีโปรเจกต์เฉพาะสำหรับการ deploy และจัดการ infrastructure

## ลิขสิทธิ์และข้อจำกัดการใช้งาน

**Copyright © 2026 Nolthawat Namsaengwanit. All Rights Reserved.**

ซอร์สโค้ดใน repository นี้เปิดเผยต่อสาธารณะเพื่อ Portfolio และการประเมินโค้ดเท่านั้น ไม่ใช่ซอร์สโค้ดแบบ Open Source และไม่ได้อนุญาตให้คัดลอก แก้ไข Fork เพื่อนำกลับมาใช้งาน เผยแพร่ จำหน่าย นำไปใช้เชิงพาณิชย์ สร้างงานต่อเนื่อง หรือใช้ส่วนใดส่วนหนึ่งของ repository โดยไม่ได้รับอนุญาตเป็นลายลักษณ์อักษรจากผู้สร้าง

การเข้าดูหรือดาวน์โหลด repository ไม่ถือว่าได้รับสิทธิการใช้งานหรือความเป็นเจ้าของ และไม่มีสิทธิใดที่มอบให้โดยนัยหรือโดยความเข้าใจผิด
