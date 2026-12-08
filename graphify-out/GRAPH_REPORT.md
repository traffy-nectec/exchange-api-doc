# Graph Report - exchange-api-doc  (2026-12-08)

## Corpus Check
- 17 files · ~26,900 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 5 file(s) not represented in the graph (top: (none) 4, .css 1)

## Summary
- 296 nodes · 308 edges · 32 communities (26 shown, 6 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `785e05ca`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- TraffyExchangeClient
- TraffyExchangeClient
- 1. API `get-issues` (ขอรายการเรื่องแจ้ง)
- get_auth.sh
- get_issues.sh
- การส่งข้อมูลให้ Traffy Fondue (Action APIs)
- การขอข้อมูลจาก Traffy Fondue (Query APIs)
- README.md
- 🔑 API `get-auth` (ขอ JWT)
- 📝 ประวัติการเปลี่ยนแปลง (Change Log)
- การส่งข้อมูลแบบ Real-time (Webhooks)
- 3. บันทึกการปรับปรุงล่าสุด (Latest Updates & Changelog)
- Architecture Decision Records (ADR)
- Traffy Fondue Exchange API - Documentation Overview
- 1. วัตถุประสงค์และผลลัพธ์หลัก (Objectives and Key Results - OKRs)
- 6. API `get-type-list` (ขอรายการประเภทปัญหา)
- ADR-002: การปรับปรุง Contract ของ `POST /get-auth/v1` ให้ `results` เป็น JSON Object
- 7. API `get-status-list` (ขอรายการสถานะ)
- Technical Context & Integration Architecture
- ADR-006: การคงความเข้ากันได้ย้อนหลัง (Backward Compatibility) และการประกาศ Dual-Version ใน OpenAPI Spec
- ADR-012: มาตรฐานการทำเอกสาร Webhook Payload และ Response Contract ให้ครบถ้วน
- ADR-007: มาตรการป้องกัน Infinite Webhook Feedback Loop ระหว่างระบบภายนอกและแพลตฟอร์ม
- ADR-011: การเพิ่มข้อมูลผู้แจ้ง (Reporter Details) และประวัติแชท (Chat Logs) ใน Response ของ `GET /get-issue/v2` พร้อมข้อกำหนดคุ้มครองข้อมูลส่วนบุคคล (PDPA)
- ADR-015: การปรับปรุง Webhook Event Contract ให้ครอบคลุม `client_ticket_id` และข้อมูลผู้ส่ง (`sender_user_id`, `sender_user_name`) พร้อมการจัดระเบียบตาราง Output Parameters
- ADR-003: การระบุคำแนะนำเชิงป้องกันสำหรับ `GET /get-org-list/v1` ให้ส่ง Parameter `org_id` เสมอ
- ADR-005: การรองรับบริบทการใช้งาน 2 รูปแบบใน `POST /comment/v1` (`comment` vs `chat`)
- ADR-013: การจำกัด Public Contract ของ `POST /join-forward/v1` ให้เหลือเฉพาะพารามิเตอร์ที่เปิดเผย
- changelog.md
- ADR-009: การปรับปรุงโครงสร้างหัวการ์ด API เป็น 2 บรรทัด (Two-Row Hierarchy) และการประกาศข้อกำหนดความรับผิดชอบต่อเนื้อหาและข้อมูลดิบ
- ADR-016: การปรับปรุงความถูกต้องของโครงสร้าง Timeline (`user_id`, `user_name`), ข้อมูลแชท (`comment_type`), คอลัมน์ CSV (`user_id`), และข้อความเตือน Loop ป้องกันข้อผิดพลาด
- ADR-018: การอัปเกรด `openapi.yaml` เป็น OpenAPI 3.1.0 และเพิ่ม Real-time Webhooks Specification

## God Nodes (most connected - your core abstractions)
1. `Architecture Decision Records (ADR)` - 20 edges
2. `3. บันทึกการปรับปรุงล่าสุด (Latest Updates & Changelog)` - 13 edges
3. `📝 ประวัติการเปลี่ยนแปลง (Change Log)` - 12 edges
4. `TraffyExchangeClient` - 8 edges
5. `TraffyExchangeClient` - 8 edges
6. `Traffy Fondue Exchange API Documentation 📘` - 8 edges
7. `การขอข้อมูลจาก Traffy Fondue (Query APIs)` - 8 edges
8. `การส่งข้อมูลให้ Traffy Fondue (Action APIs)` - 6 edges
9. `ADR-001: การกำหนดให้ `GET /get-issue/v2` เป็นมาตรฐานหลักในการดึงข้อมูลรายละเอียดเรื่องแจ้งรายใบ` - 5 edges
10. `ADR-002: การปรับปรุง Contract ของ `POST /get-auth/v1` ให้ `results` เป็น JSON Object` - 5 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Import Cycles
- None detected.

## Communities (32 total, 6 thin omitted)

### Community 2 - "1. API `get-issues` (ขอรายการเรื่องแจ้ง)"
Cohesion: 0.25
Nodes (8): 1. API `get-issues` (ขอรายการเรื่องแจ้ง), Endpoint URL, Example Request, Example Response (CSV — ใช้ endpoint `download-issues/v2`), Example Response (ผลจริงจากการทดสอบ org_id=151&duration=all — count จริง 4367 รายการ, exec_time สูงเพราะ duration=all ดึงข้อมูลทั้งหมด ปกติแนะนำใช้ duration=today จะเร็วกว่ามาก), Input Parameters (Query String), Output Parameters (JSON Response), ฟิลด์ใน `results`:

### Community 6 - "การส่งข้อมูลให้ Traffy Fondue (Action APIs)"
Cohesion: 0.07
Nodes (27): 1. API `new-issue` (ส่งเรื่องแจ้งใหม่), 2. API `update-issue` (อัปเดตสถานะเรื่องแจ้ง), 3. API `star` (ประเมินความพึงพอใจ), 4. API `comment` (สนทนา/ให้ความเห็นเพิ่มเติม), 5. API `join-forward` (เชิญร่วม & ส่งต่อเรื่องแจ้ง), Endpoint URL, Endpoint URL, Endpoint URL (+19 more)

### Community 7 - "การขอข้อมูลจาก Traffy Fondue (Query APIs)"
Cohesion: 0.07
Nodes (27): 2. API `get-issue` (ขอรายละเอียดเชิงลึกของเรื่องแจ้ง), 3. API `download-issues` (ดาวน์โหลดไฟล์ CSV), 4. API `search-org` (ค้นหาหน่วยงาน), 5. API `get-org-list` (ขอโครงสร้างหน่วยงานในสังกัด), Endpoint URL, Endpoint URL, Endpoint URL, Endpoint URL (+19 more)

### Community 8 - "README.md"
Cohesion: 0.16
Nodes (8): cURL, Node.js, Python, การยืนยันตัวตน (Authentication), 🛠 ตัวอย่างการเรียกใช้งาน, รูปแบบ Error Response, รหัสข้อผิดพลาดและการแก้ไข (Error Codes & Troubleshooting), 📋 รายการ Error Messages ที่พบบ่อย

### Community 9 - "🔑 API `get-auth` (ขอ JWT)"
Cohesion: 0.25
Nodes (8): 🔑 API `get-auth` (ขอ JWT), Endpoint URL, Example Request Body, Example Response (Success), Request Parameters (JSON Body), Response Parameters (JSON Body), คำเตือนด้านความปลอดภัย, ฟิลด์ใน `results`:

### Community 10 - "📝 ประวัติการเปลี่ยนแปลง (Change Log)"
Cohesion: 0.10
Nodes (21): 1. ขอรับ JWT Token, 2026-09-26, 2026-10-05, 2026-10-12, 2026-10-16, 2026-10-20, 2026-11-06, 2026-11-07 (+13 more)

### Community 11 - "การส่งข้อมูลแบบ Real-time (Webhooks)"
Cohesion: 0.14
Nodes (13): 1. เมื่อมีเรื่องแจ้งเข้ามาใหม่ (New Issue Event), 2. เมื่อมีการอัปเดตสถานะ (Status Update Event), 3. เมื่อมีการแสดงความคิดเห็นหรือแชท (Chat/Comment Event), Example Webhook Payload (PATCH), Example Webhook Payload (POST), Example Webhook Payload (POST), Response Example, Response Example (+5 more)

### Community 12 - "3. บันทึกการปรับปรุงล่าสุด (Latest Updates & Changelog)"
Cohesion: 0.12
Nodes (17): 1. ข้อมูลกรรมสิทธิ์และ Repositories (Project Ownership), 2. โครงสร้างและเนื้อหาสำคัญที่ส่งมอบ (Delivered Artifacts), 3. บันทึกการปรับปรุงล่าสุด (Latest Updates & Changelog), 4. ขั้นตอนการนำไปต่อยอดและพัฒนาต่อ (Next Steps & Recommendations), 🚀 Exchange API (v2) Release (Version: 2026-09-26), 💬 Get-Issue Reporter & Chat Log Alignment Release (Version: 2026-10-20), 🧪 Live API Verification & Contract Alignment Release (Version: 2026-10-05), 🔌 OpenAPI 3.1.0 Upgrade & Real-time Webhooks Spec (Version: 2026-12-08) (+9 more)

### Community 13 - "Architecture Decision Records (ADR)"
Cohesion: 0.06
Nodes (32): ADR-001: การกำหนดให้ `GET /get-issue/v2` เป็นมาตรฐานหลักในการดึงข้อมูลรายละเอียดเรื่องแจ้งรายใบ, ADR-004: การปรับ Parameter `origin_group` ใน `POST /join-forward/v1` เป็นแบบ Optional, ADR-008: การรวม Single Source of Truth สำหรับ Versioning ใน UI และการปรับปรุงความถูกต้องของ Parameter & Response Contract, ADR-010: การบังคับโครงสร้างหัวการ์ด API ขึ้นบรรทัดใหม่แยกระหว่าง Title และ Endpoint URL (Strict Line-Break & Cache-Busting Fallback), ADR-014: การขยายฟิลด์บริบทเรื่องแจ้งใน Query APIs (`type_reporter`, `user_id`, `is_follow`, `is_forward`, `status_latest`) และการรองรับ Wildcard ใน `GET /search-org/v1`, ADR-017: การปรับปรุงข้อกำหนดการป้องกัน Webhook Loop ให้ครอบคลุม Outbound Event Suppression และ Echo Loop Prevention, Architecture Decision Records (ADR), การตัดสินใจ (Decision) (+24 more)

### Community 14 - "Traffy Fondue Exchange API - Documentation Overview"
Cohesion: 0.25
Nodes (8): 📤 1. ส่งข้อมูลเข้า Traffy Fondue (Data Ingestion), 📥 2. ขอข้อมูลจาก Traffy Fondue (Data Retrieval), 🔔 3. ส่งข้อมูลแบบ Real-time (Webhooks / Push), Traffy Fondue Exchange API - Documentation Overview, 🚀 ขั้นตอนการขอใช้งาน Exchange API (Onboarding), ⚖️ ข้อกำหนดการใช้งานและข้อสงวนสิทธิ์ความรับผิดชอบ (Terms of Use & Legal Disclaimer), ⚠️ ข้อกำหนดเรื่องโควต้า (Credit Balance), 🔹 รูปแบบการเชื่อมต่อ (Integration Modes)

### Community 15 - "1. วัตถุประสงค์และผลลัพธ์หลัก (Objectives and Key Results - OKRs)"
Cohesion: 0.25
Nodes (8): 1. วัตถุประสงค์และผลลัพธ์หลัก (Objectives and Key Results - OKRs), 2.1 บริการ API แบ่งตามหมวดหมู่ (Service Domains), 2.2 มาตรฐานความถูกต้องของข้อมูล (Data Validation Principles), 2. กรอบความรู้เชิงระบบ (System Knowledge Framework), 🎯 Objective 1: เอกสาร API มาตรฐานสมบูรณ์แบบ 100% สำหรับหน่วยงานภายนอก (Standardized API Docs), 🎯 Objective 2: ลดระยะเวลาและภาระงานในการ Onboarding หน่วยงานใหม่ (Fast Integration), 🎯 Objective 3: การจัดการความปลอดภัยและโควต้าอย่างเป็นระบบ (Security & Quota Management), Objectives, Knowledge & Framework (OKF)

### Community 16 - "6. API `get-type-list` (ขอรายการประเภทปัญหา)"
Cohesion: 0.29
Nodes (7): 6. API `get-type-list` (ขอรายการประเภทปัญหา), Endpoint URL, Example Request, Example Response, Input Parameters (Query String), Output Parameters (JSON Response), ฟิลด์ใน `results`:

### Community 17 - "ADR-002: การปรับปรุง Contract ของ `POST /get-auth/v1` ให้ `results` เป็น JSON Object"
Cohesion: 0.40
Nodes (5): ADR-002: การปรับปรุง Contract ของ `POST /get-auth/v1` ให้ `results` เป็น JSON Object, การตัดสินใจ (Decision), บริบท (Context), ผลสืบเนื่อง (Consequences), สถานะ (Status)

### Community 18 - "7. API `get-status-list` (ขอรายการสถานะ)"
Cohesion: 0.29
Nodes (7): 7. API `get-status-list` (ขอรายการสถานะ), Endpoint URL, Example Request, Example Response, Input Parameters (Query String), Output Parameters (JSON Response), ฟิลด์ใน `results`:

### Community 19 - "Technical Context & Integration Architecture"
Cohesion: 0.33
Nodes (6): 1. ข้อมูลระบบและสิ่งแวดล้อม (System Overview), 2.1 Issue Data Model, 2.2 Quota & Usage Model, 2. โครงสร้างข้อมูลหลัก (Core Schemas), 3. ความปลอดภัยและข้อควรระวัง (Security & Integration Principles), Technical Context & Integration Architecture

### Community 20 - "ADR-006: การคงความเข้ากันได้ย้อนหลัง (Backward Compatibility) และการประกาศ Dual-Version ใน OpenAPI Spec"
Cohesion: 0.40
Nodes (5): ADR-006: การคงความเข้ากันได้ย้อนหลัง (Backward Compatibility) และการประกาศ Dual-Version ใน OpenAPI Spec, การตัดสินใจ (Decision), บริบท (Context), ผลสืบเนื่อง (Consequences), สถานะ (Status)

### Community 21 - "ADR-012: มาตรฐานการทำเอกสาร Webhook Payload และ Response Contract ให้ครบถ้วน"
Cohesion: 0.40
Nodes (5): ADR-012: มาตรฐานการทำเอกสาร Webhook Payload และ Response Contract ให้ครบถ้วน, การตัดสินใจ (Decision), บริบท (Context), ผลสืบเนื่อง (Consequences), สถานะ (Status)

### Community 22 - "ADR-007: มาตรการป้องกัน Infinite Webhook Feedback Loop ระหว่างระบบภายนอกและแพลตฟอร์ม"
Cohesion: 0.40
Nodes (5): ADR-007: มาตรการป้องกัน Infinite Webhook Feedback Loop ระหว่างระบบภายนอกและแพลตฟอร์ม, การตัดสินใจ (Decision), บริบท (Context), ผลสืบเนื่อง (Consequences), สถานะ (Status)

### Community 23 - "ADR-011: การเพิ่มข้อมูลผู้แจ้ง (Reporter Details) และประวัติแชท (Chat Logs) ใน Response ของ `GET /get-issue/v2` พร้อมข้อกำหนดคุ้มครองข้อมูลส่วนบุคคล (PDPA)"
Cohesion: 0.40
Nodes (5): ADR-011: การเพิ่มข้อมูลผู้แจ้ง (Reporter Details) และประวัติแชท (Chat Logs) ใน Response ของ `GET /get-issue/v2` พร้อมข้อกำหนดคุ้มครองข้อมูลส่วนบุคคล (PDPA), การตัดสินใจ (Decision), บริบท (Context), ผลสืบเนื่อง (Consequences), สถานะ (Status)

### Community 24 - "ADR-015: การปรับปรุง Webhook Event Contract ให้ครอบคลุม `client_ticket_id` และข้อมูลผู้ส่ง (`sender_user_id`, `sender_user_name`) พร้อมการจัดระเบียบตาราง Output Parameters"
Cohesion: 0.40
Nodes (5): ADR-015: การปรับปรุง Webhook Event Contract ให้ครอบคลุม `client_ticket_id` และข้อมูลผู้ส่ง (`sender_user_id`, `sender_user_name`) พร้อมการจัดระเบียบตาราง Output Parameters, การตัดสินใจ (Decision), บริบท (Context), ผลสืบเนื่อง (Consequences), สถานะ (Status)

### Community 25 - "ADR-003: การระบุคำแนะนำเชิงป้องกันสำหรับ `GET /get-org-list/v1` ให้ส่ง Parameter `org_id` เสมอ"
Cohesion: 0.40
Nodes (5): ADR-003: การระบุคำแนะนำเชิงป้องกันสำหรับ `GET /get-org-list/v1` ให้ส่ง Parameter `org_id` เสมอ, การตัดสินใจ (Decision), บริบท (Context), ผลสืบเนื่อง (Consequences), สถานะ (Status)

### Community 26 - "ADR-005: การรองรับบริบทการใช้งาน 2 รูปแบบใน `POST /comment/v1` (`comment` vs `chat`)"
Cohesion: 0.40
Nodes (5): ADR-005: การรองรับบริบทการใช้งาน 2 รูปแบบใน `POST /comment/v1` (`comment` vs `chat`), การตัดสินใจ (Decision), บริบท (Context), ผลสืบเนื่อง (Consequences), สถานะ (Status)

### Community 27 - "ADR-013: การจำกัด Public Contract ของ `POST /join-forward/v1` ให้เหลือเฉพาะพารามิเตอร์ที่เปิดเผย"
Cohesion: 0.40
Nodes (5): ADR-013: การจำกัด Public Contract ของ `POST /join-forward/v1` ให้เหลือเฉพาะพารามิเตอร์ที่เปิดเผย, การตัดสินใจ (Decision), บริบท (Context), ผลสืบเนื่อง (Consequences), สถานะ (Status)

### Community 29 - "ADR-009: การปรับปรุงโครงสร้างหัวการ์ด API เป็น 2 บรรทัด (Two-Row Hierarchy) และการประกาศข้อกำหนดความรับผิดชอบต่อเนื้อหาและข้อมูลดิบ"
Cohesion: 0.40
Nodes (5): ADR-009: การปรับปรุงโครงสร้างหัวการ์ด API เป็น 2 บรรทัด (Two-Row Hierarchy) และการประกาศข้อกำหนดความรับผิดชอบต่อเนื้อหาและข้อมูลดิบ, การตัดสินใจ (Decision), บริบท (Context), ผลสืบเนื่อง (Consequences), สถานะ (Status)

### Community 30 - "ADR-016: การปรับปรุงความถูกต้องของโครงสร้าง Timeline (`user_id`, `user_name`), ข้อมูลแชท (`comment_type`), คอลัมน์ CSV (`user_id`), และข้อความเตือน Loop ป้องกันข้อผิดพลาด"
Cohesion: 0.40
Nodes (5): ADR-016: การปรับปรุงความถูกต้องของโครงสร้าง Timeline (`user_id`, `user_name`), ข้อมูลแชท (`comment_type`), คอลัมน์ CSV (`user_id`), และข้อความเตือน Loop ป้องกันข้อผิดพลาด, การตัดสินใจ (Decision), บริบท (Context), ผลสืบเนื่อง (Consequences), สถานะ (Status)

### Community 31 - "ADR-018: การอัปเกรด `openapi.yaml` เป็น OpenAPI 3.1.0 และเพิ่ม Real-time Webhooks Specification"
Cohesion: 0.40
Nodes (5): ADR-018: การอัปเกรด `openapi.yaml` เป็น OpenAPI 3.1.0 และเพิ่ม Real-time Webhooks Specification, การตัดสินใจ (Decision), บริบท (Context), ผลสืบเนื่อง (Consequences), สถานะ (Status)

## Knowledge Gaps
- **6 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Architecture Decision Records (ADR)` connect `Architecture Decision Records (ADR)` to `README.md`, `ADR-002: การปรับปรุง Contract ของ `POST /get-auth/v1` ให้ `results` เป็น JSON Object`, `ADR-006: การคงความเข้ากันได้ย้อนหลัง (Backward Compatibility) และการประกาศ Dual-Version ใน OpenAPI Spec`, `ADR-012: มาตรฐานการทำเอกสาร Webhook Payload และ Response Contract ให้ครบถ้วน`, `ADR-007: มาตรการป้องกัน Infinite Webhook Feedback Loop ระหว่างระบบภายนอกและแพลตฟอร์ม`, `ADR-011: การเพิ่มข้อมูลผู้แจ้ง (Reporter Details) และประวัติแชท (Chat Logs) ใน Response ของ `GET /get-issue/v2` พร้อมข้อกำหนดคุ้มครองข้อมูลส่วนบุคคล (PDPA)`, `ADR-015: การปรับปรุง Webhook Event Contract ให้ครอบคลุม `client_ticket_id` และข้อมูลผู้ส่ง (`sender_user_id`, `sender_user_name`) พร้อมการจัดระเบียบตาราง Output Parameters`, `ADR-003: การระบุคำแนะนำเชิงป้องกันสำหรับ `GET /get-org-list/v1` ให้ส่ง Parameter `org_id` เสมอ`, `ADR-005: การรองรับบริบทการใช้งาน 2 รูปแบบใน `POST /comment/v1` (`comment` vs `chat`)`, `ADR-013: การจำกัด Public Contract ของ `POST /join-forward/v1` ให้เหลือเฉพาะพารามิเตอร์ที่เปิดเผย`, `ADR-009: การปรับปรุงโครงสร้างหัวการ์ด API เป็น 2 บรรทัด (Two-Row Hierarchy) และการประกาศข้อกำหนดความรับผิดชอบต่อเนื้อหาและข้อมูลดิบ`, `ADR-016: การปรับปรุงความถูกต้องของโครงสร้าง Timeline (`user_id`, `user_name`), ข้อมูลแชท (`comment_type`), คอลัมน์ CSV (`user_id`), และข้อความเตือน Loop ป้องกันข้อผิดพลาด`, `ADR-018: การอัปเกรด `openapi.yaml` เป็น OpenAPI 3.1.0 และเพิ่ม Real-time Webhooks Specification`?**
  _High betweenness centrality (0.460) - this node is a cross-community bridge._
- **Should `การส่งข้อมูลให้ Traffy Fondue (Action APIs)` be split into smaller, more focused modules?**
  _Cohesion score 0.07407407407407407 - nodes in this community are weakly interconnected._
- **Why does `การขอข้อมูลจาก Traffy Fondue (Query APIs)` connect `การขอข้อมูลจาก Traffy Fondue (Query APIs)` to `README.md`, `6. API `get-type-list` (ขอรายการประเภทปัญหา)`, `1. API `get-issues` (ขอรายการเรื่องแจ้ง)`, `7. API `get-status-list` (ขอรายการสถานะ)`?**
  _High betweenness centrality (0.265) - this node is a cross-community bridge._
- **Should `การขอข้อมูลจาก Traffy Fondue (Query APIs)` be split into smaller, more focused modules?**
  _Cohesion score 0.07407407407407407 - nodes in this community are weakly interconnected._
- **Why does `การส่งข้อมูลให้ Traffy Fondue (Action APIs)` connect `การส่งข้อมูลให้ Traffy Fondue (Action APIs)` to `README.md`?**
  _High betweenness centrality (0.151) - this node is a cross-community bridge._
- **Should `📝 ประวัติการเปลี่ยนแปลง (Change Log)` be split into smaller, more focused modules?**
  _Cohesion score 0.09523809523809523 - nodes in this community are weakly interconnected._
- **Should `การส่งข้อมูลแบบ Real-time (Webhooks)` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._