# BÁO CÁO THỰC HÀNH CÁ NHÂN — TUẦN 1
## Triển khai Odoo 19 Community bằng Docker, Vận hành ERP & Quản lý mã nguồn trên Git

---

## 1. Thông tin sinh viên

| Hạng mục | Nội dung |
| :--- | :--- |
| **Học phần** | Công nghệ phần mềm (CNPM 122005) — ĐH Giao thông Vận tải TP.HCM |
| **Họ và tên** | Đặng Huỳnh Ngân Vy |
| **MSSV** | 079307030003 |
| **Tài khoản GitHub** | `vy54` |
| **Repo GitHub nhóm** | https://github.com/tramnhb401-gif/-noname- |
| **Jira Board nhóm** | https://danghuynhnganvy2410.atlassian.net/jira/software/projects/PMP/boards/2/backlog |
| **Ngày bắt đầu thực hiện** | 11/12/2026 |
| **Ngày kết thúc thực hiện** | 15/12/2026 |
| **Tài liệu tham chiếu** | `Odoo_19_ERP_Docker_Custom_Module_Guide_Illustrated.pdf` |

---

## 2. Môi trường thực hành cá nhân

| Thành phần | Thông số thực tế trên máy cá nhân |
| :--- | :--- |
| **Hệ điều hành / Kiến trúc** | macOS Apple Silicon (`darwin/arm64`) — chạy native ARM64, không ép `linux/amd64` |
| **Docker Desktop / Engine** | Docker Desktop `4.100.1` · Engine `29.9.3` · Docker Compose `v5.7.1` |
| **Odoo Image** | `odoo:19.0` (Community Edition) |
| **Odoo Image Digest** | `sha256:bbd1adfd309c51fe0f37bb5393cd7af7daf4b0618abffefea7809659a33d73a0` |
| **PostgreSQL Image** | `postgres:15` |
| **PostgreSQL Image Digest** | `sha256:868b5ee219026c0f34c99d696d4494ccb3705cf1a18bed1e0b9de64d9c011ccd` |
| **URL local** | `http://localhost:8069` (chỉ bind `127.0.0.1`, không mở cổng PostgreSQL `5432` ra host) |

---

## 3. Cần quản lý những gì của Odoo trên repo Git?

Khi phát triển và triển khai Odoo 19 theo mô hình Docker Compose trong nhóm, nguyên tắc cốt lõi là **Git chỉ quản lý mã nguồn, cấu hình hạ tầng tái lập được và tài liệu dạng text** — vì thế **không** quản lý mật khẩu, dữ liệu runtime, backup hay mã nguồn lõi (core) của Odoo.

### 3.1. Bảng phân loại thành phần nên đưa vào Git vs. không đưa vào Git

| Nhóm | Thành phần cụ thể | Đưa vào Git? | Lý do kỹ thuật |
| :--- | :--- | :---: | :--- |
| **Hạ tầng Docker** | `compose.yaml` *(và `Dockerfile` / `requirements.txt` nếu cần pip package)* | **CÓ** | Đảm bảo mọi thành viên clone về đều dựng được môi trường giống hệt nhau (`odoo:19.0` + `postgres:15`). |
| **Template cấu hình** | `.env.example`, `config/odoo.conf.example` | **CÓ** | Cung cấp khung biến môi trường và cấu hình chuẩn mà không làm lộ mật khẩu thật. |
| **Quy tắc loại trừ** | `.gitignore` | **CÓ** | Tự động chặn đẩy nhầm file mật khẩu, backup và file rác lên repo Public. |
| **Custom Addons** | `addons/lab_equipment/`, `addons/lab_sale_extension/` *(Python, XML, CSV ACL, seed data, `tests/`)* | **CÓ** | Toàn bộ mã nguồn nghiệp vụ do nhóm phát triển, kế thừa từ Odoo mà không sửa source core. |
| **Dữ liệu mẫu & Tài liệu** | `data/*.csv` *(dữ liệu giả lập)*, `docs/*.md` *(SRS, SWD, ROLE_MATRIX, DATA_DICTIONARY, TEST_PLAN)*, `PMP/W1..W8.md`, `README.md` | **CÓ** | Phục vụ kiểm thử, tái lập danh mục và theo dõi lịch sử chỉnh sửa (dùng Markdown/LaTeX, không commit `.docx`/`.pdf`). |
| **CI/CD** | `.github/workflows/*.yml` | **CÓ** | Tự động kiểm tra cú pháp Python/XML và chạy test trên DB sạch khi tạo Pull Request. |
| **File bí mật (Secrets)** | `.env`, `config/odoo.conf` *(chứa `ODOO_DB_PASSWORD`, `admin_passwd`)* | **KHÔNG** | Lộ mật khẩu DB và Master Password trên repo Public. |
| **Dữ liệu runtime & Volume** | Docker volumes (`db_data`, `odoo_data`), `filestore/`, `sessions/`, `pgdata/` | **KHÔNG** | Dữ liệu nhị phân thay đổi liên tục, dung lượng rất lớn, không phù hợp version control. |
| **Sao lưu (Backup)** | `backups/`, `*.zip`, `*.dump`, `*.sql` | **KHÔNG** | Dung lượng lớn và chứa toàn bộ dữ liệu nghiệp vụ/tài khoản. |
| **Source Core Odoo** | Mã nguồn lõi trong `/usr/lib/python3/dist-packages/odoo` của container | **KHÔNG** | Đã được đóng gói sẵn trong official image `odoo:19.0`; mọi tùy biến phải viết thành custom addon độc lập. |
| **File rác cục bộ** | `__pycache__/`, `*.py[cod]`, `.DS_Store`, `.vscode/` | **KHÔNG** | Sinh tự động theo máy từng cá nhân, gây xung đột (conflict) không cần thiết. |

### 3.2. Cấu trúc thư mục repo Git đề xuất (để thống nhất khi họp nhóm)

```text
odoo-lab/
├── compose.yaml                # Commit — định nghĩa service db & web
├── .env.example                # Commit — mẫu biến môi trường (không chứa mật khẩu thật)
├── .env                        # IGNORE — mật khẩu PostgreSQL cục bộ
├── .gitignore                  # Commit — chặn secrets, backups, runtime & cache
├── README.md                   # Commit — hướng dẫn cài đặt, digest image, quy trình nhóm
├── config/
│   ├── odoo.conf.example       # Commit — mẫu cấu hình Odoo
│   └── odoo.conf               # IGNORE — chứa admin_passwd (Master Password)
├── addons/                     # Commit — custom modules của nhóm
│   ├── lab_equipment/
│   └── lab_sale_extension/
├── data/                       # Commit — CSV master data giả lập (không dữ liệu thật)
│   ├── contacts.csv
│   └── products.csv
├── docs/                       # Commit — tài liệu kỹ thuật dạng Markdown (.md)
│   ├── SRS.md
│   ├── SWD.md
│   ├── ROLE_MATRIX.md
│   ├── DATA_DICTIONARY.md
│   └── TEST_PLAN.md
├── PMP/                        # Commit — kế hoạch & báo cáo tuần (W1.md - W8.md)
└── backups/                    # IGNORE — lưu file backup ZIP/dump cục bộ
```

---

## 4. Kết quả thực hành cá nhân từng phần

### 4.1. Triển khai Docker Compose & Khởi tạo hệ thống (Mục 2–5)
* Kiểm tra Docker Desktop (`docker version`, `docker compose version`, `docker run --rm hello-world`) hoạt động ổn định trên `arm64`.
* Tải 2 official image `odoo:19.0` và `postgres:15`, cấu hình `compose.yaml` sử dụng named volumes (`db_data`, `odoo_data`), bind mount `./addons` và `./config/odoo.conf:ro`, healthcheck `pg_isready -U $$POSTGRES_USER -d postgres`.
* Khởi tạo database nghiệp vụ **`odoo_lab`** (bỏ chọn Demo Data), tách biệt hoàn toàn **3 mật khẩu độc lập**: mật khẩu PostgreSQL role (`.env`), Master Password (`admin_passwd` trong `odoo.conf`), và mật khẩu đăng nhập Admin ERP.
* Cài đặt đầy đủ **6 ứng dụng chuẩn**: `Sales`, `Purchase`, `Inventory`, `Invoicing`, `CRM`, `Contacts`.
* Cấu hình công ty **`ABC Trading & Manufacturing`**, Quốc gia `Vietnam`, Tiền tệ **`VND`** (trước khi phát sinh chứng từ tài chính), Timezone `Asia/Ho_Chi_Minh`, bật **Developer Mode**.
* Tạo **5 tài khoản nội bộ** theo nguyên tắc phân quyền tối thiểu (không cấp `Administration/Settings` cho 4 nhân viên nghiệp vụ):
  1. `Salesperson` (`sales@example.test`) — chỉ cấp quyền Sales (`User: Own Documents Only`).
  2. `Purchase officer` (`purchase@example.test`) — chỉ cấp quyền Purchase (`User`).
  3. `Warehouse operator` (`warehouse@example.test`) — chỉ cấp quyền Inventory (`User`), không cấp quyền Kế toán.
  4. `Finance officer` (`finance@example.test`) — chỉ cấp quyền Accounting/Invoicing (`Billing`).
  5. `ERP administrator` (`erpadmin@example.test`) — quyền quản trị hệ thống (`Administrator`).

### 4.2. Khai báo Master Data bằng CSV & Thực hành quy trình ERP liên thông (Mục 7–8)
* Chuẩn bị và import thành công 2 file UTF-8 dùng `External ID` ổn định:
  * `contacts.csv`: `CUS001` (*Cong ty Khach hang ABC*), `SUP001` (*Nha cung cap XYZ*).
  * `products.csv`: `P001` (*Chuot USB* — 150.000₫), `P002` (*Ban phim USB* — 300.000₫), `KIT-01` (*Bo ban phim va chuot* — 430.000₫), `SV001` (*Dich vu lap dat* — 100.000₫).
* Cấu hình đúng chuẩn Odoo 19: `P001`, `P002`, `KIT-01` chọn `Product Type = Goods` + bật `Track Inventory` (tồn ban đầu `0`); `SV001` chọn `Service`.
* Thực hành và đối chiếu kết quả 2 kịch bản nghiệp vụ (thuế demo `0%`):

| Kịch bản | Quy trình đã thực hiện | Kết quả kiểm chứng | Trạng thái |
| :--- | :--- | :--- | :---: |
| **Purchase-to-Pay (P2P)** | RFQ → PO `P00001` (10 `P001` × 100.000₫ từ `SUP001`) → Receipt `WH/IN/00001` → Vendor Bill (Auto-Complete từ `P00001`) → Confirm & Pay | Tổng PO/Bill: **1.000.000₫**; `P001 On Hand` nhảy `0 → 10` | **Đạt** |
| **Order-to-Cash (O2C)** | CRM Opportunity (`CUS001`, 450.000₫) → Quotation → Sales Order (3 `P001` × 150.000₫) → Delivery → Customer Invoice → Confirm & Pay | Tổng SO/Invoice: **450.000₫**; `P001 On Hand` nhảy `10 → 7` | **Đạt** |

### 4.3. Phát triển & Cài đặt 2 Custom Addon chuẩn Odoo 19 (Mục 9–11)
* **`addons/lab_equipment` (tạo mới bằng `_name`):**
  * Xây dựng 2 model `lab.equipment.category` và `lab.equipment` (quan hệ `Many2one` với `ondelete='restrict'` / `One2many`).
  * Áp dụng cú pháp chuẩn Odoo 19: `models.Constraint` (`UNIQUE(code)`, `CHECK(quantity > 0)`, `CHECK(unit_price >= 0)`), computed field `total_value` (`@api.depends` + `store=True`), view `<list>`/`<form>`/`<search>` (không dùng `<tree>`/`attrs` cũ).
  * Khai báo ACL (`security/ir.model.access.csv` với `perm_unlink=0` cho `base.group_user`) và seed data (`data/category_data.xml` với `<data noupdate="1">`).
  * Cài đặt bằng CLI (`docker compose stop web` → `docker compose run --rm web odoo -d odoo_lab -i lab_equipment,lab_sale_extension --stop-after-init --no-http` → `Exit code: 0`).
  * Kiểm thử UI: tạo `EQ-001` (*Laptop Lab*, `quantity=3`, `unit_price=12.000.000₫`) → tự tính `total_value = 36.000.000₫`, các nút chuyển trạng thái hoạt động đúng.
* **`addons/lab_sale_extension` (kế thừa bằng `_inherit`):**
  * Mở rộng in-place `sale.order` (không khai báo `_name`, dùng chung ACL/record rules của Sales), thêm trường `lab_project_code` (`copy=False`, `index=True`).
  * Chèn trường vào `sale.view_order_form` bằng XPath ngay sau `partner_id`.
  * Kiểm thử UI: nhập `PRJ-2026-001` trên báo giá, lưu thành công; khi bấm **Duplicate**, đơn sao chép không mang theo mã cũ (`copy=False` hoạt động đúng).

### 4.4. Kiểm thử tự động, Persistence & Backup/Restore (Mục 12–13)
* **Automated Test (`TransactionCase`):** Viết `addons/lab_equipment/tests/test_equipment.py` gồm 4 test case (`test_total_value`, `test_state_buttons`, `test_internal_cannot_delete`, `test_portal_cannot_read`), tạo database riêng **`odoo_test`** và chạy qua CLI với `--test-enable --test-tags /lab_equipment` → **4/4 test pass (`Exit code: 0`)**.
* **Persistence:** Chạy `docker compose down` (không dùng `-v`) rồi `docker compose up -d` → toàn bộ dữ liệu `odoo_lab`, chứng từ và cấu hình vẫn còn nguyên vẹn.
* **Backup & Restore:** Sao lưu `odoo_lab` qua `/web/database/manager` bằng định dạng **ZIP** (bao gồm cả PostgreSQL database và `filestore`), lưu vào `backups/` (đã ignore), sau đó Restore kiểm chứng sang DB riêng **`odoo_restore_test`** (chế độ neutralize) → dữ liệu và addon khớp hoàn toàn với bản gốc.

---

## 5. Vấn đề gặp phải & Bài học rút ra khi thực hành
1. **Nhầm màn hình khi Import CSV:** Bấm `Import records` khi đang đứng ở màn hình `Quotations` thay vì `Products → Products` khiến không tìm thấy cột `Internal Reference` và `Sales Price` → khắc phục bằng cách vào đúng danh sách `Products`.
2. **Thay đổi giao diện Vendor Bill trên Odoo 19:** Trên PO `P00001` hiển thị `Upload Bill` thay vì nút `Create Bill` như bản cũ → xử lý bằng cách vào `Invoicing → Vendors → Bills → New` và dùng `Auto-Complete` chọn `P00001` để tự kéo đúng số lượng/đơn giá và liên kết chứng từ.
3. **Kỷ luật Git & An toàn dữ liệu:** Luôn kiểm tra `git status` trước khi commit để không lộ `.env`/`odoo.conf`, không dùng `docker compose down -v` khi xử lý lỗi thông thường, và không chạy automated test trên database nghiệp vụ chính.

---

## 6. Kế hoạch đồng bộ với nhóm sau làm việc cá nhân
* Họp nhóm tổng kết để kiểm tra tất cả thành viên đều đã dựng được môi trường local và thống nhất danh sách thành phần Odoo quản lý trên Git (Mục 3).
* Đẩy cấu trúc chuẩn (`compose.yaml`, `.env.example`, `config/odoo.conf.example`, `.gitignore`, `data/`, `addons/`, `docs/`) lên repo GitHub chung của nhóm theo đúng quy trình: nhánh gắn mã Jira (`feature/PMP-x-...`) → commit gắn mã task → mở Pull Request review trước khi merge vào `main`.
