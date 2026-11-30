# TEAM · Track 5 · Day 01

- **Tên nhóm:** BanCuoi
- **Lớp:** Track 5
- **Ca được giao:** Ca 1 — Mars Climate Orbiter (NASA, 1999)

## Thành viên và phân công

| STT | Họ và tên | MSSV | Vai trò | Phần việc phụ trách |
|---:|---|---|---|---|
| 1 | Nguyễn Minh Nhân | 2A202603723 | Trưởng nhóm, người trình bày | Tạo repo, hoàn thiện `TEAM.md`, `cam-ket-nhom.md`, Tóm tắt lãnh đạo, Đề xuất nhóm và Thẻ 1; tích hợp báo cáo, chạy `check_submission`. |
| 2 | Nguyễn Quang Tiệp | 2A202603946 | Steward dữ liệu | Dựng Dòng thời gian; Phần A câu 1–4 (tóm tắt, lỗi gì, ai thấy khi nào, quyết định bị thiếu), mỗi câu có bằng chứng; viết Thẻ 2 |
| 3 | Trịnh Ngọc Ninh | 2A202603996 | Phụ trách quyền riêng tư, phụ trách rủi ro AI | Phần A câu 5–7 (vai trò, kiểu hỏng, chi phí 3 loại); `ban-do-vai-tro.md` cho 2 bảng, có vai trò theo Luật 91/2025 cho bảng chuyến đi; viết Thẻ 3 |

**Việc chung:** Thống nhất quyết định tại A4, soát chéo các thẻ kiểm soát theo bốn tiêu chí và hoàn thành bài cá nhân.

## INDIVIDUAL

### NguyenQuangTiep-2A202603946

- **Phần tôi đã đóng góp:** Xây dựng dòng thời gian sự cố Mars Climate Orbiter, phân tích câu 1–4 của Phần A, xây dựng Thẻ kiểm soát số 2, đánh giá chi phí kiểm soát và rà soát Thẻ kiểm soát số 3.
- **Điều tôi học được:** Việc có tiêu chuẩn dữ liệu chưa đủ để ngăn chặn sự cố. Cần xác định rõ trách nhiệm, quyền quyết định và cơ chế kiểm soát để bảo đảm tiêu chuẩn được thực thi, bất thường được phát hiện và xử lý kịp thời.

### NguyenMinhNhan-2A202603723

- **Phần tôi đã đóng góp:** Đối chiếu bằng chứng, bổ sung dòng thời gian và phân tích độ trễ của sự cố Mars Climate Orbiter. Xây dựng Thẻ kiểm soát 1, xác định ngưỡng cảnh báo, cơ chế xác minh độc lập và đánh giá chi phí. So sánh ba thẻ kiểm soát, đề xuất ưu tiên Thẻ 3, hoàn thiện tóm tắt lãnh đạo, bản cam kết nhóm và tích hợp báo cáo.
- **Điều tôi học được:** Data Governance không chỉ giải quyết lỗi kỹ thuật mà còn xác định quyền quyết định, trách nhiệm và cơ chế thực thi chính sách. Kiểm soát hiệu quả cần có ngưỡng đo lường, người chịu trách nhiệm, khả năng tự động hóa và bằng chứng kiểm chứng.
- **Công cụ hỗ trợ:** Sử dụng AI để tra cứu, biên tập và rà soát báo cáo.

#### Handout 02

| Câu | Phân loại | Quyết định | Người có thẩm quyền |
|---|---|---|---|
| 1 | Management | Đổi tên cột theo quy chuẩn đã có, không thay đổi hợp đồng dữ liệu. | Trưởng bộ phận Data Engineering. |
| 2 | Governance | Cho phép chia sẻ dữ liệu chuyến đi với đối tác bảo hiểm. | Trưởng Khối Vận hành, tham vấn bộ phận phụ trách quyền riêng tư. |
| 3 | Governance | Quyết định chính sách lưu trữ log an toàn thông tin. | Đề xuất Trưởng bộ phận An toàn thông tin, tham vấn pháp chế và quyền riêng tư. |
| 4 | Governance | Cho phép sử dụng dữ liệu chuyến đi để huấn luyện mô hình định giá. | Trưởng Khối Vận hành — Owner bảng chuyến đi. |
| 5 | Governance | Phê duyệt công bố dashboard doanh thu theo kênh. | Trưởng Khối Tài chính. |

**Giả định:** Câu 1 thực hiện theo quy chuẩn đã có. Câu 3 là đề xuất phân quyền do hồ sơ CaseCo chưa xác định Owner của log.

Nguồn: [Handout 02](docs/handouts/02-vong-1-ai-quyet-dinh.md), [Hồ sơ CaseCo](docs/handouts/01-ho-so-caseco.md), [Bản đồ vai trò](capstone/BanCuoi/ban-do-vai-tro.md).

#### Handout 03

**Quyết định:** Đổi công thức tính giá cước.

| Bên | RACI | Lý do |
|---|---|---|
| Nhóm Định giá | R | Xây dựng và đề xuất công thức. |
| Trưởng Khối Vận hành | A | Phê duyệt và chịu trách nhiệm nghiệp vụ. |
| Data Engineering | C | Tham vấn tính khả thi và tác động đến hệ thống dữ liệu. |
| Đội ứng dụng đặt xe | I | Tiếp nhận thông tin để triển khai công thức đã được phê duyệt. |

**Câu mở rộng:** Trưởng Khối Tài chính là A đối với quyết định đổi cách tính doanh thu theo kênh.

Nguồn: [Handout 03](docs/handouts/03-vong-2-mau-raci.md).

#### Phiếu ra lớp — Handout 07

Trong Build Phase, nhóm tôi xây dựng AI Agent tự động tạo dashboard từ yêu cầu ngôn ngữ tự nhiên. Quyết định chưa được phân định rõ trách nhiệm là có cho phép triển khai hệ thống khi độ chính xác của dữ liệu và KPI chưa đạt ngưỡng yêu cầu hay không.

Tôi đề xuất Trưởng nhóm dự án giữ quyền quyết định vì chịu trách nhiệm về chất lượng sản phẩm, tiến độ triển khai và rủi ro từ kết quả do AI tạo ra.

#### Soát chéo Thẻ 2

| Tiêu chí | Nhận xét |
|---|---|
| Ngưỡng | Có đơn vị N·s, bộ chuẩn đạt 100%, sai số tương đối tối đa 0,1%. Trường hợp giá trị bằng 0 sử dụng điều kiện kiểm tra và dung sai tuyệt đối phù hợp. |
| Người ký | Kỹ sư trưởng hệ thống chịu trách nhiệm phê duyệt kỹ thuật theo phương án đề xuất. |
| Tự động hóa | Kiểm thử khi cập nhật phần mềm và tiếp nhận AMD; đối chiếu bằng bộ chuẩn độc lập, đánh dấu dữ liệu chưa xác minh và liên kết bất thường với ISA của Thẻ 3. |
| Bằng chứng | Lưu phiên bản phần mềm, bộ chuẩn, mã AMD, đầu vào, đầu ra, sai số, dung sai, trạng thái kiểm thử và mã ISA. |

**Đánh giá kinh tế:** Chi phí kiểm soát trong 24 tháng là 13.200 USD. Với hiệu lực giảm rủi ro giả định 50%, thiệt hại kỳ vọng tránh được là 500.000 USD và lợi ích ròng là 486.800 USD. Phép tính nhất quán; hiệu lực cần được kiểm chứng và không cộng trùng lợi ích với các thẻ khác.