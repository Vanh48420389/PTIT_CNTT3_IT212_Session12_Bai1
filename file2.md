# Tài liệu Phân tích Nghiệp vụ: Quy trình Mở thẻ qua eKYC - ABC Bank

**Người lập:** Senior Business Analyst
**Dự án:** Số hóa toàn diện quy trình mở thẻ (Mục tiêu: Zero manual operation)

---

## 1. Actors (Các tác nhân tham gia hệ thống)
*   **Khách hàng (Customer):** Người dùng cuối thực hiện tải ứng dụng, cung cấp thông tin và thực hiện định danh eKYC để mở tài khoản/thẻ.
*   **Hệ thống eKYC (eKYC Engine):** Cung cấp các dịch vụ OCR (trích xuất thông tin từ ảnh), Face Matching (so khớp khuôn mặt), Liveness Check (kiểm tra thực thể sống), và Fraud Detection (phát hiện gian lận). Có thể là hệ thống nội bộ hoặc tích hợp với bên thứ 3 (Third-party Vendor).
*   **Hệ thống Core Banking:** Quản lý thông tin khách hàng (CIF), xử lý việc tạo số tài khoản tự động và quản lý trạng thái tài khoản.
*   **Hệ thống Quản lý Thẻ (Card Management System - CMS):** Tiếp nhận yêu cầu phát hành thẻ (thẻ phi vật lý/vật lý) sau khi tài khoản được mở thành công.
*   **Cơ sở dữ liệu Quốc gia về Dân cư (National ID Database):** (Tùy chọn/Nếu có tích hợp) Hệ thống của Bộ Công an để đối chiếu thông tin CCCD gắn chip đảm bảo tính chính xác tuyệt đối.
*   **Hệ thống Gửi thông báo (Notification System/SMS/Email Gateway):** Gửi mã OTP xác thực và các thông báo trạng thái (thành công/thất bại) cho khách hàng.

---

## 2. Business Flow (Luồng nghiệp vụ)
**Luồng cơ bản (Happy Path):**
1.  **Tải ứng dụng & Mở màn hình đăng ký:** Khách hàng tải App ABC Bank và chọn "Mở tài khoản mới".
2.  **Đăng ký & Xác thực SĐT:** Khách hàng nhập số điện thoại -> Hệ thống gửi mã OTP -> Khách hàng nhập OTP để xác thực.
3.  **Chụp ảnh CCCD (OCR):**
    *   Khách hàng chụp ảnh mặt trước và mặt sau của CCCD.
    *   Hệ thống eKYC thực hiện kiểm tra chất lượng ảnh (độ mờ, chói, lẹm góc).
    *   Hệ thống eKYC dùng OCR để trích xuất thông tin (Họ tên, Ngày sinh, Số CCCD, Địa chỉ...).
4.  **Kiểm tra tính hợp lệ của CCCD:** Hệ thống kiểm tra giả mạo (Fake ID, photocopy, chỉnh sửa). Nếu có kết nối với CSDL Quốc gia, đối chiếu dữ liệu thẻ.
5.  **Quét khuôn mặt (Face Matching & Liveness Check):**
    *   Khách hàng thực hiện các cử động khuôn mặt theo yêu cầu (quay trái, phải, mỉm cười...) hoặc quét 3D tĩnh.
    *   Hệ thống eKYC so khớp khuôn mặt vừa chụp với ảnh trên CCCD.
6.  **Xác nhận thông tin & Bổ sung dữ liệu:** Hệ thống hiển thị thông tin trích xuất từ CCCD. Khách hàng kiểm tra và bổ sung các thông tin cần thiết khác (Email, Nghề nghiệp, Chi nhánh quản lý...).
7.  **Đánh giá rủi ro (AML/Blacklist Check):** Hệ thống tự động quét thông tin khách hàng qua danh sách đen (Blacklist/AML - Chống rửa tiền) nội bộ và quốc tế.
8.  **Tạo tài khoản tự động (Core Banking):**
    *   Hệ thống tự động tạo mã khách hàng (CIF) và Số tài khoản trên Core Banking.
    *   Hệ thống CMS tạo thẻ phi vật lý (Virtual Card) ngay lập tức trên App.
9.  **Hoàn tất:** Khách hàng nhận thông báo mở tài khoản thành công qua SMS/Email/App và có thể bắt đầu giao dịch ngay.

---

## 3. Functional Requirements (Yêu cầu chức năng)
*   **FR-01: Quản lý đăng ký:** Hệ thống phải cho phép khách hàng đăng ký bằng số điện thoại và xác thực qua SMS OTP.
*   **FR-02: Chụp ảnh và Trích xuất dữ liệu (OCR):**
    *   Hệ thống phải có giao diện camera chuyên dụng với khung lưới để hướng dẫn chụp CCCD.
    *   Hệ thống phải tự động cắt ảnh, căn chỉnh góc và trích xuất ít nhất các trường: Số CCCD, Họ tên, Ngày sinh, Giới tính, Quê quán, Nơi thường trú, Ngày cấp, Nơi cấp.
*   **FR-03: Kiểm tra Thực thể sống và So khớp (Liveness & Face Matching):**
    *   Hệ thống phải phát hiện được các nỗ lực giả mạo (dùng video, ảnh in, mặt nạ).
    *   Hệ thống phải so khớp khuôn mặt hiện tại và ảnh trên CCCD, trả về tỷ lệ trùng khớp (Matching score).
*   **FR-04: Cảnh báo tự động:** Hệ thống phải tự động từ chối nếu phát hiện thông tin giả mạo, chất lượng ảnh quá kém hoặc không qua bước Liveness check, kèm theo thông báo rõ ràng cho khách hàng để thực hiện lại.
*   **FR-05: Tích hợp Blacklist/AML:** Hệ thống phải tự động tra cứu thông tin khách hàng với hệ thống phòng chống rửa tiền trước khi mở tài khoản.
*   **FR-06: Sinh số tài khoản tự động:** Hệ thống phải tự động sinh số tài khoản, số thẻ (phi vật lý) mà không cần sự can thiệp của Giao dịch viên.
*   **FR-07: Tạo mật khẩu đăng nhập App:** Hệ thống phải cho phép người dùng tự thiết lập mật khẩu/mã PIN và cài đặt sinh trắc học (vân tay/FaceID thiết bị) để đăng nhập App sau khi mở tài khoản thành công.

---

## 4. Non-Functional Requirements (Yêu cầu phi chức năng)
*   **NFR-01 (Hiệu năng - Performance):**
    *   Thời gian xử lý OCR < 3 giây/ảnh.
    *   Thời gian thực hiện Face Matching và Liveness Check < 5 giây.
    *   Tổng thời gian mở tài khoản (tính từ lúc bắt đầu nhập OTP đến khi có số tài khoản) không vượt quá 3 phút (với điều kiện mạng ổn định).
*   **NFR-02 (Độ chính xác):**
    *   Tỷ lệ trích xuất chính xác (OCR Accuracy) đạt > 98%.
    *   Tỷ lệ False Acceptance Rate (FAR - nhận diện sai người) < 0.01%.
*   **NFR-03 (Bảo mật - Security):**
    *   Dữ liệu (đặc biệt là ảnh khuôn mặt và CCCD) phải được mã hóa đầu cuối (End-to-End Encryption) khi truyền tải.
    *   Không lưu trữ bộ nhớ đệm (cache) ảnh CCCD trên thiết bị khách hàng.
    *   Tuân thủ các tiêu chuẩn bảo mật dữ liệu như PCI-DSS (nếu có liên quan thẻ) và tiêu chuẩn an toàn thông tin của Ngân hàng Nhà nước.
*   **NFR-04 (Tính khả dụng - Availability):** Hệ thống eKYC phải đảm bảo thời gian hoạt động 99.9% (uptime 24/7).
*   **NFR-05 (Trải nghiệm người dùng - UX):** Tối giản số bước nhập liệu. App phải có chỉ dẫn rõ ràng (bằng giọng nói hoặc animation) trong bước quét khuôn mặt.

---

## 5. Assumptions & Business Rules (Giả định & Quy tắc nghiệp vụ)

**Giả định (Assumptions):**
*   Khách hàng có thiết bị smartphone có camera đủ tiêu chuẩn (độ phân giải tối thiểu 5MP) và kết nối internet ổn định.
*   Hệ thống Core Banking của ABC Bank hỗ trợ API để khởi tạo CIF và Account tự động theo thời gian thực (Real-time).
*   Hệ thống eKYC Vendor hoặc hệ thống nội bộ đã được đào tạo (training AI model) tương thích tốt với các mẫu CCCD gắn chip hiện hành của Việt Nam.

**Quy tắc nghiệp vụ (Business Rules):**
*   **BR-01:** Chỉ chấp nhận CCCD (có chip hoặc không chip) còn hiệu lực pháp lý. Không chấp nhận CMND cũ 9 số, Hộ chiếu (trong luồng hoàn toàn tự động này).
*   **BR-02:** Độ tuổi đăng ký phải từ 18 tuổi trở lên (hoặc 15 tuổi tùy theo chính sách sản phẩm của ABC Bank).
*   **BR-03:** Tỷ lệ so khớp khuôn mặt (Face Matching Score) phải đạt mức Threshold tối thiểu là 85% (ngân hàng có thể cấu hình) thì mới được pass tự động.
*   **BR-04:** Nếu hệ thống phát hiện nghi ngờ gian lận (Fraud score cao) hoặc Blacklist hit, hồ sơ bắt buộc phải bị từ chối tự động (Auto-reject) để tuân thủ mục tiêu "Zero manual operation", không đẩy về luồng chờ duyệt thủ công. Khách hàng sẽ được mời ra quầy giao dịch để xử lý.
*   **BR-05:** Số điện thoại đăng ký tài khoản không được trùng với số điện thoại đã tồn tại trong Core Banking của một khách hàng khác.

---

## 6. User Stories (Danh sách Yêu cầu Người dùng)

Dưới đây là danh sách các User Stories được chia thành các Epics (nhóm tính năng lớn) tương ứng với từng bước trong quy trình eKYC:

### Epic 1: Đăng ký & Xác thực (Registration & Authentication)
*   **US1.1:** As a *Khách hàng*, I want to *nhập số điện thoại của mình vào màn hình đăng ký*, So that *tôi có thể bắt đầu quy trình mở tài khoản mới*.
*   **US1.2:** As a *Hệ thống*, I want to *gửi mã OTP qua SMS*, So that *tôi có thể xác minh số điện thoại của khách hàng là chính chủ và đang hoạt động*.
*   **US1.3:** As a *Khách hàng*, I want to *nhập mã OTP đã nhận*, So that *tôi có thể xác thực và chuyển sang bước cung cấp giấy tờ*.
*   **US1.4:** As a *Hệ thống Core Banking*, I want to *kiểm tra tính duy nhất của số điện thoại*, So that *đảm bảo mỗi số điện thoại chỉ liên kết với một tài khoản (tuân thủ BR-05)*.

### Epic 2: Thu thập và Trích xuất thông tin giấy tờ (Document Capture & OCR)
*   **US2.1:** As a *Khách hàng*, I want to *chụp ảnh mặt trước và mặt sau của CCCD qua giao diện camera có khung hướng dẫn*, So that *hình ảnh chụp được rõ nét và đúng tiêu chuẩn của ngân hàng*.
*   **US2.2:** As a *Hệ thống eKYC*, I want to *kiểm tra chất lượng ảnh (độ mờ, chói sáng, lẹm góc)*, So that *tôi có thể cảnh báo và yêu cầu khách hàng chụp lại ngay lập tức nếu ảnh không đạt*.
*   **US2.3:** As a *Hệ thống eKYC*, I want to *tự động trích xuất các thông tin văn bản từ ảnh CCCD (OCR)*, So that *tự động điền vào form đăng ký giúp khách hàng không phải nhập liệu thủ công*.
*   **US2.4:** As a *Hệ thống eKYC*, I want to *phát hiện các dấu hiệu giả mạo trên giấy tờ (photocopy, chỉnh sửa kỹ thuật số)*, So that *ngăn chặn các hồ sơ gian lận ngay từ bước đầu tiên*.

### Epic 3: Xác thực thực thể sống và So khớp khuôn mặt (Liveness Check & Face Matching)
*   **US3.1:** As a *Khách hàng*, I want to *thực hiện các hành động khuôn mặt theo hướng dẫn (quay trái, phải, chớp mắt)*, So that *chứng minh tôi là người thật đang trực tiếp thao tác*.
*   **US3.2:** As a *Hệ thống eKYC*, I want to *phân tích hình ảnh/video để chống giả mạo (dùng mặt nạ, ảnh in, màn hình điện thoại khác)*, So that *ngăn chặn các rủi ro mạo danh (Deepfake/Spoofing)*.
*   **US3.3:** As a *Hệ thống eKYC*, I want to *so khớp khuôn mặt vừa quét với ảnh thẻ trên CCCD*, So that *xác thực người đang mở thẻ chính là chủ nhân của giấy tờ tùy thân*.
*   **US3.4:** As a *Hệ thống*, I want to *tự động từ chối (auto-reject) hồ sơ nếu tỷ lệ so khớp dưới 85%*, So that *tuân thủ chính sách quản trị rủi ro và mục tiêu "Zero manual operation" (tuân thủ BR-03, BR-04)*.

### Epic 4: Bổ sung thông tin và Đánh giá rủi ro (Data Enrichment & Risk Assessment)
*   **US4.1:** As a *Khách hàng*, I want to *xem lại thông tin đã trích xuất và nhập bổ sung các trường còn thiếu (email, nghề nghiệp, chi nhánh)*, So that *tôi có thể hoàn thiện hồ sơ đăng ký của mình*.
*   **US4.2:** As a *Hệ thống*, I want to *tự động quét thông tin khách hàng qua danh sách AML (Chống rửa tiền) và Blacklist*, So that *ngăn chặn các đối tượng rủi ro mở tài khoản tại ngân hàng*.

### Epic 5: Khởi tạo tài khoản và Hoàn tất (Account Creation & Completion)
*   **US5.1:** As a *Hệ thống Core Banking*, I want to *tự động tạo mã khách hàng (CIF) và số tài khoản thanh toán khi hồ sơ vượt qua mọi kiểm tra*, So that *khách hàng có ngay tài khoản để sử dụng mà không cần chờ nhân viên phê duyệt*.
*   **US5.2:** As a *Hệ thống Quản lý Thẻ (CMS)*, I want to *tự động phát hành thẻ phi vật lý (Virtual Card) trên App*, So that *khách hàng có thể dùng thẻ để thanh toán online ngay lập tức*.
*   **US5.3:** As a *Khách hàng*, I want to *thiết lập mã PIN/mật khẩu và đăng ký sinh trắc học cho App*, So that *tôi có thể đăng nhập dễ dàng và bảo mật trong các lần sử dụng sau*.
*   **US5.4:** As a *Hệ thống Gửi thông báo*, I want to *gửi tin nhắn SMS/Email thông báo kết quả mở tài khoản thành công kèm số tài khoản*, So that *khách hàng nắm được thông tin dịch vụ của mình*.

---

## 7. Use Cases Tổng quan (High-level Use Cases)

Dựa trên luồng nghiệp vụ eKYC hoàn toàn tự động, dưới đây là danh sách các Use Case tổng quan của hệ thống:

*   **UC01: Đăng ký mở tài khoản mới**
    *   **Actor:** Khách hàng.
    *   **Mô tả:** Khách hàng khởi tạo yêu cầu mở tài khoản thông qua ứng dụng ngân hàng bằng cách nhập số điện thoại.
*   **UC02: Xác thực số điện thoại (OTP)**
    *   **Actor:** Khách hàng, Hệ thống Gửi thông báo.
    *   **Mô tả:** Hệ thống gửi mã OTP đến số điện thoại, khách hàng nhập mã này để xác thực quyền sở hữu số điện thoại đó.
*   **UC03: Thu thập và Trích xuất thông tin giấy tờ (OCR)**
    *   **Actor:** Khách hàng, Hệ thống eKYC.
    *   **Mô tả:** Khách hàng chụp ảnh CCCD 2 mặt. Hệ thống eKYC phân tích chất lượng ảnh, kiểm tra dấu hiệu giả mạo và trích xuất dữ liệu văn bản (Họ tên, Số CCCD, Ngày sinh...).
*   **UC04: Xác thực khuôn mặt (Face Matching & Liveness Check)**
    *   **Actor:** Khách hàng, Hệ thống eKYC.
    *   **Mô tả:** Khách hàng thực hiện quét khuôn mặt qua camera. Hệ thống kiểm tra thực thể sống để chống giả mạo và so khớp khuôn mặt này với ảnh trên CCCD.
*   **UC05: Bổ sung và Xác nhận thông tin**
    *   **Actor:** Khách hàng.
    *   **Mô tả:** Khách hàng kiểm tra lại các thông tin đã được OCR và nhập thêm các trường thông tin bắt buộc khác (Email, nghề nghiệp).
*   **UC06: Đánh giá rủi ro (AML/Blacklist Screening)**
    *   **Actor:** Hệ thống.
    *   **Mô tả:** Hệ thống tự động tra cứu thông tin khách hàng trên các danh sách cấm và phòng chống rửa tiền để quyết định xem có cho phép mở tài khoản hay không.
*   **UC07: Khởi tạo CIF và Tài khoản tự động**
    *   **Actor:** Hệ thống Core Banking, CMS.
    *   **Mô tả:** Nếu khách hàng thỏa mãn mọi điều kiện, Core Banking tự động tạo mã khách hàng (CIF), số tài khoản thanh toán và CMS phát hành thẻ phi vật lý ngay lập tức.
*   **UC08: Thiết lập bảo mật ứng dụng**
    *   **Actor:** Khách hàng.
    *   **Mô tả:** Khách hàng thiết lập mật khẩu đăng nhập, mã PIN hoặc sinh trắc học để quản lý ứng dụng sau khi tài khoản được tạo thành công.
*   **UC09: Thông báo kết quả giao dịch**
    *   **Actor:** Hệ thống Gửi thông báo.
    *   **Mô tả:** Hệ thống tự động gửi SMS và Email thông báo kết quả (thành công/thất bại) kèm theo số tài khoản cho khách hàng.
