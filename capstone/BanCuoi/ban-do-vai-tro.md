# Bản đồ vai trò · Nhóm BanCuoi

Dùng bảng doanh thu theo kênh và bảng dữ liệu chuyến đi trong [Hồ sơ CaseCo](../../docs/handouts/01-ho-so-caseco.md). Bảng giá cước đã làm ở Vòng 2 nên không dùng.

| | Bảng doanh thu theo kênh | Bảng dữ liệu chuyến đi |
|---|---|---|
| Owner (một chức danh) | Trưởng Khối Tài chính, vì chịu trách nhiệm nghiệp vụ đối với định nghĩa và cách tính doanh thu theo kênh. | Trưởng Khối Vận hành, vì chịu trách nhiệm nghiệp vụ đối với hoạt động và dữ liệu chuyến đi. |
| Steward | Trưởng nhóm Phân tích kinh doanh, vì xây dựng và duy trì định nghĩa, quy tắc tổng hợp doanh thu. | Trưởng Khối Vận hành, vì chịu trách nhiệm xác định tiêu chí thế nào là một chuyến đi hợp lệ. |
| Custodian | Trưởng bộ phận Data Engineering, vì chịu trách nhiệm vận hành, lưu trữ và xử lý dữ liệu kỹ thuật. | Trưởng bộ phận Data Engineering, vì chịu trách nhiệm lưu trữ và quản lý dữ liệu trong kho. |
| Consumer | Ban điều hành và Trưởng bộ phận Marketing, vì sử dụng bảng doanh thu qua dashboard. | Khối Vận hành và nhóm Phân tích kinh doanh. Đối tác bảo hiểm chưa được tính là consumer chính thức vì mới đang xin dữ liệu, chưa được cấp quyền sử dụng. |
| Thuật ngữ Luật Dữ liệu tương ứng (chủ sở hữu, chủ quản) | Chủ sở hữu: Trưởng Khối Tài chính. Chủ quản: Trưởng bộ phận Data Engineering, vì Data Engineering vận hành và khai thác dữ liệu theo yêu cầu nghiệp vụ. | Chủ sở hữu: Trưởng Khối Vận hành. Chủ quản: Trưởng bộ phận Data Engineering, vì bộ phận này lưu trữ và vận hành dữ liệu chuyến đi. |
| Vai trò theo Luật 91/2025, nếu là dữ liệu cá nhân | Không áp dụng. Bảng không phải dữ liệu cá nhân, vì chỉ chứa doanh thu tổng hợp theo kênh và ngày, không xác định hoặc giúp xác định một cá nhân cụ thể. | CaseCo là bên kiểm soát và xử lý, vì vừa quyết định mục đích, phương tiện xử lý, vừa trực tiếp lưu trữ và xử lý dữ liệu cá nhân. Điểm đón và trả là dữ liệu vị trí (Điều 31), vì giúp xác định vị trí, hành trình của một cá nhân cụ thể khi gắn với thông tin hành khách. CaseCo chỉ được cung cấp dữ liệu cho đối tác bảo hiểm khi có sự đồng ý của chủ thể dữ liệu (Điều 15 k.2 điểm b). Đối tác là bên xử lý nếu quan hệ được xác lập bằng hợp đồng và đối tác chỉ xử lý theo yêu cầu của CaseCo; nếu đối tác tự quyết định mục đích và phương tiện xử lý thì phải đánh giá lại vai trò pháp lý của đối tác. |
| Dữ liệu này của ai? | | |
| Ai được dùng, vào mục đích gì? | | |
| Thế nào là đúng? | | |
| Hỏng thì ai sửa, ai ký? | | |
| Câu nào nhóm chưa trả lời được? | | |

### Tự kiểm trước khi nộp

- [ ] Không ô owner nào ghi tên một phòng ban.
- [ ] Data Engineering không là owner của bảng nào.
- [ ] Bảng chuyến đi có ghi vai trò theo Luật 91/2025.
- [ ] Hành khách (chủ thể dữ liệu) không bị ghi là một vai trò quản trị.
- [ ] Dòng cuối có ít nhất một câu: câu chưa trả lời được là chỗ cần governance.

---

> **GỢI Ý · XÓA TOÀN BỘ PHẦN NÀY TRƯỚC KHI NỘP**
>
> Mở bảng "Ba bảng dữ liệu dùng trong ngày" trong hồ sơ CaseCo. Mỗi bảng có 4 cột: *ai soạn hoặc ghi*, *ai chạy hệ thống*, *ai đọc và dùng*. Cách làm giống thẻ 1 ở Vòng 1.
>
> **Owner:** nếu con số trong bảng sai, ai là người bị ban điều hành hỏi "sao lại thế"? Ai có quyền nói "được đổi" hay "được đưa ra ngoài"? Ghi một chức danh (trưởng ..., giám đốc ...), không ghi "khối", "nhóm", "phòng".
>
> **Steward:** ai giữ *định nghĩa* và *quy tắc chất lượng* hằng ngày, tức là biết con số được tính thế nào? Gợi ý: nhìn cột "ai soạn hoặc ghi". Với bảng chuyến đi, cột đó ghi "ứng dụng ghi tự động"; một cái máy không thể là steward, vậy người nào lo định nghĩa?
>
> **Custodian:** ai chạy hệ thống, lưu trữ, nạp dữ liệu? Người này làm theo yêu cầu, không tự quyết.
>
> **Consumer:** ai đọc và dùng? Với bảng chuyến đi, đối tác bảo hiểm *đang xin* dữ liệu: đã là consumer chưa, hay mới là bên đang chờ một quyết định?
>
> **Luật 60/2024** ([handout 08](../../docs/handouts/08-trich-luat-du-lieu-60-2024.md)): "chủ sở hữu" là bên *có quyền quyết định*; "chủ quản" là bên *làm theo yêu cầu của chủ sở hữu*. Ghép với hàng owner, custodian ở trên. Steward không có thuật ngữ tương ứng trong luật.
>
> **Luật 91/2025** ([handout 09](../../docs/handouts/09-trich-luat-bao-ve-du-lieu-ca-nhan-91-2025.md)): chỉ áp dụng nếu bảng có dữ liệu cá nhân. Bảng nào chứa tên, số điện thoại, điểm đón và trả? Điểm đón, trả có dính Điều 31 (dữ liệu vị trí) không?
> - Vai trò Luật 91 gắn với **tổ chức** (CaseCo, đối tác bảo hiểm), không phải chức danh.
> - Ai *quyết định mục đích và phương tiện* xử lý? Ai *xử lý theo yêu cầu*? Hai việc đó do cùng một tổ chức làm hay hai tổ chức khác nhau?
> - Nếu CaseCo đưa dữ liệu cho đối tác bảo hiểm, đối tác là bên gì? Điều 15 k.2 điểm b yêu cầu điều kiện gì?
>
> **"Dữ liệu này của ai?"**: phân biệt người *được dữ liệu phản ánh* (hành khách) với người *có quyền quyết định* về dữ liệu.
>
> **"Thế nào là đúng?"**: viết một quy tắc kiểm tra được, ví dụ "doanh thu kênh X trên dashboard lệch so với ... không quá ...%". Đối chiếu với nguồn nào?
>
> **"Hỏng thì ai sửa, ai ký?"**: người sửa và người ký thường khác nhau. Người sửa là vai nào, người ký là vai nào?
>
> **"Câu nào chưa trả lời được?"**: chỗ nhóm cãi nhau hoặc hồ sơ không ghi rõ chính là chỗ đáng ghi. Hồ sơ cố ý không nói owner của hai bảng là ai.
