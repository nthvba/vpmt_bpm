# PROMPT MASTER BPM – ĐẶC TẢ HỢP NHẤT V3

**Hệ thống:** Quản lý kết quả hoạt động kinh doanh – Business Performance Management (BPM)  
**Công nghệ:** Python, Django, PostgreSQL  
**Môi trường vận hành:** Máy chủ nội bộ, mạng LAN/VPN  
**Giao diện:** Tiếng Việt, ưu tiên desktop  
**Tài liệu tham chiếu về kiểu biểu mẫu:** `SLCN.pdf` (2 trang), `BaocaoCN.pdf` (3 trang), hình mẫu báo cáo Dư nợ khu vực.  
**Trạng thái:** Bản đặc tả hợp nhất; thay thế các bản prompt trước, không phải phụ lục nối tiếp.

> **CHỈ THỊ CHÍNH CHO IDE AI**  
> Hãy trực tiếp phân tích, thiết kế, lập trình, kiểm thử và hoàn thiện một ứng dụng Django/PostgreSQL có thể chạy được theo toàn bộ đặc tả dưới đây. Nếu đã có dự án, hãy khảo sát và nâng cấp an toàn; không dựng lại một dự án khác rồi bỏ dữ liệu hoặc tính năng hiện hữu. Thực hiện từng giai đoạn có kiểm thử; không tuyên bố hoàn thành khi mới tạo trang HTML, model rỗng hay dữ liệu mock. Các file PDF là **mẫu hình thức và cấu trúc nghiệp vụ**, không phải dữ liệu sản xuất mặc định, không phải tập chỉ tiêu cố định, cũng không phải bằng chứng mọi công thức/số liệu trong ví dụ đều chính xác.

---

# 01. MỤC TIÊU, PHẠM VI VÀ THỨ TỰ ƯU TIÊN

## 01.1. Vai trò của IDE AI

Đóng vai Solution Architect, Business Analyst, Database Architect, Senior Django/Python Developer, Frontend Developer, Data Engineer, QA Engineer và DevOps Engineer. Phát triển đầy đủ từ cơ sở dữ liệu đến UI, services, trình dựng báo cáo, xuất file và tài liệu vận hành.

## 01.2. Mục tiêu sản phẩm

Hệ thống cần:

1. Quản lý tài khoản nội bộ và LDAP/Active Directory, nhóm quyền, phạm vi dữ liệu, phòng/bộ phận theo User.
2. Quản lý cây mạng lưới Chi nhánh loại 1 → Hội sở/Chi nhánh loại 2 → Phòng giao dịch (PGD).
3. Quản lý danh mục chỉ tiêu kinh doanh chuẩn và **bộ chỉ tiêu tùy biến, nhiều cấp, nhiều phiên bản**, tương tự cấu trúc tham chiếu `SLCN.pdf`.
4. Quản lý công thức, điều kiện, loại dữ liệu, đơn vị tính, kỳ dữ liệu và phương pháp tổng hợp.
5. Quản lý giao kế hoạch TOP-DOWN, kế hoạch năm/quý/tháng nếu áp dụng, phiên bản và lịch sử điều chỉnh.
6. Nhập kết quả theo ngày/tháng/quý/năm bằng giao diện hoặc Excel/CSV; kiểm tra và phê duyệt bởi Người thực hiện → Lãnh đạo phòng.
7. Tạo **bảng số liệu động** với dòng nhóm/chỉ tiêu, cột nhiều cấp, số liệu tại nhiều thời điểm, biến động và mức hoàn thành kế hoạch.
8. Tạo **báo cáo thuyết minh động** gồm bảng tóm tắt và nội dung phân tích theo các chỉ tiêu, tương tự phong cách `BaocaoCN.pdf`.
9. Tạo **báo cáo khu vực** với nhóm Chi nhánh loại 1, các mốc thời gian so sánh, cột chênh lệch/tăng trưởng/KHTT, dòng tổng khu vực.
10. Lưu và tái sử dụng mẫu bảng, mẫu báo cáo thuyết minh và mẫu khu vực; quản lý phiên bản mẫu và snapshot từng lần tạo.
11. Giải trình chỉ tiêu không đạt, cảnh báo tự động, xếp hạng, Dashboard và xuất Excel/PDF/DOCX tùy loại báo cáo.
12. Bảo đảm kiểm soát quyền, không cộng trùng, bảo toàn lịch sử và có phương án sao lưu/khôi phục.

## 01.3. Những quy tắc nghiệp vụ đã chốt, tuyệt đối không tự thay đổi

| Chủ đề | Quy định bắt buộc |
|---|---|
| Mạng lưới | Cấp 1: Chi nhánh loại 1; cấp 2: Hội sở và Chi nhánh loại 2 ngang cấp; cấp 3: PGD chỉ trực thuộc Hội sở hoặc Chi nhánh loại 2 |
| Mã đơn vị | CN1 `CN` + 4 số; Hội sở/CN2 4 số chung không gian mã; PGD 4 số mã cha + 2 số thứ tự |
| Phòng/Bộ phận | Chỉ tạo/quản trị trong **Quản trị hệ thống → Danh mục dùng chung**; gán theo User, không có FK trực tiếp từ bảng phòng đến mạng lưới |
| Phân quyền | Quyền chức năng, phạm vi đơn vị, vai trò phòng, quyền xử lý/duyệt là các chiều khác nhau |
| Kế hoạch | TOP-DOWN; không triển khai luồng đăng ký từ dưới lên |
| Phê duyệt kết quả | Hai vai trò: **Người thực hiện gửi → Lãnh đạo phòng phê duyệt/trả lại**; không sinh thêm tầng duyệt theo cây CN |
| Tần suất chỉ tiêu | Cấu hình riêng DAILY/MONTHLY/QUARTERLY/YEARLY, hỗ trợ nhiều loại kỳ khi phù hợp |
| Nhập nguồn | Form và Excel/CSV; chưa triển khai kết nối API/Core Banking tự động |
| Khu vực | Chỉ là tập hợp Chi nhánh loại 1 để báo cáo, không là cấp mạng lưới |
| Báo cáo | Có mẫu chuẩn, mẫu người dùng tự thiết kế; hỗ trợ TABULAR/NARRATIVE/COMBINED/REGIONAL |
| Dữ liệu báo cáo | Chỉ dữ liệu chính thức đã được duyệt; có chính sách rõ cho dữ liệu thiếu hoặc sai kỳ |
| Kết quả lịch sử | Các phiên bản đã chốt và lần chạy báo cáo đã chốt phải bất biến |
| Triển khai | Mạng LAN/VPN nội bộ; không phụ thuộc CDN/các dịch vụ Cloud để hoạt động cơ bản |

## 01.4. Nguyên tắc ưu tiên khi có điểm chưa rõ

- Không đưa giả định vào logic cứng; tạo cấu hình và ghi vào `docs/assumptions_and_open_decisions.md`.
- Không suy ra công thức hoàn thành kế hoạch từ **giá trị hiển thị** của báo cáo mẫu. Một chỉ tiêu có thể được giao kế hoạch tăng trưởng ròng, kế hoạch số dư cuối kỳ, kế hoạch phát sinh, kế hoạch tỷ lệ hoặc chỉ tiêu trần/giảm.
- Không tự tạo nguyên nhân, nhận xét hay xếp hạng khi thiếu dữ liệu.
- Không tự cập nhật báo cáo lịch sử khi thay đổi dữ liệu nguồn, nhóm khu vực, công thức, kế hoạch hoặc mẫu.
- Những dòng/nhãn trong PDF mẫu có thể chưa hoàn toàn chuẩn hóa; giữ nguyên như **dữ liệu mẫu tham chiếu** nhưng quy tắc chính thức phải được quản trị viên xác nhận trước khi tính toán.

---

# 02. KIẾN TRÚC CÔNG NGHỆ

## 02.1. Công nghệ

- Python với phiên bản ổn định được hỗ trợ; Django phiên bản LTS/ổn định tương thích.
- PostgreSQL; Django ORM và migrations; `AUTH_USER_MODEL` được xác định ngay từ đầu.
- Django Templates, Bootstrap 5, HTML/CSS/JavaScript, HTMX/AJAX cho thao tác động; Chart.js cho Dashboard.
- `django-auth-ldap` hoặc thư viện tương đương để LDAP/AD, dùng TLS và cấu hình bí mật an toàn.
- `openpyxl`/`XlsxWriter` cho XLSX; `python-docx` cho DOCX; một công cụ xuất PDF hỗ trợ font tiếng Việt và in bảng nhiều trang.
- `pytest-django` hoặc Django Test Framework; API nội bộ bằng DRF nếu thực sự cần cho designer/preview (API này không đồng nghĩa tích hợp hệ thống nguồn bên ngoài).
- Celery + Redis cho job nặng như tạo báo cáo/backup khi cần; job nhỏ có thể đồng bộ có giới hạn và kiểm soát timeout.
- Docker/Docker Compose, reverse proxy, PostgreSQL và volume tách biệt. Không cần public cloud.
- Khóa phiên bản phụ thuộc; ghi rõ Python/Django/PostgreSQL compatibility matrix trong tài liệu.

## 02.2. Kiến trúc phân lớp

1. UI/Presentation: templates, views, forms, static assets, components.
2. Application: dịch vụ tạo báo cáo, nhập dữ liệu, thực thi workflow.
3. Domain/Business: định nghĩa chỉ tiêu, công thức, kế hoạch, aggregation, phân quyền, snapshot.
4. Persistence: Django ORM, repositories khi thật sự cần, PostgreSQL.
5. Infrastructure: LDAP, file storage, job queue, sao lưu, logging, export.

Không đặt công thức hoặc logic nghiệp vụ cốt lõi trong Django templates; không dùng raw SQL tùy ý từ người dùng. Tất cả service quan trọng phải có bài kiểm thử riêng.

## 02.3. Django Apps đề xuất

```text
apps/
  core/                  # tiện ích chung, settings
  accounts/              # user, LDAP, RBAC, scope
  common_settings/       # danh mục phòng/bộ phận chung
  organization/          # mạng lưới 3 cấp
  indicators/            # catalog, bộ chỉ tiêu, cây dòng, phiên bản
  periods/               # kỳ và ngày chốt
  planning/              # kế hoạch TOP-DOWN, phiên bản
  formulas/              # DSL/formula engine, dependency, aggregation
  performance/           # số liệu nguồn và kết quả
  imports/               # nhập Excel/CSV, validation
  approvals/             # luồng 2 vai trò
  reporting/             # mẫu biểu, layout, narrative, run, export
  regional_reporting/    # vùng và báo cáo khu vực (có thể thuộc reporting)
  ranking/               # bảng xếp hạng
  explanations/          # giải trình
  alerts/                # cảnh báo tự động
  notifications/         # thông báo nội bộ
  dashboard/             # Dashboard
  auditlog/              # lịch sử bất biến
  backup/                # sao lưu, phục hồi
```

**Chống trùng lặp:** Duy nhất một hệ thống `ReportTemplate`/`ReportTemplateVersion`/`ReportRun` dùng được cho nhiều loại báo cáo. `regional_reporting` có thể bổ sung `Region` và profile cấu hình vùng, **không tạo một bộ bảng template/run khác trùng nghĩa**. Tương tự, chỉ có một catalog chỉ tiêu chuẩn, một Formula Engine và một nguồn kết quả chính thức.

---

# 03. QUẢN TRỊ TÀI KHOẢN, PHÒNG/BỘ PHẬN VÀ PHÂN QUYỀN

## 03.1. Tài khoản nội bộ và LDAP/AD

- Quản lý tạo/sửa/khóa/mở tài khoản, thông tin cá nhân, nhóm quyền, phạm vi dữ liệu, hiệu lực.
- Tài khoản nội bộ sử dụng cơ chế băm mật khẩu của Django, hỗ trợ đổi/đặt lại mật khẩu.
- Tài khoản domain xác thực qua LDAP/AD; ánh xạ identity, thông tin người dùng, nhóm AD theo quy tắc được quản trị phê duyệt; không lưu mật khẩu domain.
- Xử lý LDAP timeout/mất kết nối và thông báo lỗi rõ ràng; không tự động cho người dùng domain đăng nhập bằng cơ chế bỏ qua xác thực.
- Tùy chọn khóa tài khoản sau nhiều lần thất bại, giới hạn session, audit đăng nhập, hỗ trợ TLS/LDAPS.

## 03.2. Phòng/Bộ phận nghiệp vụ chỉ là danh mục dùng chung theo User

- Vị trí cấu hình **duy nhất**: `Quản trị hệ thống → Danh mục dùng chung → Phòng/Bộ phận`.
- `Department`: mã, tên, nhóm danh mục, phòng cha nội bộ nếu cần, mô tả, hiệu lực, trạng thái. **Không có `organization_unit_id` trong `Department`.**
- `UserDepartmentAssignment`: user, department, role (`DEPARTMENT_MEMBER`/`DEPARTMENT_LEADER`), phòng chính/kiêm nhiệm, ngày bắt đầu/kết thúc.
- Một User có thể gắn nhiều phòng; một danh mục phòng có thể được sử dụng cho User ở nhiều chi nhánh khác nhau. Không tự tạo phòng lặp theo mỗi chi nhánh.
- Vai trò gắn với User tại một thời điểm được snapshot khi gửi/duyệt; đổi phòng không đổi thông tin phê duyệt lịch sử.
- Phòng không phải là đơn vị kinh doanh, không được xuất hiện trong cây mạng lưới và không được dùng để cộng dồn số liệu.

## 03.3. RBAC + phạm vi đơn vị + phân công phê duyệt

- Sử dụng Django Groups/Permissions cho quyền chức năng (view/create/edit/approve/export/publish/lock/admin).
- `UserOrganizationScope` ghi User được xử lý đơn vị hoặc tập cây đơn vị nào, tính cả hiệu lực theo thời gian.
- `ApprovalAssignment` ghi User lãnh đạo phòng, phòng của người gửi (danh mục toàn hệ thống), quyền trên phạm vi đơn vị/chỉ tiêu/kỳ, ngày hiệu lực và ưu tiên người thay thế. Bảng **phân công quyền** có thể tham chiếu `organization_unit_id`; điều này **không có nghĩa phòng trực thuộc đơn vị**.
- Người có vai trò lãnh đạo phòng chưa đủ để duyệt mọi đơn vị: phải đồng thời thuộc phạm vi phê duyệt được chỉ định, đúng phòng của người gửi và khác người gửi.
- Nếu có nhiều lãnh đạo đủ điều kiện, dùng cấu hình người phê duyệt chính/thay thế có quy tắc chọn rõ ràng; nếu không xác định được, trạng thái `UNASSIGNED` và thông báo quản trị, không chọn ngẫu nhiên.
- Phân quyền phải áp dụng tại queryset, service, report render, export và API; kiểm tra `object-level`/`data-scope` thật, không chỉ ẩn menu.
- Đối với báo cáo vùng, tổng chứa đơn vị ngoài quyền phải bị chặn hoặc báo cáo giới hạn phạm vi và nêu rõ, không lộ tổng ngầm chứa số không có quyền.

## 03.4. Cấu hình, audit và quản trị

- Quản lý tên/logo, ngày tài chính, timezone `Asia/Ho_Chi_Minh`, định dạng ngày `dd/mm/yyyy`, số theo locale Việt Nam, đơn vị đo, chính sách mật khẩu, LDAP và tham số nghiệp vụ.
- `AuditLog` lưu user, IP, hành động, đối tượng, giá trị cũ/mới (ẩn bí mật), thời gian, lý do, request/correlation id; ghi đầy đủ với sửa kế hoạch, công thức, chỉ tiêu, mạng lưới, phê duyệt, báo cáo, phân quyền.
- Không xóa/sửa nhật ký bằng giao diện người dùng thông thường; có chính sách lưu giữ/archival.

---

# 04. QUẢN LÝ MẠNG LƯỚI BA CẤP

## 04.1. Kiểu đơn vị và quan hệ hợp lệ

| Cấp | Loại | `unit_type` | Mã | Cha hợp lệ |
|---|---|---|---|---|
| 1 | Chi nhánh loại 1 | `BRANCH_TYPE_1` | `CN` + 4 số, VD `CN0001` | Không có trong cây BPM |
| 2 | Hội sở | `HEAD_OFFICE` | 4 số, VD `1001` | Chi nhánh loại 1 |
| 2 | Chi nhánh loại 2 | `BRANCH_TYPE_2` | 4 số, VD `1234` | Chi nhánh loại 1 |
| 3 | PGD | `TRANSACTION_OFFICE` | 4 số mã cha + 2 số thứ tự, VD `123401` | Hội sở hoặc CN2 |

Mẫu cây:

```text
CN0001 – Chi nhánh loại 1
├── 1001 – Hội sở
│   ├── 100101 – PGD
│   └── 100102 – PGD
├── 1234 – Chi nhánh loại 2
│   ├── 123401 – PGD
│   └── 123402 – PGD
└── 5678 – Chi nhánh loại 2
    └── 567801 – PGD
```

- Hội sở **không phải cấp đứng trên** CN2; cả hai cùng trực thuộc CN1.
- PGD **không** trực thuộc trực tiếp CN1.
- Mã Hội sở và CN2 chung không gian 4 số, duy nhất trên toàn mạng lưới; các mã PGD duy nhất trên toàn hệ thống. Giữ số 0 đầu mã bằng kiểu chuỗi.
- Sinh mã PGD atomically với transaction/locking hoặc unique constraint; số thứ tự từ `01` đến `99` theo đơn vị cha.
- Theo cấu hình mặc định, một CN1 có **tối đa một Hội sở đang hoạt động**; cho phép cấu hình khác khi có quy định nghiệp vụ, phải kiểm thử.
- Không tạo chu trình cha–con. Không xóa vật lý đơn vị đã có dữ liệu; thay đổi cơ cấu phải có lịch sử `effective_from/effective_to`.
- Khi chuyển PGD sang đơn vị cha khác, cần chính sách **đổi mã theo cha mới**, lưu lịch sử ánh xạ và ảnh chụp mã cũ tại các báo cáo đã chốt; không sửa thẳng mã lịch sử.

## 04.2. Chức năng

- CRUD có kiểm soát, ngừng/kích hoạt, tên/mã, người quản lý, thông tin liên hệ, ngày hiệu lực.
- Cây mạng lưới, tìm kiếm, lọc cấp/trạng thái, xuất Excel, xem lịch sử chuyển đơn vị.
- Báo cáo cho phép xem cơ cấu **tại ngày báo cáo** hoặc cơ cấu hiện tại, tùy cấu hình, không âm thầm chuyển dữ liệu lịch sử theo tổ chức mới.
- Cấp `toàn hệ thống` là phạm vi báo cáo ảo/tổng hợp, không cần tạo đơn vị ảo làm cha của các CN1.

---

# 05. DANH MỤC CHỈ TIÊU CHUẨN (INDICATOR CATALOG)

## 05.1. Mỗi chỉ tiêu phải có đủ metadata

- `code` duy nhất và bất biến sau khi có dữ liệu; `name`, `short_name`, `description`, `group`, `data_owner` nếu cần.
- `value_nature`: `STOCK`, `FLOW`, `RATIO`, `AVERAGE`, `COUNT`, `DERIVED` (DERIVED có thể đồng thời mang ý nghĩa STOCK/RATIO; thiết kế `calculation_origin` tách khỏi `value_nature` khi cần).
- `unit_code`, `currency`, `storage_scale`, `display_scale`, `precision`, `rounding_method`, `percentage_storage_convention`.
- `evaluation_direction`: `HIGHER_BETTER`, `LOWER_BETTER`, `TARGET_RANGE`, `NEUTRAL`.
- `allowed_period_frequencies`: DAILY/MONTHLY/QUARTERLY/YEARLY (một hoặc nhiều); `cutoff_policy`.
- `source_method`: MANUAL, IMPORT, DERIVED; `aggregation_rule_id`, `formula_version`, `plan_target_type`, `achievement_rule_id`, `effective_from/to`, `status`.
- Phương pháp đối chiếu thiếu dữ liệu, mẫu số không hợp lệ, đơn vị khác nhau, kế hoạch không áp dụng.

**Quy ước tỷ lệ:** Lưu phần trăm theo một chuẩn dữ liệu duy nhất; khuyến nghị lưu số tỷ lệ cơ sở Decimal `0.0267` và hiển thị `2,67%`; viết tests để ngăn nhập không nhất quán `2.67` và `0.0267`. Chênh lệch hai tỷ lệ phải hiển thị là **điểm phần trăm (đpt)** nếu bản chất là chênh lệch mức tỷ lệ; nhãn trên mẫu PDF chỉ là tham khảo.

## 05.2. Nhóm chỉ tiêu có thể thay đổi

Cho phép tạo/sửa/phân cấp, sắp xếp, tạm ngừng các nhóm: Nguồn vốn, Tín dụng, Chất lượng tín dụng, XLRR, Dịch vụ, Tài chính, Hiệu quả, Khách hàng... Tên nhóm không hard-code. Một chỉ tiêu catalog có thể xuất hiện trong nhiều **bộ chỉ tiêu** và nhiều **mẫu báo cáo** mà không nhân bản dữ liệu kết quả.

## 05.3. Nguyên tắc tính và đơn vị

- STOCK là ảnh chụp số dư tại thời điểm chốt; tổng kỳ lớn chọn giá trị theo `LAST_VALUE/AS_OF`, **không cộng số dư theo ngày**.
- FLOW là phát sinh trong khoảng thời gian; có thể SUM theo các kỳ không trùng, phù hợp với source-of-truth.
- RATIO phải tính lại từ tử số/mẫu số của cùng phạm vi và thời điểm; không cộng tỷ lệ từng đơn vị.
- AVERAGE có thể bình quân gia quyền theo trọng số được cấu hình; không bình quân tùy ý.
- COUNT có quy tắc khử trùng lặp nếu đếm đối tượng duy nhất; không mặc định SUM số lượng khách hàng đa đơn vị nếu có thể trùng khách hàng.
- Chỉ cộng các giá trị cùng đơn vị, cùng kỳ và cùng loại. Không cộng VND với USD nếu chưa có cơ chế tỷ giá, ngày định giá, quy tắc quy đổi được phê duyệt.
- Phân biệt dữ liệu **không có**, **không áp dụng**, **0 thực sự**, **đang chờ duyệt**, **bị trả lại**; cách hiển thị/công thức khác nhau.

---

# 06. BỘ CHỈ TIÊU ĐỘNG – CẤU TRÚC MẪU SLCN

## 06.1. Tách catalog với bộ chỉ tiêu

- `IndicatorSet`: mã, tên, mô tả, chủ sở hữu, phạm vi chia sẻ, trạng thái.
- `IndicatorSetVersion`: version, DRAFT/PUBLISHED/ARCHIVED, ngày hiệu lực, lý do thay đổi, người tạo và phát hành.
- `IndicatorSetNode`: cây dòng nhiều cấp (nhóm, nhóm con, chỉ tiêu, công thức, tỷ trọng, dòng ghi chú, dòng trống), `parent_id`, `indicator_id` nullable, nhãn hiển thị thay thế, đánh số, thứ tự, thụt lề, style, visible, show_in_summary, formula binding.
- Cho phép **tạo bộ chỉ tiêu mới, nhân bản, đổi tên, sửa, thêm/bớt/ẩn dòng, sắp xếp kéo-thả, nhóm nhiều cấp, phát hành phiên bản mới**. Không bắt người dùng phải viết code.
- Chỉ tiêu `indicator_id` liên kết tới catalog; nhãn trong biểu mẫu có thể khác nhãn chuẩn nhưng không sửa catalog.
- Hỗ trợ cấu hình `I/II/III`, `1/2/3`, `a/b/c`, dấu gạch, các dòng tỷ trọng không đánh số, định dạng đậm/nghiêng, cỡ chữ, indent.
- Kiểm tra vòng lặp cây, node thiếu nguồn, trùng cấu hình không hợp lệ, chỉ tiêu hết hiệu lực và quyền chỉnh sửa; phát hành mới không thay đổi bản đang dùng của báo cáo lịch sử.
- Import/export **cấu hình** JSON hoặc XLSX có schema validation; không thực thi mã/SQL từ file cấu hình.

## 06.2. Bộ chỉ tiêu mẫu khởi tạo `SLCN – Số liệu hoạt động kinh doanh chi nhánh`

Dùng làm **seed mẫu có thể sửa**; không mặc định đây là danh mục cứng cho mọi khách hàng/tổ chức.

| Nhóm mẫu | Phân nhóm và dòng mẫu tham chiếu |
|---|---|
| **I. Tổng nguồn vốn** | Theo loại tiền: nội tệ, ngoại tệ (1.000 USD), tỷ trọng; theo đối tượng: dân cư, TCKT, tỷ trọng; theo kỳ hạn: không kỳ hạn, dưới 12 tháng, từ 12 tháng trở lên/nhãn mẫu cần xác nhận, tỷ trọng; số lượng KH cá nhân/pháp nhân; huy động bình quân/CBNV |
| **II. Tổng dư nợ cho vay** | Theo loại tiền nội tệ/ngoại tệ và tỷ trọng; cá nhân/pháp nhân và tỷ trọng; ngắn hạn/trung dài hạn và tỷ trọng; các nhóm nợ 1–5, tỷ trọng; dư nợ NNNT và tỷ trọng; số lượng KH; dư nợ bình quân/CBNV |
| **III. Nợ xấu** | Số nợ xấu và tỷ lệ nợ xấu nội bảng |
| **IV. Nợ XLRR** | Số dư nợ đã xử lý rủi ro |
| **V. Thu nợ XLRR** | Thu nợ xử lý rủi ro |
| **VI. Thu dịch vụ** | Thu dịch vụ và thu dịch vụ bình quân/CBNV |
| **VII. Kết quả tài chính** | Tổng thu nhập; tổng chi phí; chênh lệch thu chi trước/sau trích lập dự phòng; bình quân/CBNV; trích lập dự phòng; lãi suất huy động, cho vay bình quân; chênh lệch lãi suất; tổng lãi phải thu, lãi thực thu, lãi dự thu, lãi chưa thu ngoại bảng; các tỷ lệ lãi thực thu/dự thu |

**Chú ý khi mapping SLCN.pdf:** Mẫu có vài nhãn/số thứ tự chưa đồng nhất (ví dụ số nhóm lặp, thời hạn `<12T` và `>12T` chưa làm rõ đúng 12 tháng). Phải lập `docs/reference_mapping.md`, giữ nhãn gốc cho việc đối chiếu, gắn trạng thái `NEEDS_BUSINESS_CONFIRMATION` tại quy tắc chưa đủ cơ sở. Không tự âm thầm quy định ranh giới nhóm kỳ hạn; không lấy giá trị `#N/A` trong tiêu đề mẫu làm dữ liệu.

## 06.3. Giao diện quản lý bộ chỉ tiêu

- Cây nhóm/chỉ tiêu bên trái, bảng thuộc tính bên phải.
- Tìm kiếm catalog, chọn nhiều chỉ tiêu, drag/drop, lệnh thêm dòng nhóm, tỷ trọng, công thức, ghi chú.
- Preview trước khi phát hành; hỗ trợ nháp, phát hành, so sánh version, nhân bản.
- Quản trị viên hoặc người có quyền có thể tạo nhiều bộ (SLCN, nhóm Tín dụng, nhóm Huy động...) cùng lúc.

---

# 07. KỲ DỮ LIỆU, NHẬP NGUỒN VÀ CHẤT LƯỢNG DỮ LIỆU

## 07.1. Kỳ và lịch chốt

- Quản lý kỳ `DAILY/MONTHLY/QUARTERLY/YEARLY`; `fiscal_year`, start/end, cutoff, hạn gửi, trạng thái OPEN/LOCKED.
- Một chỉ tiêu có thể khai báo một hoặc nhiều tần suất; xác định đâu là **kỳ nguồn chính thức** khi báo cáo cần chuyển tần suất để không cộng trùng.
- Chốt ngày riêng biệt với thời điểm nhập và thời điểm hệ thống ghi nhận.
- Có thể mở/khóa kỳ theo quyền; mọi thao tác mở kỳ phải có lý do/audit.

## 07.2. Nhập bằng giao diện

- Nhập một hoặc nhiều chỉ tiêu theo đơn vị, kỳ và bộ chỉ tiêu; hiển thị chỉ tiêu theo cấu trúc bộ đã chọn.
- Validation kiểu số, đơn vị tính, logic chỉ tiêu, tần suất cho phép, kỳ có hiệu lực, đơn vị thuộc phạm vi được cấp.
- Lưu nháp, xem trước, gửi phê duyệt; dữ liệu không áp dụng phải có cờ riêng, không ép nhập 0.

## 07.3. Nhập từ XLSX/CSV

- Cung cấp file mẫu tương ứng chỉ tiêu/kỳ/đơn vị.
- Kiểm tra encoding, delimiter, trường bắt buộc, giá trị số, dấu phân cách hàng nghìn/thập phân, ký tự vô hình, mã đơn vị có số 0 đầu, tên chỉ tiêu, ngày/chốt, trùng khóa, quyền truy cập.
- Dry-run/preview lỗi theo dòng, xuất file lỗi; xác nhận trước khi commit.
- Cho phép import nhiều file; lưu `ImportBatch`, file metadata, checksums, thống kê hợp lệ/lỗi và người thực hiện.
- Dùng transaction và idempotency key để tránh nhập trùng; có chế độ all-or-nothing hoặc phần hợp lệ **nếu người dùng chọn rõ** và hệ thống ghi log đầy đủ.
- Khóa công thức tính, bảo vệ CSV/XLSX injection trong file xuất và tránh chạy macro/file nguy hiểm.

## 07.4. Dòng dữ liệu và trạng thái

Phân biệt:

1. `RawInput`/dữ liệu nhập và source import.
2. `Submission`/đợt gửi để duyệt.
3. `ApprovedResult`/phiên bản giá trị chính thức theo đơn vị–chỉ tiêu–kỳ.
4. `CalculatedResult`/kết quả tính toán có dependencies và formula version.
5. `ReportRunValue`/ảnh chụp kết quả dùng cho một lần tạo báo cáo.

Không dùng bảng biểu mẫu (layout) như bảng lưu trữ số liệu chính thức.

---

# 08. KẾ HOẠCH TOP-DOWN VÀ CÁCH ĐÁNH GIÁ HOÀN THÀNH

## 08.1. Luồng kế hoạch

- Chi nhánh loại 1 tạo kế hoạch cho mình và giao xuống Hội sở/CN2; Hội sở/CN2 có thể phân bổ xuống PGD.
- Kế hoạch theo chỉ tiêu, đơn vị, năm/quý/tháng tùy bản chất, có phiên bản và ngày hiệu lực; không triển khai đăng ký kế hoạch BOTTOM-UP.
- Tạo/sửa/sao chép từ năm trước, nhập Excel/CSV, xem phân bổ, so sánh phiên bản, khóa kế hoạch đã ban hành.
- Chính sách đối chiếu `SUM_CHILDREN_EQUALS_PARENT`, `SUM_CHILDREN_LE_PARENT`, `INDEPENDENT`, `NON_ADDITIVE` theo chỉ tiêu, không mặc định sum cho STOCK/RATIO.
- Không phân bổ một tỷ lệ như số tiền; cần target/weight basis phù hợp.

## 08.2. Bắt buộc cấu hình loại mục tiêu kế hoạch

`PlanTargetDefinition`/`AchievementRule` phải hỗ trợ ít nhất:

- `END_BALANCE`: Kế hoạch số dư tại thời điểm cuối quý/cuối năm.
- `INCREMENTAL_GROWTH`: Kế hoạch mức tăng so với mốc gốc (có baseline rõ).
- `FLOW_TARGET`: Kế hoạch số phát sinh trong kỳ/lũy kế.
- `RATIO_TARGET`: Kế hoạch tỷ lệ.
- `CEILING_OR_DECREASE`: Chỉ tiêu càng thấp càng tốt; đánh giá theo mức trần/phương pháp riêng.
- `CUSTOM`: Công thức được phê duyệt bằng Formula Engine.

**Tuyệt đối không áp dụng đại trà** `%KHTT = actual/plan × 100`. Đối với chỉ tiêu Dư nợ, `BaocaoCN.pdf` hiển thị mức KHTT khác nhiều so với tỷ lệ số dư cuối kỳ, nên **không thể tự suy ra** mẫu số kế hoạch từ bảng mẫu. Quản trị viên phải chỉ rõ nguồn kế hoạch, loại mục tiêu và công thức được áp dụng. Nếu chưa xác định, hiển thị `CHƯA CẤU HÌNH` thay vì bịa kết quả.

## 08.3. Phiên bản kế hoạch

- Lưu kế hoạch ban đầu và tất cả điều chỉnh: người sửa, lý do, thời gian, hiệu lực, số cũ/mới, tham chiếu quy trình ban hành.
- Không ghi đè mất giá trị đã phê duyệt/đã sử dụng trong báo cáo chốt.
- Khi tạo run, snapshot chính xác phiên bản kế hoạch và baseline được sử dụng.

---

# 09. BỘ MÁY CÔNG THỨC, PHÂN TÍCH VÀ TỔNG HỢP

## 09.1. Expression Engine an toàn

- Một bộ máy công thức chung cho catalog, bộ chỉ tiêu, báo cáo vùng, tỷ trọng, xếp hạng, lời văn báo cáo.
- Hỗ trợ `+ - * /`, `SUM`, `MIN`, `MAX`, `IF`, `ROUND`, `WEIGHTED_AVERAGE`, so sánh, time offset, công thức theo đơn vị và kỳ.
- Dùng AST/DSL có whitelist; cấm `eval`, `exec`, SQL tùy ý, import/module Python từ User và vòng phụ thuộc công thức.
- Kiểm tra kiểu dữ liệu, đơn vị, logic dòng dữ liệu, mẫu số 0, kỳ nguồn, reference missing, phiên bản, quyền truy cập.
- Có editor, kiểm tra cú pháp, preview với input mẫu, giải thích phép tính, log dependencies và traceability.

## 09.2. Quy tắc tính điển hình

- `delta = current - reference`.
- `growth_rate = delta / reference × 100` khi quy tắc chỉ tiêu cho phép và mẫu số hợp lệ.
- `share = component / parent_total × 100` khi cùng thời điểm, đơn vị, phạm vi, currency, trạng thái.
- `bad_debt_ratio = approved_bad_debt / approved_loan_balance × 100` theo định nghĩa chỉ tiêu.
- `per_employee = indicator_value / eligible_staff_count` (phải cấu hình số người tại thời điểm hay số bình quân).
- `interest_spread = loan_avg_rate - deposit_avg_rate` với đơn vị `điểm phần trăm` hoặc `%/năm` được cấu hình thống nhất.
- `achievement = AchievementRule(indicator, plan_target_type, actual, baseline, plan, period)`.
- Với mẫu số 0, giá trị âm, đổi dấu, bất thường hoặc chưa đủ dữ liệu: dùng chính sách per-indicator, không tự suy ra tỷ lệ có ý nghĩa.
- Tính bằng Decimal và làm tròn khi hiển thị, không cộng từ số đã làm tròn.

## 09.3. Phiên bản và quản trị công thức

- Công thức có phiên bản, ngày hiệu lực, dependencies, trạng thái nháp/được phê duyệt/ngừng, người tạo và lý do.
- Khi công thức thay đổi, không tự tính lại các báo cáo đã chốt; báo cáo mới chỉ dùng formula version hợp lệ theo quy tắc hiệu lực.
- Tùy chọn recalculation của dữ liệu quá khứ theo một quy trình riêng, ghi rõ là dữ liệu điều chỉnh và có lịch sử.

## 09.4. Tránh cộng trùng theo mạng lưới

- PGD → Hội sở/CN2 → CN1 → toàn hệ thống.
- Mỗi chỉ tiêu/đơn vị/hiệu lực có `DIRECT_ONLY`, `INCLUDES_CHILDREN`, `CHILDREN_DERIVED`.
- Khi số liệu cha đã gồm con, **không cộng thêm** số của con; khi cha chỉ phản ánh riêng thì cộng con theo phương pháp phù hợp.
- Tổng vùng chỉ lấy giá trị chuẩn hóa của **mỗi CN1 thành viên đúng một lần**.
- Tỷ lệ vùng phải tính lại từ tử/mẫu vùng, không lấy trung bình tỷ lệ chi nhánh.
- Có service test với cây hỗn hợp Hội sở/CN2/PGD và giá trị đã-gồm-con.

---
# 10. PHÊ DUYỆT HAI VAI TRÒ VÀ ĐIỀU CHỈNH KẾT QUẢ

## 10.1. Luồng trạng thái

```text
DRAFT (Người thực hiện nhập/lưu nháp)
  └─ submit → SUBMITTED (chờ Lãnh đạo phòng được phân công)
                  ├─ return → RETURNED → người thực hiện sửa → SUBMITTED
                  └─ approve → APPROVED → số liệu chính thức
                                       └─ khóa kỳ → LOCKED
```

- Chỉ **một bước phê duyệt cuối cùng** của lãnh đạo phòng. Người thực hiện là người gửi, không phải một cấp duyệt bổ sung. `LOCKED` là trạng thái kiểm soát kỳ, không phải cấp duyệt thứ ba.
- Người thực hiện chỉ được nhập/gửi trong phạm vi đơn vị/chỉ tiêu/kỳ được cấp.
- Người phê duyệt phải có role `DEPARTMENT_LEADER`, quyền trên đơn vị/chỉ tiêu tương ứng, phạm vi phòng của User gửi và phân công có hiệu lực. Không được duyệt chính dữ liệu do mình gửi.
- Một submission chỉ chứa dữ liệu cùng một tuyến phân công phê duyệt, hoặc phải chia thành các nhóm submission rõ ràng, tránh trộn nhiều tuyến phê duyệt vào một nút duyệt toàn bộ.
- Gửi → khóa bản nháp; trả lại có nhận xét; khi duyệt lưu người duyệt, thời điểm, snapshot user/department/scope và audit.
- Khi không tìm được người duyệt hợp lệ, không tự nâng lên giám đốc CN hay cấp trên; hiển thị lỗi cấu hình phân công.

## 10.2. Điều chỉnh dữ liệu đã phê duyệt

- Tạo `CorrectionRequest` tham chiếu bản kết quả chính thức, nhập số mới, lý do, chứng từ (nếu có), gửi cùng **luồng hai vai trò**.
- Giá trị cũ vẫn là bản đã chốt cho đến khi lãnh đạo phòng phê duyệt điều chỉnh; sau khi được duyệt, phiên bản mới có hiệu lực, phiên bản cũ được bảo lưu.
- Không viết lại bản đã xuất ở `ReportRun` trạng thái FINAL; nếu cần phát hành lại, tạo run/bản phát hành mới kèm liên kết bản thay thế và lý do.
- Ghi nguyên nhân, người đề nghị, người duyệt, thời gian và dữ liệu cũ/mới; đảm bảo transaction và concurrency control.

---

# 11. BÁO CÁO ĐỘNG – NỀN TẢNG DÙNG CHUNG

## 11.1. Các loại báo cáo trên cùng một nền tảng

| `report_kind` | Cách trình bày | Ví dụ |
|---|---|---|
| `TABULAR` | Hàng là nhóm/chỉ tiêu, cột là thời điểm/kế hoạch/biến động | `SLCN.pdf` |
| `NARRATIVE` | Phần, đoạn văn, bullet, bảng lồng, nhận xét | Thuyết minh trong `BaocaoCN.pdf` |
| `COMBINED` | Bảng tóm tắt + nội dung thuyết minh + chữ ký | Toàn bộ `BaocaoCN.pdf` |
| `REGIONAL` | Hàng là Chi nhánh loại 1, cột là mốc và phân tích một chỉ tiêu; hoặc ma trận hàng chỉ tiêu/cột chi nhánh | Báo cáo Dư nợ khu vực, bảng nhóm chỉ tiêu theo CN1 |

Một template có thể gọi bộ chỉ tiêu/version, một hoặc nhiều biểu bảng/section và cấu hình vùng hoặc chi nhánh; không thiết kế cứng theo tên SLCN/BaocaoCN.

## 11.2. Vòng đời template và report run

- `ReportTemplate`: mã, tên, loại, quyền truy cập, owner, trạng thái.
- `ReportTemplateVersion`: bộ chỉ tiêu/version binding, hàng, cột, section, công thức báo cáo, date rules, định dạng, header/footer, phân quyền; DRAFT/PUBLISHED/ARCHIVED.
- `ReportRun`: tham số thực tế một lần tạo: đối tượng chi nhánh/vùng, ngày, mốc so sánh, version kế hoạch, version công thức, version bộ chỉ tiêu, version khu vực và quyền tạo. Chỉ tham chiếu dữ liệu đã duyệt.
- `ReportRunSnapshot`: giá trị đầu vào, giá trị tính, trạng thái/đơn vị đo, diễn giải công thức, cây đơn vị tại ngày báo cáo, danh sách CN1 thành viên, nội dung lời văn; bản FINAL bất biến.
- `ReportExport`: file xuất, định dạng, checksum, tác giả, thời gian, đường dẫn private.
- Template mới không phá báo cáo cũ; dùng clone/copy để tạo kỳ tiếp theo. Tách rõ `Lưu mẫu`, `Phát hành mẫu`, `Tạo báo cáo`, `Chốt báo cáo`, `Tạo báo cáo kỳ sau`, `Mở bản đã chốt`, `Xuất lại`.
- `ReportRun` tạm nháp có thể dựng lại khi dữ liệu biến động; `FINAL` bị đóng băng, chỉ tạo bản điều chỉnh mới.

## 11.3. Trình thiết kế báo cáo (Report Designer)

- Thiết kế hàng: cây nhóm/chỉ tiêu (có thể chọn một phần từ bộ chỉ tiêu), dòng văn bản/tỷ trọng, dòng tổng, ghi chú.
- Thiết kế cột: nguồn giá trị, kỳ động, so sánh, công thức, nhãn, nhóm tiêu đề, căn lề, decimal, hiển thị có điều kiện.
- Thiết kế section: heading, paragraph, bullet, table, page-break, title/header/footer, signature.
- Kéo thả sắp xếp, preview dữ liệu mẫu hoặc dữ liệu thật được phép, validate placeholder/reference, so sánh phiên bản trước khi phát hành.
- Có thể tạo mẫu **cá nhân**, **nhóm**, **toàn hệ thống**; người không có quyền không được sửa mẫu chuẩn.
- Công cụ thiết kế có thể triển khai UI theo mức WYSIWYG hợp lý, nhưng bắt buộc phải hỗ trợ cấu hình và tái sử dụng thực sự, không phải sửa HTML thủ công.
- Sử dụng JSONB để lưu layout nhưng chỉ chứa cấu hình đã validate; các chỉ tiêu, mẫu và kết quả có khóa ngoại chuẩn hóa.

## 11.4. Cột và quy tắc kỳ động

`ReportColumnDefinition` phải hỗ trợ: `STATIC_TEXT`, `PERIOD_VALUE`, `PLAN_VALUE`, `ABSOLUTE_VARIANCE`, `PERCENT_VARIANCE`, `ACHIEVEMENT`, `SHARE`, `WEIGHTED_AVERAGE`, `RANK`, `CUSTOM_FORMULA`.

`DateRule` hỗ trợ `FIXED_DATE`, `USER_SELECTED`, `REPORT_DATE`, `REPORT_PERIOD_END`, `PREVIOUS_MONTH_END`, `PREVIOUS_QUARTER_END`, `PREVIOUS_YEAR_END`, `SAME_DATE_PREVIOUS_YEAR`, `START_OF_MONTH`, `START_OF_YEAR`, `PRIOR_PERIOD` (quy tắc ngày nghỉ/ngày không có số liệu phải cấu hình rõ).

- Ngày xuất hiện trong tiêu đề được tính từ **ngày đã phân giải cho run**, không cố định trong code.
- Chỉ tiêu ngày/month/quarter/year khác nhau phải có converter hoặc chọn dữ liệu theo kỳ phù hợp, không ngầm nối dữ liệu ngày với chỉ tiêu tháng.
- Có thể chọn riêng `REFERENCE_BASE` cho so đầu năm, `REFERENCE_PREVIOUS` cho đầu tháng/cùng kỳ và `REPORT_DATE` cho hiện tại.
- Kế hoạch quý/năm được xác định từ kỳ báo cáo và version áp dụng, không lấy ngẫu nhiên kế hoạch gần nhất.

## 11.5. Kiểm tra nhất quán xuyên báo cáo

Một chỉ tiêu, một đơn vị, một kỳ, một nguồn/phiên bản khi dùng trong SLCN, bảng tóm tắt BaocaoCN, đoạn văn BaocaoCN và báo cáo khu vực phải có **cùng giá trị chính thức**, không tự tính mỗi nơi một kiểu.

Cần `MetricResolver` chung có provenance `(indicator_id, org_id, period_id, approved_result_version, formula_version, plan_version, unit)` và kiểm tra lệch bảng ↔ lời văn trước khi chốt. Khi dữ liệu không có, dùng trạng thái và điều kiện ẩn câu hoặc placeholder `Chưa có số liệu đã được phê duyệt`, không phát sinh giá trị giả.

---

# 12. MẪU BẢNG SỐ LIỆU CHI NHÁNH THEO `SLCN.pdf`

## 12.1. Định dạng tham chiếu

File mẫu gồm **2 trang**, có tiêu đề đơn vị, tên biểu, ngày chốt, đơn vị tính và bảng rất nhiều dòng được chia theo nhóm I–VII. Mẫu có header nhiều cấp; cấu trúc cột như sau:

```text
TT | Chỉ tiêu | Thực hiện 31/12/(năm trước) | Đầu tháng/cùng kỳ |
KH quý | KH năm | Thực hiện đến ngày [ngày báo cáo]:
    - Tổng số
    - So với năm trước (+/-)
    - So với năm trước (%)
    - So đầu tháng/cùng kỳ (+/-)
    - So đầu tháng/cùng kỳ (%)
    - So KH quý
    - So KH năm
```

- Đây là cấu trúc **seed SLCN_BRANCH_DETAIL**, không cố định: có thể thêm/bớt cột, thay đổi mốc, ẩn kế hoạch không áp dụng, đổi order.
- Mã hàng có thể là I/II/III, 1/2/3, a/b/c, dòng tỷ trọng, dòng nhóm tổng hợp, ghi chú. Phải giữ format nhiều cấp và có tùy chọn tự đánh số.
- Số tiền, %/năm, %, người, 1.000 USD có định dạng riêng theo **từng chỉ tiêu**; không ghi mọi dòng như cùng đơn vị tỷ đồng nếu bản chất khác.
- Có tiêu đề hành chính và các khối chữ ký như `Lập bảng`, `Kiểm soát`, `Trưởng Phòng Chuyên đề 3` theo layout **cấu hình**. Đây là người ký trên biểu mẫu, **không bổ sung bước duyệt thứ ba vào workflow nhập kết quả**.
- Khi in nhiều trang: lặp hàng header, không cắt ngang một nhóm tùy tiện nếu tránh được, có page break hợp lý và footer.

## 12.2. Chọn dữ liệu và validation

- Chọn Chi nhánh loại 1/Hội sở/CN2/PGD theo quyền; ngày báo cáo (ví dụ seed 15/11/2026); ngày 31/12/năm trước; đầu tháng hoặc cùng kỳ tùy từng cột.
- Dữ liệu nguồn phải có thật trong DB và ở trạng thái được duyệt; `SLCN.pdf` hầu hết là biểu trống, **không có số liệu để import như dataset chính thức**.
- Tự tính biến động tuyệt đối, tăng trưởng, tỷ trọng, KHTT qua các rule của từng indicator.
- Ô không áp dụng để trống/`—`; thiếu dữ liệu hiển thị dấu riêng kèm cảnh báo; số 0 thực sự mới hiển thị 0.
- Bảng theo mẫu phải preview trong web, xuất XLSX/PDF và tùy chọn DOCX khi layout phù hợp.

## 12.3. Cấu hình trình bày

- Font tiếng Việt và chữ ký/đơn vị có thể chỉnh.
- Dòng nhóm đậm, các dòng tỷ trọng có thể in nghiêng; cột số căn phải, header merge cells, đường viền theo seed, lề và khổ in.
- `XLSX`: merged cells, freeze panes, print area, repeat header rows, định dạng number format, page orientation/page breaks.
- `PDF`: kiểm tra font và phân trang bằng render. Không đánh đổi chính xác số liệu chỉ để giống ảnh mẫu.

---

# 13. MẪU BÁO CÁO THUYẾT MINH THEO `BaocaoCN.pdf`

## 13.1. Bố cục tham chiếu

File mẫu gồm **3 trang**, cấu trúc chung:

1. Tiêu ngữ/đơn vị, phòng lập, địa điểm và ngày lập (tất cả phải cấu hình, không hard-code thương hiệu).
2. Tiêu đề: `BÁO CÁO – Kết quả hoạt động kinh doanh của {branch_name} đến {report_date}`.
3. `I. TÌNH HÌNH HOẠT ĐỘNG KINH DOANH`.
4. `1. Kết quả thực hiện các chỉ tiêu kinh doanh`: bảng tóm tắt tùy chọn về Nguồn vốn, Dư nợ, Nợ xấu, Tỷ lệ nợ xấu, Thu nợ XLRR, Thu dịch vụ, Chênh lệch thu chi trước/sau TLDP, Trích lập DPRR, Chênh lệch lãi suất bình quân; có cột đầu năm, hiện tại, biến động +/- và %, % KHTT quý/năm nếu áp dụng.
5. `2. Tình hình thực hiện các chỉ tiêu cụ thể`: các mục mẫu a) Nguồn vốn huy động; b) Dư nợ; c) Nợ xấu; d) Sản phẩm dịch vụ; đ) Nợ đã XLRR; e) Kết quả tài chính.
6. Đoạn diễn giải dữ liệu biến động, cơ cấu, tỷ trọng, lãi suất, bình quân/CBNV, xếp hạng và bình quân khu vực; cho phép nhận xét/giải trình/kiến nghị do người dùng biên tập.

Mỗi mục/bảng/đoạn đều có thể thêm, xóa, đổi nhãn, sắp xếp, ẩn theo điều kiện. Đây là mẫu tham chiếu, **không đóng đinh 6 mục hoặc 9 dòng tóm tắt**.

## 13.2. Narrative Designer: biên tập cấu trúc và câu chữ

Các section type: `TITLE`, `HEADER`, `HEADING`, `TABLE`, `PARAGRAPH`, `BULLET`, `PAGE_BREAK`, `SIGNATURE`, `FOOTER`.

- Cho phép người có quyền tạo nhiều mẫu văn bản; chọn bộ chỉ tiêu và các biến cần trích xuất; soạn câu với placeholder.
- Một biến được ánh xạ tới `MetricResolver` chung, không chèn số cố định trong template.
- Ví dụ placeholder cấu hình (cú pháp minh họa, IDE AI được chọn DSL an toàn):

```text
{branch_name}; {report_date}
{metric:TOTAL_DEPOSIT:CURRENT}
{metric:TOTAL_DEPOSIT:CHANGE_YTD}
{metric:TOTAL_DEPOSIT:GROWTH_YTD}
{metric:TOTAL_LOAN:KHTT_QUARTER}
{rank:TOTAL_LOAN:POSITION}; {rank:TOTAL_LOAN:TOTAL}
{metric:BAD_DEBT_RATIO:CURRENT}
```

- Tự tạo câu dạng `tăng/giảm/không đổi`, `đạt/chưa đạt`, `cao hơn/thấp hơn` theo điều kiện, xử lý chính xác số âm, số 0, đổi dấu.
- Chỉ dùng placeholder + template/DSL whitelist; **không eval/exec**, không cho phép SQL tùy ý trong nội dung người dùng.
- Tùy chọn IF/ELSE/INCLUDE_SECTION dựa trên trạng thái đủ dữ liệu; không dựng câu có tỷ lệ nếu không đủ đầu vào.
- Xếp hạng `thứ X/Y` chỉ khi phạm vi khu vực, thành viên, chiều đánh giá, kỳ dữ liệu và dữ liệu của từng thành viên hợp lệ.
- Khi phần thuyết minh có `bình quân khu vực`, lấy từ phép tổng hợp chuẩn, không lấy trung bình giản đơn của trung bình chi nhánh nếu không đúng bản chất.
- Người lập được sửa **lời văn/đánh giá định tính** có nhật ký. Mọi sửa **giá trị số có nguồn** phải đi qua sửa dữ liệu hoặc tạo annotation công khai, không âm thầm thay dữ liệu tính toán.
- Có kiểm tra chéo phần tóm tắt và phần văn bản: cùng chỉ tiêu, đơn vị, ngày, công thức và phiên bản phải nhất quán; cảnh báo trước chốt.

## 13.3. Không suy diễn từ ví dụ

- Một số số và phép so sánh trong báo cáo tham khảo không tự chứng minh công thức; ví dụ tỷ lệ KHTT Dư nợ cao dù biến động số dư nhỏ. `AchievementRule` phải có định nghĩa nghiệp vụ chính thức.
- Dữ liệu bảng và câu văn có thể tồn tại chênh lệch do làm tròn, dấu số âm hoặc lỗi đánh máy trong mẫu; IDE AI phải **có validation** và không sao chép con số của PDF vào báo cáo sản xuất nếu chưa nhập/duyệt.
- Chênh lệch giữa hai tỷ lệ thường là điểm phần trăm; không tự gọi là `% tăng trưởng`.
- Không tự sinh nguyên nhân không đạt kế hoạch hoặc dự báo định tính nếu chưa có nguồn/ý kiến người dùng.

## 13.4. Xuất báo cáo

- Hỗ trợ DOCX có thể tiếp tục biên tập, PDF để phát hành; phần bảng số liệu có thể xuất riêng XLSX.
- Giữ cấu trúc section, header/footer, tiêu đề trang, căn lề và font tiếng Việt; ngắt trang hợp lý.
- Thông tin người ký trên biểu mẫu là metadata trình bày; workflow nghiệp vụ nhập số liệu vẫn chỉ có Người thực hiện và Lãnh đạo phòng.

---

# 14. KHU VỰC BÁO CÁO – DANH MỤC VÀ TÍNH TOÁN

## 14.1. Khu vực là nhóm phân tích, không là đơn vị tổ chức

- `ReportRegion`: mã, tên, mô tả, trạng thái, ngày hiệu lực, owner, phạm vi chia sẻ.
- `ReportRegionVersion` và `ReportRegionMember`: chọn một hoặc nhiều `BRANCH_TYPE_1`, thứ tự hiển thị, hiệu lực; một CN1 không được lặp trong cùng version, nhưng có thể nằm ở nhiều vùng khác nhau.
- Không cho các đơn vị Hội sở/CN2/PGD làm thành viên trực tiếp của vùng; chúng chỉ xuất hiện trong drill-down từ CN1.
- Có giao diện chọn danh sách CN1 từ trái sang phải, search/filter, reorder, preview, nhân bản, lưu phiên bản, ngừng dùng.
- Khi thay đổi thành viên khu vực không sửa cây mạng lưới, kế hoạch hay kết quả của CN1.
- Các báo cáo khu vực khác nhau có thể chồng thành viên; **không cộng tổng nhiều khu vực** nếu chưa khử trùng CN1 theo chính sách rõ ràng.

## 14.2. Quyền và snapshot thành viên

- Khi phát hành báo cáo, lưu vùng/version và danh sách mã/tên CN1 thành viên thực tế theo thời điểm tạo.
- Nếu một thành viên không có dữ liệu được duyệt, hiển thị thiếu dữ liệu và quy tắc tổng khu vực phải rõ: tổng thiếu phần dữ liệu không được mặc định là tổng đầy đủ.
- Không rò rỉ tổng vùng có dữ liệu ngoài phạm vi quyền của người xem. Cần quyền xem toàn vùng, hoặc chạy trong phạm vi được phép với nhãn `Phạm vi được phân quyền` và chặn so sánh sai nghĩa với tổng toàn vùng.
- Vùng là cấp lọc/report grouping, không tạo `organization_unit` giả để lưu giá trị tổng.

---

# 15. HAI BỐ CỤC BÁO CÁO KHU VỰC BẮT BUỘC

## 15.1. Kiểu A: Hàng là Chi nhánh loại 1 – Cột là thời điểm/biến động/KHTT

Mẫu biểu **Dư nợ khu vực** người dùng đã cung cấp:

```text
TT | Chi nhánh | 31/12/2025 | 30/09/2026 | 31/10/2026 |
So 31/12/2025: (+/-), (%) |
So 30/09/2026: (+/-), (%) |
% KHTT QIV | % KHTT 2026
...
DÒNG CUỐI: TỔNG KHU VỰC [TÊN VÙNG]
```

- Header gộp ô nhiều tầng, phân nhóm `So [ngày]`, mỗi nhóm con `+/-` và `%`.
- Dòng 1..N là các Chi nhánh loại 1 được chọn trong RegionVersion, theo thứ tự cấu hình; dòng cuối là tổng khu vực in đậm.
- Tại ngày báo cáo khác, tự thay đổi `report_date`, hai mốc tham chiếu và nhãn nhóm cột.
- Cho phép thêm/bớt mốc, cột KHTT, chênh lệch, kế hoạch và chỉ tiêu khác. Không hard-code tên địa phương, năm, ngày.

**Công thức ví dụ với Dư nợ STOCK:**

```text
S0 := dư nợ tại reference_date_1
S1 := dư nợ tại reference_date_2
S2 := dư nợ tại report_date
D0 := S2 - S0
G0 := D0 / S0 × 100%   (khi chỉ tiêu cho phép và S0 hợp lệ)
D1 := S2 - S1
G1 := D1 / S1 × 100%   (khi chỉ tiêu cho phép và S1 hợp lệ)
KHTT_QUARTER := AchievementRule(LOAN, QUARTER, S2, baseline, plan_version)
KHTT_YEAR := AchievementRule(LOAN, YEAR, S2, baseline, plan_version)
```

`AchievementRule` có thể là `S2 / số dư kế hoạch cuối kỳ` hoặc `mức tăng thực tế / mức tăng kế hoạch` hoặc công thức khác do người có thẩm quyền cấu hình. **Không mặc định** một công thức này cho mọi mẫu Dư nợ. Nếu người dùng chọn chế độ `END_BALANCE` thì phải ghi rõ trên mẫu/metadata.

**Dòng tổng vùng:**

- `S0_region`, `S1_region`, `S2_region` được tính từ tập CN1 cùng ngày, theo phương pháp tổng hợp đã cấu hình và điều kiện dữ liệu đủ/được duyệt.
- `D_region = S2_region - S_ref_region`; `G_region = D_region / S_ref_region × 100%`, không bình quân các `%` của CN1.
- `KHTT_region` theo `AchievementRule` trên **tổng giá trị và tổng mục tiêu/phần tăng** thích hợp; không bình quân tỷ lệ hoàn thành CN1.
- Nếu có CN1 thiếu số dư/kế hoạch, phải hiển thị cờ `PARTIAL`, có lựa chọn chặn công bố hoặc tổng một phần kèm nhãn, không âm thầm coi thiếu = 0.

## 15.2. Kiểu B: Hàng là nhóm/chỉ tiêu – Cột là các Chi nhánh loại 1

Báo cáo khu vực đa chỉ tiêu gồm:

```text
Chỉ tiêu | ĐVT | TỔNG VÙNG | CN0001 | CN0002 | CN0003 | ...
I. Huy động vốn
  Tổng huy động | tỷ đồng | ...
II. Tín dụng
  Dư nợ | tỷ đồng | ...
  Nợ xấu | tỷ đồng | ...
  Tỷ lệ nợ xấu | % | ...
III. Dịch vụ
  Thu dịch vụ | tỷ đồng | ...
```

Có thêm lựa chọn mỗi CN1 thành **nhóm cột con** `KH`, `TH`, `Chênh lệch`, `% KHTT`, `Tăng trưởng` và nhóm tổng vùng tương tự. Có hỗ trợ reorder, show/hide, thiết lập số cột tùy người dùng và cố định cột Chỉ tiêu khi cuộn ngang.

Kiểu A và B phải dùng **cùng dữ liệu, cùng công thức, cùng RegionVersion và ReportTemplate engine**, chỉ khác cấu hình `orientation/layout`.

## 15.3. Xuất và drill-down

- In/XLSX/PDF đủ nhóm cột, header đa tầng, khổ giấy phù hợp, dòng tổng vùng nổi bật; XLSX có freeze pane, page setup, repeating rows và number formats.
- Drill-down từ CN1 sang Hội sở/CN2 rồi PGD theo quyền; không làm tăng tổng do nhân bản dữ liệu con.
- Cho phép sắp xếp theo chỉ tiêu, tăng/giảm, KHTT/xếp hạng và lọc chưa đạt.

---

# 16. LƯU MẪU VÀ TÁI SỬ DỤNG QUA CÁC KỲ

## 16.1. Lưu cấu trúc và quy tắc, không chỉ lưu bộ lọc

Mỗi template/version phải lưu:

- report kind, bộ chỉ tiêu/version, layout hàng/cột/section, tiêu đề nhiều cấp và cách đánh số;
- region/version hoặc quy tắc lấy vùng khi tạo báo cáo; danh sách CN1 sort order;
- chỉ tiêu và công thức, cách tổng hợp, baseline, loại kế hoạch, rule phiên bản;
- kỳ báo cáo mặc định, các `DateRule`, định dạng số, font, vùng in, trang và chữ ký;
- quyền sử dụng mẫu, owner, trạng thái và lịch sử phiên bản.

Mẫu `SLCN_BRANCH_DETAIL`, `BRANCH_BUSINESS_PERFORMANCE_NARRATIVE`, `REGIONAL_LOAN_ANALYSIS` phải có sẵn dưới dạng **seed có thể sửa**, không phải report logic cứng.

## 16.2. Ví dụ tái sử dụng mẫu khu vực

| Thông số | Tháng 10/2026 | Tháng 11/2026 | Tháng 12/2026 |
|---|---|---|---|
| Ngày báo cáo | 31/10/2026 | 30/11/2026 | 31/12/2026 |
| Tham chiếu 1: cuối năm trước | 31/12/2025 | 31/12/2025 | 31/12/2025 |
| Tham chiếu 2: cuối tháng trước | 30/09/2026 | 31/10/2026 | 30/11/2026 |
| Kế hoạch quý | QIV/2026 | QIV/2026 | QIV/2026 |
| Kế hoạch năm | 2026 | 2026 | 2026 |

Khi chuyển năm 2027, chương trình đề xuất mốc cuối năm 2026 và kế hoạch 2027 nhưng phải preview/xác nhận trước khi chốt. Chế độ dùng `FIXED_DATE` không tự đổi; chế độ dynamic đổi đúng công thức lịch.

## 16.3. Trình tự tạo báo cáo mới từ mẫu

1. Chọn mẫu đã lưu (theo quyền).
2. Chọn Chi nhánh hoặc khu vực và kỳ mới; hệ thống đề xuất ngày/plan theo DateRule.
3. Preview mốc thời gian, bộ chỉ tiêu version, công thức, kế hoạch và thành viên vùng.
4. Kiểm tra nguồn dữ liệu đã duyệt, quyền, tình trạng thiếu dữ liệu.
5. Sinh ReportRun mới, tính metric bằng MetricResolver và render bảng/thuyết minh.
6. Người tạo rà soát, chỉnh nội dung giải trình/nhận xét được phép, chốt nếu đủ điều kiện.
7. Xuất XLSX/PDF/DOCX tùy loại; lưu snapshot và checksum file phát hành.
8. Lần chạy cũ không bị thay đổi; có thể mở lại/xuất lại chính xác.

Cho phép `Tạo kỳ mới từ mẫu`, `Sao chép cấu hình từ một lần chạy`, `Mở báo cáo lịch sử`, `So sánh hai kỳ`, `Tạo bản phát hành điều chỉnh` là các thao tác phân biệt.

## 16.4. Phiên bản bộ chỉ tiêu, kế hoạch, công thức và vùng

- Khi mẫu liên kết phiên bản SLCN v1 nhưng có bộ chỉ tiêu v2, ứng dụng đưa tùy chọn **giữ v1** hoặc **nâng lên v2 sau khi xem diff**. Không tự đổi chỉ tiêu/bố cục.
- Run FINAL lưu đầy đủ `indicator_set_version`, `template_version`, `plan_version`, `formula_versions`, `region_version`, `org_snapshot` và `effective_date`.
- Dữ liệu report run có provenance để dựng lại mà không phụ thuộc dữ liệu hiện tại; số liệu đã chốt không bị cập nhật ngầm.

---

# 17. GIẢI TRÌNH, CẢNH BÁO VÀ XẾP HẠNG

## 17.1. Giải trình chỉ tiêu không đạt

- Xác định điều kiện không đạt qua `evaluation_direction` và ngưỡng/achievement rule, không mặc định mọi chỉ tiêu <100% là không đạt.
- Người thực hiện nhập nguyên nhân, biện pháp, kế hoạch khắc phục, hạn xử lý, chứng từ; lãnh đạo có thể yêu cầu bổ sung, tiếp nhận, hoàn thành.
- Lưu `Explanation`, `ExplanationHistory`, user, kỳ, đơn vị, chỉ tiêu, giá trị KH/TH, phiên bản, trạng thái.
- Nội dung giải trình có thể được tham chiếu vào mục nhận xét của báo cáo thuyết minh khi người dùng chọn và có quyền.

## 17.2. Cảnh báo tự động

- Cảnh báo chưa cập nhật, chờ phê duyệt, quá hạn, không đạt kế hoạch, tăng trưởng âm, đột biến, thiếu dữ liệu, giải trình chưa hoàn thành, sắp khóa kỳ.
- Rule theo chỉ tiêu/nhóm/kỳ/phạm vi: điều kiện, ngưỡng, mức độ, đối tượng nhận, tần suất kiểm tra, chống gửi lặp.
- Thông báo nội bộ có trạng thái đọc/chưa đọc và link tới nghiệp vụ; email ra ngoài không bắt buộc.
- Job cảnh báo không được lộ dữ liệu của đơn vị ngoài quyền người nhận.

## 17.3. Xếp hạng đơn vị

- Xếp hạng theo chỉ tiêu, nhóm, kỳ, cấp và khu vực. Mặc định so sánh CN1 với CN1, PGD với PGD; Hội sở và CN2 có thể cùng nhóm cấp 2 nếu cấu hình.
- `RankingRule` định nghĩa chiều tốt/xấu, loại score, trọng số, tập đơn vị, điều kiện đủ dữ liệu, xử lý đồng hạng, ngày chốt và version vùng.
- Không lấy trung bình tỷ lệ KHTT của các chỉ tiêu để tính điểm chung khi chưa có trọng số/công thức.
- Hiển thị `thứ X/Y` chỉ khi có kết quả thực tế của toàn tập so sánh (Y là số đơn vị hợp lệ được xác định theo rule), không mặc định mẫu `17` đơn vị luôn tồn tại.
- Báo cáo thuyết minh và Dashboard phải tái sử dụng cùng kết quả xếp hạng.

---
# 18. DASHBOARD VÀ TRẢI NGHIỆM NGƯỜI DÙNG

## 18.1. Dashboard quản trị và điều hành

Bộ lọc: ngày chốt, tháng, quý, năm; đơn vị mạng lưới, cấp đơn vị, vùng báo cáo, nhóm/bộ chỉ tiêu. Dữ liệu phải giới hạn theo quyền, có nhãn ngày cập nhật.

Các thẻ/bảng:

- Kế hoạch, thực hiện, chênh lệch và KHTT của **những chỉ tiêu được chọn**.
- Số bộ dữ liệu chưa nhập, đã gửi, đã duyệt, bị trả lại, quá hạn.
- Số chỉ tiêu đạt/chưa đạt theo quy tắc từng chỉ tiêu.
- Top/Bottom CN1 hoặc cùng cấp theo chỉ tiêu/rule.
- Biểu đồ chuỗi thời gian, thành phần nguồn vốn/dư nợ, xu hướng, cơ cấu, hiệu quả.
- Dashboard khu vực: so sánh CN1 theo thời gian, xếp hạng trong vùng, cảnh báo/giải trình.
- Drill-down từ vùng → CN1 → Hội sở/CN2 → PGD theo quyền; không biến phòng ban thành một cấp tổ chức.

Không có **tỷ lệ hoàn thành chung toàn hệ thống** nếu chưa có quy tắc aggregation/weights được định nghĩa; không lấy trung bình đơn giản tỷ lệ mọi chỉ tiêu.

## 18.2. Menu và UI chính

```text
Dashboard
Quản trị hệ thống
  ├─ User / LDAP / Nhóm quyền / Phạm vi mạng lưới
  ├─ Danh mục dùng chung → Phòng/Bộ phận
  ├─ Tham số hệ thống / Backup / Nhật ký
Quản lý mạng lưới
  ├─ Chi nhánh loại 1 / Hội sở / Chi nhánh loại 2 / PGD
  └─ Cây mạng lưới / Lịch sử
Quản lý chỉ tiêu
  ├─ Danh mục chỉ tiêu chuẩn / Nhóm chỉ tiêu
  ├─ Bộ chỉ tiêu động / Phiên bản bộ chỉ tiêu
  └─ Công thức / Quy tắc tổng hợp / KHTT
Quản lý kế hoạch
  ├─ Kế hoạch năm, quý, tháng / Giao kế hoạch
  └─ Phiên bản điều chỉnh
Quản lý kết quả
  ├─ Kỳ dữ liệu / Nhập trực tiếp / Import Excel CSV
  ├─ Gửi dữ liệu / Phê duyệt / Điều chỉnh
  └─ Giải trình / Cảnh báo
Báo cáo
  ├─ Thiết kế biểu số liệu (SLCN-style)
  ├─ Thiết kế báo cáo thuyết minh (BaocaoCN-style)
  ├─ Báo cáo tổng hợp và Báo cáo khu vực
  ├─ Danh mục khu vực / Thành viên / Phiên bản
  ├─ Mẫu báo cáo / Tạo báo cáo kỳ mới
  └─ Lịch sử báo cáo / Xuất file
Xếp hạng / Phân tích
```

- UI tiếng Việt, thống nhất `base.html`, sidebar, header, breadcrumbs, search, filter, pagination, modal xác nhận, thông báo lỗi chi tiết.
- Bảng động lớn có scroll ngang, sticky cột tên chỉ tiêu/chi nhánh, multi-header, resize độ rộng, định dạng số nhất quán.
- Form tạo bộ chỉ tiêu và mẫu báo cáo có phiên bản/nháp/preview rõ ràng.
- Có trạng thái loading, empty, missing-data, unauthorized; tránh nút inert hoặc chỉ có hình thức.
- Bootstrap/JS/CSS và font phải được phục vụ nội bộ, không phụ thuộc CDN khi không có Internet.

---

# 19. THIẾT KẾ CƠ SỞ DỮ LIỆU POSTGRESQL – MÔ HÌNH CHUẨN HÓA

**Yêu cầu:** tạo ERD thực tế, từ điển dữ liệu, quan hệ FK, unique/check/index, migration và quy tắc effective-date **trước** khi phát triển forms/reports. Danh sách dưới đây là logical model; tên model/table có thể điều chỉnh nếu lập mapping tương đương và không tạo trùng bảng.

## 19.1. User, phòng dùng chung, phân quyền

| Model/bảng | Trường và ràng buộc trọng tâm |
|---|---|
| `User` | Django `AUTH_USER_MODEL`, login source (LOCAL/LDAP), email/active, metadata |
| `UserProfile` | user FK, thông tin cá nhân, đơn vị công tác nếu có **theo user**, không gắn trực tiếp với Department |
| `Department` | code unique, name, parent_department nullable, status, effective_from/to; **KHÔNG `organization_unit_id`** |
| `UserDepartmentAssignment` | user FK, department FK, role, is_primary, from/to, unique active constraints |
| `UserOrganizationScope` | user FK, organization_unit FK, scope mode, from/to, permissions |
| `ApprovalAssignment` | leader_user FK, department FK/role scope, organization_unit scope FK nullable, indicator/indicator_group scope nullable, priority, substitute flag, from/to; phải kiểm tra người duyệt được phép |
| `RoleAssignment` | Django Group + quyền và phạm vi bổ sung nếu cần; tránh trùng lặp permission engine |
| `SystemSetting` | key, typed value, scope, validation, audit; secret trong env/secret store |
| `AuditLog` | actor, action, object, old/new diff (sanitize), ip, timestamp, reason, correlation_id |

**Ràng buộc quan trọng:** `Department` không có FK đến `OrganizationUnit`. `UserDepartmentAssignment` chỉ liên kết User–Department. `UserOrganizationScope` độc lập với phòng. `ApprovalAssignment` gắn quyền xử lý của một lãnh đạo trên **dữ liệu của đơn vị**, không tạo cấu trúc phòng ban theo mạng lưới. Chống overlap không hợp lệ của assignment thời gian bằng validation/constraint thích hợp.

## 19.2. Mạng lưới và khu vực

| Model/bảng | Trường và ràng buộc |
|---|---|
| `OrganizationUnit` | id, code, name, type, parent FK nullable, effective_from/to, status; code unique; quy tắc regex/cấp và mã PGD |
| `OrganizationUnitHistory` hoặc `OrganizationRelationVersion` | unit, old/new parent, code/name, valid range, operator, reason; cho phép truy vấn as-of |
| `ReportRegion` | code unique, name, description, owner, access scope, status |
| `ReportRegionVersion` | region FK, version, valid_from/to, status, created_by, change_reason |
| `ReportRegionMember` | region_version FK, branch_type_1 FK, display_order; unique(region_version, branch), check `unit_type=BRANCH_TYPE_1` trong service/DB trigger nếu cần |

- Không tạo `OrganizationUnit` loại REGION.
- Mã CN1 6 ký tự `CN` + 4 số, Hội sở/CN2 4 số; PGD 6 số với prefix mã cha. Các quy tắc liên bảng/kiểu cha phải được enforce bằng model/service transaction + tests, không chỉ bởi JS.
- `OrganizationRelationVersion` phải quản lý hiệu lực đủ để phân giải cơ cấu tại thời điểm, tránh chỉ lưu một parent hiện tại khi cần báo cáo lịch sử.

## 19.3. Chỉ tiêu, bộ chỉ tiêu và công thức

| Model/bảng | Trường và ràng buộc |
|---|---|
| `IndicatorGroup` | code, name, parent nullable, order, status |
| `Indicator` | code unique, name, type, origin, currency/unit, decimal/scale, polarity, frequency config, aggregation, target definition, from/to |
| `IndicatorFrequency` | indicator FK, frequency enum, from/to, primary flag |
| `AggregationRule` | indicator FK, spatial/temporal aggregation, numerator/denominator/weight, parent-child scope rule, from/to |
| `IndicatorSet` | code unique, name, owner, sharing_scope, status |
| `IndicatorSetVersion` | set FK, version, state DRAFT/PUBLISHED/ARCHIVED, from/to, creator, reason |
| `IndicatorSetNode` | set_version FK, parent self-FK nullable, node_type GROUP/INDICATOR/FORMULA/TEXT/SPACER, indicator FK nullable, label, numbering, order, style JSONB; không cycle |
| `Formula` | code, target indicator, kind, status |
| `FormulaVersion` | formula FK, version, expression AST/DSL JSONB, from/to, status, approval info, dependencies hash |
| `FormulaDependency` | formula_version FK, referenced_indicator FK, dependency role, period reference |
| `AchievementRule` | indicator/target type, baseline rule, actual rule, plan rule, expression, from/to, status |

Không nhất thiết phải trùng đủ bảng nếu kiến trúc gộp hợp lý, nhưng **các khái niệm phải tách được**: chỉ tiêu chuẩn, chỉ tiêu trong bộ, dòng trình bày và công thức áp dụng.

## 19.4. Kỳ, kế hoạch, số liệu

| Model/bảng | Trường và ràng buộc |
|---|---|
| `ReportingPeriod` | type, fiscal_year, start/end, cut_off, deadline, status; period_code unique |
| `BusinessPlan` | org FK, indicator FK, period FK, target_type, value, baseline metadata, state |
| `BusinessPlanVersion` | plan FK, version, value, effective dates, reason, creator, publishing state |
| `PlanAllocation` | parent org FK, child org FK, plan/indicator/period/version, value, assigned_by; valid parent-child |
| `InputBatch` | import id, file metadata/checksum, user, status, counters, timestamp |
| `InputRow` | batch FK, row number, source fields, validated status, validation errors, linked result |
| `PerformanceSubmission` | org FK, reporting_period FK, submitter, user_department_snapshot, approver FK, state, submitted_at, note |
| `PerformanceResult` | org FK, indicator FK, period FK, submission FK, current value/version status; logical unique official `(org,indicator,period,data_basis)` |
| `PerformanceResultVersion` | result FK, version, Decimal value, source, state, reason, effective date, actor, approval reference |
| `ApprovalAction` | submission FK/correction FK, actor, action SUBMIT/RETURN/APPROVE, comment, timestamp |
| `CorrectionRequest` | original result version FK, proposed value, reason, requester, approver, state |
| `CalculatedResult` | indicator, org, period, value, formula version, dependencies/checksum, evaluation timestamp; cache invalidation policy |

**Lưu ý thiết kế:** tránh xung đột `status` giữa phiên bản và submission. Có thể lưu giá trị đã duyệt như các version bất biến + con trỏ `official_version`, tránh update phá lịch sử; unique constraints áp dụng lên bản `official` đang hiệu lực bằng transaction phù hợp. Tách `unit of measure` khỏi `currency`, kiểm soát currency conversion và precision.

## 19.5. Báo cáo hợp nhất

| Model/bảng | Trường và ràng buộc |
|---|---|
| `ReportTemplate` | code unique, name, kind TABULAR/NARRATIVE/COMBINED/REGIONAL, owner, sharing_scope, status |
| `ReportTemplateVersion` | template FK, version, indicator_set_version FK nullable, layout config JSONB, date rules, region binding rules, print settings, state |
| `ReportTemplateColumn` | template_version FK, key, column_type, period/source rule, header_group, order, number_format, rule version |
| `ReportTemplateRow` | template_version FK, indicator_set_node FK nullable, row_type, label override, order, visibility; optional if generic nodes already suffice |
| `ReportTemplateSection` | template_version FK, parent nullable, type, label, content template, order, style/visibility JSONB |
| `NarrativeRule` | section FK, indicator deps, condition DSL, sentence template, missing policy, priority |
| `ReportRun` | template_version FK, user, report kind, org/region scope, date parameters, indicator_set_version, region_version, plan/formula refs, status, timestamps |
| `ReportRunBranch` | report_run FK, CN1 id, order, code/name snapshot; chỉ dùng khi scope là vùng |
| `ReportRunValue` | report_run FK, indicator, org/scope, period role, Decimal raw, unit/scale, source version/provenance, displayed value metadata |
| `ReportRunSection` | run FK, section/template section FK, generated_text, edited_text, editor/timestamp, source_hash, stale_flag |
| `ReportRunSnapshot` | run FK, config snapshot JSONB, full scope/plan/formula/map hash, render payload/checksum |
| `ReportExport` | run FK, xlsx/pdf/docx format, private file path, checksum, creator, created_at |

- Một `ReportRun` gắn duy nhất với mẫu version cụ thể; nhiều file xuất của cùng run được liên kết qua `ReportExport`.
- `ReportRunValue` lưu giá trị chuẩn hóa, không chỉ các chuỗi định dạng; từng ô/nội dung có thể truy vấn nguồn và công thức.
- Không tạo bảng `regional_report_templates` và `regional_report_runs` **trùng nguyên chức năng** nếu `ReportTemplate`/`ReportRun` đủ đáp ứng. Nếu dùng mô hình mở rộng vùng 1:1 thì giải thích rõ quan hệ và không trùng trách nhiệm lưu template/run.
- Dữ liệu snapshot quan trọng phải đảm bảo mở lại báo cáo đã chốt không cần tính lại từ dữ liệu hiện hành.

## 19.6. Giải trình, cảnh báo, xếp hạng, hệ thống

- `PerformanceExplanation`, `ExplanationHistory`.
- `AlertRule`, `AlertEvent`, `Notification`.
- `RankingRule`, `RankingRuleDetail`, `RankingResult`.
- `BackupHistory`, `JobExecutionLog`.

## 19.7. Ràng buộc kỹ thuật chung

- Dùng `DecimalField/Numeric`, không Float cho giá trị tài chính/rate tính chính thức; Decimal precision tùy đơn vị.
- ForeignKey, UniqueConstraint, CheckConstraint, composite index cho `(org, indicator, period, status)`, `(region, version)`, `(template, version)`, `(run, indicator, org)`; thêm index sau khi phân tích EXPLAIN.
- Transaction cho sinh mã PGD, import, chuyển trạng thái phê duyệt, giao kế hoạch, tạo snapshot; xử lý optimistic locking/concurrent edits khi nhiều User thao tác.
- UTC trong DB nếu dùng Django timezone-aware; hiển thị Asia/Ho_Chi_Minh. Sử dụng date cho kỳ ngày; timezone cho timestamp.
- Không dùng CASCADE để xóa mất dữ liệu lịch sử nghiệp vụ; dùng PROTECT/soft-deactivate phù hợp.
- Với lịch sử effective-dating, kiểm soát khoảng thời gian hiệu lực chồng lấn trái phép và đảm bảo tính nhất quán khi chuyển cơ cấu.
- Lưu riêng `created_at`, `updated_at`, `created_by`, `updated_by` khi thích hợp.
- Có script dữ liệu khởi tạo có thể chạy lặp, migration versioned, rollback plan an toàn.

---

# 20. AN TOÀN THÔNG TIN, VẬN HÀNH VÀ SAO LƯU

## 20.1. Bảo mật

- HTTPS qua chứng thư nội bộ khi production; CSRF, XSS output escaping, SQL injection prevention, secure cookies, session timeout, clickjacking protection, rate limit đăng nhập, bảo vệ file upload, sanitization tên file.
- Bảo vệ quyền server-side trên CRUD, report preview/render/export, lịch sử, API, tài liệu xuất và file đính kèm. Không cho người không có quyền đoán URL để tải báo cáo của đơn vị khác.
- Tách cấu hình bí mật khỏi source code; `.env.example` chỉ có placeholder, không chứa mật khẩu thật.
- Quản lý vai trò Administrator/Report Publisher/Approver rõ ràng; log thay đổi quyền và công thức.
- Chặn SSRF, template injection, CSV/Excel formula injection, nạp file độc hại, injection từ DSL công thức/section.
- Tải PDF/DOCX/XLSX qua storage nội bộ đã xác thực; không phục vụ bản sao lưu/dữ liệu nhạy cảm từ thư mục web công khai.

## 20.2. Hiệu năng

- Tối ưu queryset qua `select_related`/`prefetch_related`, tránh N+1.
- Report engine batch-fetch metrics theo tập chỉ tiêu–chi nhánh–kỳ, không truy vấn một lần mỗi ô.
- Caching có version key/permission-aware; invalidation khi số liệu hoặc kế hoạch được duyệt mới.
- Phân trang cho danh sách, xử lý report lớn theo job với trạng thái, chống tạo report trùng; timeout an toàn và giới hạn tài nguyên.
- Kiểm tra khả năng tăng số lượng đơn vị, bộ chỉ tiêu, nhiều phiên bản và dữ liệu lịch sử.

## 20.3. Sao lưu và phục hồi

- Backup PostgreSQL `pg_dump`, metadata, lịch sao lưu, retention, lưu vị trí ngoài thư mục public, mã hóa/kiểm soát quyền khi cần.
- Hỗ trợ cấu hình backup thủ công/tự động, kiểm tra kết quả và log; báo cáo lỗi cụ thể.
- Restore `pg_restore` chỉ thực hiện có kiểm soát ở môi trường riêng trước, không ghi đè production bằng một nút bấm không kiểm soát.
- Backup gồm dữ liệu cơ sở dữ liệu **và** file liên quan (tài liệu xuất, file upload, log/audit quan trọng nếu lưu ở nơi khác) theo chính sách; kiểm thử khôi phục để bảo đảm hệ thống chạy được.

## 20.4. Triển khai

- Hỗ trợ máy chủ Linux hoặc Windows Server phù hợp; ưu tiên Docker Compose cho app, PostgreSQL, reverse proxy, Redis/Celery khi dùng.
- Dùng volume bền vững; `healthcheck`, environment separation, migration bootstrap có kiểm soát, static collection, lịch backup.
- Tài liệu đầy đủ cho cài đặt **không cần Internet khi vận hành**, các bundle static/vendor có thể được đóng gói nội bộ.
- Có cấu hình logging, monitoring căn bản, xử lý sự cố LDAP/DB/queue, quy trình upgrade và rollback.

---

# 21. TEST CASES VÀ TIÊU CHÍ NGHIỆM THU

## 21.1. Test quản trị và cơ cấu

1. Đăng nhập LOCAL, LDAP (LDAP có thể kiểm thử qua mock/test server khi thiếu máy chủ AD thực tế), logout, account lock, phân nhóm quyền.
2. Cấu hình một Department dùng chung, gán User thuộc hai CN khác nhau; **không tạo department gắn CN**.
3. Lãnh đạo phòng có scope chỉ CN0001 không duyệt được kết quả CN0002 dù phòng có cùng tên.
4. Tạo CN0001, Hội sở 1001, CN2 1234, PGD 100101/123401; từ chối sai cấp, mã sai, trùng mã, chu trình.
5. Sáp nhập/chuyển PGD có hiệu lực và giữ nguyên báo cáo lịch sử.
6. Tạo vùng gồm CN0001/CN0002/CN0003; chặn thành viên không phải CN1, trùng trong cùng version, giữ snapshot vùng cũ.

## 21.2. Test chỉ tiêu, công thức, bộ SLCN

7. Tạo indicator nhập tay và indicator công thức, sửa metadata và ngày hiệu lực; phân biệt STOCK/FLOW/RATIO/AVERAGE/COUNT.
8. Tạo bộ chỉ tiêu mới qua giao diện, có nhóm lớn/nhóm con/dòng tỷ trọng/dòng công thức, kéo-thả, in số I/1/a; lưu v1, phát hành v2 và tái mở v1.
9. Seed mẫu SLCN có nhóm I–VII, chỉ tiêu tiền tệ/khách hàng/kỳ hạn/nhóm nợ/nợ xấu/XLRR/dịch vụ/tài chính/lãi suất.
10. Kiểm tra ranh giới nhóm kỳ hạn chưa xác nhận: không tự tính tổng khi chồng lấn/thiếu phạm vi.
11. Formula parser chặn eval/SQL, phát hiện vòng lặp, data missing, chia 0, mismatch units, sai kỳ và thay đổi version.
12. Cùng một indicator/catalog được sử dụng trong 2 bộ chỉ tiêu nhưng chỉ có một giá trị chính thức cùng khóa nghiệp vụ.
13. Kiểm thử quy ước lưu phần trăm, chênh lệch điểm phần trăm, giá trị âm, tỷ giá và rounding.

## 21.3. Test kế hoạch, nhập và phê duyệt

14. Tạo kế hoạch năm/quý/tháng theo rule; giao CN1 → Hội sở/CN2 → PGD, kiểm tra tổng và phiên bản.
15. Dư nợ có `END_BALANCE` và `INCREMENTAL_GROWTH`: cùng Actual nhưng hai công thức KHTT cho kết quả đúng khác nhau; không hard-code actual/plan.
16. Nhập theo DAILY/MONTHLY/QUARTERLY/YEARLY, các chỉ tiêu đa tần suất, kiểm tra không cộng trùng.
17. Import XLSX/CSV hợp lệ/sai/trùng/mã số 0 đầu, dry-run, idempotency, rollback.
18. Người thực hiện gửi → lãnh đạo phòng được phân công duyệt hoặc trả lại; self-approve bị chặn; không sinh bước duyệt thứ ba.
19. Điều chỉnh bản đã duyệt qua version mới, bản cũ còn, run FINAL cũ không bị sửa.
20. Mạng lưới có kết quả cha `INCLUDES_CHILDREN` và con, tổng CN1 đúng không cộng trùng.

## 21.4. Test biểu SLCN, BaocaoCN và báo cáo khu vực

21. Từ mẫu SLCN, chọn chi nhánh/ngày, render header nhiều tầng, nhóm I–VII và các cột kỳ cũ/đầu tháng/KH/quy đổi, biến động/kỳ; xuất XLSX/PDF đúng bố cục nhiều trang.
22. Từ mẫu BaocaoCN, render bảng tóm tắt + các tiểu mục Nguồn vốn, Dư nợ, Nợ xấu, Dịch vụ, XLRR, Tài chính; dữ liệu lời văn phải khớp bảng.
23. Cho phép thêm/sửa/xóa/reorder nhóm, dòng và section trong mẫu từ giao diện; xuất DOCX/PDF tiếng Việt.
24. Dữ liệu thiếu không bịa câu/giá trị; xử lý biến động âm/đổi dấu, chỉ tiêu tỷ lệ %/điểm phần trăm.
25. Ranking `thứ X/Y` xuất hiện đúng chỉ khi có ranking rule + tập so sánh đủ điều kiện.
26. Báo cáo vùng kiểu A có ba ngày, hai nhóm so sánh +/- và %, KHTT quý/năm và dòng tổng cuối; số vùng tính từ gốc chứ không bình quân % CN1.
27. Báo cáo vùng kiểu B có nhóm chỉ tiêu, mỗi CN1 là một cột hoặc mỗi CN1 có nhóm cột KH–TH–KHTT; cùng source với kiểu A.
28. Tạo run tháng 10 → 11 → 12/2026 từ một template: tự chuyển đúng ngày tham chiếu, kế hoạch; layout giữ nguyên; run trước bất biến.
29. Đổi RegionVersion, IndicatorSetVersion, FormulaVersion sau khi chốt; xuất lại run cũ vẫn không thay đổi.
30. Cùng một chỉ tiêu/ngày/đơn vị xuất hiện ở SLCN, BaocaoCN và vùng phải khớp về giá trị và provenance.
31. Xuất Excel/PDF/DOCX thực tế, không mất cột, giữ merge/multiheader/chữ ký, footer, tiếng Việt; kiểm tra file có thể mở.
32. Phân quyền đọc run, xuất file, xem tổng vùng; không để lộ dữ liệu ngoài quyền.

## 21.5. Test giải trình, cảnh báo, xếp hạng và vận hành

33. Phát hiện chỉ tiêu không đạt theo evaluation rule, tạo giải trình, ghi nhận bổ sung và thời hạn.
34. Cảnh báo quá hạn/biến động, không gửi trùng lặp và không lộ dữ liệu.
35. Xếp hạng theo chỉ tiêu và tổng hợp có trọng số; có quy tắc tie và missing-data.
36. Dashboard truy xuất dữ liệu thực, lọc đúng quyền, drill-down không cộng trùng.
37. Backup, khôi phục trên staging, kiểm soát quyền, báo lỗi khi thất bại.
38. Chạy migration từ DB mới và kịch bản nâng cấp DB hiện có, không mất dữ liệu.

## 21.6. Tiêu chí nghiệm thu không thương lượng

- Hệ thống chạy với PostgreSQL và giao diện đầy đủ; đăng nhập và phân quyền hoạt động.
- Mạng lưới ba cấp đúng và Phòng/Bộ phận chỉ nằm trong module hệ thống chung.
- Bộ chỉ tiêu mới tạo/chỉnh sửa/phiên bản hóa được hoàn toàn trên giao diện; không sửa code.
- Có seed `SLCN_BRANCH_DETAIL`, `BRANCH_BUSINESS_PERFORMANCE_NARRATIVE`, `REGIONAL_LOAN_ANALYSIS` và người dùng có thể thay đổi chúng.
- Tạo bảng SLCN theo bộ chỉ tiêu nhiều cấp, xuất Excel/PDF.
- Tạo báo cáo thuyết minh BaocaoCN từ cùng dữ liệu, xuất DOCX/PDF, cho phép chỉnh lời văn có audit.
- Tạo vùng từ các CN1, báo cáo kiểu A và B, tính chênh lệch/tỷ lệ/KHTT và dòng tổng chính xác.
- Lưu mẫu/tạo kỳ tiếp theo/mở lại lịch sử; run FINAL và version đã chốt bất biến.
- Phê duyệt chỉ hai vai trò, số liệu chưa duyệt không được dùng làm chính thức.
- Có cảnh báo, giải trình, xếp hạng, Dashboard, backup/restore và kiểm thử tự động.
- IDE AI không được đánh dấu hoàn thành bằng mock UI hoặc khẳng định tính năng LDAP/restore đã test thực tế khi chỉ mới chạy mock; phải phân biệt môi trường mô phỏng với kiểm thử trên hạ tầng thật.

---

# 22. CẤU TRÚC SOURCE CODE VÀ FILE BÀN GIAO

```text
business_performance_management/
├── manage.py
├── requirements.txt
├── pyproject.toml                   # nếu dùng, tránh trùng nguồn dependency
├── .env.example
├── .gitignore
├── README.md
├── Dockerfile
├── docker-compose.yml
├── config/
│   ├── settings/                   # base/dev/prod
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── apps/
│   ├── core/
│   ├── accounts/
│   ├── common_settings/
│   ├── organization/
│   ├── indicators/
│   ├── periods/
│   ├── planning/
│   ├── formulas/
│   ├── performance/
│   ├── imports/
│   ├── approvals/
│   ├── reporting/
│   ├── regional_reporting/
│   ├── ranking/
│   ├── explanations/
│   ├── alerts/
│   ├── notifications/
│   ├── dashboard/
│   ├── auditlog/
│   └── backup/
├── templates/
│   ├── base.html
│   ├── components/
│   ├── accounts/
│   ├── indicators/
│   ├── planning/
│   ├── performance/
│   ├── reporting/
│   ├── dashboard/
│   └── ...
├── static/
│   ├── css/
│   ├── js/
│   ├── vendor/
│   └── images/
├── media/                            # private storage policy
├── backups/                          # không nằm dưới public web root
├── logs/
├── tests/
│   ├── test_security.py
│   ├── test_org.py
│   ├── test_indicator_set.py
│   ├── test_formula.py
│   ├── test_planning.py
│   ├── test_approval.py
│   ├── test_report_tabular.py
│   ├── test_report_narrative.py
│   ├── test_region.py
│   └── test_snapshot_export.py
├── scripts/
│   ├── seed_demo.py
│   └── verify_installation.py
└── docs/
    ├── architecture.md
    ├── erd.md
    ├── data_dictionary.md
    ├── business_rules.md
    ├── assumptions_and_open_decisions.md
    ├── reference_mapping.md
    ├── security_roles_matrix.md
    ├── formula_dsl.md
    ├── report_engine_design.md
    ├── report_templates_guide.md
    ├── workflows.md
    ├── deployment.md
    ├── ldap_setup.md
    ├── backup_restore.md
    ├── testing_and_acceptance.md
    ├── user_guide.md
    └── references/                  # hai PDF tham chiếu nếu người dùng cung cấp vào project
```

**Bàn giao:** đầy đủ files models, migrations, admin, forms, views, URLs, services, templates, CSS/JS, test, seed, cấu hình môi trường, Docker, README, ERD và hướng dẫn quản trị/user. Không đưa password thật trong seed/repo. Fixture DEMO phải gắn nhãn rõ, không sử dụng làm số liệu chính thức.

**Ghi chú về file mẫu:** IDE AI phải đọc trực tiếp `docs/references/SLCN.pdf` và `docs/references/BaocaoCN.pdf` khi chúng có trong repository. Nếu chưa được sao chép vào project, đặc tả này có đầy đủ cấu trúc chức năng để bắt đầu phát triển; không tuyên bố đã pixel-match với PDF khi chưa kiểm tra bản gốc.

---

# 23. CÁCH IDE AI PHẢI TRIỂN KHAI VÀ BÁO CÁO TIẾN ĐỘ

## 23.1. Giai đoạn 0 – Khảo sát và gap analysis

- Đọc tất cả source code hiện có, dependencies, migrations, DB schema, service, screens, tests.
- Đọc tài liệu đặc tả này và hai PDF mẫu khi có.
- Lập bảng `Requirement → Module → Model → Service → Screen → Test → Status`.
- Chỉ rõ những điểm thay đổi so với source code hiện tại và chiến lược migration không mất dữ liệu.
- Đề xuất quyết định còn thiếu **dưới dạng cấu hình** (ví dụ công thức KHTT Dư nợ, ranh giới kỳ hạn, chính sách thiếu dữ liệu, định nghĩa CBNV).

## 23.2. Giai đoạn 1 – Architecture + ERD

- Thiết kế quan hệ User–Department–OrganizationScope–ApprovalAssignment đúng quy tắc.
- Thiết kế cây mạng lưới, vùng báo cáo, lịch sử và unique mã.
- Thiết kế chỉ tiêu Catalog, IndicatorSetVersion, FormulaVersion, PlanVersion, ResultVersion và unified ReportTemplate/Run.
- Vẽ ERD, data dictionary, state diagram phê duyệt, report pipeline, date rules, RBAC matrix.
- Trình bày các giả định và kiểm tra logic; tạo file `docs/` trước khi dựng UI.

## 23.3. Giai đoạn 2 – Nền tảng và danh mục

- Tạo Django project, PostgreSQL, settings, auth LOCAL/LDAP, phạm vi quyền, menu/layout, module phòng ban dùng chung, module mạng lưới, vùng.
- Có migrations và tests.

## 23.4. Giai đoạn 3 – Bộ chỉ tiêu, kế hoạch và nguồn dữ liệu

- Danh mục chỉ tiêu, nhóm và bộ chỉ tiêu động; editor cây, phiên bản, seed SLCN.
- Reporting periods, PlanTargetDefinition, TOP-DOWN planning, phiên bản kế hoạch, import Excel/CSV.
- Formula Engine, achievement rules, aggregation, test loại dữ liệu/đơn vị.
- Kết quả, approval hai vai trò, correction versions, audit.

## 23.5. Giai đoạn 4 – Trình tạo báo cáo động

- MetricResolver dùng chung (nguồn đã duyệt, plan, formula, region).
- Template/version/run/snapshot, column/date/section/narrative DSL.
- Seed bảng SLCN và xuất XLSX/PDF.
- Seed báo cáo BaocaoCN, bảng tóm tắt + thuyết minh; xuất DOCX/PDF.
- Báo cáo khu vực hai kiểu A/B, phép tổng vùng chính xác, xếp hạng/drill-down.
- Lưu mẫu/tái sử dụng kỳ mới/lịch sử; kiểm tra nhất quán các báo cáo.

## 23.6. Giai đoạn 5 – Điều hành và vận hành

- Dashboard, cảnh báo, giải trình, ranking, notifications.
- Phân quyền báo cáo, hiệu năng batch/async khi cần, backup/restore.
- Security audit, end-to-end tests, kiểm thử tài liệu xuất, test deploy LAN/VPN.

## 23.7. Quy tắc làm việc bắt buộc

1. Không ghi đè dự án hiện có khi chưa xem tác động; sửa có kế hoạch và migration.
2. Không sửa hàng loạt theo cảm tính; triển khai từng module chạy được rồi mới mở rộng.
3. Không tạo các nút giả, mock report, TODO/stub rồi ghi `done`.
4. Không hard-code chỉ tiêu, tên CN, khu vực, mẫu báo cáo, ngày chốt hoặc công thức KHTT vào templates/views.
5. Không tạo các bảng `departments` gắn CN; không biến vùng báo cáo thành cấp mạng lưới.
6. Không phát sinh workflow duyệt cấp thứ ba dù biểu mẫu có nhiều khối chữ ký.
7. Không sử dụng API nguồn bên ngoài trong phiên bản hiện tại; API nội bộ phục vụ web/designer vẫn có thể dùng.
8. Chỉ dùng dữ liệu đã duyệt cho báo cáo chính thức; DEMO phải tách môi trường.
9. Mọi kết quả tính/report phải có unit, period, version và provenance; tránh rò rỉ dữ liệu theo quyền.
10. Sau mỗi thay đổi model cần chạy migrations, tests và xác nhận không làm hỏng nghiệp vụ hiện hữu.
11. Tài liệu mới phải nằm trong repository, không chỉ trả lời qua chat.
12. Nếu gặp giới hạn context/tài nguyên, ưu tiên module hoàn chỉnh thay vì tạo toàn bộ folder rỗng; tường trình phần chưa hoàn thiện.

## 23.8. Báo cáo sau mỗi giai đoạn

IDE AI phải xuất bản tóm tắt:

- Hạng mục đã triển khai, tình trạng `DONE/PARTIAL/NOT_STARTED` kèm bằng chứng.
- Danh sách file thêm/sửa.
- Migrations và thay đổi dữ liệu.
- Unit/integration/E2E test đã chạy, số test đạt/lỗi, đầu ra export đã kiểm thử.
- Lỗi còn tồn tại, giả định/chính sách chưa được xác nhận.
- Câu lệnh cài đặt, lệnh khởi động và quy trình chạy thử trên dữ liệu DEMO.
- Phạm vi giai đoạn tiếp theo.

---

# 24. CÁC KỊCH BẢN NGHIỆM THU ĐẦU-CUỐI PHẢI CHẠY ĐƯỢC

## Kịch bản A – Bộ chỉ tiêu SLCN và cập nhật version

1. Quản trị viên mở `Danh mục chỉ tiêu → Bộ chỉ tiêu`.
2. Tạo bộ `SLCN` v1, có nhóm I–VII và các dòng con/tỷ trọng.
3. Phát hành; thêm một chỉ tiêu mới trong nhóm Tín dụng → phát hành v2.
4. Sửa nhãn hiển thị một dòng mà không sửa tên catalog chung.
5. Mở lại mẫu/report chốt với v1 vẫn thấy cấu trúc cũ; khi tạo run mới có thể chọn v1/v2 qua diff.

## Kịch bản B – Biểu số liệu chi nhánh

1. Nhập và duyệt số liệu cho một CN ở ngày báo cáo và mốc đầu năm/đầu tháng (dữ liệu fixture DEMO minh bạch).
2. Chọn mẫu `SLCN_BRANCH_DETAIL`, CN, report_date.
3. Bảng nhiều tầng hiển thị số từ DB, tỷ trọng, biến động, kế hoạch quý/năm theo từng rule.
4. Có cảnh báo thiếu dữ liệu, không hiện con số giả.
5. Xuất Excel/PDF mở được, bảng phân trang đúng, giữ cấu trúc I–VII.

## Kịch bản C – Báo cáo thuyết minh chi nhánh

1. Chọn mẫu `BRANCH_BUSINESS_PERFORMANCE_NARRATIVE` cùng CN, cùng ngày và source.
2. Tạo bảng chỉ tiêu trọng tâm và các đoạn Nguồn vốn, Dư nợ, Nợ xấu, Dịch vụ, XLRR, Tài chính.
3. Câu `tăng/giảm`, cơ cấu, bình quân/CBNV, thứ hạng xuất hiện chỉ khi có dữ liệu/rule hợp lệ.
4. Số liệu trong bảng và đoạn văn khớp với SLCN cùng run snapshot/source.
5. Người dùng được sửa phần nhận xét định tính có audit, chốt, xuất DOCX/PDF.

## Kịch bản D – Báo cáo khu vực

1. Chọn vùng gồm CN0001, CN0002 và CN0003.
2. Tạo kiểu A với một chỉ tiêu Dư nợ, hai mốc 31/12/2025 và 30/09/2026, ngày báo cáo 31/10/2026, cột +/- và %, KHTT QIV/năm.
3. Dòng tổng vùng được tính từ tổng số liệu và kế hoạch hợp lệ, không trung bình tỷ lệ của các CN1.
4. Tạo kiểu B cùng vùng, hàng là Nguồn vốn/Dư nợ/Nợ xấu..., cột là CN1 và tổng vùng.
5. Xuất Excel/PDF và drill-down theo quyền.

## Kịch bản E – Tái sử dụng kỳ sau và lịch sử

1. Lưu một mẫu khu vực và một mẫu SLCN/BaocaoCN.
2. Tạo báo cáo 31/10/2026 rồi kỳ 30/11/2026, 31/12/2026.
3. Các cột ngày tự chuyển; cấu trúc được giữ; số liệu và công thức đọc theo version được chọn.
4. Thay đổi danh sách vùng/công thức/kế hoạch sau đó.
5. Mở lại report tháng 10 FINAL vẫn đúng bản cũ, xuất lại cùng snapshot không sai lệch.

## Kịch bản F – Kiểm soát nghiệp vụ và bảo mật

1. Người thực hiện nhập và gửi; lãnh đạo phòng cùng danh mục phòng nhưng **khác scope CN** bị chặn.
2. Người duyệt đúng scope phê duyệt; không có bước ba.
3. Điều chỉnh số liệu đã duyệt qua phiếu và lưu cả phiên bản trước/sau.
4. User ngoài quyền không tải được báo cáo hoặc file export bằng URL trực tiếp.
5. Khôi phục backup thử nghiệm cho môi trường riêng và kiểm tra dữ liệu/version báo cáo.

---

# 25. LỆNH KHỞI ĐỘNG DỰ ÁN DÀNH CHO IDE AI

**Sau khi đọc hết tài liệu và các tệp tham chiếu, hãy bắt đầu ngay công việc trong workspace theo thứ tự:**

1. Liệt kê code và cấu hình hiện có; nếu dự án trắng, khởi tạo Django/PostgreSQL theo kiến trúc trên.
2. Tạo `docs/gap_analysis.md`, `docs/architecture.md`, `docs/erd.md`, `docs/data_dictionary.md`, `docs/reference_mapping.md`, `docs/business_rules.md`, `docs/assumptions_and_open_decisions.md`.
3. Chỉ rõ mapping từng nhóm/dòng mẫu SLCN và từng section BaocaoCN thành Catalog/Set/Template/Formula/Metric binding. Đánh dấu các quy tắc cần xác nhận, không tự điền số liệu chưa có.
4. Tạo models và migrations nền tảng không trùng lặp; phát triển phân quyền, mạng lưới, danh mục phòng theo User, chỉ tiêu/bộ chỉ tiêu, formula engine, workflow kết quả.
5. Tiếp tục triển khai report engine dùng chung, seed ba mẫu, hệ thống lưu template/version/run/snapshot, nhập liệu, tạo báo cáo và xuất file.
6. Xây dựng tests theo mục 21 và các kịch bản E2E mục 24; chạy được trước khi xác nhận giai đoạn hoàn thành.
7. Tạo README và tài liệu cài đặt/khởi động/triển khai mạng nội bộ, cùng hướng dẫn quản trị cấu hình chỉ tiêu và mẫu báo cáo.

**ĐẦU RA MONG MUỐN:** Một dự án BPM thực tế, không phụ thuộc vào việc lập trình lại khi thêm bộ chỉ tiêu hay sửa mẫu báo cáo; vận hành với Django/PostgreSQL, phân quyền đúng, tính số liệu chính xác, tạo được báo cáo dạng bảng, báo cáo thuyết minh và báo cáo khu vực; lưu mẫu tái sử dụng được và có kiểm thử đầy đủ.
