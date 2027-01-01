# 01: Business process

ขั้นตอนที่โค้ดทำจริงวันนี้ ระบบนี้เป็นตัวอย่างอ้างอิงที่อ่านข้อมูลตัวอย่างในเครื่อง ยังไม่มีที่ให้บริการออนไลน์

Last reviewed: 2027-01-01

```mermaid
flowchart TD
  M["ผู้ดูแล: แก้ data/landing, data/bronze และ manifest ใน Git"] --> K
  V{"load_dataset(): path, SHA-256, schema, จำนวน, records ของ source ตรงกับ bronze"}
  V -->|"ไม่ผ่านข้อใดข้อหนึ่ง"| E["หยุดพร้อม error และไม่เสิร์ฟข้อมูล"]
  K["ผู้ดูแล: CLI validate, metadata, records"] --> V
  V -->|"ผ่าน: validate, metadata, records"| C["พิมพ์ผลแล้วจบ"]
  Q{"serve: มี token หรือใส่ --allow-unauthenticated-local กับ host ในรายชื่อของ config.py"} -->|"ไม่ใช่"| X["หยุดก่อนเปิด port"]
  Q -->|"ใช่"| V
  V -->|"ผ่าน: serve"| H["HTTP server ถือข้อมูลในหน่วยความจำ"]
  R["ผู้อ่าน: คนหรือโปรแกรม"] -->|"GET, HEAD, POST, PUT, PATCH, DELETE"| H
  H --> L{"ไม่เกินจำนวนครั้งต่อนาที"}
  L -->|"เกิน"| T["429 พร้อม Retry-After"]
  L -->|"ไม่เกิน"| P{"เส้นทางที่มี และ method เป็น GET หรือ HEAD"}
  P -->|"ไม่ใช่"| N["404 หรือ 405"]
  P -->|"/healthz"| O["200 ไม่ต้องใช้ token ไม่มี record"]
  P -->|"/v1/*"| A{"header Authorization มี Bearer token ตรง (เมื่อตั้ง token)"}
  A -->|"ไม่ตรง"| U["401"]
  A -->|"ตรง"| B["200: GET ได้ data_status, lineage และ ETag ส่วน HEAD ได้ header อย่างเดียว; 304 เมื่อ If-None-Match ตรง; 400 เมื่อคำค้นของ /v1/records ผิด; 404 เมื่อไม่มี record ตาม id"]
```

| ใคร | ทำอะไร | หลักฐาน |
| --- | --- | --- |
| ผู้ดูแล | แก้ไฟล์ข้อมูลและ manifest ให้ตรงกัน แล้วรัน `make test && make check` | `data/`, `Makefile` |
| ระบบ | ตรวจข้อมูลทุกครั้งที่โหลด และไม่เสิร์ฟเมื่อไม่ผ่าน | `src/book_data_api/store.py`, `src/book_data_api/schema.py` |
| ผู้อ่าน | ดู metadata, ค้นแบบกรองและแบ่งหน้า, อ่านทีละรายการ | `src/book_data_api/api.py` |

ไม่มีขั้นตอนเขียนข้อมูลผ่าน API ผู้ดูแลแก้ไฟล์ใน repository แล้ว commit เอง ระบบอ่านไฟล์ที่อยู่ในเครื่องและไม่ได้ตรวจว่า commit แล้ว
