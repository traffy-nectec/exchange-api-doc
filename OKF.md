# Objectives, Knowledge & Framework (OKF)

เอกสารวัตถุประสงค์ ผลลัพธ์หลัก และกรอบความรู้เชิงระบบ (Objectives, Key Results & Knowledge Framework) สำหรับ **Traffy Fondue Exchange API Documentation**

---

## 1. วัตถุประสงค์และผลลัพธ์หลัก (Objectives and Key Results - OKRs)

### 🎯 Objective 1: เอกสาร API มาตรฐานสมบูรณ์แบบ 100% สำหรับหน่วยงานภายนอก (Standardized API Docs)
- **KR 1.1:** จัดทำและรวบรวม Endpoint ทั้งหมดของ Exchange API ครอบคลุมทั้ง Inbound (ส่งข้อมูลเข้า), Outbound (ดึงข้อมูลออก), และ Real-time Push (Webhooks)
- **KR 1.2:** พัฒนา Interactive Web Portal (`docs.html`, `index.html`) ที่มีระบบ Live Search, Collapsible Sections (เปิด Request/cURL เป็นค่าเริ่มต้น และซ่อน Response/JSON Schema เพื่อความสะอาด), และปุ่มคัดลอกโค้ด
- **KR 1.3:** แปลงสเปกจาก Google Docs และ Notion มาเป็นเอกสาร Markdown ที่มีโครงสร้างชัดเจน พร้อม Schema, Parameters, Error Codes, และ Example Requests/Responses
- **KR 1.4:** จัดทำ OpenAPI 3.1.0 Specification (`openapi.yaml`) ที่ครอบคลุมทั้ง REST Endpoints และ Real-time Webhooks และผ่านการ Validate สามารถนำไป Import เข้า Swagger UI, Postman หรือใช้สร้าง Client SDK ได้ทันที
- **KR 1.5:** บันทึกและกำกับการตัดสินใจเชิงสถาปัตยกรรมผ่าน Architecture Decision Records ([`ADR.md`](ADR.md)) เพื่อให้ข้อกำหนดทางเทคนิคสอดคล้องกับพฤติกรรมจริงของ Live Server อย่างสมบูรณ์ (Contract Alignment)
- **KR 1.6:** วางโครงสร้างการนำทางบนเอกสารเว็บแบบ Single Source of Truth โดยแยกเวอร์ชันออกจากเมนูนำทางด้านซ้าย เพื่อลดความซ้ำซ้อนและป้องกันข้อผิดพลาดในการดูแลรักษาเวอร์ชัน (ADR-008)
- **KR 1.7:** พัฒนาโครงสร้างการแสดงผลหัวการ์ด API เป็น 2 บรรทัด (Two-Row Hierarchy) แยกชื่อฟังก์ชันคำอธิบายภาษาไทยและ Full Production URL ออกจากกันอย่างชัดเจน พร้อมกลไก Strict Line-Break และ Cache-Busting เพื่อความสะดวกในการอ่านและเรียกใช้งาน (ADR-009, ADR-010)
- **KR 1.8:** กำหนดมาตรฐานเอกสาร Webhook ให้ระบุฟิลด์ครบถ้วนตาม JSON Payload จริง พร้อม Type และ Response Example มาตรฐาน (`status`, `message`) รวมถึงรักษา Public Contract ของ `POST /join-forward/v1` ให้แสดงเฉพาะพารามิเตอร์ที่เปิดเผยต่อผู้ใช้งาน (ADR-012, ADR-013)
- **KR 1.9:** ขยายฟิลด์ผลลัพธ์ใน Query APIs (`get-issues`, `download-issues`, `get-issue`) ให้ครอบคลุม `type_reporter`, `user_id`, `is_follow`, `is_forward`, `status_latest`, `sender_user_id`, และ `user_name` พร้อมระบุความสามารถ Wildcard Search ใน `search-org` (ADR-014)
- **KR 1.10:** บรรจุฟิลด์ `client_ticket_id` และข้อมูลระบุตัวตนผู้ส่ง (`sender_user_id`, `sender_user_name`) ลงใน Webhook Events ทั้ง 3 รูปแบบ พร้อมจัดระเบียบตาราง Output Parameters ของเอกสารสาธารณะให้กระชับและตรงตาม Business Payload (ADR-015)
- **KR 1.11:** ปรับปรุงความถูกต้องของโครงสร้างผลลัพธ์ใน `get-issue/v2` ให้ใช้ `user_id` และ `user_name` ใน Timeline, เพิ่ม `comment_type` ใน Chat Logs, และระบุคอลัมน์ `user_id` ในไฟล์ CSV `download-issues/v2` ให้ตรงตาม Live Server 100% (ADR-016)
- **KR 1.12:** ระบุข้อกำหนดการป้องกัน Webhook Loop อย่างชัดเจนครบถ้วน ทั้งมิติ Outbound Event Suppression (ไม่ส่ง event จาก Action API ฝั่งตนเอง) และ Inbound Echo Prevention (ห้ามนำข้อมูลจาก Webhook วนกลับมายิง Action API) (ADR-017)
- **KR 1.13:** อัปเกรด `openapi.yaml` เป็น OpenAPI 3.1.0 พร้อมบรรจุ Real-time Webhooks ทั้ง 3 เหตุการณ์ (`new-issue`, `update-issue`, `chat/comment`) ให้สเปกที่ดาวน์โหลดสมบูรณ์ตรงตามหน้าเอกสาร 100% (ADR-018)

### 🎯 Objective 2: ลดระยะเวลาและภาระงานในการ Onboarding หน่วยงานใหม่ (Fast Integration)
- **KR 2.1:** มี Onboarding Flow ที่ชัดเจน 4 ขั้นตอน ตั้งแต่การกรอกแบบฟอร์มขอใช้งาน การรับสิทธิ์ การแลก Token และการเริ่มยิง API
- **KR 2.2:** มีตัวอย่าง Code Wrapper พร้อมใช้ใน 3 ภาษา/เครื่องมือหลัก ได้แก่ cURL Shell Scripts, Python SDK Client, และ Node.js/JavaScript Client
- **KR 2.3:** มีตาราง Error Codes & Troubleshooting Guide ที่ครอบคลุมปัญหาหลัก เช่น Token หมดอายุ, โควต้าเต็ม, รูปแบบ JSON ไม่ถูกต้อง เพื่อให้ผู้พัฒนาแก้ปัญหาได้เองทันที

### 🎯 Objective 3: การจัดการความปลอดภัยและโควต้าอย่างเป็นระบบ (Security & Quota Management)
- **KR 3.1:** กำหนดมาตรฐานการยืนยันตัวตนด้วย JWT Bearer Token และห้ามเปิดเผย Credential (`user`/`pass`) สู่ Client-side
- **KR 3.2:** ระบบติดตามโควต้าการใช้งานประจำเดือน (`credit_balance` / `quota_limit`) พร้อมช่องทางประสานงานขอขยายโควต้าผ่าน LINE Official: `@fonduehelp`
- **KR 3.3:** ประกาศข้อกำหนดความรับผิดชอบต่อเนื้อหาทางกฎหมาย (Platform Liability Disclaimer) และวางมาตรการเตือนเรื่องข้อมูลดิบที่ไม่ผ่านการเซนเซอร์ (Raw Uncensored Data Caution) ให้สอดคล้องกับ พ.ร.บ. คุ้มครองข้อมูลส่วนบุคคล (PDPA)

---

## 2. กรอบความรู้เชิงระบบ (System Knowledge Framework)

### 2.1 บริการ API แบ่งตามหมวดหมู่ (Service Domains)

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                       Traffy Fondue Exchange Platform                       │
├──────────────────────────┬──────────────────────────┬───────────────────────┤
│   🔐 Authentication      │   📥 Data Retrieval      │   📤 Data Submission  │
├──────────────────────────┼──────────────────────────┼───────────────────────┤
│ • POST /get-auth/v1      │ • GET /get-issues/v2     │ • POST /new-issue/v1  │
│   (JWT Token Generation) │ • GET /get-issue/v2      │ • PATCH /update-issue/v1│
│                          │ • GET /download-issues/v2│ • POST /star/v1       │
│                          │ • GET /search-org/v1     │ • POST /comment/v1    │
│                          │ • GET /get-org-list/v1   │ • POST /join-forward/v1│
│                          │ • GET /get-type-list/v2  │                       │
│                          │ • GET /get-status-list/v2│                       │
├──────────────────────────┴──────────────────────────┴───────────────────────┤
│                        🔔 Real-time Push (Webhooks)                         │
│ • POST -> Client Webhook (เมื่อมีเรื่องแจ้งใหม่)                              │
│ • PATCH -> Client Webhook (เมื่อมีการอัปเดตสถานะ)                            │
│ • POST -> Client Webhook (เมื่อมีความคิดเห็นหรือแชท)                          │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 มาตรฐานความถูกต้องของข้อมูล (Data Validation Principles)
1. **HTTP Methods:** หมวด Data Retrieval ใช้ `GET` Method พร้อม Query Parameters และหมวด Data Submission ใช้ `POST` (หรือ `PATCH` สำหรับ `update-issue`) พร้อม Request Body แบบ JSON (`Content-Type: application/json`)
2. **Authentication Contract:** การเรียก `POST /get-auth/v1` จะคืนค่า `results` เป็น JSON Object ซึ่งบรรจุ `token` (JWT String) และ `expire_timestamp` (ADR-002)
3. **Primary Endpoints:** กำหนดให้ใช้ `/get-issue/v2` เป็นมาตรฐานหลักสำหรับการเรียกดูรายละเอียดเรื่องแจ้ง เพื่อให้ได้โครงสร้างข้อมูลองค์กรและสถานะล่าสุดที่สมบูรณ์ (ADR-001)
4. **Timezone:** ข้อมูลวันเวลาในระบบใช้เวลามาตรฐานประเทศไทย (UTC+7 / `Asia/Bangkok`) รูปแบบ `YYYY-MM-DD HH:MM:SS` หรือ ISO 8601
5. **Geo-coordinates:** พิกัดตำแหน่งใช้ระบบพิกัด WGS84 (Latitude, Longitude เป็นเลขทศนิยม)
6. **Defensive Parameter Hygiene:** แนะนำให้ส่ง `?org_id={org_id}` สำหรับ `GET /get-org-list/v1` เสมอ เพื่อป้องกัน Backend Warning ปะปนหน้า JSON Output (ADR-003)
7. **Webhook Loop Prevention:** เพื่อป้องกัน Infinite Data Loop (1) ระบบจะไม่ส่ง event ที่เกิดจาก Action API (`/new-issue`, `/update-issue`, `/comment`) วนกลับมายัง Webhook ของหน่วยงาน และ (2) หน่วยงานผู้รับ Webhook ห้ามนำข้อมูลที่ได้รับวนกลับมายิง Action API โดยเด็ดขาด (ADR-007, ADR-017)
8. **Single Source of Truth for Endpoint Versioning:** เมนูนำทางของเอกสารอ้างอิงเฉพาะชื่อฐานของ Resource โดยกำหนดให้การ์ดรายละเอียดของแต่ละ API เป็นจุดระบุและควบคุมเวอร์ชันเพียงจุดเดียว เพื่อป้องกันการแก้ไขเวอร์ชันไม่ครบถ้วน (ADR-008)
9. **Two-Row API Header & Full Production URL:** หัวการ์ด API แสดงชื่อ Resource พร้อมคำอธิบายในบรรทัดแรก และแสดง Full Production URL ควบคู่กับ Method Badge และ Auth Method ในบรรทัดที่สอง (ADR-009)
10. **Data Privacy & Raw Data Governance:** ข้อมูลที่ส่งผ่าน Exchange API เป็นข้อมูลดิบที่ไม่ผ่านการเซนเซอร์ ผู้นำข้อมูลไปใช้ต่อมีหน้าที่ต้องทำ Data Masking / Redaction ข้อมูลส่วนบุคคลตาม พ.ร.บ. คุ้มครองข้อมูลส่วนบุคคล (PDPA) ก่อนการเผยแพร่ออกสู่สาธารณะโดยเด็ดขาด (ADR-009)
11. **Webhook Payload Completeness & Response Contract:** ตาราง Incoming Payload ของ Webhook ทุกตัวต้องแสดงฟิลด์ครบตาม JSON Sample จริงพร้อม Type และต้องมี Response Example มาตรฐาน `{ "status": "success", "message": "" }` เพื่อให้ผู้เชื่อมต่อทราบรูปแบบการตอบกลับ (ADR-012)
12. **Public Contract Hygiene:** เอกสารสาธารณะต้องแสดงเฉพาะพารามิเตอร์ที่ผู้ใช้งานภายนอกสามารถส่งได้จริง โดยไม่เปิดเผยพารามิเตอร์ภายในหรือข้อมูลส่งผ่านจาก internal API เช่น กรณีของ `POST /join-forward/v1` (ADR-013)
13. **Rich Context Retrieval:** เอกสาร Query APIs ต้องสะท้อนฟิลด์บริบทเรื่องแจ้งที่จำเป็น เช่น `type_reporter` (ประเภทปัญหาที่ผู้แจ้งระบุ), `is_follow`, `is_forward`, และ `status_latest` เพื่อให้ระบบภายนอกประมวลผลข้อมูลได้ลึกซึ้งโดยไม่ต้องยิง query ซ้ำซ้อน (ADR-014)
14. **Full Webhook Identity Context:** Webhook Payload ทุกเหตุการณ์ต้องแสดง `client_ticket_id` สำหรับจับคู่กับระบบปลายทาง และระบุตัวตนของผู้ดำเนินการผ่าน `sender_user_id` และ `sender_user_name` เสมอ (ADR-015)
15. **Precise Object Model Alignment:** ฟิลด์ในโมเดลย่อย (Sub-objects) เช่น `timeline[]` (`user_id`, `user_name`) และ `chat[]` (`comment_type`, `user_id`, `user_name`) ต้องตรงตาม Server Schema ล่าสุดอย่างเคร่งครัด รวมถึงข้อความเตือนความปลอดภัยต้องอ้างอิงถึง Public Endpoints (ADR-016)

