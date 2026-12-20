# คู่มือ Agent — Room Booking

ใช้คู่มือนี้เมื่อทำงานใน repo นี้ อ่านไฟล์ต้นทางตามขอบเขตงานและตรวจ `git status --short` ก่อนแก้ไข รักษางานเดิมของทีม และรายงานผลการตรวจจริงพร้อมข้อจำกัดทุกครั้ง

## ภาพรวมระบบและเครื่องมือ

ระบบจองห้องประชุมภายในสำนักงาน มีรายการห้อง ตัวกรอง ห้องโปรด ปฏิทินรายวัน/สัปดาห์ ค้นหาห้องว่าง จองครั้งเดียวหรือซ้ำ แก้ไข ยกเลิก เช็กอิน คิวรอ แจ้งเตือน ส่งออก CSV/ICS และหน้าจัดการห้อง/สถิติ/audit log

- `employee` จองและจัดการรายการของตนเอง เข้าคิวรอ และอ่านแจ้งเตือนของตน
- `admin` ใช้ฟังก์ชันทั่วไปและจัดการห้อง เปิด/ปิดห้อง กำหนดช่วงซ่อมบำรุง ดูสถิติและ audit log รวมถึงอ่านรายละเอียด/ส่งออก ICS ของผู้อื่นได้
- ปัจจุบันเป็น demo identity ใช้เมนู Acting as และ cookie ผ่าน `apps/web/lib/session.ts` ส่วน API เชื่อ `x-user-id` ยังไม่มีระบบ login จริง
- Monorepo ใช้ pnpm workspace (`apps/*`), Node.js 24 (`.nvmrc`, engine >=24), pnpm 12.6.0 และ TypeScript 6.0.3 แบบ strict
- Web ใช้ Next.js 16.5.0 (App Router, Server Actions), React 19.3.1, CSS ใน `apps/web/app/globals.css`
- API ใช้ Express 5.3.0, pg 8.23.1, PostgreSQL 18-alpine ผ่าน Docker Compose; ทดสอบด้วย Vitest 5.1.2 และ Playwright 1.65.2
- แหล่งอ้างอิงเวอร์ชันและคำสั่งคือ `package.json`, `apps/web/package.json`, `apps/api/package.json`, `pnpm-workspace.yaml`, `pnpm-lock.yaml`, `tsconfig.base.json`, `docker-compose.yml` และ Dockerfile ของทั้งสอง app

## Code Architecture

| ส่วน | หน้าที่ / จุดเริ่มอ่าน |
| --- | --- |
| `apps/web/app/` | หน้า App Router เช่น `page.tsx`, `rooms/[id]/page.tsx`, `find/page.tsx`, `calendar/page.tsx`, `my-bookings/page.tsx`, `waitlist/page.tsx`, `notifications/page.tsx`, `admin/` และ route ดาวน์โหลด CSV/ICS |
| `apps/web/components/` | UI และ interaction เช่น `BookingForm.tsx`, `EditBookingForm.tsx`, `Track.tsx`, `UserSwitcher.tsx`, `admin/` |
| `apps/web/app/actions.ts`, `app/admin/actions.ts` (ภายใน web) | Server Actions รับ form ส่งคำขอ API และ revalidate/redirect |
| `apps/web/lib/` | `api.ts` HTTP client, `session.ts` demo identity, `types.ts` รูปแบบข้อมูล, `booking-rules.ts` validation ฝั่ง UI, `calendar.ts` และ `format.ts` จัดการเวลา |
| `apps/api/src/app.ts`, `server.ts` | `createApp(repo, { now })` ประกอบ Express routers และ health endpoint; server ใช้ PgRepository และเริ่ม no-show job |
| `apps/api/src/http.ts`, `routes/` | ตรวจผู้ใช้/role แปลง input และกำหนด HTTP response; `rooms.ts`, `schedule.ts` ค้นหาและตารางเวลา, `bookings.ts` จอง/แก้ไข/เช็กอิน, `me.ts` ข้อมูลส่วนตัว/คิวรอ, `admin.ts` งานจัดการ |
| `apps/api/src/bookings/` | Business logic ใน `rules.ts`, `overlap.ts`, `availability.ts`, `recurrence.ts`, `waitlist.ts`, `no-show.ts`, `audit.ts`, `stats.ts`, `exports.ts`, `catalogue.ts` |
| `apps/api/src/bookings/repository.ts` | สัญญาการเข้าถึงข้อมูล ใช้ `PgRepository` ในระบบจริงและ `InMemoryRepository` ในการทดสอบ รักษาพฤติกรรมให้ตรงกันทั้งสอง implementation |
| `apps/api/src/db/`, `db/migrations/` | `pool.ts` เชื่อมต่อ DB, `migrate.ts` รัน SQL ตามชื่อไฟล์ใน transaction ต่อไฟล์ บันทึกใน `schema_migrations`; 001–003 สร้าง users/rooms/bookings, 005–007 เพิ่ม catalogue/role/รายละเอียดการจอง, 008–012 เพิ่ม maintenance/favourite/waitlist/notification/audit, 004 และ 013 เป็น seed demo |
| `tests/`, `docs/` | unit/integration/contract/PG/E2E แยกชั้นชัดเจน; ภาพและวิดีโอ demo อยู่ใน `docs/` และสร้างผ่าน `tests/screenshots/` |

## ตัวอย่างการตามงานจาก UI ถึงฐานข้อมูล — จองห้องครั้งเดียว

1. `apps/web/app/rooms/[id]/book/page.tsx` (`BookRoomPage`) โหลดห้องและตารางเวลา แล้วแสดง `apps/web/components/BookingForm.tsx` (`BookingForm`) ซึ่งใช้ `validateBooking` และ `useActionState`.
2. `apps/web/app/actions.ts` (`createBookingAction`) อ่าน date/start/duration และรายละเอียดจาก form แปลงเป็น ISO timestamps ใช้ `currentUserId()` จาก `lib/session.ts` ส่ง `POST /bookings` พร้อม `x-user-id` ไปยัง API.
3. `apps/api/src/app.ts` mount `bookingsRouter` จาก `routes/bookings.ts` ตรวจผู้ใช้ เวลา ความจุ ห้องเปิดใช้งาน booking ที่ confirmed และ maintenance ด้วย `overlaps`.
4. เรียก `Repository.createBooking` ซึ่ง `apps/api/src/bookings/pg-repository.ts` (`PgRepository.createBooking`) ทำ INSERT แบบ parameterized ลง `bookings` ตาม `db/migrations/003_create_bookings.sql` และ `007_booking_details.sql`; ตารางอ้าง FK ไป `rooms` และ `users`.
5. `recordAudit` ใน `apps/api/src/bookings/audit.ts` เรียก `repo.addAudit` ลง `booking_audit_log` (migration 012) แล้ว route ตอบ HTTP 201. Server Action revalidate หน้าและแสดงผลสำเร็จในฟอร์ม; เมื่อ conflict จะส่งรายละเอียดให้ปุ่ม Join waitlist.
6. `apps/web/app/my-bookings/page.tsx` (`MyBookingsPage`) อ่านรายการผ่าน `getMyBookings` / `getMyBookingHistory` ใน `lib/api.ts` จาก API `/bookings` และ `/me/bookings` แล้วแสดงรายการและสถานะ ตรวจ flow นี้ได้ใน `tests/integration/bookings-api.test.ts`, `tests/integration/booking-changes-api.test.ts` และ `tests/e2e/booking.spec.ts`.

## Business Rules ที่ยืนยันจาก source และ test

ข้อความต่อไปนี้อธิบายพฤติกรรมปัจจุบันจากการอ่านโค้ดและ test cases ยังไม่ได้รัน test ในรอบ init

| กฎ | เงื่อนไขและผลต่อผู้ใช้ | หลักฐาน |
| --- | --- | --- |
| เวลาและความจุ | API ปฏิเสธเวลาที่ผ่านมา, end <= start, นอกเวลา 08:00–18:00 ตามเวลาสำนักงาน, นาทีที่ไม่ลงช่วง 15 นาที, ระยะเกิน 3 ชั่วโมง หรือผู้เข้าร่วมเกินความจุ ด้วย 400 และข้อความผิดพลาด; UI มีค่าต่างจาก API (ดูคำถามด้านล่าง) | `apps/api/src/routes/bookings.ts`, `apps/api/src/bookings/rules.ts` (`checkBookingTimes`), `tests/unit/booking-rules-api.test.ts`, `tests/integration/bookings-api.test.ts` |
| ห้องว่างและซ่อมบำรุง | ห้องปิดหรือเวลาชนกับ confirmed booking/maintenance จองไม่ได้ (409); รายการยกเลิกไม่นับเป็นเวลาที่จองอยู่ ห้องอื่นจองเวลาเดียวกันได้; admin สร้าง maintenance ทับ confirmed booking ไม่ได้ | `apps/api/src/routes/bookings.ts`, `routes/admin.ts` (ใน API), `apps/api/src/bookings/availability.ts`, `overlap.ts` (ใน bookings), `tests/integration/bookings-api.test.ts`, `booking-changes-api.test.ts`, `me-and-admin-api.test.ts` (ใน integration) |
| สิทธิ์ | `/admin` ต้องเป็น admin; ขาด/ไม่รู้จักผู้ใช้ผ่าน `requireUser` ได้ 401, role ไม่ตรงได้ 403; เจ้าของเท่านั้นที่แก้รายการ confirmed ที่ยังไม่เริ่ม ยกเลิกก่อนเริ่ม หรือเช็กอินของตน ส่วนรายละเอียดราย booking และ ICS ให้เจ้าของหรือ admin อ่านได้ ผู้ใช้ทั่วไปเข้า admin จาก UI จะเห็น Admins only | `apps/api/src/http.ts`, `routes/bookings.ts`, `routes/admin.ts` (ใน API), `apps/web/app/admin/layout.tsx`, `tests/integration/booking-changes-api.test.ts`, `bookings-api.test.ts`, `exports-api.test.ts`, `me-and-admin-api.test.ts` |
| เช็กอินและคืนห้อง | เจ้าของรายการ confirmed เช็กอินได้ตั้งแต่ 15 นาทีก่อนเริ่มถึง 15 นาทีหลังเริ่ม (รวมขอบเวลา) และทำได้ครั้งเดียว; เมื่อย้ายห้องหรือเวลาเริ่มจะต้องเช็กอินใหม่; job ทำงานทันทีแล้วทุก 60 วินาทีโดยค่าเริ่มต้น คืนห้องเมื่อเริ่มเกิน 15 นาทีและยังไม่เช็กอิน เปลี่ยนสถานะเป็น `released` พร้อม audit และแจ้งเจ้าของ ผู้ใช้เห็นประวัติ Released และห้องกลับมาว่าง | `apps/api/src/bookings/rules.ts`, `no-show.ts`, `pg-repository.ts` (ใน bookings), `apps/web/app/my-bookings/page.tsx`, `tests/unit/no-show-job.test.ts`, `tests/integration/booking-changes-api.test.ts`, `waitlist-notifications-api.test.ts`, `tests/contract/repository-contract.ts` |
| คิวรอ | เข้าคิวช่วงที่คนอื่นจองไว้เท่านั้น ห้ามคิวซ้ำในช่วงเดิม ห้องต้องเปิด/ไม่มี maintenance ทับ; เมื่อยกเลิก ย้าย หรือ release จะหา entry ที่ยังรอและช่วงที่ต้องการว่างทั้งหมด แจ้งคนแรกตามลำดับที่เข้าเงื่อนไข เปลี่ยนเป็น `notified` ผู้ใช้เห็นลำดับคิวและได้ notification พร้อมลิงก์ไปจองเอง | `apps/api/src/routes/me.ts`, `apps/api/src/bookings/waitlist.ts` (`offerFreedSlot`), `db/migrations/010_waitlist_entries.sql`, `011_notifications.sql`, `tests/integration/waitlist-notifications-api.test.ts`, `tests/e2e/booking-flows.spec.ts` |
| จองซ้ำ | daily/weekly 2–12 ครั้ง จองวันที่ว่างและรายงานเหตุผลของวันที่ชนหรือไม่ผ่านกฎเป็นรายวัน หากไม่มีวันว่างจะได้ 409; API รองรับ `dryRun` เพื่อดูผลก่อนโดยไม่มีการจอง | `apps/api/src/routes/bookings.ts` (`POST /bookings/series`), `apps/api/src/bookings/recurrence.ts`, `apps/web/components/SeriesReport.tsx`, `tests/integration/booking-changes-api.test.ts` |

## วิธีเปิดระบบและตรวจสอบ

ทำจาก root หลังเตรียม Node 24, pnpm 12.6.0 และ Docker Compose โดยอ้าง `README.md` และ scripts ใน `package.json`.

1. หากยังไม่มี `.env` ให้สร้างด้วย `cp .env.example .env` และตั้งค่ากับทีมโดยไม่เปิดเผยข้อมูลลับ ตัวแปรใน `.env.example` มี `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `DATABASE_URL`, `PORT`, `API_URL`, `DEMO_USER_ID`, `TZ`. ใช้เวลาสำนักงาน `Asia/Bangkok` สำหรับทั้ง web/API โดยเฉพาะการรัน local ที่ไม่ได้ใช้ Compose.
2. แบบ Docker ทั้งระบบ ใช้ `docker compose up --build` (API container รัน migration ก่อนเริ่ม server; DB มี healthcheck `pg_isready`).
3. แบบ local ใช้ `pnpm install`, `docker compose up -d db`, `pnpm db:migrate`, `pnpm dev` ตามลำดับ ถ้าใช้ DB อื่นต้องยืนยันเป้าหมายก่อน migrate.
4. ตรวจ `docker compose ps` สำหรับบริการใน Compose, `curl -f http://localhost:4000/health` ควรได้ status ok (ตรวจว่า API ตอบได้), `curl -f http://localhost:4000/rooms` ตรวจว่า query DB ได้ และเปิด `http://localhost:3000` ตรวจหน้าเว็บด้วย demo user. ใช้ log เฉพาะที่จำเป็นและปกปิดข้อมูลผู้ใช้

## การทดสอบและเกณฑ์เลือกตรวจเมื่อแก้ไข

| ชั้น | วิธีรัน / เงื่อนไข |
| --- | --- |
| TypeScript/build | `pnpm typecheck` ตรวจ apps และ tests; `pnpm build` ตรวจ web production build ตาม workspace scripts |
| Unit และ integration | `pnpm test` ใช้ `vitest.config.ts` (TZ Asia/Bangkok) รวม in-memory repository contract และ HTTP tests ผ่าน `tests/helpers/test-server.ts`; เจาะจงไฟล์ด้วย `pnpm exec vitest run tests/unit/booking-rules-api.test.ts` หรือ path integration ที่เกี่ยวข้อง |
| PostgreSQL contract | เตรียม DB test แยกที่ทิ้งได้ รัน `DATABASE_URL='<test-db-url>' pnpm db:migrate` แล้ว `TEST_DATABASE_URL='<test-db-url>' pnpm test:pg` (ตัวแปรสำหรับ test อ้างจาก `vitest.pg.config.ts` และ `tests/pg/pg-repository.test.ts`; ถ้าไม่ตั้งจะ skip) ใช้ `pnpm exec vitest run --config vitest.pg.config.ts` หากต้องตรวจ HTTP integration กับ PG ด้วย |
| E2E | เปิด stack พร้อม seed demo ที่แก้ไขข้อมูลได้ก่อน รัน `pnpm exec playwright install chromium` เมื่อยังไม่มี browser และ `pnpm test:e2e` ตาม `playwright.config.ts` (ค่าเริ่มต้น localhost:3000); มี test ยกเลิกใน `tests/e2e/booking.spec.ts` ที่ถูก skip อยู่ |

- แก้ UI, form หรือ calendar ให้ตรวจ web helpers, typecheck/build และ E2E บน flow นั้น รวมขนาดมือถือและผล success/error.
- แก้เวลา/availability/booking ให้ตรวจทั้ง `apps/web/lib/booking-rules.ts`, `apps/api/src/routes/bookings.ts` และ `apps/api/src/bookings/rules.ts` รวมการจองซ้ำ ย้ายห้อง maintenance จุดขอบเวลา และ timezone; รัน unit + integration + E2E ที่เกี่ยวข้อง
- แก้ permission, API contract หรือ field ให้ตรวจทั้ง `apps/web/lib/types.ts` และ `apps/api/src/bookings/types.ts`, server actions, routes; ตรวจกรณีเจ้าของ/ผู้อื่น/admin และ response 400/401/403/404/409 ตาม endpoint.
- แก้ persistence/schema ให้รักษา `Repository` และสอง implementation ให้สอดคล้องกัน ตรวจ migration บน DB ใหม่และ DB ที่มีข้อมูลเดิมด้วย migration ถัดไป พร้อม repository contract ทั้งสองแบบและ PG integration ที่เกี่ยวข้อง
- แก้ check-in/release/cancel/move/waitlist ให้ตรวจลำดับคิว สถานะ booking, notification, audit และผล retry/คำขอพร้อมกัน; ใช้ clock ที่ inject ผ่าน `createApp` หรือ job ใน test เมื่อทำได้
- แก้ exports ให้ตรวจสิทธิ์ ข้อมูล CSV/ICS และ escaping (รวม formula injection) ผ่าน `tests/unit/exports.test.ts` และ `tests/integration/exports-api.test.ts`.

## ข้อควรระวังเรื่องข้อมูลและการทำงานร่วมกัน

- ใช้ `.env.example` สำหรับชื่อ key เท่านั้น ไม่อ่านหรือแปะ `.env`, connection strings, passwords, tokens, ชื่อ/อีเมล/รายละเอียดการจองส่วนบุคคลลงคู่มือหรือผลการทำงาน ใช้ fixture และอ้าง path ต้นทาง
- `tests/helpers/pg.ts` ทำ `TRUNCATE ... CASCADE` ทุกครั้งที่ reset; ยืนยันว่า test database แยกจาก dev และ production ก่อนรัน แม้ `pnpm test` ก็ใช้ PG ได้หากมี `TEST_DATABASE_URL` ใน environment. E2E สร้างและแก้ข้อมูลจริงใน stack ที่ทดสอบ
- ระวัง `docker compose down -v` ซึ่งลบ volume `pgdata`; อย่าลบ DB/volume หรือแก้ migration ที่ deploy ไปแล้วโดยพลการ; seed 004/013 ใช้ข้อมูล demo และวันที่อิงวันรัน migration
- ตรวจผลกระทบของการเปลี่ยนแปลงจาก entry point ถึง DB, รักษา API compatibility และระบุ test ที่รัน/ไม่ได้รันจริง ไม่ commit/push หรือเพิ่ม dependency/Skill/Hook เว้นแต่เป็นส่วนของงานที่ได้รับมอบหมาย

## คำถามที่ยังต้องยืนยันกับทีม

1. ควรยึด slot 15 นาทีและระยะสูงสุด 3 ชั่วโมงของ API หรือกฎเดิมใน UI? `apps/web/lib/booking-rules.ts` ยังใช้ 30 นาที/4 ชั่วโมง (ทั้ง create/edit form) และรับ prefill ผ่าน `withOption`; API ปฏิเสธ 4 ชั่วโมงจริง
2. การจองต่อกันโดย end ของรายการก่อนเท่ากับ start ของรายการถัดไปควรทำได้หรือไม่? `apps/api/src/bookings/overlap.ts` ใช้ `<=` จึงถือว่าชน ขณะที่ SQL filter บางตัวใช้ `<`/`>` และ unit test ยังไม่มีกรณีปลายชนกันโดยตรง
3. จะรองรับการจองพร้อมกันหลาย request อย่างไร? POST ตรวจ overlap ก่อน INSERT แยกกัน และ schema ปัจจุบันไม่มี exclusion constraint สำหรับช่วงเวลาห้อง จึงยังต้องยืนยันนโยบายป้องกัน double booking และความสอดคล้องของ booking/audit/notification เมื่อขั้นตอนใดล้มเหลว
4. demo identity จะเปลี่ยนเป็น login/SSO และจำกัดการเปิดเผย booking อย่างไร? `/bookings` (list)/`users` อ่านได้โดยไม่ผ่าน `requireUser` แต่รายละเอียดราย booking มีการตรวจสิทธิ์ ซึ่งควรยืนยันก่อนใช้กับข้อมูลจริง
5. ต้องการ validation เวลา/จำนวนผู้เข้าร่วมที่สม่ำเสมอกันแค่ไหน (เช่น จองข้ามวัน, วินาทีที่ไม่ลง slot, จำนวนเป็นศูนย์หรือติดลบ)? POST เดิมตรวจเวลาและใช้ `Number` ต่างจาก PATCH/series ที่ใช้ `checkBookingTimes` และ `parseInteger`; POST/cancel ยังใช้ `Date.now()` ต่างจาก clock ที่ inject ได้
6. คิวรอควรรับประกันสิทธิ์จองหรือเพียงแจ้งให้แข่งขันจอง และควรแจ้งคนถัดไปเมื่อคนแรกไม่จองหรือไม่? โค้ดปัจจุบันแจ้งคนแรกที่เข้าเงื่อนไขและให้กดจองเอง ยังต้องยืนยันนโยบายต่อจากนั้น

อ้างคำสั่งและภาพรวมเพิ่มเติมใน `README.md` เมื่อพฤติกรรมขัดกันให้ตรวจ code + tests ที่เกี่ยวข้องและถามทีมก่อนเปลี่ยนกฎธุรกิจ
