# 🍛 CRMA Food Express | ระบบสั่งและจัดส่งอาหาร โรงเรียนนายร้อยพระจุลจอมเกล้า (จปร.)

🌐 **เข้าใช้งานเว็บไซต์ออนไลน์ (Live Website):** [https://newfood-film.vercel.app](https://newfood-film.vercel.app)

- **หน้าร้าน & กระดานติดตามการจัดส่งอาหาร รร.จปร.:** [https://newfood-film.vercel.app](https://newfood-film.vercel.app)
- **หน้า Workshop 5 (Database Live Tasks - `/tasks`):** [https://newfood-film.vercel.app/tasks](https://newfood-film.vercel.app/tasks)
- **หน้า Workshop 6 (Protected User Dashboard - `/dashboard`):** [https://newfood-film.vercel.app/dashboard](https://newfood-film.vercel.app/dashboard)
- **หน้าเข้าสู่ระบบ (`/login`):** [https://newfood-film.vercel.app/login](https://newfood-film.vercel.app/login)
- **หน้าสมัครสมาชิก (`/register`):** [https://newfood-film.vercel.app/register](https://newfood-film.vercel.app/register)
- **แผนผังเว็บไซต์ (Sitemap XML):** [https://newfood-film.vercel.app/sitemap.xml](https://newfood-film.vercel.app/sitemap.xml)

---

## 📌 รายละเอียดโครงการ (CRMA Food Delivery)
บริการสั่งและจัดส่งอาหารด่วนภายในพื้นที่ **โรงเรียนนายร้อยพระจุลจอมเกล้า (รร.จปร.) เขาชะโงก จ.นครนายก** รองรับการจัดส่งถึง:
- กองพันนักเรียนนายร้อยที่ 1 – 4 (กรมนักเรียนนายร้อย)
- อาคารเรียนส่วนการศึกษา (ตึกเรียนรวม)
- กองบัญชาการโรงเรียนนายร้อย จปร. (บก.รร.จปร.)
- โรงพยาบาลโรงเรียนนายร้อย จปร. (รพ.รร.จปร.)
- สโมสรนายทหารสัญญาบัตร และอ่างเก็บน้ำห้วยปรือ

---

## 🛠️ เทคโนโลยีที่ใช้พัฒนา (Workshop 5 & Workshop 6)
1. **Next.js 15 (App Router & Server Actions)**: จัดการข้อมูลแบบ Server-Side CRUD พร้อม `revalidatePath`
2. **Prisma ORM & Relational Database**:
   - `model Task`: จัดเก็บรายการสั่งอาหาร ร้านอาหาร จุดจัดส่งใน รร.จปร. และสถานะการจัดส่ง (`isDone`)
   - `model ChatMessage`: ระบบแชทพูดคุยสดระหว่าง **ผู้ส่งอาหาร (ไรเดอร์ จปร.)** และ **ผู้รับอาหาร (นักเรียนนายร้อย / บุคลากร)** เชื่อมด้วย Foreign Key (`taskId`)
   - `model User`: ระบบสมาชิกแยกตามระดับสิทธิ์ (`MEMBER`, `RIDER`, `ADMIN`)
3. **Authentication & Security (`bcryptjs` & Next.js Middleware)**:
   - เข้ารหัสรหัสผ่านทางเดียวด้วย `bcrypt.hash(password, 10)` และตรวจสอบด้วย `bcrypt.compare()`
   - ป้องกันการเข้าถึงหน้า `/dashboard` ด้วย Next.js Middleware (`src/middleware.ts`)
