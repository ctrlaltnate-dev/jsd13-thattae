# 🌿 สรุปสถาปัตยกรรมและกระบวนการทำงานทางเทคนิค (Technical Architecture & Workflow)
### โครงการ "ธาตุแท้" (That Tae) — Thai 4-Element Cooking Kit & Health Cuisine Platform
> **เอกสารอ้างอิงหลักสำหรับเตรียมสไลด์นำเสนอ (Slide Preparation Master Guide)**  
> **หมวดการนำเสนอ:** กระบวนการทำงาน (Technical Process & Problem Solving)  
> **ผู้นำเสนอ:** Nat (Frontend) และ Nate (Backend & Collaboration)  
> **จุดเน้น:** อธิบายเป็นโฟลว์ขั้นตอน (Step-by-Step Flow) ควบคู่กับแผนผังลำดับ (Sequence & Flowchart Diagrams)

---

## 📌 สารบัญโฟลว์กระบวนการทำงาน
1. [โฟลว์กระบวนการทำงานและการประสานงานในทีม (Agile Collaboration Flow)](#1-โฟลว์กระบวนการทำงานและการประสานงานในทีม-agile-collaboration-flow)
2. [โฟลว์สถาปัตยกรรมระบบภาพรวม (Full-Stack Request-Response Lifecycle Flow)](#2-โฟลว์สถาปัตยกรรมระบบภาพรวม-full-stack-request-response-lifecycle-flow)
3. [โฟลว์เจาะลึกสถาปัตยกรรมฝั่งหน้าบ้าน (Frontend Technical Deep-Dive Flow — Nat)](#3-โฟลว์เจาะลึกสถาปัตยกรรมฝั่งหน้าบ้าน-frontend-technical-deep-dive-flow--nat)
   - 3.1 [โฟลว์วงจรชีวิต State & Provider Layer](#31-โฟลว์วงจรชีวิต-state--provider-layer)
   - 3.2 [แผนผังลำดับระบบตะกร้าสินค้าแบบไฮบริด (Hybrid Cart `useCartSync` Sequence)](#32-แผนผังลำดับระบบตะกร้าสินค้าแบบไฮบริด-hybrid-cart-usecartsync-sequence)
   - 3.3 [แผนผังลำดับแบบประเมินธาตุเจ้าเรือน (Element Quiz & Auto-Filter Flow)](#33-แผนผังลำดับแบบประเมินธาตุเจ้าเรือน-element-quiz--auto-filter-flow)
   - 3.4 [แผนผังลำดับระบบสุ่มเมนู Bento (Menu Randomizer Flow)](#34-แผนผังลำดับระบบสุ่มเมนู-bento-menu-randomizer-flow)
4. [โฟลว์เจาะลึกสถาปัตยกรรมฝั่งหลังบ้าน (Backend Technical Deep-Dive Flow — Nate)](#4-โฟลว์เจาะลึกสถาปัตยกรรมฝั่งหลังบ้าน-backend-technical-deep-dive-flow--nate)
   - 4.1 [โฟลว์การประมวลผลคำขอ Express 5.x Pipeline](#41-โฟลว์การประมวลผลคำขอ-express-5x-pipeline)
   - 4.2 [แผนผังลำดับระบบจัดเก็บและสตรีมรูปภาพ MongoDB GridFS](#42-แผนผังลำดับระบบจัดเก็บและสตรีมรูปภาพ-mongodb-gridfs)
   - 4.3 [แผนผังลำดับการสั่งซื้อและตัดสต็อก 7 ขั้นตอน (7-Step Atomic Checkout Flow)](#43-แผนผังลำดับการสั่งซื้อและตัดสต็อก-7-ขั้นตอน-7-step-atomic-checkout-flow)
   - 4.4 [โฟลว์การตรวจสอบและบันทึกประวัติ (Audit Logging Plugin Flow)](#44-โฟลว์การตรวจสอบและบันทึกประวัติ-audit-logging-plugin-flow)
5. [โฟลว์ระบบปัญญาประดิษฐ์ Server-Side RAG AI Advisor (Gemini API)](#5-โฟลว์ระบบปัญญาประดิษฐ์-server-side-rag-ai-advisor-gemini-api)
   - 5.1 [แผนผังลำดับที่ 1: การเตรียมคลังความรู้เวกเตอร์ (Offline Indexing Flow)](#51-แผนผังลำดับที่-1-การเตรียมคลังความรู้เวกเตอร์-offline-indexing-flow)
   - 5.2 [แผนผังลำดับที่ 2: การตอบคำถามและการใช้เหตุผลสด (Runtime Retrieval & Generation Flow)](#52-แผนผังลำดับที่-2-การตอบคำถามและการใช้เหตุผลสด-runtime-retrieval--generation-flow)
   - 5.3 [แผนผังลำดับการแยกสิทธิ์ 3 ระดับ (3-Tier Role-Based Security Flow)](#53-แผนผังลำดับการแยกสิทธิ์-3-ระดับ-3-tier-role-based-security-flow)
6. [โฟลว์สรุปการแก้ปัญหาทางเทคนิคสำคัญ (Technical Problem Solving Flows)](#6-โฟลว์สรุปการแก้ปัญหาทางเทคนิคสำคัญ-technical-problem-solving-flows)

---

## 1. โฟลว์กระบวนการทำงานและการประสานงานในทีม (Agile Collaboration Flow)

ทีมพัฒนาใช้กระบวนการทำงานแบบ **Iterative Agile / Scrum** โดยเชื่อมต่อเครื่องมือสื่อสาร การจัดการงาน และระบบควบคุมเวอร์ชันเข้าด้วยกันเป็นกระบวนการแบบปิด (Closed-loop Lifecycle):

```mermaid
sequenceDiagram
    autonumber
    actor Team as สมาชิกในทีม (5 คน)
    participant Trello as Trello (Kanban Board)
    participant Discord as Discord (#api-contracts / Voice)
    participant Git as GitHub (Feature Branch / PR)
    participant CI as Smoke Test & Review
    participant Prod as Deployment (Vercel / Render)

    Note over Team,Trello: Phase 1: Planning & Task Breakdown
    Team->>Trello: 1. แตก User Story เป็นการ์ดงาน (กำหนด Acceptance Criteria & DoD)
    Team->>Trello: 2. ดึงการ์ดเข้าคอลัมน์ Sprint Backlog -> In Progress

    Note over Team,Discord: Phase 2: Design & API Alignment
    Team->>Discord: 3. เข้าห้องเสียง Daily Standup (15 นาทีทุกเช้า: อัปเดตงาน & Blocker)
    Team->>Discord: 4. ห้อง #api-contracts: ตกลง JSON Schema (Req/Res Body) ก่อนเริ่มโค้ด

    Note over Team,Git: Phase 3: Development & Code Quality
    Team->>Git: 5. แตกกิ่ง feature/xxx พัฒนาตามสัญญา API
    Team->>Git: 6. เปิด Pull Request (PR) เมื่อทำตามเกณฑ์ DoD ครบ
    Git-->>Discord: 7. Webhook แจ้งเตือนเพื่อนร่วมทีมในห้อง #github-alerts

    Note over Team,CI: Phase 4: Peer Review & Integration QA
    Team->>CI: 8. สมาชิกร่วมตรวจสอบโค้ด (Peer Code Review) + รัน Smoke Test
    Team->>Trello: 9. ย้ายการ์ดเข้าสู่คอลัมน์ Code Review -> QA Testing
    CI-->>Git: 10. Approve & Merge เข้าสู่ branch main

    Note over Git,Prod: Phase 5: Continuous Deployment
    Git->>Prod: 11. Auto-deploy ขึ้น Vercel (Client) และ Render (Server)
    Team->>Trello: 12. ย้ายการ์ดสู่คอลัมน์ "Done" (เสร็จสมบูรณ์)
```

### รายละเอียดแต่ละขั้นตอนของโฟลว์:
* **Step 1-2 (Trello Management):** มี 6 คอลัมน์ชัดเจน (`Product Backlog`, `Sprint Backlog`, `In Progress`, `Code Review`, `QA`, `Done`) แต่ละการ์ดระบุผู้รับผิดชอบ ป้ายสีโมดูล และ Checklist ตรวจรับ
* **Step 3-4 (Discord Synchronization):** หัวใจสำคัญคือ **`#api-contracts`** ทำให้ Frontend กับ Backend เห็นพ้องเรื่องชื่อฟิลด์ (เช่น `productId`, `dominantElement`, `recipe`) ก่อนเขียนโค้ดจริง ลดข้อผิดพลาด Type Mismatch 100%
* **Step 5-7 (Git Flow & Alerts):** สื่อสารผ่าน Webhook อัตโนมัติ ทำให้คนในทีมไม่ต้องคอยทวงถามสถานะ PR
* **Step 8-12 (Review to Production):** ตรวจสอบจนแน่ใจว่าไม่มี Console Error และสามารถเชื่อมต่อ HTTPS ระหว่าง Vercel กับ Render ได้สมบูรณ์

---

## 2. โฟลว์สถาปัตยกรรมระบบภาพรวม (Full-Stack Request-Response Lifecycle Flow)

แผนผังลำดับแสดงการเดินทางของข้อมูลตั้งแต่ฝั่งผู้ใช้งาน (Browser) ผ่าน API Gateway, Express Server, Security Guard, MongoDB Atlas จนถึงภายนอก (Gemini AI & Stripe):

```mermaid
sequenceDiagram
    autonumber
    actor User as ผู้ใช้งาน / เบราว์เซอร์
    participant Client as React 19 Frontend (Vercel)
    participant Gateway as Express Gateway (CORS / Cookies / JSON)
    participant AuthGuard as Auth & Role Middleware
    participant Controller as Feature Routes & Controllers
    participant DB as MongoDB Atlas (Data & GridFS)
    participant External as Cloud Services (Gemini / Stripe)

    User->>Client: 1. มีการกระทำบนหน้าเว็บ (คลิก, สั่งซื้อ, แชท AI)
    Client->>Client: 2. Context ตรวจสอบแคช / อัปเดต Optimistic UI ทันที
    Client->>Gateway: 3. ส่ง HTTP REST Request (แนบ JWT Cookie / Bearer Header)
    
    Gateway->>Gateway: 4. ตรวจสอบ CORS Whitelist & แปลง Cookie / JSON Payload
    Gateway->>AuthGuard: 5. ส่งผ่านไปยังด่านตรวจสอบสิทธิ์ (Middleware Guard)
    
    alt ต้องใช้สิทธิ์ล็อกอิน (เช่น /cart, /checkout, /advisor/chat)
        AuthGuard->>AuthGuard: 6. ตรวจถอดรหัส JWT Token (Verify Signature & Expiry)
        alt Token ไม่ถูกต้อง / หมดอายุ
            AuthGuard-->>Client: 401 Unauthorized (แจ้งให้ล็อกอินใหม่)
        end
    end

    AuthGuard->>Controller: 7. ส่งคำขอพร้อม Object req.user เข้าสู่ Controller
    
    alt บริการทั่วไป (Products / Cart / Orders)
        Controller->>DB: 8. ดำเนินการคำสั่ง Mongoose CRUD / Atomic Update
        DB-->>Controller: 9. ส่งคืนผลลัพธ์ Document / Chunks
    else บริการ AI Advisor (RAG)
        Controller->>DB: 8.1 ทำ Vector Search ใน collection advisorchunks
        DB-->>Controller: 8.2 ส่งคืน Knowledge Chunks ที่ตรงความหมาย
        Controller->>External: 8.3 ส่ง Context + Prompt เข้า Gemini 3.5 Flash Lite
        External-->>Controller: 8.4 ส่งคืนคำตอบ JSON ตาม Schema
    else บริการชำระเงิน (Stripe)
        Controller->>External: 8.5 สร้าง Stripe Checkout Session
        External-->>Controller: 8.6 ส่งคืน Checkout URL
    end

    Controller-->>Client: 10. ส่ง JSON Response + HTTP Cache Headers กลับสู่หน้าบ้าน
    Client->>Client: 11. อัปเดต React Context State + แจ้งเตือน Toast Notification
    Client-->>User: 12. หน้าจอแสดงผลลัพธ์ลื่นไหล สวยงาม และแม่นยำ
```

---

## 3. โฟลว์เจาะลึกสถาปัตยกรรมฝั่งหน้าบ้าน (Frontend Technical Deep-Dive Flow — Nat)

### 3.1 โฟลว์วงจรชีวิต State & Provider Layer

แอปพลิเคชันจัดลำดับการกระจายข้อมูลแบบ Cascade จากบนลงล่าง (Top-Down Data Cascading) เพื่อให้ทุก Component มีข้อมูลพร้อมใช้งานเสมอ:

```mermaid
flowchart TD
    Start([1. เริ่มต้นโหลดเว็บ main.jsx]) --> AppRouter[2. createBrowserRouter: Data Router Engine]
    
    subgraph ProviderLayer ["Provider Hierarchy (Top-Down Context Flow)"]
        AppRouter --> AuthP["3. AuthProvider\n- ตรวจสอบ Token จาก Cookie / localStorage\n- กำหนด currentUser, role (user/admin)"]
        AuthP --> ProdP["4. ProductsProvider\n- ดึงข้อมูลเมนู & แคชลง State\n- เตรียมฟังก์ชันค้นหา getProductById"]
        ProdP --> ToastP["5. ToastProvider\n- จัดเตรียมฟังก์ชัน triggerToast แจ้งเตือน"]
        ToastP --> StripeP["6. Stripe Elements Provider\n- โหลด SDK ชำระเงิน"]
    end

    subgraph ShellAndPages ["Global Layout Shell & Dynamic Routing"]
        StripeP --> LayoutShell["7. Layout Shell (Navbar, CartGuide, AIWidget, Footer)"]
        LayoutShell --> DynamicNav["8. Navbar ปรับเปลี่ยนเมนูตาม Role อัตโนมัติ"]
        LayoutShell --> PagesOutlet["9. Pages Outlet Rendering"]
        
        PagesOutlet --> PageHome["Home.jsx"]
        PagesOutlet --> PageQuiz["ElementQuizPage.jsx"]
        PagesOutlet --> PageMenu["MenuOverview.jsx (Bento Grid)"]
        PagesOutlet --> PageCart["Cart.jsx & CheckoutPage.jsx"]
        PagesOutlet --> PageAdmin["AdminDashboard.jsx (Protected)"]
    end
```

---

### 3.2 แผนผังลำดับระบบตะกร้าสินค้าแบบไฮบริด (Hybrid Cart `useCartSync` Sequence)

นี่คือฟังก์ชันไฮไลท์ที่แก้ปัญหาความไม่ต่อเนื่องในการซื้อสินค้า โดยจัดการสลับโหมดระหว่าง **Guest Cookie** กับ **MongoDB Database** อัตโนมัติ:

```mermaid
sequenceDiagram
    autonumber
    actor Customer as ลูกค้า
    participant UI as หน้าร้าน / ตะกร้า (Cart Component)
    participant Hook as Custom Hook (useCartSync.js)
    participant Cookie as Browser Cookie (Guest Cart)
    participant API as Backend API (/api/v2/cart)
    participant DB as MongoDB Atlas (carts collection)

    Note over Customer,Cookie: กรณีที่ 1: ผู้ใช้ยังไม่ล็อกอิน (Guest Shopping)
    Customer->>UI: 1. กด "เพิ่มชุด Cooking Kit ลงตะกร้า"
    UI->>Hook: 2. เรียก addItem(productId, qty)
    Hook->>UI: 3. อัปเดต State ตะกร้าบนหน้าจอทันที (Optimistic UI)
    Hook->>Cookie: 4. บันทึกรายการลงในคุกกี้ that_tae_guest_cart

    Note over Customer,DB: กรณีที่ 2: ผู้ใช้ทำการล็อกอินเข้าสู่ระบบ (Cart Auto-Merge)
    Customer->>UI: 5. ทำการ Login สำเร็จผ่าน Auth Modal
    UI->>Hook: 6. Event userKey เปลี่ยนจาก 'guest' -> 'userId'
    Hook->>Cookie: 7. อ่านรายการสินค้าที่ค้างอยู่ใน Cookie
    Hook->>API: 8. ยิง POST /api/v2/cart/merge (ส่งรายการใน Cookie ไปรวมกับของเดิมใน DB)
    API->>DB: 9. ทำการ Merge รายการสินค้าและอัปเดต Document
    DB-->>API: 10. ส่งคืนตะกร้าฉบับสมบูรณ์
    API-->>Hook: 11. อัปเดต cartItems State ใน React
    Hook->>Cookie: 12. สั่งล้างคุกกี้ Guest Cart ให้หมดจด (Clean Up)

    Note over Customer,DB: กรณีที่ 3: ปรับจำนวนสินค้าขณะล็อกอิน (Debounced Sync)
    Customer->>UI: 13. กดเพิ่ม/ลดจำนวนสินค้า (+ / -)
    Hook->>UI: 14. อัปเดตตัวเลขบนหน้าจอทันที ไม่ต้องรอเน็ตเวิร์ก
    Hook->>Hook: 15. หน่วงเวลา Debounce 400ms (รวมการกดถี่ๆ เป็น 1 Request)
    Hook->>API: 16. ส่ง PUT /api/v2/cart บันทึกลงฐานข้อมูล
    API->>DB: 17. ซิงก์ข้อมูลลง MongoDB สำเร็จ
```

---

### 3.3 แผนผังลำดับแบบประเมินธาตุเจ้าเรือน (Element Quiz & Auto-Filter Flow)

```mermaid
sequenceDiagram
    autonumber
    actor User as ผู้ใช้งาน
    participant QuizPage as ElementQuizPage.jsx
    participant Engine as quizHelpers.js (สูตรแพทย์แผนไทย)
    participant Auth as AuthContext / LocalStorage
    participant Catalog as MenuOverview.jsx (แค็ตตาล็อกอาหาร)

    User->>QuizPage: 1. ตอบแบบสอบถาม 5 มิติ (รูปร่าง, ผิวพรรณ, อารมณ์, ระบบย่อย, สภาพอากาศ)
    QuizPage->>Engine: 2. ส่งคำตอบ 5 ข้อเข้าฟังก์ชันคำนวณ
    Engine->>Engine: 3. คำนวณคะแนนแจกแจง 4 ธาตุ (ดิน, น้ำ, ลม, ไฟ)
    Engine->>Engine: 4. ระบุธาตุเด่นที่มีคะแนนสูงสุด (Dominant Element)
    Engine-->>QuizPage: 5. ส่งผลลัพธ์ธาตุเด่น + คำแนะนำทางโภชนาการ + รสยาที่ควรทาน
    
    QuizPage->>Auth: 6. บันทึกธาตุเด่นลง Profile (DB) และจำใน localStorage
    QuizPage->>User: 7. แสดงผลลัพธ์ Bento Card กราฟฟิกสวยงาม พร้อมปุ่ม "ดูเมนูที่เหมาะกับธาตุคุณ"
    
    User->>Catalog: 8. คลิกนำทางมายังหน้าแค็ตตาล็อก (/menus)
    Catalog->>Auth: 9. ตรวจจับธาตุประจำตัวของผู้ใช้
    Catalog->>Catalog: 10. ทำ Auto-filter แสดงเฉพาะเมนูอาหารที่ปรับสมดุลธาตุนั้นโดยอัตโนมัติ
```

---

### 3.4 แผนผังลำดับระบบสุ่มเมนู Bento (Menu Randomizer Flow)

```mermaid
sequenceDiagram
    autonumber
    actor User as ผู้ใช้งาน
    participant UI as MenuRandomizerPage.jsx
    participant Cache as ProductsContext (เมนูในเครื่อง)
    participant Sound as Web Audio Effect
    participant Card as Bento Slot Display

    User->>UI: 1. กำหนดเงื่อนไข (ล็อกธาตุประจำตัว, เลือกงบประมาณไม่เกิน 300 บาท)
    User->>UI: 2. กดปุ่ม "หมุนวงล้อสุ่มเมนูสุขภาพ"
    UI->>Sound: 3. เล่นเสียงเอฟเฟกต์วงล้อหมุนตื่นเต้น
    UI->>Cache: 4. กรองรายการเมนูที่มีในแคชตามเงื่อนไข (Client-side Filtering ไม่ต้องยิงเซิร์ฟเวอร์)
    UI->>UI: 5. รันแอนิเมชันสล็อตหมุนสลับการ์ดอาหาร (Frame Interval 80ms -> 300ms)
    UI->>Card: 6. หยุดที่เมนูอาหารที่สุ่มได้ จัดแสดงแบบ Compact Bento Card
    Card-->>User: 7. แสดงรูปภาพ, คุณค่าสารอาหาร, รสยา และปุ่ม "สั่ง Cooking Kit เมนูนี้ทันที"
```

---

## 4. โฟลว์เจาะลึกสถาปัตยกรรมฝั่งหลังบ้าน (Backend Technical Deep-Dive Flow — Nate)

### 4.1 โฟลว์การประมวลผลคำขอ Express 5.x Pipeline

```mermaid
flowchart TD
    InboundReq(["🌐 HTTP Request จากไคลเอนต์"]) --> CorsM["1. CORS Middleware (ตรวจ Origin Whitelist & อนุญาต Credentials)"]
    CorsM --> CookieM["2. Cookie-Parser (แกะ HttpOnly JWT Token จาก Cookie)"]
    CookieM --> JsonM["3. Express JSON Body Parser (จำกัด Payload ขนาด 10MB)"]
    JsonM --> RouterIndex["4. routes/index.js (Version Switcher)"]
    RouterIndex --> V2Router["5. routes/v2/index.js (Master V2 Router)"]
    
    subgraph RouteDispatch ["การคัดแยกเส้นทาง (Route Dispatching)"]
        V2Router --> PublicRoutes["เส้นทางสาธารณะ (Public)\n- /products (แค็ตตาล็อก)\n- /auth/login, /auth/register\n- /upload/image/:id (GridFS)"]
        V2Router --> ProtectedRoutes["เส้นทางป้องกัน (requireAuth)\n- /cart\n- /checkout\n- /users/profile\n- /advisor/chat"]
        V2Router --> AdminRoutes["เส้นทางแอดมิน (requireAdmin)\n- /admin/dashboard\n- /admin/products\n- /admin/ingredients"]
    end

    ProtectedRoutes --> TokenVerify{"ตรวจความถูกต้องของ JWT"}
    TokenVerify -- ผ่าน --> InjectUser["แนบข้อมูลเข้าสู่ req.user"]
    TokenVerify -- ล้มเหลว --> Err401(["401 Unauthorized"])
    
    AdminRoutes --> RoleVerify{"req.user.role === 'admin' ?"}
    RoleVerify -- ผ่าน --> NextController["ส่งเข้า Controller จัดการข้อมูล"]
    RoleVerify -- ไม่ผ่าน --> Err403(["403 Forbidden (ไม่มีสิทธิ์แอดมิน)"])

    PublicRoutes --> NextController
    InjectUser --> NextController
    
    NextController --> ModelOp["ดำเนินการผ่าน Mongoose Model"]
    ModelOp --> DBAtlas[("🍃 MongoDB Atlas")]
```

---

### 4.2 แผนผังลำดับระบบจัดเก็บและสตรีมรูปภาพ MongoDB GridFS

แก้ไขปัญหาไฟล์หายบน Cloud Ephemeral Filesystem (Render) ด้วยการจัดเก็บรูปภาพใน Database Atlas โดยตรง:

```mermaid
sequenceDiagram
    autonumber
    actor Admin as แอดมิน / ผู้ใช้
    participant Client as Frontend UI
    participant Route as upload.routes.js
    participant Multer as Multer-GridFS Storage
    participant GridFS as MongoDB Atlas (GridFSBucket)
    actor Visitor as ผู้เข้าชมเว็บทั่วไป

    Note over Admin,GridFS: โฟลว์ที่ 1: การอัปโหลดรูปภาพสินค้า (Upload Flow)
    Admin->>Client: 1. เลือกไฟล์รูปภาพเมนูอาหาร (.jpg / .png / .webp)
    Client->>Route: 2. ยิง POST /api/v2/upload/image (FormData)
    Route->>Multer: 3. ตรวจสอบ Mime-type และขนาดไฟล์ (ไม่เกิน 5MB)
    Multer->>GridFS: 4. ซอยไฟล์ออกเป็น Chunk ย่อยขนาด 255KB
    GridFS->>GridFS: 5. บันทึก Metadata ใน uploads.files และ Binary ใน uploads.chunks
    GridFS-->>Route: 6. ส่งคืน ObjectId เช่น "65f2a1b9e8..."
    Route-->>Client: 7. ส่ง JSON { imageUrl: "/api/v2/upload/image/65f2a1b9e8..." }

    Note over Visitor,GridFS: โฟลว์ที่ 2: การสตรีมภาพความเร็วสูง (High-Performance Streaming)
    Visitor->>Client: 8. เปิดหน้าเว็บที่มีแท็ก img src="/api/v2/upload/image/65f2..."
    Client->>Route: 9. ส่ง GET /api/v2/upload/image/:id
    Route->>GridFS: 10. เรียก bucket.openDownloadStream(new ObjectId(id))
    Route->>Route: 11. แนบ Header 'Cache-Control: public, max-age=31536000, immutable'
    GridFS-->>Visitor: 12. สตรีมข้อมูล Binary ผ่าน Stream Pipe ตรงสู่เบราว์เซอร์ทันที (RAM เซิร์ฟเวอร์ไม่พุ่ง)
    Note over Visitor: เบราว์เซอร์แคชภาพไว้ 1 ปี การเปิดครั้งต่อไปโหลดจากดิสก์เครื่องทันที (0ms)
```

---

### 4.3 แผนผังลำดับการสั่งซื้อและตัดสต็อก 7 ขั้นตอน (7-Step Atomic Checkout Flow)

โฟลว์ตัดสต็อกที่ออกแบบมาอย่างรัดกุมโดยไม่พึ่งพา Replica Set Session ทำให้รันได้เสถียร 100% บน MongoDB Free Tier:

```mermaid
sequenceDiagram
    autonumber
    actor Customer as ลูกค้า
    participant API as checkout.routes.js
    participant ProductDB as Product Model
    participant IngDB as Ingredient Model
    participant OrderDB as Order Model
    participant CartDB as Cart Model
    participant UserDB as User Model

    Customer->>API: 1. ยิงคำสั่งซื้อ POST /api/v2/checkout (รายการสินค้า, ที่อยู่, วิธีชำระเงิน)
    
    rect rgb(240, 248, 255)
        Note over API,ProductDB: ขั้นที่ 1: ตรวจสอบความถูกต้องและสต็อกสินค้าชุด Cooking Kit
        API->>ProductDB: ตรวจสอบว่าสินค้ามีครบทุกรายการหรือไม่
        alt สินค้าบางตัวหมดสต็อก
            API-->>Customer: ตอบกลับ 400 Bad Request ("สินค้า X มีสต็อกไม่เพียงพอ")
        end
    end

    rect rgb(255, 250, 240)
        Note over API,ProductDB: ขั้นที่ 2: หักสต็อกสินค้าแบบ Atomic ด้วย $inc
        API->>ProductDB: findByIdAndUpdate(..., { $inc: { quantity: -qty } })
    end

    rect rgb(245, 255, 250)
        Note over API,IngDB: ขั้นที่ 3: หักสต็อกวัตถุดิบรายภาคตามสูตรของเมนู
        loop ทุกวัตถุดิบใน Recipe
            API->>IngDB: หักสต็อกตามภูมิภาค เช่น regionalStocks.north -= grams
        end
    end

    rect rgb(255, 245, 245)
        Note over API,OrderDB: ขั้นที่ 4: สร้างใบสั่งซื้อสมบูรณ์ (Order Creation)
        API->>OrderDB: Order.create({ orderId, items, totalAmount, paymentMethod, status: 'PAID' })
    end

    rect rgb(248, 248, 255)
        Note over API,CartDB: ขั้นที่ 5: ล้างตะกร้าสินค้าของผู้ใช้
        API->>CartDB: findOneAndUpdate({ userId }, { items: [] })
    end

    rect rgb(255, 255, 240)
        Note over API,UserDB: ขั้นที่ 6: คำนวณแต้มสะสม Loyalty Points (10 บาท = 1 แต้ม)
        API->>UserDB: findByIdAndUpdate(userId, { $inc: { points: earnedPoints } })
    end

    rect rgb(240, 255, 240)
        Note over API,Customer: ขั้นที่ 7: ยืนยันคำสั่งซื้อสำเร็จ
        API-->>Customer: ตอบกลับ 201 Created (ส่งคืนข้อมูล Order พร้อมเลขติดตามพัสดุ)
    end
```

---

### 4.4 โฟลว์การตรวจสอบและบันทึกประวัติ (Audit Logging Plugin Flow)

```mermaid
flowchart LR
    Action["แอดมินหรือระบบสั่ง แก้ไขสินค้า / ปรับสต็อก / ลบสมาชิก"] --> AuditPlugin["models/auditPlugin.js"]
    AuditPlugin --> TokenExtract["ดึง actor (id, name, email, role) จาก Server JWT เท่านั้น (ห้ามเชื่อค่าจาก Client)"]
    TokenExtract --> DiffCompare["เปรียบเทียบหาเฉพาะฟิลด์ที่มีการเปลี่ยนแปลงจริง (Changes Diff)"]
    DiffCompare --> WriteLog["บันทึกลง collection 'auditlogs' ทันที"]
    WriteLog --> Complete["งานหลักทำงานต่อไปอย่างปลอดภัย โดยไม่มีผลกระทบหาก Log ล้มเหลว"]
```

---

## 5. โฟลว์ระบบปัญญาประดิษฐ์ Server-Side RAG AI Advisor (Gemini API)

ระบบเรือธงที่ทำให้ AI ตอบคำถามได้อย่างถูกต้องแม่นยำ ไม่แต่งข้อมูลมโน (Zero Hallucination) ตามหลักศาสตร์แพทย์แผนไทย

### 5.1 แผนผังลำดับที่ 1: การเตรียมคลังความรู้เวกเตอร์ (Offline Indexing Flow)
กระบวนการเตรียมความรู้ล่วงหน้า ทำงานอัตโนมัติผ่านสคริปต์ `buildAdvisorIndex.js` หรือตั้งเวลา Background Cron:

```mermaid
sequenceDiagram
    autonumber
    participant Sources as แหล่งข้อมูล (30 เมนู + 217 วัตถุดิบ + ตำรา 4 ธาตุ)
    participant Indexer as indexer.js / knowledgeBase.js
    participant GeminiAPI as Google gemini-embedding-001
    participant DB as MongoDB Atlas (advisorchunks)

    Sources->>Indexer: 1. อ่านข้อมูลทั้งหมดเข้าระบบ (เมนู, รสยา, สรรพคุณสมุนไพร, นโยบายร้าน)
    Indexer->>Indexer: 2. แตกข้อจำเป็นชิ้นย่อย (Semantic Chunking) ไม่เกิน 400 คำต่อ Chunk
    Indexer->>Indexer: 3. สร้างเนื้อหาและคำนวณ Content Hash ป้องกันการแปลงเวกเตอร์ซ้ำซ้อน
    
    loop แต่ละ Chunk ความรู้
        Indexer->>GeminiAPI: 4. ส่งข้อความขอแปลงเวกเตอร์ (Embedding Request)
        GeminiAPI-->>Indexer: 5. ส่งคืนเวกเตอร์ตัวเลขทศนิยม 768 มิติ (Array of 768 floats)
        Indexer->>DB: 6. บันทึกลงคอลเลกชัน advisorchunks พร้อม Metadata และ Embeddings
    end

    DB->>DB: 7. MongoDB Atlas ทำการสร้าง Atlas Vector Search Index (Cosine Similarity)
    Note over DB: คลังความรู้เวกเตอร์พร้อมสำหรับการค้นหาด้วยความหมายตลอด 24 ชม.
```

---

### 5.2 แผนผังลำดับที่ 2: การตอบคำถามและการใช้เหตุผลสด (Runtime Retrieval & Generation Flow)

โฟลว์ที่เกิดขึ้นเมื่อผู้ใช้พิมพ์หรือใช้เสียงถามคำถามเข้ามาที่วิดเจ็ต AI:

```mermaid
sequenceDiagram
    autonumber
    actor User as ผู้ใช้งาน (Guest / Customer / Admin)
    participant Widget as AIAdvisorWidget.jsx
    participant Route as advisor.routes.js
    participant Guard as guardrails.js (9-Tier Defense)
    participant Scope as scopePolicy.js (สิทธิ์ตาม JWT)
    participant Retriever as retriever.js (Vector Search)
    participant DB as MongoDB Atlas (Chunks & Live DB)
    participant Gemini as Google Gemini 3.5 Flash Lite
    participant ActionEngine as actions.js (Action Validator)

    User->>Widget: 1. พิมพ์คำถาม: "ฉันธาตุไฟ ท้องอืดง่าย มีเซตอาหารแนะนำไหม?"
    Widget->>Route: 2. ยิงคำถามมาที่ POST /api/v2/advisor/chat (แนบ JWT Cookie)
    
    Route->>Guard: 3. ตรวจสอบ Rate Limit (ไม่เกินโควตาต่อนาที/วัน)
    Guard->>Guard: 4. ตรวจสอบคำสั่ง Jailbreak / Prompt Injection / คำถามนอกเรื่อง
    alt พบพฤติกรรมผิดปกติ
        Guard-->>Widget: ปฏิเสธคำขอทันที ไม่เสียค่า API
    end

    Route->>Scope: 5. ตรวจสอบ Role ของผู้ใช้จาก JWT บนเซิร์ฟเวอร์ (Guest / Customer / Admin)
    
    rect rgb(240, 248, 255)
        Note over Scope,DB: ขั้นตอนการค้นหาความรู้จริง (Retrieval Phase)
        Scope->>Retriever: 6. ส่งคำถามไปค้นหาเวกเตอร์ที่ความหมายคล้ายกัน
        Retriever->>DB: 7. ดำเนินการ $vectorSearch บน advisorchunks (ดึง Chunk ที่ดีที่สุด 4 ชิ้น)
        DB-->>Retriever: 8. ส่งคืนข้อมูลเมนูและหลักการแพทย์แผนไทยที่เกี่ยวข้อง
        Scope->>DB: 9. ดึงข้อมูลสด (Live Data): ราคาจริง, จำนวนสต็อกคงเหลือปัจจุบัน
        alt หากเป็น Customer
            Scope->>DB: 9.1 ดึงโปรไฟล์และประวัติคำสั่งซื้อล่าสุดเฉพาะของ userId นี้เท่านั้น
        end
    end

    rect rgb(255, 250, 240)
        Note over Retriever,Gemini: ขั้นตอนการสังเคราะห์คำตอบ (Augmentation & Generation)
        Retriever->>Gemini: 10. สังเคราะห์ System Prompt + Context ข้อมูลจริงในร้าน + คำถามผู้ใช้
        Gemini->>Gemini: 11. เรียบเรียงคำตอบภายใต้กฎ "ห้ามตอบเรื่องที่ไม่มีในบริบท"
        Gemini-->>ActionEngine: 12. ส่งคืนคำตอบแบบมีโครงสร้าง JSON (Answer Text + Proposed Actions)
    end

    rect rgb(245, 255, 250)
        Note over ActionEngine,Widget: ขั้นตอนการตรวจสอบและสร้าง Action ปลอดภัย
        ActionEngine->>ActionEngine: 13. ตรวจสอบ Action เช่น build_set, add_to_cart, navigate
        ActionEngine->>ActionEngine: 14. ตรวจสอบ URL ปลายทางว่ามีอยู่ในเว็บจริง ตัดลิงก์ภายนอกทิ้ง
        ActionEngine-->>Widget: 15. ส่ง JSON Response (ข้อความตอบกลับ + การ์ดแนะนำอาหาร + ปุ่มกดซื้อทั้งเซต)
    end

    Widget-->>User: 16. แสดงการ์ดแนะนำชุดอาหารปรับธาตุไฟ พร้อมปุ่ม "เพิ่มชุดนี้ลงตะกร้า" ในคลิกเดียว
```

---

### 5.3 แผนผังลำดับการแยกสิทธิ์ 3 ระดับ (3-Tier Role-Based Security Flow)

```mermaid
flowchart TD
    Req["คำถามจากผู้ใช้ + Token"] --> TokenCheck{"เซิร์ฟเวอร์ตรวจสอบ Role จาก JWT"}
    
    TokenCheck -- "Role: Guest (ยังไม่ล็อกอิน)" --> ScopeGuest["ขอบเขต Guest:\n- เข้าถึงเฉพาะ Chunks ที่ visibility = 'public'\n- เห็นความรู้ธาตุ 4 และเมนูที่เปิดขายทั่วไป\n- ห้ามถามประวัติคำสั่งซื้อหรือข้อมูลส่วนบุคคล"]
    
    TokenCheck -- "Role: Customer (ลูกค้าทั่วไป)" --> ScopeUser["ขอบเขต Customer:\n- เห็นความรู้สาธารณะทั้งหมด\n- ดึงข้อมูลสดของตนเอง: ออเดอร์, ธาตุ, ตะกร้า (Query ตรงด้วย userId)\n- ⚠️ ไม่ทำเวกเตอร์ข้อมูลส่วนตัวเด็ดขาด เพื่อป้องกันข้อมูลรั่วไหลข้ามคน"]
    
    TokenCheck -- "Role: Admin (ผู้ดูแลระบบ)" --> ScopeAdmin["ขอบเขต Admin:\n- ถามสถิติร้าน, วัตถุดิบใกล้หมด, เมนูขายดีได้\n- เห็น Chunks พิเศษระดับ 'admin'\n- ⚠️ AI เป็นแบบ Read-only เท่านั้น ไม่มีสิทธิ์สั่งแก้ไขหรือลบฐานข้อมูล"]

    ScopeGuest --> FilterContext["ประกอบ Context เฉพาะที่ได้รับอนุญาต"]
    ScopeUser --> FilterContext
    ScopeAdmin --> FilterContext
    FilterContext --> SendToLLM["ส่งข้อมูลที่ปลอดภัยเข้าสู่ Google Gemini"]
```

---

## 6. โฟลว์สรุปการแก้ปัญหาทางเทคนิคสำคัญ (Technical Problem Solving Flows)

แผนผังลำดับการวิเคราะห์สาเหตุและแนวทางแก้ไข 5 ปัญหาทางเทคนิคหลักของโครงการ:

```mermaid
flowchart LR
    subgraph Problem1 ["1. ปัญหารูปหายบน Cloud"]
        P1["Render รีสตาร์ท\nLocal Disk ถูกล้าง"] --> S1["ใช้ MongoDB GridFS\nฝังรูปลง DB Atlas\nสตรีมภาพผ่าน Stream Pipe"]
    end

    subgraph Problem2 ["2. ข้อจำกัด Free Tier ReplicaSet"]
        P2["mongoose.startSession()\nError บน Free Tier"] --> S2["ออกแบบ 7-Step Atomic Flow\nใช้ $inc + Optimistic Check\nการันตีความเสถียร 100%"]
    end

    subgraph Problem3 ["3. AI ตอบมโน & ข้อมูลรั่ว"]
        P3["LLM แต่งชื่อเมนูเอง\nและเสี่ยงข้อมูลผู้ใช้รั่ว"] --> S3["ใช้ Server RAG (Gemini)\nเวกเตอร์ 768 มิติ\nแยก Role Scope 3 ระดับ"]
    end

    subgraph Problem4 ["4. ตะกร้าสินค้า Guest หาย"]
        P4["เลือกของไว้เป็น Guest\nพอล็อกอินแล้วของหาย"] --> S4["สร้าง Hook useCartSync\nเก็บ Cookie ตอนเป็น Guest\nAuto-merge เข้า DB ทันทีที่ล็อกอิน"]
    end
```

| ปัญหาทางเทคนิค (Technical Challenge) | สาเหตุที่แท้จริง (Root Cause) | ผลกระทบ (Impact) | โฟลว์การแก้ไขปัญหา (Solution Flow) |
| :---| :---| :---| :---|
| **1. Ephemeral Cloud Filesystem** | แพลตฟอร์ม Cloud Container (เช่น Render) มีระบบไฟล์ชั่วคราว ล้างข้อมูลทุกครั้งที่ Deploy หรือเซิร์ฟเวอร์หลับ | รูปภาพเมนูอาหารและรูปสลิปโอนเงินสูญหาย | ย้ายไปเก็บใน **MongoDB GridFS** แบ่งไฟล์เป็นก้อน 255KB สตรีมผ่าน `/api/v2/upload/image/:id` พร้อม HTTP Cache 1 ปี |
| **2. Replica Set Session Limitation** | MongoDB Atlas Free Tier ไม่รองรับ Multi-Document Transaction ข้ามหลาย Collection ได้อย่างเสถียร | ฟังก์ชันสั่งซื้อล้มเหลวขณะรันคำสั่ง `startSession()` | เปลี่ยนมาใช้ **Atomic Pipeline** ตรวจสอบสต็อกล่วงหน้าแล้วตัดสต็อกด้วย Operator `$inc` ทีละแถวอย่างปลอดภัย |
| **3. AI Hallucination & Privacy Risk** | ถามโมเดล LLM ทั่วไปโดยไม่มี Context จากฐานข้อมูล และการค้นหาเวกเตอร์อาจดึงข้อมูลคนอื่นมาปน | AI แนะนำเมนูที่ร้านไม่มีขาย และอาจตอบประวัติคำสั่งซื้อของลูกค้ารายอื่น | ใช้ **RAG Architecture** ควบคุมคลังความรู้ด้วยเวกเตอร์ และแยกดึงข้อมูลส่วนตัวด้วย `userId` จาก JWT โดยตรงเท่านั้น |
| **4. Cart State Desynchronization** | การแยกจัดเก็บระหว่าง Browser Cookie (Guest) กับ MongoDB Document (Customer) | ลูกค้าเลือกอาหารไว้ พอสมัครสมาชิกหรือล็อกอิน รายการของในตะกร้าหายไป | พัฒนา **`useCartSync` Custom Hook** ให้ตรวจจับจังหวะ Login แล้วดึงของใน Cookie ยิง API Auto-Merge เข้า DB ทันที |
| **5. Cross-Platform Responsive Break** | ข้อมูลคุณค่าทางโภชนาการและรสยาสมุนไพรมีตารางข้อมูลหลายคอลัมน์ | เมื่อแสดงผลบนหน้าจอมือถือ ตารางจะล้นและอ่านยากมาก | ปรับสถาปัตยกรรม UI เป็น **Bento Micro-Cards** สลับตารางเป็นกล่อง Bento สรุปสารอาหารที่กระชับบนมือถือ |

---

*เอกสารฉบับนี้พร้อมใช้งานสำหรับการนำไดอะแกรม Sequence และ Flowchart ไปจัดทำสไลด์การนำเสนอในหัวข้อ "กระบวนการทำงาน" (Technical Process & Problem Solving)*
