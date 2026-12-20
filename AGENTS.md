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

ข้อความต่อไปนี้อธิบายพฤติกรรมปัจจุบันจาก source code และผลการรัน unit/integration tests ด้วย InMemoryRepository วันที่ 2026-12-20 (137 ผ่าน, 2 ข้าม) ตัวอย่างขอบเงื่อนไขที่ยังไม่มี Test ยืนยันและประเด็นนโยบายที่ยังไม่ตกลงระบุไว้ในหัวข้อคำถามด้านล่าง รอบนี้ยังไม่ได้รัน PostgreSQL contract หรือ E2E

| กฎ | เงื่อนไขและผลต่อผู้ใช้ | หลักฐาน |
| --- | --- | --- |
| เวลาและความจุ | employee/admin ใช้กฎ API เดียวกัน โดยตรวจเวลาที่ผ่านมา, end <= start, ชั่วโมงเปิด 08:00–18:00 ตามเวลาสำนักงาน, นาทีที่หาร 15 ลงตัว, ระยะสูงสุด 3 ชั่วโมง และความจุห้อง เช่น 10:15–11:45 หรือ 17:00–18:00 ผ่านการตรวจเวลา ส่วน 07:00–08:00, 09:00–12:30 หรือจำนวนเกินความจุได้ 400 ตามกรณีที่ Test ยืนยัน ส่วน UI ใช้ค่า slot และระยะสูงสุดต่างจาก API และการตรวจวินาที/จำนวนผู้เข้าร่วมยังมีข้อจำกัด (ดูคำถามด้านล่าง) | `apps/api/src/routes/bookings.ts` (`bookingsRouter`), `apps/api/src/bookings/rules.ts` (`checkBookingTimes`), `apps/web/lib/booking-rules.ts` (`validateBooking`), `tests/unit/booking-rules-api.test.ts`, `tests/integration/bookings-api.test.ts` |
| ห้องว่างและซ่อมบำรุง | ห้องปิดหรือเวลาชนกับ confirmed booking/maintenance จองไม่ได้ (409); รายการยกเลิกไม่นับเป็นเวลาที่จองอยู่ ห้องอื่นจองเวลาเดียวกันได้; admin สร้าง maintenance ทับ confirmed booking ไม่ได้ | `apps/api/src/routes/bookings.ts`, `routes/admin.ts` (ใน API), `apps/api/src/bookings/availability.ts`, `overlap.ts` (ใน bookings), `tests/integration/bookings-api.test.ts`, `booking-changes-api.test.ts`, `me-and-admin-api.test.ts` (ใน integration) |
| สิทธิ์ | `/admin` ต้องเป็น admin ขาด/ไม่รู้จักผู้ใช้ใน route ที่เรียก `requireUser` ได้ 401 และ role ไม่ตรงได้ 403 เจ้าของเท่านั้นที่แก้รายการ confirmed โดยเวลาเริ่มต้องยังไม่ผ่านและเช็กอินตามเงื่อนไข ผู้ใช้ที่เป็นเจ้าของหรือ admin อ่านรายละเอียดราย booking และ ICS ได้ ส่วน employee คนอื่นได้ 403 สำหรับการอ่านดังกล่าว การยกเลิกตรวจ `x-user-id` เทียบเจ้าของโดยตรง หากพบ booking แต่ ID ไม่ตรงหรือ header หายจะได้ 403 หากสถานะเป็น `cancelled` แล้วได้ 409 หากเวลาเริ่มน้อยกว่า `Date.now()` ได้ 400 โดย route นี้ไม่มีเงื่อนไขบังคับสถานะ `confirmed` และยอมรับเวลาเริ่มที่เท่ากับเวลาปัจจุบันตามเงื่อนไขใน source ผู้ใช้ทั่วไปเข้า admin จาก UI จะเห็น Admins only | `apps/api/src/http.ts` (`requireUser`, `requireAdmin`), `apps/api/src/routes/bookings.ts` (`bookingsRouter`), `apps/api/src/routes/admin.ts`, `apps/web/app/admin/layout.tsx`, `tests/integration/booking-changes-api.test.ts`, `bookings-api.test.ts`, `exports-api.test.ts`, `me-and-admin-api.test.ts` (ใน integration) |
| เช็กอินและคืนห้อง | เจ้าของรายการ confirmed เช็กอินได้ตั้งแต่ 15 นาทีก่อนเริ่มถึง 15 นาทีหลังเริ่ม (รวมขอบเวลา) และทำได้ครั้งเดียว; เมื่อย้ายห้องหรือเวลาเริ่มจะต้องเช็กอินใหม่; job ทำงานทันทีแล้วทุก 60 วินาทีโดยค่าเริ่มต้น คืนห้องเมื่อเริ่มเกิน 15 นาทีและยังไม่เช็กอิน เปลี่ยนสถานะเป็น `released` พร้อม audit และแจ้งเจ้าของ ผู้ใช้เห็นประวัติ Released และห้องกลับมาว่าง | `apps/api/src/bookings/rules.ts`, `no-show.ts`, `pg-repository.ts` (ใน bookings), `apps/web/app/my-bookings/page.tsx`, `tests/unit/no-show-job.test.ts`, `tests/integration/booking-changes-api.test.ts`, `waitlist-notifications-api.test.ts`, `tests/contract/repository-contract.ts` |
| คิวรอ | employee/admin เข้าคิวช่วงที่คนอื่นจองไว้ได้ (201) ห้องต้องเปิดและไม่มี maintenance ทับ การเข้าคิวช่วงว่าง ช่วงที่ตนเป็นผู้จอง หรือช่วงเดียวกับ entry ของตนที่ยัง `waiting` ได้ 409 เมื่อยกเลิก ย้าย หรือ release จะตรวจคิว `waiting` ของห้องที่เวลาทับช่วงที่คืนและยังไม่สิ้นสุด ตรวจว่าช่วงที่ต้องการว่างทั้งหมดจาก confirmed booking/maintenance แล้วแจ้งคนแรกที่เข้าเงื่อนไขตาม `createdAt` เปลี่ยนเป็น `notified` ผลจากปุ่ม Join waitlist แสดงลำดับตอนเข้าคิวสำเร็จ หน้า Waitlist แสดง `Waiting` หรือ `Slot is free` พร้อมปุ่มจองเมื่อได้รับแจ้ง ผู้รับ notification ต้องส่งคำขอจองเองและเห็นข้อความเมื่อโหลดข้อมูลใหม่ | `apps/api/src/routes/me.ts` (`meRouter`), `apps/api/src/bookings/waitlist.ts` (`offerFreedSlot`), `apps/web/app/actions.ts` (`joinWaitlistAction`), `apps/web/app/waitlist/page.tsx`, `apps/web/app/notifications/page.tsx`, `db/migrations/010_waitlist_entries.sql`, `011_notifications.sql`, `tests/integration/waitlist-notifications-api.test.ts`, `tests/e2e/booking-flows.spec.ts` (ยังไม่ได้รัน E2E รอบนี้) |
| จองซ้ำ | daily/weekly 2–12 ครั้ง จองวันที่ว่างและรายงานเหตุผลของวันที่ชนหรือไม่ผ่านกฎเป็นรายวัน หากไม่มีวันว่างจะได้ 409; API รองรับ `dryRun` เพื่อดูผลก่อนโดยไม่มีการจอง | `apps/api/src/routes/bookings.ts` (`POST /bookings/series`), `apps/api/src/bookings/recurrence.ts`, `apps/web/components/SeriesReport.tsx`, `tests/integration/booking-changes-api.test.ts` |

### Test cases ที่ตรวจพฤติกรรมสำคัญ

| กฎ | Test ที่ผ่านจริง (ชื่อใน source) |
| --- | --- |
| เวลาและความจุ | `tests/unit/booking-rules-api.test.ts` — `accepts a quarter-hour booking inside office hours`, `allows a booking that ends exactly at 18:00`; `tests/integration/bookings-api.test.ts` — `rejects bookings outside office hours`, `rejects bookings longer than 3 hours`, `rejects more attendees than the room fits` |
| ห้องว่างและ maintenance | `tests/integration/bookings-api.test.ts` — `rejects a booking that overlaps an existing one`, `allows the same time in a different room`, `ignores cancelled bookings when checking for overlaps`; `tests/integration/me-and-admin-api.test.ts` — `blocks bookings in that time and can be removed`, `refuses to block a time that confirmed bookings already use` |
| สิทธิ์ | `tests/integration/bookings-api.test.ts` — `cancels your own booking`, `does not let you cancel someone else's booking`; `tests/integration/booking-changes-api.test.ts` — `shows a booking to its owner and to admins only`, `only lets the owner change an upcoming, confirmed booking` |
| เช็กอินและคืนห้อง | `tests/unit/booking-rules-api.test.ts` — `is too early before 09:45, open until 10:15 and closed after`; `tests/integration/booking-changes-api.test.ts` — `opens 15 minutes before the start and closes 15 minutes after it`, `is closed once 15 minutes have passed`; `tests/integration/waitlist-notifications-api.test.ts` — `releases a booking nobody checked in to, tells the owner and the waitlist`, `keeps bookings that were checked in` |
| คิวรอ | `tests/integration/waitlist-notifications-api.test.ts` — `queues people for a taken slot in arrival order`, `refuses a free slot, your own slot and a second entry for the same slot`, `tells only the first person in line when the booking is cancelled`, `skips people whose slot is still taken by another booking` |

กรณีการยกเลิกที่มีคิวรอ `CancelButton.onCancel` → `cancelBookingAction` → `POST /bookings/:id/cancel` → `repo.setBookingStatus` (`cancelled`) → `recordAudit`/`repo.addAudit` → `offerFreedSlot` ซึ่งเรียก `repo.setWaitlistStatus` (`notified`) และ `repo.createNotification` เมื่อพบคิวที่ผ่านเงื่อนไข จากนั้น API ตอบ HTTP 200 เมื่อทำงานสำเร็จ และ Server Action เรียก `revalidatePath` เส้นทางปกติใช้ `PgRepository` จาก `apps/api/src/server.ts` ส่วน integration test ใช้ `InMemoryRepository` จาก `tests/helpers/test-server.ts` ทั้งสองเรียก route และ business logic เดียวกัน การเขียนสถานะและ audit/notification เป็นหลายคำสั่งแยกกันโดยยังไม่มี transaction ครอบคลุม flow นี้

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
| Unit และ integration | `pnpm test` ใช้ `vitest.config.ts` (TZ Asia/Bangkok) รวม in-memory repository contract และ HTTP tests ผ่าน `tests/helpers/test-server.ts` ก่อนรันแบบ fixture ให้ `unset TEST_DATABASE_URL DATABASE_URL` ใน shell ที่รัน Test (helper เลือก `InMemoryRepository` เมื่อไม่มี `TEST_DATABASE_URL`) เจาะจงไฟล์ด้วย `pnpm exec vitest run tests/unit/booking-rules-api.test.ts` หรือ path integration ที่เกี่ยวข้อง ใช้ dependency ที่เตรียมไว้และรักษา lockfile |
| PostgreSQL contract | เตรียม DB test แยกที่ทิ้งได้ รัน `DATABASE_URL='<test-db-url>' pnpm db:migrate` แล้ว `TEST_DATABASE_URL='<test-db-url>' pnpm test:pg` (ตัวแปรสำหรับ test อ้างจาก `vitest.pg.config.ts` และ `tests/pg/pg-repository.test.ts`; ถ้าไม่ตั้งจะ skip) ใช้ `pnpm exec vitest run --config vitest.pg.config.ts` หากต้องตรวจ HTTP integration กับ PG ด้วย |
| E2E | เปิด stack พร้อม seed demo ที่แก้ไขข้อมูลได้ก่อน รัน `pnpm exec playwright install chromium` เมื่อยังไม่มี browser และ `pnpm test:e2e` ตาม `playwright.config.ts` (ค่าเริ่มต้น localhost:3000); มี test ยกเลิกใน `tests/e2e/booking.spec.ts` ที่ถูก skip อยู่ |

### ผลการตรวจ Business Rules วันที่ 2026-12-20

ตรวจ `docker compose ps` พบ `web`, `api` และ PostgreSQL service `db` ทำงานอยู่ (port 3000, 4000 และ 5432 ตามลำดับ) Test รอบนี้ใช้ fixture ในหน่วยความจำหลัง unset ตัวแปรฐานข้อมูลทั้งสองตัวและไม่มีการ reset ฐานข้อมูล Compose ใช้ pnpm 12.6.0 กับ dependency ตาม lockfile เดิม

| คำสั่งที่รัน | ผล |
| --- | --- |
| `pnpm typecheck` | ผ่าน (exit 0) |
| `pnpm test --reporter=default --silent` | 20 ไฟล์ผ่าน, 137 tests ผ่าน, 0 ล้มเหลว, 2 ข้าม |
| `pnpm exec vitest run tests/unit/booking-rules-api.test.ts --reporter=verbose --silent` | 6 tests ผ่าน, 0 ล้มเหลว, 0 ข้าม |

Test ที่ข้ามใน `tests/integration/bookings-api.test.ts` คือ `allows back-to-back bookings` (รอข้อสรุปเรื่องช่วงคั่นการประชุม) และ `lets only one of two simultaneous requests book the same slot` (รอการป้องกัน double booking ระดับฐานข้อมูล) รอบนี้ไม่ได้รัน `pnpm test:pg`, `pnpm test:e2e` หรือ `pnpm build` การรันผ่านในหน่วยความจำยังต้องตรวจ PG/E2E แยกเมื่อมีงานที่เกี่ยวข้อง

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
2. การจองต่อกันโดย end ของรายการก่อนเท่ากับ start ของรายการถัดไปควรทำได้หรือไม่? `apps/api/src/bookings/overlap.ts` ใช้ `<=` จึงถือว่าชน ขณะที่ SQL filter บางตัวใช้ `<`/`>` และ integration test `allows back-to-back bookings` ถูก skip ระหว่างรอข้อสรุป
3. จะรองรับการจองพร้อมกันหลาย request อย่างไร? POST ตรวจ overlap ก่อน INSERT แยกกัน และ schema ปัจจุบันไม่มี exclusion constraint สำหรับช่วงเวลาห้อง ส่วนการยกเลิกและแจ้งคิวรอเขียนสถานะ, audit และ notification แยกกัน จึงยังต้องยืนยันนโยบายป้องกัน double booking, atomicity และผล retry เมื่อขั้นตอนใดล้มเหลว Test `lets only one of two simultaneous requests book the same slot` ถูก skip และยังไม่มี Test สำหรับ cancel/audit/waitlist/notification ที่ล้มเหลวกลางทางหรือทำงานพร้อมกันทั้ง flow
4. demo identity จะเปลี่ยนเป็น login/SSO และจำกัดการเปิดเผย booking อย่างไร? `/bookings` (list)/`users` อ่านได้โดยไม่ผ่าน `requireUser` แต่รายละเอียดราย booking มีการตรวจสิทธิ์ ซึ่งควรยืนยันก่อนใช้กับข้อมูลจริง
5. ต้องการ validation เวลา/จำนวนผู้เข้าร่วมที่สม่ำเสมอกันแค่ไหน (เช่น จองข้ามวัน, วินาทีที่ไม่ลง slot, จำนวนเป็นศูนย์หรือติดลบ)? POST เดิมตรวจเวลาและใช้ `Number` ต่างจาก PATCH/series ที่ใช้ `checkBookingTimes` และ `parseInteger`; POST/cancel ยังใช้ `Date.now()` ต่างจาก clock ที่ inject ได้
6. คิวรอควรรับประกันสิทธิ์จองหรือเพียงแจ้งให้แข่งขันจอง ควรแจ้งคนถัดไปเมื่อคนแรกไม่จองหรือแสดงลำดับคิวปัจจุบันหรือไม่? โค้ดปัจจุบันแจ้งคนแรกที่เข้าเงื่อนไขและให้กดจองเอง ลำดับที่แสดงเป็นค่าจากตอนเข้าคิวสำเร็จ In-memory กำหนด `createdAt` ของคิวให้ต่างกัน ส่วน PostgreSQL เรียงด้วย `created_at` เพียงอย่างเดียว จึงต้องยืนยันนโยบายเมื่อเวลาที่เข้าคิวเท่ากันด้วย
7. การยกเลิกควรบังคับสถานะเดิมเป็น `confirmed` หรือไม่ และควรอนุญาตที่เวลาเริ่มพอดีหรือให้ปฏิเสธ? Cancel endpoint ปัจจุบันตรวจสถานะ `cancelled` และเวลาเริ่ม `< Date.now()` เท่านั้น รวมถึงควรใช้ `requireUser` เพื่อให้กรณี header หายหรือผู้ใช้ไม่รู้จักตอบ 401 เช่นเดียวกับ route อื่นหรือไม่ กรณีเหล่านี้ยังไม่มี Test ยืนยันโดยตรง

อ้างคำสั่งและภาพรวมเพิ่มเติมใน `README.md` เมื่อพฤติกรรมขัดกันให้ตรวจ code + tests ที่เกี่ยวข้องและถามทีมก่อนเปลี่ยนกฎธุรกิจ
