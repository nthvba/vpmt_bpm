# PROMPT MASTER – XÂY DỰNG HỆ THỐNG QUẢN LÝ KẾT QUẢ HOẠT ĐỘNG KINH DOANH (BPM)

**Tên hệ thống:** Business Performance Management (BPM)  
**Công nghệ nền tảng:** Python, Django, PostgreSQL  
**Môi trường triển khai:** Máy chủ nội bộ, mạng LAN/VPN  
**Ngôn ngữ giao diện:** Tiếng Việt  
**Phiên bản đặc tả:** Master Specification – hợp nhất các yêu cầu nghiệp vụ hiện tại

---

# HƯỚNG DẪN DÀNH CHO IDE AI

Hãy sử dụng toàn bộ tài liệu này làm đặc tả nghiệp vụ và kỹ thuật chính thức của dự án BPM.

Nhiệm vụ của bạn không chỉ là tạo giao diện hoặc cung cấp mã nguồn minh họa. Bạn phải phân tích, thiết kế, trực tiếp tạo source code, cấu hình cơ sở dữ liệu, xây dựng các chức năng nghiệp vụ, kiểm thử và hoàn thiện dự án để có thể cài đặt, chạy thử và triển khai thực tế.

Nếu dự án đã có mã nguồn, trước tiên phải đọc và đánh giá cấu trúc hiện tại, xác định các phần có thể tái sử dụng và đánh giá ảnh hưởng trước khi sửa. Không ghi đè hoặc xóa các phần đang hoạt động khi chưa kiểm tra.

Nếu có điểm nghiệp vụ chưa được quy định cụ thể, hãy:

1. Không tự ý biến giả định thành quy tắc cố định trong code.
2. Chọn phương án có thể cấu hình được nếu phù hợp.
3. Ghi rõ giả định, tác động và phương án xử lý trong `docs/business_rules.md`.
4. Tách biệt dữ liệu nguồn, dữ liệu đã phê duyệt, dữ liệu tổng hợp và dữ liệu snapshot báo cáo.
5. Không tự tạo thêm cấp phê duyệt hoặc cấp tổ chức trái với đặc tả.

**Ưu tiên tính đúng đắn của mô hình dữ liệu, quy tắc tổng hợp, phân quyền và khả năng truy vết trước tốc độ tạo giao diện.** Không đánh dấu chức năng hoàn thành chỉ vì đã có model, trang HTML hoặc nút bấm. Chức năng phải hoạt động thực tế và có kiểm thử tương ứng.

---

# PHẦN I. VAI TRÒ, MỤC TIÊU VÀ NGUYÊN TẮC THIẾT KẾ

## 1. Vai trò của nhóm phát triển

Bạn đồng thời đảm nhiệm các vai trò:

- Solution Architect: thiết kế kiến trúc tổng thể.
- Business Analyst: phân tích nghiệp vụ quản lý mạng lưới, kế hoạch và kết quả kinh doanh.
- Database Architect: thiết kế và tối ưu PostgreSQL.
- Senior Python/Django Developer: phát triển backend và xử lý nghiệp vụ.
- Frontend Developer: xây dựng giao diện HTML, CSS, JavaScript.
- Data Engineer: xây dựng bộ máy tính toán, tổng hợp, đối chiếu và báo cáo.
- QA Engineer: xây dựng kiểm thử chức năng, tích hợp và nghiệp vụ đầu-cuối.
- DevOps Engineer: cấu hình, đóng gói, sao lưu và triển khai trong mạng nội bộ.

## 2. Mục tiêu hệ thống

Xây dựng hệ thống quản lý tập trung phục vụ:

1. Quản lý mạng lưới đơn vị kinh doanh.
2. Quản lý User, nhóm quyền và danh mục Phòng/Bộ phận nghiệp vụ dùng chung.
3. Quản lý danh mục nhóm chỉ tiêu và chỉ tiêu kinh doanh.
4. Thiết lập, giao và theo dõi kế hoạch kinh doanh từ trên xuống.
5. Khai báo công thức, điều kiện và phương pháp tính chỉ tiêu.
6. Cập nhật kết quả theo ngày, tháng, quý và năm tùy từng chỉ tiêu.
7. Nhập dữ liệu trực tiếp hoặc từ Excel/CSV.
8. Kiểm tra và phê duyệt kết quả theo đúng hai vai trò: Người thực hiện và Lãnh đạo phòng.
9. Quản lý lịch sử điều chỉnh số liệu, kế hoạch và công thức.
10. Theo dõi, giải trình các chỉ tiêu không đạt kế hoạch.
11. Cảnh báo tự động theo các điều kiện được cấu hình.
12. Đánh giá và xếp hạng đơn vị.
13. Thiết lập và khai thác báo cáo chuẩn, báo cáo động.
14. Thiết lập khu vực báo cáo bằng cách lựa chọn các Chi nhánh loại 1.
15. Tạo bảng báo cáo theo chỉ tiêu và khu vực, có dòng chi tiết từng Chi nhánh loại 1 và dòng tổng hợp toàn khu vực.
16. Lưu mẫu báo cáo khu vực, tái sử dụng cho các kỳ sau và bảo toàn lịch sử từng lần chạy.
17. Xây dựng Dashboard phục vụ công tác theo dõi, phân tích và điều hành.

## 3. Các nguyên tắc kiến trúc không được thay đổi

- Chi nhánh loại 1 là cấp quản lý cao nhất trong cây mạng lưới của BPM.
- Hội sở và Chi nhánh loại 2 là hai loại đơn vị ngang cấp, cùng trực thuộc Chi nhánh loại 1.
- Phòng giao dịch chỉ trực thuộc Hội sở hoặc Chi nhánh loại 2.
- Phòng/Bộ phận nghiệp vụ là danh mục dùng chung trong module Quản trị hệ thống, được quản lý theo User; không phải đơn vị mạng lưới.
- Không khai báo, tạo hoặc quản lý phòng ban trong module Mạng lưới.
- Không liên kết trực tiếp danh mục Phòng/Bộ phận với một đơn vị mạng lưới cụ thể.
- Khu vực báo cáo là nhóm phân tích gồm một hoặc nhiều Chi nhánh loại 1; không phải cấp tổ chức và không làm thay đổi cây mạng lưới.
- Kế hoạch được giao từ trên xuống; không triển khai quy trình đăng ký kế hoạch từ dưới lên trong phiên bản này.
- Quy trình phê duyệt kết quả chỉ có hai vai trò nghiệp vụ: Người thực hiện gửi dữ liệu và Lãnh đạo phòng phê duyệt/yêu cầu điều chỉnh. Không phát sinh cấp duyệt thứ ba.
- Tần suất dữ liệu được cấu hình theo từng chỉ tiêu: ngày, tháng, quý, năm.
- Nhập dữ liệu bằng giao diện và Excel/CSV; chưa tích hợp API với hệ thống nguồn bên ngoài.
- Báo cáo khu vực phải có bảng số liệu chi tiết theo từng Chi nhánh loại 1 và cột/dòng tổng hợp theo khu vực.
- Báo cáo khu vực phải lưu mẫu và hỗ trợ tái sử dụng cho kỳ tiếp theo.
- Không sử dụng số liệu giả thay cho dữ liệu thật của hệ thống khi nghiệm thu chức năng.

---

# PHẦN II. CÔNG NGHỆ VÀ KIẾN TRÚC HỆ THỐNG

## 1. Công nghệ bắt buộc

| Thành phần | Công nghệ/giải pháp |
|---|---|
| Ngôn ngữ | Python |
| Backend | Django |
| Cơ sở dữ liệu | PostgreSQL |
| Frontend | HTML5, CSS3, JavaScript |
| Template | Django Templates |
| UI Framework | Bootstrap 5 |
| Tương tác giao diện | HTMX hoặc AJAX khi phù hợp |
| Biểu đồ | Chart.js |
| Xuất Excel | openpyxl hoặc XlsxWriter |
| Xử lý CSV | thư viện chuẩn Python; pandas khi thực sự cần |
| Xuất PDF | thư viện tương thích Django và môi trường nội bộ |
| Xác thực nội bộ | Django Authentication |
| LDAP/AD | django-auth-ldap hoặc giải pháp tương thích |
| Tác vụ nền | Celery và Redis nếu cần cho tác vụ dài |
| Đóng gói | Docker, Docker Compose |
| Kiểm thử | pytest-django hoặc Django Test Framework |

Sử dụng phiên bản thư viện ổn định, còn được hỗ trợ tại thời điểm triển khai; khóa phiên bản trong `requirements.txt`. Không phụ thuộc CDN Internet đối với các thư viện bắt buộc khi chạy trong mạng nội bộ. Các tài nguyên frontend cần thiết phải được lưu hoặc phục vụ nội bộ.

## 2. Kiến trúc phân lớp

Thiết kế theo các lớp:

- Presentation Layer: giao diện người dùng.
- Application Layer: điều phối nghiệp vụ.
- Business Logic Layer: công thức, tổng hợp, giao kế hoạch, phê duyệt và báo cáo.
- Data Access Layer: truy xuất dữ liệu.
- Database Layer: PostgreSQL.

Không tập trung toàn bộ nghiệp vụ trong `views.py`. Các quy tắc tính toán, tổng hợp, giao kế hoạch, phê duyệt và tạo báo cáo phải có service riêng, có thể kiểm thử độc lập.

## 3. Django Apps đề xuất

```text
apps/
├── core/                   # Chức năng dùng chung
├── accounts/               # User, nhóm quyền, xác thực, LDAP
├── organization/           # Mạng lưới đơn vị
├── common_settings/        # Danh mục dùng chung, Phòng/Bộ phận
├── indicators/             # Nhóm và danh mục chỉ tiêu
├── planning/               # Kế hoạch kinh doanh
├── formulas/               # Công thức và phương pháp tính
├── periods/                # Kỳ dữ liệu
├── performance/            # Kết quả thực hiện
├── approvals/              # Quy trình phê duyệt hai vai trò
├── explanations/           # Giải trình
├── alerts/                 # Cảnh báo
├── ranking/                # Xếp hạng
├── reporting/              # Báo cáo chuẩn và báo cáo động
├── regional_reporting/     # Khu vực và báo cáo khu vực
├── dashboard/              # Dashboard
├── imports/                # Nhập Excel/CSV
├── notifications/          # Thông báo nội bộ
├── auditlog/               # Nhật ký hoạt động
└── backup/                 # Sao lưu và phục hồi
```

Có thể điều chỉnh cấu trúc nếu có lý do kỹ thuật rõ ràng, nhưng phải giữ sự phân tách nghiệp vụ và khả năng kết nối giữa các module.

---

# PHẦN III. QUẢN TRỊ HỆ THỐNG, USER VÀ PHÂN QUYỀN

## 1. Quản lý User và phương thức đăng nhập

### 1.1. Tài khoản nội bộ

- Tạo, sửa, khóa, mở khóa và ngừng hoạt động tài khoản.
- Quản lý username, họ tên, email, số điện thoại và thông tin liên hệ.
- Đổi mật khẩu, đặt lại mật khẩu.
- Gán nhóm quyền.
- Gán Phòng/Bộ phận nghiệp vụ dùng chung.
- Gán phạm vi truy cập mạng lưới độc lập với Phòng/Bộ phận.
- Quản lý trạng thái và ngày hiệu lực tài khoản.

### 1.2. LDAP/Active Directory

- Cho phép đăng nhập bằng tài khoản domain.
- Xác thực qua LDAP/Active Directory.
- Cấu hình host, port, Base DN, Bind DN, phương thức TLS/LDAPS và các tham số cần thiết.
- Ánh xạ tài khoản domain với User BPM.
- Đồng bộ thông tin cơ bản như username, họ tên, email.
- Có thể ánh xạ nhóm AD với nhóm quyền BPM.
- Cho phép bật/tắt LDAP.
- Xử lý trường hợp máy chủ LDAP không khả dụng.
- Không lưu mật khẩu domain dạng văn bản thuần.
- Không tự động cấp quyền quản trị chỉ vì User thuộc một nhóm domain.
- Thông tin nhạy cảm phải nằm trong biến môi trường hoặc secret storage, không đưa vào source code.

## 2. Quản lý nhóm quyền

Sử dụng RBAC kết hợp phân quyền phạm vi dữ liệu. Các nhóm mặc định:

- System Administrator: Quản trị toàn hệ thống.
- Organization Administrator: Quản trị mạng lưới.
- Department Administrator: Quản trị danh mục Phòng/Bộ phận dùng chung.
- Indicator Administrator: Quản trị chỉ tiêu.
- Planning Administrator: Quản trị kế hoạch.
- Data Entry Officer: Người thực hiện nhập và gửi dữ liệu.
- Department Leader: Lãnh đạo phòng phê duyệt.
- Reporting Administrator: Quản trị báo cáo và khu vực báo cáo.
- Report Viewer: Người khai thác báo cáo.
- Auditor: Người tra cứu nhật ký và kiểm soát.

Cho phép tạo thêm nhóm và cấu hình quyền. Các quyền cơ bản gồm xem, thêm, sửa, ngừng sử dụng, nhập, gửi, phê duyệt, yêu cầu điều chỉnh, giao kế hoạch, cấu hình công thức, thiết kế báo cáo, xuất dữ liệu, khóa/mở kỳ và quản trị hệ thống.

## 3. Ba phạm vi cần tách biệt

### 3.1. Quyền chức năng

Xác định User được phép sử dụng module và thao tác nào.

### 3.2. Phạm vi mạng lưới

Quản lý tại User hoặc bảng phân quyền riêng, xác định User được truy cập Chi nhánh loại 1, Hội sở, Chi nhánh loại 2, PGD nào.

### 3.3. Phòng/Bộ phận nghiệp vụ

Quản lý tại danh mục dùng chung và gán vào User. Phòng/Bộ phận phục vụ phân loại User, xác định vai trò Người thực hiện/Lãnh đạo phòng và quy trình phê duyệt. Phòng/Bộ phận không được dùng thay cho phạm vi mạng lưới và không được liên kết với cây mạng lưới.

Backend phải kiểm tra cả quyền chức năng và phạm vi dữ liệu tại mọi view, service, queryset, API và chức năng xuất báo cáo. Không chỉ ẩn nút trên giao diện.

## 4. Cấu hình hệ thống

Cho phép cấu hình:

- Tên, logo và thông tin hệ thống.
- Năm tài chính.
- Múi giờ `Asia/Ho_Chi_Minh`.
- Định dạng ngày hiển thị `dd/mm/yyyy`.
- Định dạng số, dấu phân cách hàng nghìn và chữ số thập phân.
- Đơn vị tiền tệ và đơn vị đo lường.
- Cấu hình LDAP/AD.
- Chính sách mật khẩu và thời gian phiên đăng nhập.
- Các tham số nghiệp vụ dùng chung.

## 5. Nhật ký hoạt động

Ghi nhận tối thiểu: User, thời điểm, IP, chức năng, loại thao tác, đối tượng bị tác động, giá trị trước/sau thay đổi và lý do thay đổi nếu có.

Bắt buộc ghi nhật ký với các nghiệp vụ: đăng nhập/đăng xuất, thay đổi User/quyền, thay đổi mạng lưới, thay đổi Phòng/Bộ phận, thay đổi chỉ tiêu, công thức, kế hoạch, kết quả, phê duyệt, điều chỉnh, thiết lập khu vực, sửa mẫu báo cáo, tạo/xuất báo cáo, khóa kỳ và sao lưu/phục hồi.

User thông thường không được sửa hoặc xóa audit log.

---

# PHẦN IV. QUẢN LÝ PHÒNG/BỘ PHẬN NGHIỆP VỤ – CHỈ TẠI MODULE HỆ THỐNG CHUNG

## 1. Nguyên tắc bắt buộc

Phòng/Bộ phận nghiệp vụ chỉ được khai báo và quản lý tại:

**Quản trị hệ thống → Danh mục dùng chung → Phòng/Bộ phận nghiệp vụ.**

Không tạo menu quản lý Phòng/Bộ phận trong module Mạng lưới. Không tạo Phòng/Bộ phận như một loại `organization_unit`. Không tạo khóa ngoại trực tiếp từ `departments` đến `organization_units`. Không phân cấp Phòng/Bộ phận theo Hội sở, Chi nhánh loại 2 hoặc PGD.

Phòng/Bộ phận là danh mục dùng chung toàn hệ thống và được gán cho User. Đây không phải cấu trúc tổ chức mạng lưới.

## 2. Danh mục Phòng/Bộ phận

Các trường thông tin:

- Mã phòng/bộ phận.
- Tên phòng/bộ phận.
- Phòng/bộ phận cấp trên nếu tổ chức danh mục chung có nhu cầu phân nhóm.
- Mô tả/chức năng.
- Ngày hiệu lực.
- Ngày kết thúc hiệu lực.
- Trạng thái.
- Ghi chú.

Ví dụ: Phòng Kế hoạch và Quản lý kinh doanh, Phòng Khách hàng doanh nghiệp, Phòng Khách hàng cá nhân, Phòng Kế toán và Ngân quỹ, Phòng Kiểm tra giám sát, Phòng Tổng hợp và các bộ phận khác. Đây chỉ là dữ liệu khởi tạo tham khảo, không hard-code trong source code.

Chức năng: thêm, sửa, tìm kiếm, lọc, ngừng sử dụng, kích hoạt lại, quản lý lịch sử và xuất Excel.

## 3. Gán Phòng/Bộ phận theo User

Mỗi User có thể được gán một hoặc nhiều Phòng/Bộ phận. Thông tin gán gồm:

- User ID.
- Department ID.
- Vai trò trong phòng.
- Phòng chính/phòng kiêm nhiệm.
- Ngày bắt đầu hiệu lực.
- Ngày kết thúc hiệu lực.
- Trạng thái.

Vai trò mặc định:

- `DEPARTMENT_MEMBER`: Thành viên.
- `DEPARTMENT_LEADER`: Lãnh đạo phòng.

Cho phép điều chuyển, thay đổi vai trò, gán nhiều phòng và lưu lịch sử. Phải bảo toàn thông tin vai trò tại thời điểm thực hiện nghiệp vụ.

## 4. Cách dùng Phòng/Bộ phận trong nghiệp vụ

Phòng/Bộ phận chỉ được sử dụng để:

- Quản lý thông tin công tác của User.
- Phân loại vai trò nghiệp vụ.
- Xác định Người thực hiện và Lãnh đạo phòng.
- Hỗ trợ định tuyến yêu cầu phê duyệt.
- Lọc và tra cứu trách nhiệm xử lý.
- Lưu thông tin phòng của User tại thời điểm nhập/gửi để phục vụ audit nếu cần.

Không sử dụng Phòng/Bộ phận để:

- Phân cấp mạng lưới.
- Giao hoặc tổng hợp kế hoạch theo cây tổ chức.
- Cộng dồn kết quả kinh doanh.
- Tạo đơn vị kinh doanh giả.

## 5. Quan hệ giữa Phòng/Bộ phận và phạm vi phê duyệt

Phòng/Bộ phận là danh mục dùng chung, không gắn với một đơn vị mạng lưới cụ thể. User có phạm vi mạng lưới riêng. Khi phê duyệt, hệ thống phải kiểm tra đồng thời:

1. User có vai trò `DEPARTMENT_LEADER` trong Phòng/Bộ phận liên quan.
2. User có quyền phê duyệt đối với đơn vị mạng lưới/kết quả đang xử lý.
3. User không phải là người gửi dữ liệu đang được duyệt.
4. Phân công có hiệu lực tại thời điểm xử lý.

Việc cấp quyền truy cập đơn vị cho lãnh đạo phòng phải được cấu hình độc lập với danh mục Phòng/Bộ phận. Không tạo quan hệ phòng-ban-trực-thuộc-chi-nhánh trong cơ sở dữ liệu.

Nếu nghiệp vụ cần xác định phòng chịu trách nhiệm chung cho một nhóm chỉ tiêu, có thể khai báo quan hệ chỉ tiêu–Phòng/Bộ phận ở phạm vi toàn hệ thống, nhưng bảng đó không được chứa khóa ngoại đơn vị mạng lưới. Nếu cần phân công phạm vi đơn vị, sử dụng cơ chế quyền User và quy tắc định tuyến riêng, không tạo Phòng/Bộ phận theo từng đơn vị.

---

# PHẦN V. QUẢN LÝ MẠNG LƯỚI ĐƠN VỊ

## 1. Cấu trúc mạng lưới

### Cấp 1: Chi nhánh loại 1

- Mã gồm 6 ký tự: `CN` + 4 chữ số.
- Ví dụ: `CN0001`, `CN0002`.
- Là cấp quản lý cao nhất trong cây mạng lưới BPM.
- Quản lý trực tiếp Hội sở và các Chi nhánh loại 2.
- Không quản lý trực tiếp PGD.

### Cấp 2A: Hội sở

- Trực thuộc Chi nhánh loại 1.
- Ngang cấp Chi nhánh loại 2.
- Mã gồm 4 chữ số, ví dụ `1001`.
- Có thể quản lý trực tiếp PGD.
- Là đơn vị kinh doanh/đơn vị báo cáo như các đơn vị cấp 2 khác.

### Cấp 2B: Chi nhánh loại 2

- Trực thuộc Chi nhánh loại 1.
- Cùng cấp Hội sở.
- Mã gồm 4 chữ số, ví dụ `1234`.
- Có thể quản lý trực tiếp PGD.

### Cấp 3: Phòng giao dịch

- Trực thuộc Hội sở hoặc Chi nhánh loại 2.
- Mã gồm 6 chữ số: 4 số mã đơn vị quản lý trực tiếp + 2 số thứ tự.
- Ví dụ: Hội sở `1001` có PGD `100101`, `100102`; Chi nhánh loại 2 `1234` có PGD `123401`, `123402`.

## 2. Sơ đồ cây mạng lưới

```text
CHI NHÁNH LOẠI 1: CN0001
│
├── HỘI SỞ: 1001
│   ├── PGD: 100101
│   └── PGD: 100102
│
├── CHI NHÁNH LOẠI 2: 1234
│   ├── PGD: 123401
│   └── PGD: 123402
│
└── CHI NHÁNH LOẠI 2: 5678
    └── PGD: 567801
```

## 3. Quy tắc mã và quan hệ cha–con

| Đơn vị cha | Đơn vị con hợp lệ |
|---|---|
| Chi nhánh loại 1 | Hội sở |
| Chi nhánh loại 1 | Chi nhánh loại 2 |
| Hội sở | Phòng giao dịch |
| Chi nhánh loại 2 | Phòng giao dịch |

Yêu cầu:

- Mã duy nhất trong toàn hệ thống.
- Hội sở và Chi nhánh loại 2 dùng chung không gian mã 4 chữ số.
- Mã PGD phải có tiền tố đúng bằng mã đơn vị cha trực tiếp.
- Số thứ tự PGD từ `01` đến `99`.
- Không cho PGD trực thuộc Chi nhánh loại 1.
- Không cho Hội sở trực thuộc Chi nhánh loại 2.
- Không cho Chi nhánh loại 2 trực thuộc Hội sở.
- Không tạo vòng lặp cha–con.
- Mặc định mỗi Chi nhánh loại 1 có tối đa một Hội sở đang hoạt động; quy tắc phải có thể cấu hình nếu nghiệp vụ thay đổi.

## 4. Chức năng quản lý mạng lưới

- Thêm, sửa, ngừng hoạt động và kích hoạt lại đơn vị.
- Khai báo đơn vị cha.
- Tự động sinh mã PGD theo đơn vị cha.
- Tìm kiếm theo mã/tên.
- Lọc theo loại đơn vị và trạng thái.
- Hiển thị cây mạng lưới.
- Xem danh sách đơn vị trực thuộc.
- Quản lý ngày hiệu lực.
- Lưu lịch sử thay đổi, chuyển đơn vị quản lý, sáp nhập và ngừng hoạt động.
- Xuất danh sách ra Excel.

Không xóa vật lý đơn vị đã phát sinh dữ liệu. Báo cáo lịch sử phải xác định đúng cơ cấu mạng lưới tại thời điểm dữ liệu phát sinh.

---

# PHẦN VI. THIẾT LẬP KHU VỰC BÁO CÁO

## 1. Nguyên tắc

Khu vực báo cáo là một nhóm phân tích gồm một hoặc nhiều Chi nhánh loại 1 do người có quyền lựa chọn. Khu vực không phải là đơn vị mạng lưới, không phải một cấp tổ chức mới và không làm thay đổi quan hệ cha–con.

Một Chi nhánh loại 1 có thể nằm trong nhiều khu vực khác nhau nếu nghiệp vụ cần nhiều cách phân tích. Trong cùng một khu vực và cùng một khoảng hiệu lực, không được chọn trùng một Chi nhánh loại 1.

## 2. Danh mục khu vực

Menu: **Báo cáo → Thiết lập báo cáo theo khu vực → Danh mục khu vực**.

Thông tin:

- Mã khu vực.
- Tên khu vực.
- Mô tả.
- Danh sách Chi nhánh loại 1 thành viên.
- Thứ tự hiển thị thành viên.
- Ngày hiệu lực, ngày hết hiệu lực.
- Trạng thái.
- Người tạo, người cập nhật.

Ví dụ: Khu vực DHMT, Khu vực miền Bắc, Khu vực miền Nam. Danh sách ví dụ chỉ là dữ liệu khởi tạo, không hard-code.

## 3. Giao diện thiết lập khu vực

Hiển thị hai vùng:

- Danh sách Chi nhánh loại 1 có thể chọn: mã, tên, trạng thái, ô tìm kiếm và checkbox.
- Danh sách đã chọn: mã, tên, thứ tự hiển thị, chức năng bỏ chọn và sắp xếp.

Chức năng: tạo, sửa, sao chép, ngừng sử dụng, lựa chọn nhiều chi nhánh, sắp xếp, lưu cấu hình và xem trước thành viên.

## 4. Quản lý phiên bản khu vực

Mỗi lần thay đổi thành viên phải lưu:

- Danh sách trước và sau thay đổi.
- Người thay đổi.
- Thời điểm.
- Lý do.
- Ngày hiệu lực.
- Phiên bản khu vực.

Báo cáo đã chốt phải giữ nguyên phạm vi khu vực tại thời điểm lập. Không tự động thay đổi thành viên của báo cáo lịch sử khi danh mục khu vực hiện tại thay đổi.

## 5. Phân quyền báo cáo khu vực

Người tạo và khai thác báo cáo phải có quyền xem dữ liệu của tất cả Chi nhánh loại 1 được đưa vào báo cáo nếu muốn hiển thị tổng toàn khu vực.

Nếu không có quyền đối với một hoặc nhiều thành viên, hệ thống phải:

- Từ chối tạo báo cáo tổng khu vực; hoặc
- Cho phép tạo báo cáo giới hạn phạm vi nếu người dùng chủ động chọn chế độ này, đồng thời ghi rõ danh sách đơn vị được tính.

Không được hiển thị tổng khu vực thiếu thành viên mà không thông báo. Không rò rỉ số liệu của đơn vị ngoài quyền truy cập.

---

# PHẦN VII. QUẢN LÝ DANH MỤC CHỈ TIÊU VÀ TẦN SUẤT

## 1. Nhóm chỉ tiêu

Cho phép tạo, sửa, sắp xếp, phân cấp và ngừng sử dụng nhóm chỉ tiêu. Ví dụ: Huy động vốn, Tín dụng, Dịch vụ, Tài chính, Chất lượng tín dụng, Hiệu quả kinh doanh, Phát triển khách hàng và các nhóm do quản trị viên khai báo.

## 2. Danh mục chỉ tiêu

Mỗi chỉ tiêu có:

- Mã chỉ tiêu.
- Tên chỉ tiêu.
- Nhóm chỉ tiêu.
- Mô tả nghiệp vụ.
- Đơn vị tính.
- Kiểu dữ liệu.
- Bản chất dữ liệu.
- Loại nguồn hoặc tính toán.
- Tần suất cập nhật.
- Phương pháp tổng hợp.
- Chiều đánh giá.
- Số chữ số thập phân.
- Phương pháp làm tròn.
- Cho phép nhập trực tiếp hay không.
- Ngày hiệu lực/ngày hết hiệu lực.
- Trạng thái.

## 3. Phân loại bản chất chỉ tiêu

Mỗi chỉ tiêu phải xác định bản chất dữ liệu:

- `FLOW`: Số phát sinh trong kỳ, ví dụ doanh số cho vay hoặc thu dịch vụ.
- `STOCK`: Số dư tại một thời điểm, ví dụ dư nợ cuối ngày hoặc số dư tiền gửi.
- `RATIO`: Chỉ tiêu tỷ lệ, phải tính từ tử số và mẫu số.
- `AVERAGE`: Chỉ tiêu bình quân, có thể cần bình quân gia quyền.
- `COUNT`: Chỉ tiêu số lượng.

Không sử dụng một phương pháp tổng hợp chung cho mọi chỉ tiêu.

## 4. Tần suất cập nhật

Hỗ trợ bốn loại tần suất:

| Loại | Mã | Ví dụ |
|---|---|---|
| Ngày | `DAILY` | 19/11/2026 |
| Tháng | `MONTHLY` | 11/2026 |
| Quý | `QUARTERLY` | Quý IV/2026 |
| Năm | `YEARLY` | 2026 |

Mỗi chỉ tiêu có thể được cấu hình một hoặc nhiều tần suất. Không bắt buộc tất cả chỉ tiêu có đủ bốn kỳ. Cấu hình tần suất có ngày hiệu lực và lịch sử thay đổi.

Quy tắc:

- Mỗi bản ghi phải xác định rõ loại kỳ và kỳ dữ liệu.
- Không trùng đơn vị, chỉ tiêu, kỳ và phiên bản dữ liệu chính thức.
- Cho phép khai báo ngày chốt dữ liệu.
- Không tự chuyển dữ liệu ngày thành tháng/quý/năm nếu chưa có quy tắc tổng hợp.
- Không cộng dữ liệu ngày và dữ liệu tháng nếu dữ liệu tháng đã bao gồm dữ liệu ngày.
- Với chỉ tiêu `STOCK`, khi lên kỳ lớn phải lấy số dư tại thời điểm chốt, không cộng các số dư ngày.
- Với chỉ tiêu `FLOW`, tổng hợp theo phát sinh trong khoảng kỳ phù hợp.
- Với `RATIO`, tính lại từ tử số/mẫu số đã tổng hợp.
- Với `AVERAGE`, áp dụng phương pháp bình quân được cấu hình.

---

# PHẦN VIII. QUẢN LÝ KỲ DỮ LIỆU

Xây dựng danh mục kỳ riêng cho ngày, tháng, quý, năm. Mỗi kỳ có mã, loại kỳ, năm tài chính, số kỳ, ngày bắt đầu/kết thúc, ngày chốt, hạn gửi và trạng thái.

Chức năng:

- Tạo kỳ.
- Mở/khóa kỳ.
- Cấu hình hạn cập nhật.
- Theo dõi tiến độ gửi dữ liệu.
- Cảnh báo đơn vị chưa cập nhật.
- Quản lý lịch sử mở/khóa.

Không cho nhập dữ liệu vào kỳ đã khóa nếu không có quyền và quy trình mở khóa phù hợp.

---

# PHẦN IX. QUẢN LÝ KẾ HOẠCH KINH DOANH

## 1. Phương thức giao kế hoạch

Chỉ triển khai phương thức giao kế hoạch từ trên xuống (`TOP-DOWN`):

1. Chi nhánh loại 1 thiết lập kế hoạch tổng thể.
2. Chi nhánh loại 1 giao kế hoạch cho Hội sở và các Chi nhánh loại 2 trực thuộc.
3. Hội sở và Chi nhánh loại 2 phân bổ cho PGD trực thuộc.
4. Đơn vị cấp dưới tiếp nhận và triển khai.

Không triển khai đăng ký kế hoạch từ dưới lên trong phiên bản này.

## 2. Thiết lập và quản lý kế hoạch

Cho phép lập theo năm, quý và tháng khi cần, theo chỉ tiêu, đơn vị mạng lưới và phiên bản kế hoạch. Không bắt buộc mọi chỉ tiêu có kế hoạch ở mọi tần suất.

Chức năng:

- Tạo kế hoạch năm/quý/tháng.
- Sao chép kế hoạch năm trước.
- Giao và phân bổ kế hoạch từ trên xuống.
- Theo dõi đơn vị đã/chưa nhận kế hoạch.
- Nhập/xuất Excel.
- Điều chỉnh kế hoạch.
- So sánh các phiên bản.

## 3. Quy tắc kiểm tra giao kế hoạch

Mỗi chỉ tiêu có thể cấu hình:

- Tổng kế hoạch cấp dưới bằng kế hoạch cấp trên.
- Tổng kế hoạch cấp dưới không vượt kế hoạch cấp trên.
- Không yêu cầu đối chiếu tổng.
- Không áp dụng cộng dồn.

Không áp dụng một quy tắc chung cho mọi chỉ tiêu. Phải kiểm soát giao kế hoạch đúng cây mạng lưới.

## 4. Phiên bản kế hoạch

Lưu giá trị ban đầu, các giá trị điều chỉnh, phiên bản, người thay đổi, thời điểm, lý do, ngày hiệu lực và trạng thái. Không ghi đè mất kế hoạch đã ban hành. Báo cáo phải xác định đúng phiên bản kế hoạch áp dụng theo quy tắc và thời điểm báo cáo.

---

# PHẦN X. QUẢN LÝ CÔNG THỨC VÀ PHƯƠNG PHÁP TÍNH

## 1. Khả năng cấu hình

Cho phép khai báo công thức từ các chỉ tiêu nguồn, tham số và điều kiện. Hỗ trợ:

- Cộng, trừ, nhân, chia.
- Tỷ lệ phần trăm.
- Chênh lệch tuyệt đối.
- Tốc độ tăng trưởng.
- Bình quân và bình quân gia quyền.
- Lũy kế.
- Điều kiện IF/THEN/ELSE.
- So sánh kỳ trước, cùng kỳ và kế hoạch.
- Các hàm đã được hệ thống cho phép.

Ví dụ:

- Tỷ lệ hoàn thành = Thực hiện / Kế hoạch × 100%.
- Tăng trưởng = (Kỳ này / Kỳ trước − 1) × 100%.
- Tỷ lệ nợ xấu = Nợ xấu / Tổng dư nợ × 100%.

## 2. Phiên bản công thức

Mỗi công thức lưu mã, chỉ tiêu áp dụng, biểu thức, đầu vào, tham số, điều kiện, phương pháp làm tròn, phiên bản, ngày hiệu lực, người tạo, lý do thay đổi và trạng thái.

Khi thay đổi công thức phải tạo phiên bản mới. Không làm thay đổi kết quả lịch sử đã chốt.

## 3. Formula Engine

Xây dựng bộ máy thực thi riêng. Không sử dụng `eval()` hoặc thực thi Python tùy ý từ biểu thức người dùng nhập. Sử dụng parser/AST với danh sách hàm, biến và toán tử cho phép.

Bắt buộc:

- Kiểm tra biểu thức trước khi lưu.
- Kiểm tra chỉ tiêu đầu vào tồn tại.
- Phát hiện tham chiếu vòng lặp.
- Kiểm tra chia cho 0 và dữ liệu thiếu.
- Kiểm thử trên dữ liệu mẫu trước khi áp dụng.
- Lưu phiên bản công thức đã dùng cho từng kết quả tính.
- Có khả năng tính lại theo quy tắc được phê duyệt.
- Cho phép xem diễn giải cách tính.

---

# PHẦN XI. QUẢN LÝ KẾT QUẢ THỰC HIỆN

## 1. Dữ liệu cập nhật

Kết quả được ghi nhận theo:

- Đơn vị mạng lưới.
- Chỉ tiêu.
- Kỳ ngày/tháng/quý/năm.
- Ngày chốt số liệu.
- Nguồn dữ liệu.
- Người nhập và thời gian nhập.

Có thể lưu Phòng/Bộ phận của User tại thời điểm gửi để truy vết trách nhiệm; đây là thông tin audit, không phải quan hệ tổ chức mạng lưới và không dùng để tổng hợp kinh doanh.

## 2. Hai phương thức nhập

### 2.1. Nhập trực tiếp

- Nhập một hoặc nhiều chỉ tiêu.
- Nhập theo đơn vị và kỳ.
- Lưu nháp.
- Kiểm tra dữ liệu.
- Gửi phê duyệt.
- Xem lịch sử.

### 2.2. Nhập Excel/CSV

- Tải file mẫu.
- Tải file lên.
- Kiểm tra cấu trúc, mã đơn vị, mã chỉ tiêu, kỳ và kiểu dữ liệu.
- Kiểm tra trùng lặp.
- Xem trước.
- Hiển thị lỗi theo dòng/cột.
- Cho phép tải danh sách lỗi.
- Chỉ ghi nhận sau khi người dùng xác nhận.
- Sử dụng transaction để tránh nhập dở dang không kiểm soát.
- Lưu lịch sử mỗi đợt nhập.

## 3. Phạm vi tích hợp dữ liệu

Phiên bản hiện tại chỉ hỗ trợ nhập trực tiếp và Excel/CSV. Không triển khai API với Core Banking, hệ thống kế toán hoặc hệ thống bên ngoài. Có thể thiết kế kiến trúc mở để tích hợp trong tương lai nhưng không được tuyên bố đã có chức năng tích hợp nếu chưa triển khai.

## 4. Quy trình phê duyệt – đúng hai vai trò

### Vai trò 1: Người thực hiện

- Nhập dữ liệu.
- Kiểm tra.
- Lưu nháp.
- Gửi dữ liệu cho Lãnh đạo phòng.
- Điều chỉnh dữ liệu khi được yêu cầu.

### Vai trò 2: Lãnh đạo phòng

- Nhận và xem dữ liệu gửi.
- Kiểm tra số liệu.
- Đối chiếu kế hoạch và biến động.
- Phê duyệt hoặc yêu cầu điều chỉnh.
- Nhập ý kiến khi cần.

### Quy tắc xác định người phê duyệt

Xác định người phê duyệt dựa trên:

- Vai trò `DEPARTMENT_LEADER` của User trong danh mục Phòng/Bộ phận dùng chung.
- Phạm vi mạng lưới được cấp riêng cho User.
- Phòng/Bộ phận liên quan của người thực hiện hoặc quy tắc định tuyến đã cấu hình.
- Ngày hiệu lực của phân công.

Không tạo Phòng/Bộ phận trực thuộc đơn vị mạng lưới. Không mặc định người đứng đầu Chi nhánh loại 1, Hội sở hoặc Chi nhánh loại 2 là người phê duyệt. Không tự động chuyển hồ sơ lên cấp duyệt thứ ba.

Người gửi không được tự phê duyệt dữ liệu của mình. Chỉ Lãnh đạo phòng có vai trò phù hợp và phạm vi đơn vị được cấp mới được phê duyệt.

Nếu một bộ dữ liệu có các chỉ tiêu thuộc các Phòng/Bộ phận khác nhau, phải tách thành các đợt gửi/luồng xử lý phù hợp để người có thẩm quyền chịu trách nhiệm rõ ràng; không tạo phê duyệt nhiều cấp.

### Trạng thái dữ liệu

- `DRAFT`: Nháp.
- `SUBMITTED`: Đã gửi, chờ Lãnh đạo phòng.
- `RETURNED`: Yêu cầu điều chỉnh.
- `APPROVED`: Đã phê duyệt.
- `LOCKED`: Đã khóa kỳ.

Luồng xử lý:

```text
NGƯỜI THỰC HIỆN
      │
      ▼
     NHÁP
      │
      ▼
    ĐÃ GỬI
      │
      ▼
 LÃNH ĐẠO PHÒNG
      │
      ├── Yêu cầu điều chỉnh ──> Người thực hiện
      │
      └── Phê duyệt ──────────> Dữ liệu chính thức
```

Việc gửi của người thực hiện là bước khởi tạo xử lý, không phải một cấp phê duyệt độc lập. Không phát sinh bước duyệt thứ ba.

## 5. Điều chỉnh dữ liệu sau phê duyệt

Mỗi yêu cầu điều chỉnh phải lưu:

- Giá trị cũ.
- Giá trị đề nghị mới.
- Lý do.
- Người đề nghị.
- Người phê duyệt điều chỉnh.
- Thời điểm.
- Phiên bản dữ liệu.

Không cho phép sửa trực tiếp dữ liệu đã phê duyệt mà không có quy trình điều chỉnh. Không xóa lịch sử.

---

# PHẦN XII. TỔNG HỢP DỮ LIỆU VÀ KIỂM SOÁT CỘNG TRÙNG

## 1. Cây tổng hợp

Tổng hợp theo cây mạng lưới:

1. PGD lên Hội sở hoặc Chi nhánh loại 2.
2. Hội sở và Chi nhánh loại 2 lên Chi nhánh loại 1.
3. Chi nhánh loại 1 lên phạm vi toàn hệ thống hoặc khu vực báo cáo.

Phòng/Bộ phận không phải cấp tổng hợp và không được đưa vào cây tính toán.

## 2. Phương pháp tổng hợp

Hỗ trợ:

- `SUM`.
- `AVERAGE`.
- `WEIGHTED_AVERAGE`.
- `LAST_VALUE`.
- `MAX`.
- `MIN`.
- `COUNT`.
- `FORMULA`.

Phương pháp được cấu hình riêng theo chỉ tiêu và kỳ.

## 3. Kiểm soát số liệu đơn vị cha/con

Theo từng chỉ tiêu và đơn vị, cấu hình cách ghi nhận:

- `DIRECT_ONLY`: Số liệu phản ánh hoạt động trực tiếp của đơn vị, chưa bao gồm cấp dưới.
- `INCLUDES_CHILDREN`: Số liệu đã bao gồm các đơn vị trực thuộc.
- `CHILDREN_DERIVED`: Số liệu được tổng hợp từ các đơn vị cấp dưới.

Ví dụ: nếu số liệu Hội sở đã bao gồm PGD trực thuộc thì khi tổng hợp lên Chi nhánh loại 1 không được cộng thêm các PGD lần thứ hai.

Cấu hình phải có phạm vi thời gian hiệu lực. Không sử dụng cách tổng hợp mặc định cho mọi chỉ tiêu.

## 4. Điều kiện đưa vào số liệu chính thức

Chỉ sử dụng dữ liệu:

- Đã được phê duyệt.
- Chưa bị vô hiệu hóa.
- Đúng kỳ và ngày chốt.
- Đúng phiên bản công thức.
- Đúng phiên bản kế hoạch nếu so sánh kế hoạch.
- Đúng cơ cấu mạng lưới tại thời điểm phát sinh.

Dữ liệu nháp, chờ duyệt hoặc bị trả lại không được coi là số liệu chính thức.

---

# PHẦN XIII. GIẢI TRÌNH CHỈ TIÊU KHÔNG ĐẠT KẾ HOẠCH

Xây dựng module giải trình riêng.

## 1. Điều kiện phát sinh

Có thể phát sinh giải trình khi:

- Chỉ tiêu không đạt kế hoạch.
- Tăng trưởng âm.
- Biến động vượt ngưỡng.
- Lãnh đạo yêu cầu.

Ngưỡng phải cấu hình theo chỉ tiêu.

## 2. Thông tin giải trình

- Đơn vị mạng lưới.
- Chỉ tiêu.
- Kỳ báo cáo.
- Kế hoạch.
- Thực hiện.
- Chênh lệch.
- Nguyên nhân.
- Nội dung giải trình.
- Biện pháp khắc phục.
- Người thực hiện.
- Thời hạn hoàn thành.
- Ý kiến người tiếp nhận.
- Trạng thái.

## 3. Trạng thái

- Chưa giải trình.
- Đang giải trình.
- Đã gửi.
- Đã tiếp nhận.
- Yêu cầu bổ sung.
- Đã hoàn thành.

Lưu lịch sử trao đổi và các lần bổ sung.

---

# PHẦN XIV. CẢNH BÁO TỰ ĐỘNG

## 1. Các loại cảnh báo

- Chưa cập nhật đúng hạn.
- Chưa gửi dữ liệu.
- Dữ liệu chờ phê duyệt quá hạn.
- Dữ liệu bị yêu cầu điều chỉnh.
- Chỉ tiêu không đạt kế hoạch.
- Tỷ lệ hoàn thành thấp hơn ngưỡng.
- Tăng trưởng âm.
- Biến động bất thường.
- Giải trình chưa hoàn thành.
- Kỳ sắp đến hạn khóa.

## 2. Cấu hình

Cho phép đặt ngưỡng hoàn thành, tăng trưởng, giảm, biến động, điều kiện so sánh, tần suất kiểm tra và đối tượng nhận cảnh báo.

Ví dụ ngưỡng 80% và 60% chỉ là tham số minh họa; không hard-code.

## 3. Thông báo

Thông báo nội bộ gồm nội dung, mức độ, thời điểm, đơn vị, chỉ tiêu, người nhận, trạng thái đọc/chưa đọc và liên kết đến nghiệp vụ tương ứng. Không triển khai gửi email bên ngoài trong phiên bản hiện tại.

---

# PHẦN XV. ĐÁNH GIÁ VÀ XẾP HẠNG ĐƠN VỊ

## 1. Phương thức xếp hạng

- Theo từng chỉ tiêu.
- Theo nhóm chỉ tiêu.
- Theo kỳ.
- Theo Chi nhánh loại 1.
- Theo Hội sở/Chi nhánh loại 2.
- Theo PGD.
- Theo khu vực.

Mặc định Hội sở và Chi nhánh loại 2 cùng nhóm cấp 2; PGD là nhóm riêng; Chi nhánh loại 1 là nhóm riêng. Có thể cấu hình nhóm so sánh khác nếu nghiệp vụ cho phép.

## 2. Quy tắc đánh giá

Mỗi chỉ tiêu phải cấu hình chiều đánh giá: càng cao càng tốt, càng thấp càng tốt hoặc quy tắc riêng; điều kiện đủ dữ liệu; phương pháp chuẩn hóa; cách xử lý đồng hạng.

Không xếp hạng đơn vị không có dữ liệu hợp lệ. Không so sánh trực tiếp khác cấp nếu chưa chuẩn hóa.

## 3. Xếp hạng tổng hợp

Cho phép cấu hình trọng số từng chỉ tiêu/nhóm, điều kiện tham gia, phương pháp tính điểm và mức xếp loại. Tổng trọng số phải được kiểm tra. Không tự lấy trung bình các tỷ lệ hoàn thành nếu chưa khai báo công thức và trọng số.

---

# PHẦN XVI. THIẾT LẬP VÀ KHAI THÁC BÁO CÁO CHUNG

## 1. Hai loại báo cáo

### Báo cáo mẫu chuẩn

- Quản trị viên thiết lập.
- Ban hành sử dụng chung.
- Có phiên bản, điều kiện lọc và quyền truy cập.

### Báo cáo động

User có quyền có thể chọn nhóm/chỉ tiêu, kỳ, đơn vị, khu vực, cột, điều kiện lọc, điều kiện so sánh và lưu mẫu cá nhân/nhóm/toàn hệ thống.

Không cho User nhập SQL tùy ý. Sử dụng report builder với các trường, phép toán và bộ lọc được whitelist.

## 2. Các cột báo cáo có thể cấu hình

- Mã chỉ tiêu.
- Tên chỉ tiêu.
- Đơn vị tính.
- Kế hoạch.
- Thực hiện.
- Chênh lệch.
- Tỷ lệ hoàn thành.
- Cùng kỳ.
- Kỳ trước.
- Lũy kế.
- Tăng trưởng.
- Xếp hạng.
- Ghi chú.

## 3. Điều kiện so sánh

- Thực hiện so với kế hoạch.
- Thực hiện so với cùng kỳ.
- Thực hiện so với kỳ liền trước.
- So sánh giữa đơn vị.
- So sánh giữa cấp đơn vị.
- So sánh giữa các thời điểm.
- So sánh kế hoạch ban đầu và kế hoạch điều chỉnh.

## 4. Khai thác và xuất báo cáo

Hiển thị bảng, nhóm chỉ tiêu, tổng hợp theo mạng lưới, lọc, tìm kiếm, sắp xếp, phân trang và drill-down. Hỗ trợ Excel/PDF với tiêu đề, kỳ, đơn vị, định dạng số, phần trăm, dòng tổng hợp, độ rộng cột, freeze panes và thiết lập in.

---

# PHẦN XVII. BÁO CÁO KHU VỰC THEO CẤU TRÚC BẢNG PHÂN TÍCH DƯ NỢ

Đây là chức năng trọng tâm bắt buộc triển khai. Không được thay thế bảng số liệu yêu cầu bằng Dashboard hoặc biểu đồ đơn thuần.

## 1. Mục tiêu

Cho phép chọn khu vực đã khai báo, lấy dữ liệu của các Chi nhánh loại 1 thành viên, tạo bảng so sánh theo chỉ tiêu và thời điểm. Báo cáo phải có dòng chi tiết từng Chi nhánh loại 1 và dòng tổng hợp toàn khu vực.

Phiên bản đầu tiên phải triển khai đầy đủ cấu trúc báo cáo cho chỉ tiêu DƯ NỢ theo mẫu bảng nghiệp vụ dưới đây; kiến trúc phải mở rộng được cho chỉ tiêu khác.

## 2. Các tham số báo cáo

Người dùng được chọn:

- Khu vực.
- Một hoặc nhiều nhóm chỉ tiêu/chỉ tiêu.
- Ngày báo cáo.
- Ngày tham chiếu 1.
- Ngày tham chiếu 2.
- Kỳ kế hoạch quý.
- Kỳ kế hoạch năm.
- Phiên bản kế hoạch áp dụng.
- Cách lấy dữ liệu tại ngày chốt.
- Các cột cần hiển thị.
- Thứ tự Chi nhánh loại 1.
- Điều kiện lọc khác.

Ngày tháng không được hard-code. Tiêu đề ngày phải tự sinh theo định dạng `dd/mm/yyyy`.

## 3. Cấu trúc bảng chuẩn cho chỉ tiêu Dư nợ

Bảng có các cột theo thứ tự:

1. TT.
2. Chi nhánh.
3. Số dư tại ngày tham chiếu 1, ví dụ 31/12/2025.
4. Số dư tại ngày tham chiếu 2, ví dụ 30/09/2026.
5. Số dư tại ngày báo cáo, ví dụ 31/10/2026.
6. So với ngày tham chiếu 1 – chênh lệch tuyệt đối (+/-).
7. So với ngày tham chiếu 1 – tỷ lệ (%).
8. So với ngày tham chiếu 2 – chênh lệch tuyệt đối (+/-).
9. So với ngày tham chiếu 2 – tỷ lệ (%).
10. % KHTT quý.
11. % KHTT năm.

Minh họa:

| TT | Chi nhánh | 31/12/2025 | 30/09/2026 | 31/10/2026 | So 31/12/2025 +/- | So 31/12/2025 % | So 30/09/2026 +/- | So 30/09/2026 % | % KHTT QIV | % KHTT 2026 |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Chi nhánh 1 | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 2 | Chi nhánh 2 | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 3 | Chi nhánh 3 | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| | **KV DHMT** | **...** | **...** | **...** | **...** | **...** | **...** | **...** | **...** | **...** |

Danh sách Chi nhánh loại 1 và tên dòng tổng hợp phải lấy từ cấu hình khu vực, không hard-code.

Dòng tổng hợp khu vực đặt cuối bảng, in đậm và định dạng khác biệt.

## 4. Cấu trúc tiêu đề nhiều cấp

Giao diện phải hỗ trợ tiêu đề nhiều cấp (multi-level header):

- Nhóm cột số dư theo từng ngày.
- Nhóm so sánh với ngày tham chiếu 1 gồm +/- và %.
- Nhóm so sánh với ngày tham chiếu 2 gồm +/- và %.
- Nhóm % KHTT quý và % KHTT năm.

Cho phép thay đổi ngày và tự động cập nhật nhãn cột. Không cố định các mốc 31/12/2025, 30/09/2026 hoặc 31/10/2026 trong code.

## 5. Công thức tính đối với chỉ tiêu Dư nợ

Xác định Dư nợ là chỉ tiêu `STOCK`, phản ánh số dư tại một thời điểm.

Ký hiệu:

- `S0`: Số dư tại ngày tham chiếu 1.
- `S1`: Số dư tại ngày tham chiếu 2.
- `S2`: Số dư tại ngày báo cáo.

Công thức:

**So với ngày tham chiếu 1:**

- Chênh lệch tuyệt đối: `S2 - S0`.
- Tỷ lệ tăng/giảm: `(S2 - S0) / S0 × 100%`.

**So với ngày tham chiếu 2:**

- Chênh lệch tuyệt đối: `S2 - S1`.
- Tỷ lệ tăng/giảm: `(S2 - S1) / S1 × 100%`.

**Tỷ lệ hoàn thành kế hoạch quý:**

Mặc định đối với Dư nợ:

`% KHTT QUÝ = SỐ DƯ THỰC HIỆN TẠI NGÀY BÁO CÁO / KẾ HOẠCH SỐ DƯ CUỐI QUÝ × 100%`.

**Tỷ lệ hoàn thành kế hoạch năm:**

`% KHTT NĂM = SỐ DƯ THỰC HIỆN TẠI NGÀY BÁO CÁO / KẾ HOẠCH SỐ DƯ CUỐI NĂM × 100%`.

Công thức cụ thể có thể cấu hình theo chỉ tiêu. Đối với Dư nợ, phải xác định rõ kế hoạch quý là mục tiêu số dư cuối quý hay mục tiêu tại ngày báo cáo. Không tự suy diễn kế hoạch lũy kế theo tiến độ thời gian.

## 6. Quy tắc lấy số dư tại ngày

Đối với chỉ tiêu `STOCK`, mặc định ưu tiên số liệu snapshot đúng ngày được yêu cầu.

Nếu không có snapshot đúng ngày, áp dụng chính sách dữ liệu được cấu hình:

- `EXACT_DATE_ONLY`: chỉ lấy đúng ngày; nếu thiếu thì hiển thị thiếu dữ liệu.
- `LATEST_AVAILABLE_ON_OR_BEFORE`: lấy số liệu gần nhất trước hoặc bằng ngày yêu cầu, đồng thời hiển thị ngày dữ liệu thực tế được dùng.

Không tự động thay số liệu thiếu bằng 0. Báo cáo phải phân biệt rõ giá trị 0 hợp lệ và dữ liệu không có.

## 7. Xử lý trường hợp đặc biệt

- Mẫu số bằng 0: hiển thị `-` hoặc trạng thái không đủ cơ sở tính, không phát sinh lỗi chia cho 0.
- Thiếu dữ liệu: hiển thị ký hiệu thiếu dữ liệu theo cấu hình, không coi là 0.
- Giá trị âm: giữ nguyên dấu.
- Tỷ lệ mặc định hiển thị một chữ số thập phân, có thể cấu hình.
- Làm tròn chỉ ở bước hiển thị; không làm mất độ chính xác lưu trữ.
- Chỉ dùng dữ liệu đã phê duyệt cho báo cáo chính thức.

## 8. Tổng hợp dòng khu vực

Dòng tổng hợp khu vực phải tính từ số liệu gốc của các Chi nhánh loại 1 được chọn:

- Số dư từng ngày: tổng số dư của các Chi nhánh loại 1 tại cùng thời điểm.
- Chênh lệch tuyệt đối: tổng số dư ngày báo cáo trừ tổng số dư ngày tham chiếu.
- Tỷ lệ tăng trưởng: tính từ hai tổng số dư, không lấy trung bình tỷ lệ của các Chi nhánh.
- % hoàn thành kế hoạch quý: tổng kết quả thực hiện / tổng kế hoạch tương ứng × 100%.
- % hoàn thành kế hoạch năm: tổng kết quả thực hiện / tổng kế hoạch năm tương ứng × 100%.

Không lấy trung bình cộng các tỷ lệ của Chi nhánh loại 1. Phải kiểm tra quy tắc số liệu đơn vị cha/con để không cộng trùng số liệu Hội sở, Chi nhánh loại 2 và PGD khi đã tổng hợp lên Chi nhánh loại 1.

## 9. Mở rộng cho các chỉ tiêu khác

Cùng một bộ máy báo cáo phải mở rộng cho các chỉ tiêu khác như huy động vốn, tiền gửi dân cư, tiền gửi tổ chức kinh tế, dư nợ, nợ xấu, tỷ lệ nợ xấu, thu dịch vụ, thu nhập, chi phí và các chỉ tiêu do quản trị viên khai báo.

Phương pháp tính phải tuân theo bản chất chỉ tiêu:

- `FLOW`: tổng hợp phát sinh trong khoảng kỳ.
- `STOCK`: lấy số liệu tại thời điểm chốt.
- `RATIO`: tính từ tử số và mẫu số tổng hợp.
- `AVERAGE`: sử dụng bình quân hoặc bình quân gia quyền.
- `COUNT`: đếm theo quy tắc được khai báo.

Không hard-code danh sách chỉ tiêu nêu trên.

---

# PHẦN XVIII. LƯU MẪU VÀ TÁI SỬ DỤNG BÁO CÁO KHU VỰC

Đây là chức năng bắt buộc, không phải tùy chọn.

## 1. Mục tiêu

Người dùng thiết kế và lưu mẫu báo cáo khu vực một lần. Trong các kỳ tiếp theo, chỉ cần chọn mẫu, chọn kỳ mới hoặc chấp nhận kỳ được hệ thống đề xuất; hệ thống tự cập nhật ngày tham chiếu, ngày báo cáo, kỳ kế hoạch và tiêu đề cột theo quy tắc đã lưu.

Không phải thiết kế lại bảng, chọn lại chỉ tiêu, sắp xếp lại cột hay khai báo lại công thức ở từng kỳ.

## 2. Nội dung được lưu trong mẫu

Mỗi mẫu lưu:

- Mã và tên mẫu.
- Mô tả.
- Khu vực áp dụng.
- Phiên bản khu vực hoặc quy tắc lấy thành viên khu vực.
- Danh sách chỉ tiêu và thứ tự hiển thị.
- Cấu trúc nhóm cột và thứ tự cột.
- Loại báo cáo.
- Quy tắc ngày báo cáo.
- Quy tắc ngày tham chiếu 1.
- Quy tắc ngày tham chiếu 2.
- Quy tắc kỳ kế hoạch quý.
- Quy tắc kỳ kế hoạch năm.
- Quy tắc chọn phiên bản kế hoạch.
- Công thức và phương pháp tổng hợp.
- Quy tắc lấy số liệu STOCK.
- Định dạng số, tỷ lệ và hiển thị.
- Thứ tự Chi nhánh loại 1.
- Các bộ lọc và tham số mặc định.
- Phạm vi chia sẻ và quyền sử dụng.
- Người tạo, ngày tạo, ngày cập nhật và trạng thái.

## 3. Quản lý mẫu

Cho phép:

- Tạo mẫu mới.
- Lưu cấu hình báo cáo hiện tại thành mẫu.
- Chỉnh sửa mẫu.
- Sao chép mẫu.
- Đổi tên.
- Ngừng sử dụng.
- Xóa mẫu chưa sử dụng theo chính sách lưu trữ.
- Tìm kiếm và lọc mẫu.
- Phân quyền mẫu cá nhân, mẫu nhóm và mẫu chuẩn toàn hệ thống.
- Chia sẻ mẫu cho User hoặc nhóm User.

Không cho User không có quyền sửa mẫu chuẩn.

## 4. Quy tắc ngày động

Khi lưu mẫu, người dùng chọn quy tắc xác định thời gian, thay vì chỉ lưu ngày cố định.

Các loại quy tắc hỗ trợ:

- `FIXED_DATE`: ngày cố định.
- `REPORT_PERIOD_END`: ngày cuối kỳ báo cáo.
- `PREVIOUS_PERIOD_END`: ngày cuối kỳ liền trước.
- `PREVIOUS_MONTH_END`: ngày cuối tháng trước.
- `PREVIOUS_QUARTER_END`: ngày cuối quý trước.
- `PREVIOUS_YEAR_END`: ngày cuối năm trước.
- `SAME_PERIOD_PREVIOUS_YEAR`: cùng kỳ năm trước.
- `USER_SELECTED`: người dùng chọn khi chạy báo cáo.

Cho phép cấu hình độ lệch kỳ nếu cần.

### Ví dụ mẫu Dư nợ khu vực DHMT

Mẫu tháng 10/2026:

- Ngày tham chiếu 1: 31/12/2025 – quy tắc ngày cuối năm trước.
- Ngày tham chiếu 2: 30/09/2026 – quy tắc ngày cuối tháng trước.
- Ngày báo cáo: 31/10/2026 – quy tắc ngày cuối kỳ báo cáo.
- Kế hoạch quý: Quý IV/2026.
- Kế hoạch năm: 2026.

Khi tạo tháng 11/2026, hệ thống đề xuất:

- Ngày tham chiếu 1: 31/12/2025.
- Ngày tham chiếu 2: 31/10/2026.
- Ngày báo cáo: 30/11/2026.
- Kế hoạch quý: Quý IV/2026.
- Kế hoạch năm: 2026.

Khi tạo tháng 12/2026, hệ thống đề xuất:

- Ngày tham chiếu 1: 31/12/2025.
- Ngày tham chiếu 2: 30/11/2026.
- Ngày báo cáo: 31/12/2026.
- Kế hoạch quý: Quý IV/2026.
- Kế hoạch năm: 2026.

Khi chuyển sang năm 2027, phải cho phép sao chép/chuyển mẫu sang năm mới và xác nhận lại năm gốc, ngày tham chiếu, kỳ kế hoạch và phiên bản kế hoạch. Không tự ý thay đổi năm gốc nếu người dùng chưa xác nhận.

## 5. Quy trình tạo báo cáo từ mẫu

Menu chức năng: **Báo cáo khu vực → Tạo báo cáo từ mẫu đã lưu**.

Quy trình:

1. Chọn mẫu.
2. Hiển thị thông tin mẫu: khu vực, thành viên, chỉ tiêu, cấu trúc cột, công thức và phương pháp tổng hợp.
3. Chọn kỳ mới hoặc sử dụng kỳ tiếp theo do hệ thống đề xuất.
4. Tự động tính các ngày tham chiếu và kỳ kế hoạch theo quy tắc.
5. Hiển thị màn hình xác nhận thông số.
6. Người dùng được phép điều chỉnh tham số nếu có quyền.
7. Xác nhận tạo báo cáo.
8. Hệ thống lấy dữ liệu chính thức, tính toán và hiển thị bảng.
9. Người dùng xem, xuất Excel/PDF và lưu lần chạy báo cáo.

Không yêu cầu người dùng chọn lại danh sách chỉ tiêu, các cột và công thức nếu không có thay đổi.

## 6. Phân biệt mẫu, phiên bản mẫu và lần chạy báo cáo

### Mẫu báo cáo (`Report Template`)

Lưu cấu trúc và quy tắc chung để tái sử dụng.

### Phiên bản mẫu (`Template Version`)

Khi thay đổi chỉ tiêu, cột, công thức, điều kiện hoặc quy tắc ngày, tạo phiên bản mới; lưu phiên bản cũ, người thay đổi, thời điểm và lý do. Không ghi đè mất cấu hình cũ.

### Lần chạy báo cáo (`Report Run`)

Mỗi lần tạo báo cáo là một bản ghi riêng, lưu:

- Mẫu và phiên bản mẫu.
- Khu vực và phiên bản khu vực.
- Danh sách Chi nhánh loại 1 đã sử dụng.
- Kỳ báo cáo.
- Ngày báo cáo và ngày tham chiếu.
- Phiên bản kế hoạch.
- Phiên bản công thức.
- Điều kiện lọc và snapshot cấu hình.
- Người tạo, thời điểm tạo, trạng thái.
- Snapshot dữ liệu/kết quả đủ để tái hiện báo cáo đã chốt.
- File Excel/PDF đã xuất nếu có.

Không ghi đè kết quả của lần chạy trước.

## 7. Ba thao tác trên giao diện

- **Tạo báo cáo kỳ mới:** dùng mẫu, tự chuyển kỳ theo quy tắc.
- **Tạo bản sao báo cáo:** giữ cấu hình, cho phép thay đổi tham số.
- **Mở báo cáo lịch sử:** xem lại kết quả snapshot đã tạo, không tự tính lại bằng dữ liệu hiện tại.

Cho phép so sánh kết quả giữa hai lần chạy báo cáo.

---

# PHẦN XIX. DASHBOARD

## 1. Bộ lọc

- Năm, tháng, quý, ngày chốt.
- Chi nhánh loại 1.
- Hội sở.
- Chi nhánh loại 2.
- PGD.
- Khu vực.
- Nhóm chỉ tiêu.

Phòng/Bộ phận không phải bộ lọc phân cấp mạng lưới; chỉ dùng để lọc trách nhiệm User nếu có nghiệp vụ phù hợp và được phân quyền.

## 2. Thẻ tổng quan

- Tổng số chỉ tiêu.
- Số chỉ tiêu đạt kế hoạch.
- Số chỉ tiêu không đạt.
- Số chỉ tiêu vượt kế hoạch.
- Số đơn vị đã cập nhật.
- Số đơn vị chưa cập nhật.
- Số dữ liệu chờ phê duyệt.
- Số giải trình chưa hoàn thành.

## 3. Biểu đồ

- Kế hoạch so với thực hiện.
- Tăng trưởng theo thời gian.
- Cơ cấu theo nhóm chỉ tiêu.
- So sánh các đơn vị.
- Xếp hạng Chi nhánh loại 1.
- So sánh các khu vực.
- Tiến độ cập nhật dữ liệu.

## 4. Dashboard khu vực

- Kết quả tổng khu vực.
- So sánh từng Chi nhánh loại 1.
- Xếp hạng trong khu vực.
- Tỷ lệ hoàn thành kế hoạch.
- Tăng trưởng.
- Đơn vị cao nhất/thấp nhất.
- Chỉ tiêu chưa đạt.
- Cảnh báo của khu vực.

Có drill-down từ khu vực đến Chi nhánh loại 1 và các đơn vị trực thuộc theo quyền.

---

# PHẦN XX. THIẾT KẾ CƠ SỞ DỮ LIỆU POSTGRESQL

Thiết kế chuẩn hóa, bảo đảm toàn vẹn, khả năng mở rộng, phiên bản và truy vết. Tên bảng có thể điều chỉnh theo quy ước Django nhưng phải giữ đúng quan hệ nghiệp vụ dưới đây.

## 1. Nhóm tài khoản và quyền

- `users`: sử dụng Django `AUTH_USER_MODEL`.
- `user_profiles`: thông tin bổ sung.
- `user_organization_scopes`: phạm vi mạng lưới của User.
- `role_assignments`: nhóm quyền, quyền và thời gian hiệu lực.

## 2. Nhóm Phòng/Bộ phận dùng chung

### `departments`

- id.
- code.
- name.
- parent_department_id (nếu cần phân nhóm danh mục chung).
- description.
- effective_from.
- effective_to.
- status.

**Không có `organization_unit_id`.** Không liên kết Phòng/Bộ phận với Hội sở, Chi nhánh loại 2 hoặc PGD.

### `user_department_assignments`

- id.
- user_id.
- department_id.
- department_role.
- is_primary.
- effective_from.
- effective_to.
- status.

Dùng để gán User vào Phòng/Bộ phận và xác định vai trò thành viên/lãnh đạo.

## 3. Nhóm mạng lưới

### `organization_units`

- id.
- code.
- name.
- unit_type.
- parent_id.
- address.
- manager.
- effective_from.
- effective_to.
- status.

`unit_type` gồm:

- `BRANCH_TYPE_1`.
- `HEAD_OFFICE`.
- `BRANCH_TYPE_2`.
- `TRANSACTION_OFFICE`.

### `organization_unit_histories`

Lưu lịch sử thay đổi mã, tên, loại đơn vị, đơn vị cha, trạng thái và thời gian hiệu lực.

## 4. Nhóm khu vực

### `report_regions`

- id.
- code.
- name.
- description.
- effective_from.
- effective_to.
- status.
- created_by.
- created_at.
- updated_at.

### `report_region_members`

- id.
- region_id.
- organization_unit_id.
- effective_from.
- effective_to.
- display_order.
- status.

`organization_unit_id` chỉ được phép tham chiếu Chi nhánh loại 1. Một Chi nhánh loại 1 không trùng hai lần trong cùng khu vực tại cùng khoảng hiệu lực; một Chi nhánh loại 1 có thể thuộc nhiều khu vực khác nhau.

### `report_region_versions`

Lưu version, thành viên, thời gian hiệu lực, người thay đổi và lý do. Có thể sử dụng bảng version chi tiết để snapshot thành viên theo từng phiên bản.

## 5. Nhóm chỉ tiêu

- `indicator_groups`.
- `indicators`.
- `indicator_periodicities`.
- `indicator_aggregation_rules`.
- `indicator_unit_scope_rules`.

## 6. Nhóm công thức

- `indicator_formulas`.
- `indicator_formula_versions`.
- `indicator_formula_dependencies`.

## 7. Nhóm kỳ và kế hoạch

- `reporting_periods`.
- `planning_years`.
- `business_plans`.
- `business_plan_versions`.
- `plan_allocations`.

## 8. Nhóm kết quả và phê duyệt

- `performance_submissions`.
- `performance_results`.
- `performance_result_versions`.
- `performance_approval_actions`.
- `approval_assignments` hoặc cơ chế phân công phê duyệt tương đương.

`performance_results` có thể lưu `department_id_snapshot` hoặc thông tin phòng của người thực hiện tại thời điểm gửi để audit. Đây là dữ liệu phân loại lịch sử, không phải quan hệ tổ chức mạng lưới và không dùng để tổng hợp kết quả.

## 9. Nhóm giải trình, cảnh báo, xếp hạng

- `performance_explanations`.
- `explanation_histories`.
- `alert_rules`.
- `alert_events`.
- `notifications`.
- `ranking_rules`.
- `ranking_rule_details`.
- `ranking_results`.

## 10. Nhóm báo cáo chuẩn

- `report_templates`.
- `report_template_columns`.
- `report_template_filters`.
- `report_template_versions`.
- `generated_reports`.

## 11. Nhóm báo cáo khu vực

### `regional_report_templates`

- id.
- code.
- name.
- region_id.
- description.
- owner_id.
- sharing_scope.
- status.
- created_at.
- updated_at.

### `regional_report_template_versions`

- id.
- template_id.
- version_number.
- configuration (JSONB có kiểm soát).
- change_reason.
- created_by.
- created_at.
- status.

### `regional_report_template_indicators`

- id.
- template_version_id.
- indicator_id.
- display_order.
- display_name.
- is_visible.

### `regional_report_column_configs`

- id.
- template_version_id.
- column_code.
- column_label.
- column_type.
- source_date_rule.
- comparison_date_reference.
- plan_period_type.
- formula_type.
- display_order.
- number_format.
- decimal_places.
- is_visible.

Các loại cột cần hỗ trợ: `SNAPSHOT`, `VARIANCE_AMOUNT`, `VARIANCE_PERCENT`, `PLAN_ACHIEVEMENT`, `GROWTH`, `CUSTOM_FORMULA`.

### `regional_report_date_rules`

- id.
- template_version_id.
- date_parameter.
- date_rule_type.
- offset_value.
- fixed_date.
- period_reference.
- description.

Hỗ trợ `FIXED_DATE`, `REPORT_PERIOD_END`, `PREVIOUS_PERIOD_END`, `PREVIOUS_MONTH_END`, `PREVIOUS_QUARTER_END`, `PREVIOUS_YEAR_END`, `SAME_PERIOD_PREVIOUS_YEAR`, `USER_SELECTED`.

### `regional_report_runs`

- id.
- template_id.
- template_version_id.
- region_id.
- region_version_id.
- reporting_period_id.
- report_date.
- reference_date_1.
- reference_date_2.
- quarter_plan_period_id.
- annual_plan_period_id.
- plan_version_id.
- filter_snapshot.
- formula_version_snapshot.
- configuration_snapshot.
- created_by.
- created_at.
- status.

### `regional_report_run_branches`

- id.
- report_run_id.
- organization_unit_id.
- display_order.
- branch_code_snapshot.
- branch_name_snapshot.

### `regional_report_run_details`

Lưu snapshot số liệu theo lần chạy, Chi nhánh loại 1 và chỉ tiêu, bao gồm các giá trị ngày tham chiếu, ngày báo cáo, chênh lệch, tỷ lệ tăng trưởng, tỷ lệ hoàn thành kế hoạch và trạng thái dữ liệu.

Dòng tổng hợp khu vực có thể lưu bằng bản ghi tổng hợp với `organization_unit_id` để trống hoặc một cấu trúc riêng. **Không tạo organization_unit giả cho khu vực.**

Có thể dùng JSONB cho snapshot cấu hình và tham số, nhưng dữ liệu số liệu cần truy vấn/đối chiếu nên lưu cấu trúc quan hệ phù hợp. Lưu đường dẫn file Excel/PDF và mã kiểm tra file nếu cần tái tải bản đã xuất.

## 12. Nhóm nhập liệu và hệ thống

- `import_batches`.
- `import_rows`.
- `import_error_logs`.
- `audit_logs`.
- `system_settings`.
- `backup_histories`.

## 13. Nguyên tắc cơ sở dữ liệu

- Dùng UUID hoặc BigAutoField phù hợp.
- Có khóa ngoại, unique constraints và check constraints.
- Có index theo đơn vị, chỉ tiêu, kỳ, khu vực và trạng thái.
- Dùng `DecimalField`/`NUMERIC` cho số liệu tài chính và số liệu cần độ chính xác; không dùng FLOAT cho dữ liệu nghiệp vụ.
- Transaction đối với thao tác nhiều bảng.
- Thời gian lưu nhất quán; hiển thị theo `Asia/Ho_Chi_Minh`.
- Không xóa vật lý dữ liệu nghiệp vụ đã phát sinh.
- Có created_at, updated_at và User thao tác ở các bảng phù hợp.
- Quản lý ngày hiệu lực và lịch sử thay đổi đối với mạng lưới, User, Phòng/Bộ phận, chỉ tiêu, kế hoạch, công thức và khu vực.
- Trước khi lập models phải xây dựng ERD và từ điển dữ liệu.

---

# PHẦN XXI. GIAO DIỆN NGƯỜI DÙNG

## 1. Phong cách

- Hiện đại, chuyên nghiệp, tối giản.
- Màu chủ đạo xanh dương, nền trắng/xám nhạt.
- Xanh lá cho trạng thái đạt; vàng cho chờ/cần lưu ý; đỏ cho cảnh báo; xám cho ngừng sử dụng.
- Ưu tiên desktop, hỗ trợ máy tính bảng.

## 2. Menu chính

1. Dashboard.
2. Quản trị hệ thống:
   - Quản lý User.
   - Nhóm quyền.
   - Phòng/Bộ phận nghiệp vụ dùng chung.
   - LDAP/AD.
   - Cấu hình hệ thống.
   - Sao lưu/phục hồi.
3. Quản lý mạng lưới:
   - Chi nhánh loại 1.
   - Hội sở.
   - Chi nhánh loại 2.
   - Phòng giao dịch.
   - Cây mạng lưới.
4. Quản lý chỉ tiêu.
5. Quản lý kế hoạch.
6. Quản lý công thức.
7. Quản lý kỳ dữ liệu.
8. Cập nhật kết quả.
9. Phê duyệt kết quả.
10. Giải trình.
11. Cảnh báo.
12. Xếp hạng.
13. Quản lý báo cáo:
    - Báo cáo chuẩn.
    - Báo cáo động.
    - Danh mục khu vực.
    - Thiết lập mẫu báo cáo khu vực.
    - Tạo báo cáo từ mẫu.
    - Lịch sử báo cáo khu vực.
    - Khai thác báo cáo.
14. Nhật ký hệ thống.

Phòng/Bộ phận chỉ xuất hiện trong Quản trị hệ thống, không xuất hiện trong Quản lý mạng lưới.

## 3. Trải nghiệm người dùng

- Sidebar, header, breadcrumb và footer dùng chung.
- Tìm kiếm, lọc nhiều điều kiện, sắp xếp, phân trang.
- Form có kiểm tra dữ liệu.
- Cảnh báo khi rời trang chưa lưu.
- Xác nhận thao tác quan trọng.
- Thông báo lỗi/thành công rõ ràng.
- Bảng số liệu dễ đọc.
- Bảng báo cáo khu vực hỗ trợ tiêu đề nhiều cấp, cố định cột TT/Chi nhánh, cuộn ngang, gộp nhóm cột và dòng tổng hợp.
- Không có nút bấm giả hoặc trang chỉ mang tính trang trí.

---

# PHẦN XXII. AN TOÀN THÔNG TIN, SAO LƯU VÀ TRIỂN KHAI

## 1. Môi trường

Triển khai trên máy chủ nội bộ, truy cập qua LAN/VPN. Hỗ trợ Windows Server hoặc Linux Server, ưu tiên Docker Compose. Không yêu cầu public cloud.

Kiến trúc có thể gồm Django Application Server, PostgreSQL, static/media storage, backup storage, LDAP/AD nội bộ và reverse proxy.

## 2. Bảo mật

- CSRF protection.
- XSS protection.
- Chống SQL Injection.
- Kiểm soát quyền tại backend.
- Bảo vệ file upload, giới hạn kích thước và loại file.
- Secure session/cookie.
- Giới hạn đăng nhập sai.
- HTTPS bằng chứng thư nội bộ khi triển khai chính thức.
- Không đưa SECRET_KEY, mật khẩu, LDAP credentials vào source code.
- Không mở công khai cổng database.
- Không đặt file backup trong thư mục web có thể truy cập trực tiếp.

## 3. Sao lưu và phục hồi

- Sao lưu PostgreSQL bằng `pg_dump`.
- Sao lưu tự động theo lịch và thủ công.
- Quản lý thời điểm, dung lượng, trạng thái và chính sách lưu trữ.
- Có thể mã hóa file backup.
- Phục hồi bằng `pg_restore`.
- Ghi nhật ký backup/restore.
- Kiểm thử phục hồi trong môi trường riêng.
- Không cho phục hồi ghi đè production nếu chưa có kiểm soát và xác nhận thích hợp.

---

# PHẦN XXIII. KIỂM THỬ VÀ NGHIỆM THU

Phải có Unit Test, Integration Test và End-to-End Test. Tối thiểu bao gồm:

## 1. Quản trị và phân quyền

- Đăng nhập nội bộ.
- Xác thực LDAP/AD.
- Khóa/mở User.
- Gán nhóm quyền.
- Gán Phòng/Bộ phận theo User.
- Gán phạm vi mạng lưới độc lập.
- Ngăn truy cập trái phép.
- Kiểm tra User không thể tự phê duyệt.
- Audit log.

## 2. Mạng lưới

- Tạo Chi nhánh loại 1.
- Tạo Hội sở trực thuộc Chi nhánh loại 1.
- Tạo Chi nhánh loại 2 trực thuộc Chi nhánh loại 1.
- Tạo PGD trực thuộc Hội sở.
- Tạo PGD trực thuộc Chi nhánh loại 2.
- Không cho PGD trực thuộc Chi nhánh loại 1.
- Kiểm tra mã duy nhất và đúng cấu trúc.
- Không tạo vòng lặp.
- Kiểm soát số lượng Hội sở theo cấu hình.

## 3. Phòng/Bộ phận

- Khai báo tại module Quản trị hệ thống.
- Gán một/nhiều phòng cho User.
- Gán vai trò thành viên/lãnh đạo.
- Điều chuyển và lưu lịch sử.
- Không có danh mục phòng trong module Mạng lưới.
- Không có khóa ngoại `departments` đến `organization_units`.
- Phòng không tham gia phép tổng hợp mạng lưới.

## 4. Khu vực

- Tạo khu vực.
- Chọn nhiều Chi nhánh loại 1.
- Không chọn đơn vị khác cấp.
- Không trùng thành viên trong cùng khu vực.
- Cho phép một Chi nhánh loại 1 thuộc nhiều khu vực khác nhau.
- Sửa, sao chép và ngừng khu vực.
- Quản lý phiên bản/thời gian hiệu lực.
- Báo cáo lịch sử giữ nguyên thành viên đã sử dụng.
- Kiểm tra quyền truy cập toàn bộ thành viên khu vực.

## 5. Chỉ tiêu và kỳ dữ liệu

- Chỉ tiêu DAILY.
- Chỉ tiêu MONTHLY.
- Chỉ tiêu QUARTERLY.
- Chỉ tiêu YEARLY.
- Chỉ tiêu nhiều tần suất.
- Không trùng kỳ.
- Không cộng trùng ngày và tháng.
- STOCK, FLOW, RATIO, AVERAGE và COUNT được tính đúng bản chất.

## 6. Kế hoạch và công thức

- Giao kế hoạch từ trên xuống.
- Phân bổ đến đúng đơn vị.
- Kiểm tra quy tắc tổng kế hoạch.
- Điều chỉnh và giữ phiên bản cũ.
- Kiểm thử công thức hợp lệ/không hợp lệ.
- Chia cho 0.
- Thiếu đầu vào.
- Tham chiếu vòng lặp.
- Thay đổi phiên bản công thức.
- Kiểm tra độ chính xác Decimal.

## 7. Kết quả và phê duyệt

- Nhập trực tiếp.
- Nhập Excel/CSV.
- Kiểm tra file sai/trùng/thiếu.
- Người thực hiện gửi dữ liệu.
- Lãnh đạo phòng nhận và phê duyệt.
- Lãnh đạo phòng yêu cầu điều chỉnh.
- Người gửi không tự duyệt.
- Người ngoài phạm vi không được duyệt.
- Không phát sinh cấp duyệt thứ ba.
- Dữ liệu chưa duyệt không được coi là chính thức.
- Điều chỉnh sau duyệt có giá trị cũ/mới và lịch sử.

## 8. Tổng hợp

- PGD lên Hội sở.
- PGD lên Chi nhánh loại 2.
- Hội sở và Chi nhánh loại 2 lên Chi nhánh loại 1.
- Chi nhánh loại 1 lên khu vực/toàn hệ thống.
- Không cộng trùng đơn vị cha-con.
- Không tổng hợp theo Phòng/Bộ phận.
- Tỷ lệ khu vực tính từ tử số/mẫu số tổng hợp, không lấy trung bình tỷ lệ.

## 9. Báo cáo khu vực và mẫu tái sử dụng

- Tạo mẫu Dư nợ khu vực.
- Lưu mẫu.
- Tạo phiên bản mẫu mới khi sửa cấu hình.
- Tạo báo cáo tháng 10, 11, 12 liên tiếp từ cùng mẫu.
- Tự chuyển ngày tham chiếu theo quy tắc.
- Tự xác định kỳ kế hoạch quý/năm.
- Giữ đúng danh sách Chi nhánh loại 1 theo snapshot.
- Tính đúng số dư, chênh lệch tuyệt đối, tỷ lệ tăng trưởng, % KHTT quý và năm.
- Tính đúng dòng tổng hợp khu vực.
- Thiếu dữ liệu và mẫu số bằng 0 được xử lý rõ.
- Mở lại báo cáo lịch sử không bị thay đổi bởi dữ liệu hiện tại.
- So sánh hai lần chạy báo cáo.
- Xuất Excel/PDF đúng cấu trúc tiêu đề nhiều cấp.
- Kiểm tra phân quyền khu vực.

## 10. Các tiêu chí nghiệm thu tổng thể

| STT | Hạng mục | Điều kiện nghiệm thu |
|---:|---|---|
| 1 | PostgreSQL | Kết nối và thao tác dữ liệu thực |
| 2 | Đăng nhập | Tài khoản nội bộ hoạt động |
| 3 | LDAP/AD | Có cấu hình và xác thực tích hợp |
| 4 | User/quyền | Phân quyền đúng chức năng và phạm vi |
| 5 | Phòng/Bộ phận | Chỉ quản lý trong module chung, gán theo User |
| 6 | Mạng lưới | Đúng cấu trúc và quan hệ cha-con |
| 7 | Khu vực | Chọn được nhóm Chi nhánh loại 1 |
| 8 | Chỉ tiêu | Danh mục và phương pháp tổng hợp cấu hình động |
| 9 | Kỳ dữ liệu | Ngày/tháng/quý/năm |
| 10 | Kế hoạch | Giao từ trên xuống |
| 11 | Phiên bản kế hoạch | Truy vết được |
| 12 | Công thức | Tạo, kiểm thử và thực thi được |
| 13 | Phiên bản công thức | Bảo toàn lịch sử |
| 14 | Nhập liệu | Trực tiếp và Excel/CSV |
| 15 | Phê duyệt | Đúng hai vai trò, không có bước thứ ba |
| 16 | Điều chỉnh | Có lịch sử đầy đủ |
| 17 | Tổng hợp | Đúng bản chất, không cộng trùng |
| 18 | Giải trình | Hoạt động thực tế |
| 19 | Cảnh báo | Theo ngưỡng cấu hình |
| 20 | Xếp hạng | Theo quy tắc đã khai báo |
| 21 | Báo cáo chuẩn | Hoạt động |
| 22 | Báo cáo động | Tự thiết kế và lưu mẫu được |
| 23 | Báo cáo khu vực | Có chi tiết từng CN loại 1 và tổng khu vực |
| 24 | Lưu mẫu | Tái sử dụng được cho kỳ sau |
| 25 | Snapshot | Mở lại lịch sử đúng kết quả đã chốt |
| 26 | Excel/PDF | Xuất đúng cấu trúc |
| 27 | Dashboard | Dùng dữ liệu thực |
| 28 | Nhật ký | Truy vết được |
| 29 | Backup | Sao lưu và phục hồi được |
| 30 | Triển khai | Chạy trong mạng nội bộ |

Không được xác nhận hoàn thành chỉ vì có file code hoặc giao diện. Phải có kết quả kiểm thử thực tế.

---

# PHẦN XXIV. CẤU TRÚC SOURCE CODE VÀ SẢN PHẨM BÀN GIAO

Cấu trúc dự án đề xuất:

```text
business_performance_management/
├── manage.py
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
├── Dockerfile
├── docker-compose.yml
├── config/
│   ├── settings/
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── apps/
│   ├── core/
│   ├── accounts/
│   ├── organization/
│   ├── common_settings/
│   ├── indicators/
│   ├── planning/
│   ├── formulas/
│   ├── periods/
│   ├── performance/
│   ├── approvals/
│   ├── explanations/
│   ├── alerts/
│   ├── ranking/
│   ├── reporting/
│   ├── regional_reporting/
│   ├── dashboard/
│   ├── imports/
│   ├── notifications/
│   ├── auditlog/
│   └── backup/
├── templates/
│   ├── base.html
│   ├── components/
│   ├── authentication/
│   └── ...
├── static/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── vendor/
├── media/
├── logs/
├── backups/
├── tests/
└── docs/
    ├── architecture.md
    ├── database_erd.md
    ├── data_dictionary.md
    ├── business_rules.md
    ├── workflows.md
    ├── regional_reporting.md
    ├── deployment.md
    ├── security.md
    └── user_guide.md
```

Sản phẩm bàn giao:

1. Toàn bộ source code Python/Django.
2. HTML Templates.
3. CSS và JavaScript.
4. PostgreSQL models và migrations.
5. `requirements.txt`.
6. Dockerfile và Docker Compose.
7. `.env.example`.
8. Bộ dữ liệu khởi tạo và dữ liệu demo.
9. Tài khoản quản trị mẫu chỉ dùng development.
10. Bộ kiểm thử.
11. Tài liệu cài đặt và sử dụng.
12. ERD và từ điển dữ liệu.
13. Tài liệu quy tắc nghiệp vụ.
14. Tài liệu cấu hình LDAP.
15. Tài liệu báo cáo khu vực và lưu mẫu.
16. Hướng dẫn backup/restore.
17. Hướng dẫn triển khai mạng nội bộ.

Không đưa mật khẩu thật hoặc thông tin kết nối nội bộ vào file mẫu.

---

# PHẦN XXV. LỘ TRÌNH PHÁT TRIỂN

Không tạo đồng loạt các module rỗng hoặc giao diện sơ sài. Phải triển khai tuần tự, mỗi giai đoạn có chức năng chạy được và kiểm thử được.

## Giai đoạn 1: Phân tích và thiết kế

- Phân tích nghiệp vụ.
- Thiết kế kiến trúc.
- ERD và từ điển dữ liệu.
- Mô hình mạng lưới.
- Danh mục Phòng/Bộ phận dùng chung theo User.
- Mô hình khu vực.
- Phân quyền.
- Quy trình phê duyệt hai vai trò.
- Quy tắc tổng hợp và công thức.
- Thiết kế báo cáo Dư nợ khu vực và cơ chế lưu mẫu/tái sử dụng.

## Giai đoạn 2: Nền tảng

- Khởi tạo Django/PostgreSQL.
- Giao diện dùng chung.
- User, nhóm quyền, LDAP.
- Danh mục Phòng/Bộ phận chung và gán User.
- Quản lý mạng lưới.
- Nhật ký.

## Giai đoạn 3: Chỉ tiêu và kế hoạch

- Nhóm/chỉ tiêu.
- Kỳ dữ liệu và tần suất.
- Kế hoạch.
- Giao kế hoạch từ trên xuống.
- Phiên bản kế hoạch.
- Khu vực báo cáo và phiên bản thành viên.

## Giai đoạn 4: Công thức và kết quả

- Formula Engine.
- Phiên bản công thức.
- Nhập trực tiếp.
- Nhập Excel/CSV.
- Phê duyệt hai vai trò.
- Lịch sử điều chỉnh.
- Giải trình.

## Giai đoạn 5: Báo cáo và điều hành

- Báo cáo chuẩn và báo cáo động.
- Báo cáo khu vực theo cấu trúc Dư nợ.
- Tổng hợp theo Chi nhánh loại 1.
- Lưu mẫu và tái sử dụng kỳ báo cáo.
- Snapshot và lịch sử báo cáo.
- Xếp hạng.
- Cảnh báo.
- Dashboard.

## Giai đoạn 6: Kiểm thử và triển khai

- Kiểm thử tổng thể.
- Khắc phục lỗi.
- Tối ưu hiệu năng.
- Kiểm thử backup/restore.
- Đóng gói.
- Triển khai nội bộ.
- Hoàn thiện tài liệu.

---

# PHẦN XXVI. CHỈ THỊ CUỐI CÙNG ĐỐI VỚI IDE AI

## 1. Các quy tắc nghiệp vụ không được thay đổi

1. Chi nhánh loại 1 là cấp 1.
2. Hội sở trực thuộc Chi nhánh loại 1 và ngang cấp Chi nhánh loại 2.
3. Hội sở và Chi nhánh loại 2 dùng mã 4 chữ số, duy nhất trong cùng không gian mã.
4. PGD chỉ trực thuộc Hội sở hoặc Chi nhánh loại 2.
5. Phòng/Bộ phận chỉ khai báo trong module Quản trị hệ thống chung và gán theo User.
6. Không thiết lập Phòng/Bộ phận tại module Mạng lưới.
7. Không liên kết trực tiếp Phòng/Bộ phận với organization_units.
8. Phạm vi mạng lưới của User được quản lý độc lập với Phòng/Bộ phận.
9. Khu vực báo cáo là nhóm các Chi nhánh loại 1, không phải cấp mạng lưới.
10. Báo cáo khu vực có bảng chi tiết từng Chi nhánh loại 1 và dòng tổng hợp khu vực.
11. Báo cáo Dư nợ phải có các cột số dư tại các ngày, chênh lệch tuyệt đối, tỷ lệ tăng/giảm, % KHTT quý và % KHTT năm.
12. Báo cáo khu vực phải lưu mẫu, phiên bản mẫu, từng lần chạy và hỗ trợ tái sử dụng cho kỳ tiếp theo.
13. Báo cáo lịch sử phải được bảo toàn bằng snapshot; không tự tính lại bằng dữ liệu hiện tại khi mở báo cáo đã chốt.
14. Chỉ tiêu hỗ trợ tần suất ngày, tháng, quý, năm theo cấu hình.
15. Kế hoạch giao từ trên xuống.
16. Nhập dữ liệu trực tiếp và Excel/CSV; chưa kết nối API hệ thống bên ngoài.
17. Quy trình phê duyệt chỉ có hai vai trò nghiệp vụ: Người thực hiện và Lãnh đạo phòng. Không có bước duyệt thứ ba.
18. Có quản lý phiên bản kế hoạch, công thức và lịch sử điều chỉnh.
19. Có giải trình, cảnh báo và xếp hạng.
20. Triển khai trong mạng LAN/VPN nội bộ.

## 2. Nguyên tắc lập trình

- Nếu chưa có code, khởi tạo dự án mới.
- Nếu đã có code, đọc toàn bộ cấu trúc và đánh giá ảnh hưởng trước khi sửa.
- Thiết kế ERD và từ điển dữ liệu trước khi tạo models.
- Đồng bộ models, migrations, services, forms, views, templates, báo cáo, Dashboard và tests.
- Không chỉ sửa tên hiển thị mà bỏ qua quan hệ dữ liệu và logic.
- Không tạo module rỗng để tuyên bố hoàn thành.
- Không dùng dữ liệu giả thay chức năng thật.
- Không hard-code chỉ tiêu, công thức, cột báo cáo hoặc thành viên khu vực.
- Không dùng `eval()` cho biểu thức người dùng nhập.
- Không cho phép SQL tùy ý từ Report Builder.
- Không bỏ qua kiểm tra quyền backend.
- Không xóa lịch sử dữ liệu nghiệp vụ.
- Khi đổi schema phải tạo migration và kiểm thử module liên quan.
- Xử lý lỗi/ngoại lệ và thông báo rõ cho người dùng.
- Tối ưu truy vấn, tránh N+1 và hỗ trợ phân trang.

## 3. Báo cáo tiến độ từng giai đoạn

Sau mỗi giai đoạn, cung cấp:

- Chức năng đã hoàn thành.
- Danh sách file tạo/sửa.
- Migrations đã chạy.
- Kết quả kiểm thử.
- Lỗi còn tồn tại.
- Chức năng chưa hoàn thiện.
- Hướng dẫn chạy thử.

Không tuyên bố hoàn thành nếu chưa có kiểm thử tương ứng.

## 4. Yêu cầu kết thúc

Trực tiếp xây dựng hệ thống BPM hoàn chỉnh bằng Django và PostgreSQL, có khả năng chạy thực tế trong mạng nội bộ.

Hệ thống phải có đầy đủ quản trị, User, Phòng/Bộ phận dùng chung theo User, mạng lưới, chỉ tiêu, kế hoạch, công thức, kết quả, phê duyệt, giải trình, cảnh báo, xếp hạng, báo cáo và Dashboard.

Đặc biệt phải triển khai đầy đủ chức năng báo cáo khu vực: chọn nhóm Chi nhánh loại 1, tạo bảng số liệu theo chỉ tiêu với chi tiết từng Chi nhánh và tổng hợp khu vực; hỗ trợ các mốc thời gian, so sánh, tỷ lệ hoàn thành kế hoạch; lưu mẫu, tái sử dụng cho kỳ sau, quản lý phiên bản và mở lại báo cáo lịch sử chính xác.

**Không dừng ở bản thiết kế, giao diện demo hoặc mã nguồn minh họa. Sản phẩm cuối cùng phải là dự án có đầy đủ mã nguồn, dữ liệu, giao diện, xử lý nghiệp vụ, kiểm thử và tài liệu triển khai.**
