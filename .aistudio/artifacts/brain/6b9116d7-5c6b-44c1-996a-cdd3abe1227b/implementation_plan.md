# แผนปรับโฉม Sidebar ลอยทับพร้อมฉากหลังเบลอสไตล์ iOS (Floating Overlay Sidebar)

เปลี่ยนพฤติกรรมแถบเมนูซ้าย (`Sidebar`) บนหน้าจอคอมพิวเตอร์ จากเดิมที่กางออกแล้วดันเนื้อหาด้านขวาให้หดตัว (Layout Reflow) มาเป็น **แผงกระจกฝ้าลอยทับด้านบน (Floating Glass Overlay)** พร้อม **ฉากหลังเบลอโปร่งใสเบาๆ สไตล์ iOS** ที่คลุมพื้นที่ฝั่งขวาและแถบด้านบนโดยที่หน้าจอหลักไม่ขยับแม้แต่พิกเซลเดียว

---

## User Review & Critical Decisions

> [!IMPORTANT]
> สรุปแนวทางที่ยืนยันตามความต้องการของคุณ และขอบเขตการปรับแก้ที่จะไม่กระทบ Logic ข้อมูลของระบบ:

- **Confirmed Decision 1 (ระดับความเบลอของฉากหลัง)**: ใช้ฉากหลังเบลอแบบโปร่งใสบางเบา (`backdrop-blur-[3px]` พร้อมสีขาวอมฟ้าลาเวนเดอร์จางๆ `bg-slate-900/10`) เพื่อให้ตัวหนังสือและการ์ดด้านหลังดูนุ่มลงและขับให้ Sidebar เด่นขึ้นโดยไม่มืดทึบ
- **Confirmed Decision 2 (ขอบเขตพื้นที่เบลอ)**: ฉากหลังเบลอจะคลุมพื้นที่ฝั่งขวาทั้งหมด **รวมถึงแถบ Navbar ด้านบน** (`z-30`) โดยมีเพียงแผง Sidebar (`z-40`) ที่ลอยคมชัดอยู่ชั้นบนสุด และยังคงอยู่ใต้หน้าต่าง Modal ป๊อปอัป (`z-50`) ตามลำดับชั้นปกติ
- **Confirmed Decision 3 (จังหวะการกางและหุบเมนู)**:
  - **หน่วงเวลาก่อนกางเล็กน้อย (~90ms Hover Intent)**: ป้องกันเวลาเลื่อนเมาส์เฉี่ยวขอบซ้ายโดยไม่ได้ตั้งใจแล้วหน้าจอกระพริบเบลอ
  - **หุบทันทีเมื่อคลิกเลือกเมนู**: เมื่อคลิกเปลี่ยนหน้าหรือกดเปิดหน้าต่างตั้งค่าใดๆ ใน Sidebar เมนูจะหุบกลับและเคลียร์ฉากเบลอทันทีเพื่อให้เข้าใช้งานหน้าหลักได้ต่อเนื่อง

---

## 1. Overview & Core Concept

- **What It Does**: ล็อกความกว้างที่จองไว้ในโครงหน้าจอหลักด้านซ้ายให้คงที่ที่ `74px` ตลอดเวลา ส่วนตัวแผง Sidebar จริงจะลอยทับ (`fixed`) เมื่อกางออกที่ความกว้าง `268px` พร้อมแสดงม่านเบลอโปร่งใสคลุมพื้นที่ทำงานฝั่งขวาทั้งหมด
- **Target Audience / Persona**: ทีมตัดต่อและผู้ดูแลคลังฟุตเทจที่สลับหน้าไปมาระหว่างตารางฟุตเทจ, หน้าหั่นคลิป และหน้าจัด 5 อันดับบ่อยๆ บนจอคอมพิวเตอร์
- **Key Value**:
  - **หน้าจอขวาไม่กระตุกหรือบีบตัว**: ตารางและการ์ดไม่ต้องคำนวณความกว้างใหม่ (Zero Layout Reflow) เวลาเอาเมาส์ชี้เมนู
  - **ลื่นไหลระดับ 60fps**: แอนิเมชันทำงานเฉพาะบนชั้น Overlay ด้านบน ไม่กระทบ DOM ของตารางข้อมูลขนาดใหญ่ด้านขวา
  - **โฟกัสสายตาแบบ iOS / iPadOS**: ม่านกระจกฝ้าบางๆ ช่วยพักสายตาจากตารางที่แน่นขนัดมาโฟกัสที่เมนูนำทางได้อย่างเป็นธรรมชาติ

---

## 2. User Experience & Visual Design

- **Key User Flows**:
  1. **สถานะปกติ (Collapsed State — 74px)**: แถบเมนูซ้ายแสดงเฉพาะไอคอนตรงกลางในพื้นที่ `74px` พื้นที่ทำงานด้านขวาและแถบ Navbar แสดงผลคมชัด 100%
  2. **เลื่อนเมาส์แช่ที่ Sidebar (Hover Intent — 90ms)**: เมื่อเมาส์วางบน Sidebar เกิน 90 มิลลิวินาที แผงเมนูจะกางออกอย่างนุ่มนวลเป็น `268px` ลอยทับเหนือพื้นที่ด้านขวา พร้อมม่านเบลอใส (`backdrop-blur-[3px]`) ค่อยๆ เฟดขึ้นมาคลุมฝั่งขวาและ Navbar
  3. **คลิกเลือกเมนูหรือเลื่อนเมาส์ออก (Instant Collapse)**: ทันทีที่คลิกเปลี่ยนแท็บ (เช่น ไปหน้าคลังฟุตเทจ) หรือคลิกเปิดป๊อปอัปตั้งค่า หรือเลื่อนเมาส์ออกจากแผงเมนู แผง Sidebar จะหุบกลับเป็น `74px` และม่านเบลอจะจางหายไปทันที
- **Visual Identity & Theme**:
  - *Aesthetic Direction*: iOS / iPadOS Floating Glass Sheet
  - *Color Palette & Mood*:
    - **Floating Sidebar Surface**: กระจกฝ้าขาวสว่างเมื่อกางออก (`bg-white/92 backdrop-blur-2xl border-r border-white/95`) พร้อมเงาพาสเทลนุ่มลึก (`shadow-[14px_0_40px_-10px_rgba(99,102,241,0.22)]`) เพื่อแยกชั้นออกจากพื้นหลังอย่างชัดเจน
    - **iOS Backdrop Scrim**: ฟิล์มโปร่งแสงสีครามจางๆ (`bg-indigo-950/10 backdrop-blur-[3px]`) ที่ไม่ทำให้หน้าจอดูมืดแต่เบลอรายละเอียดด้านหลังอย่างละมุน
- **Interactive Feedback & Motion**:
  - ใช้ Spring Physics เดิมที่นุ่มนวล (`stiffness: 340, damping: 30`) สำหรับการกางความกว้างจาก `74px` → `268px`
  - ม่านเบลอด้านหลังใช้ `AnimatePresence` เฟด `opacity: 0 → 1` ภายใน `160ms`

---

## 3. Key Product Decisions & Trade-Offs

- **Decision 1: Fixed 74px Layout Footprint + Fixed Floating Panel**
  - *Chosen Approach*: สร้างกล่องจองพื้นที่ความกว้างคงที่ `w-[74px] shrink-0` ใน Flex Layout หลัก ส่วนตัว `<motion.aside>` ให้เป็น `fixed top-0 left-0 h-dvh z-40`
  - *Why*: ทำให้พื้นที่ฝั่งขวา (`Main Viewport`) มีความกว้างคงที่ 100% ตลอดเวลา ไม่มีการขยับของการ์ดหรือตารางแม้แต่น้อยเวลา Sidebar กางออก
  - *Alternatives Considered*: การให้ Sidebar เป็น `relative` แล้วใช้负 margin ตอนกางออก ซึ่งเสี่ยงต่อการเกิด layout jitter ในบางเบราว์เซอร์
- **Decision 2: 90ms Hover Intent Delay + Auto-Collapse on Click**
  - *Chosen Approach*: ใช้ `setTimeout` 90ms เมื่อ `onMouseEnter` (และยกเลิกทันทีเมื่อ `onMouseLeave`) พร้อมผูกฟังก์ชัน `collapseSidebar()` เข้ากับปุ่มเมนูทุกปุ่มใน Sidebar
  - *Why*: เวลาผู้ใช้เลื่อนเมาส์ไปกดปุ่มมุมซ้ายบนของตารางหรือ Navbar จะไม่เผลอไปสะกิดให้หน้าจอเบลอโดยไม่ตั้งใจ และเมื่อคลิกเลือกเมนูแล้วไม่ต้องเสียเวลาขยับเมาส์หนีเพื่อให้ฉากเบลอหายไป

---

## 4. Technical Architecture & Data Strategy *(Technical Reference)*

- **Architecture & Layer Stacking Diagram**:

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Root Flex Container (h-dvh w-screen overflow-hidden)                    │
│                                                                         │
│  ┌──────────────────┐  ┌──────────────────────────────────────────────┐ │
│  │ Static Spacer    │  │ Main Viewport Container (flex-1, fixed width)│ │
│  │ (74px width,     │  │  ├─ PWAUpdateBanner / OfflineIndicator       │ │
│  │  hidden md:block)│  │  ├─ Navbar (Sticky top)                      │ │
│  └──────────────────┘  │  └─ Scrollable Workspace (<main>)            │ │
│                        └──────────────────────────────────────────────┘ │
│                                                                         │
│  [Layer z-30: iOS Frosted Backdrop Scrim (AnimatePresence)]             │
│   └─ fixed inset-0 bg-indigo-950/10 backdrop-blur-[3px]                 │
│      (Covers Main Viewport + Navbar when Sidebar is expanded)           │
│                                                                         │
│  [Layer z-40: Floating Sidebar Panel (<motion.aside>)]                  │
│   └─ fixed top-0 left-0 h-dvh (74px collapsed ──► 268px expanded)       │
│                                                                         │
│  [Layer z-50: Global Modals & Popovers]                                 │
└─────────────────────────────────────────────────────────────────────────┘
```

- **Interactive Component & State Mapping**:
  - **Hover Intent Timer (`useRef<number | null>`)**:
    - `handleMouseEnter`: ตั้งเวลา `90ms` ก่อนเปลี่ยน `isHovered = true`
    - `handleMouseLeave`: ล้าง timer ทันทีและตั้ง `isHovered = false`
  - **Action Click Handler**:
    - เมื่อคลิกเลือกแท็บ (`setActiveTab`) หรือคลิกปุ่มตั้งค่าด้านล่าง (`setIsThreeTierManagerOpen`, `setIsClearClipsModalOpen`, `setIsAuthModalOpen`, `setIsSyncCenterModalOpen`) จะเรียก `handleCollapseImmediate()` เพื่อล้าง timer และหุบ Sidebar พร้อมปิดฉากเบลอทันที
  - **Backdrop Click Dismiss**:
    - หากคลิกที่พื้นที่ม่านเบลอ (`z-30`) ด้านนอก Sidebar จะสั่งหุบ Sidebar ทันทีเช่นกัน (รองรับจอทัชสกรีนโน้ตบุ๊ก/แท็บเล็ตแนวนอน)
