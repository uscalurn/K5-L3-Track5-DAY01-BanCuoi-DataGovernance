# Bản đồ vai trò · Nhóm BanCuoi

Dùng bảng doanh thu theo kênh và bảng dữ liệu chuyến đi trong [Hồ sơ CaseCo](../../docs/handouts/01-ho-so-caseco.md). Bảng giá cước đã làm ở Vòng 2 nên không dùng.

| | Bảng doanh thu theo kênh | Bảng dữ liệu chuyến đi |
|---|---|---|
| Owner (một chức danh) | Trưởng Khối Tài chính, vì chịu trách nhiệm nghiệp vụ đối với định nghĩa và cách tính doanh thu theo kênh. | Trưởng Khối Vận hành, vì chịu trách nhiệm nghiệp vụ đối với hoạt động và dữ liệu chuyến đi. |
| Steward | Trưởng nhóm Phân tích kinh doanh, vì xây dựng và duy trì định nghĩa, quy tắc tổng hợp doanh thu. | Trưởng Khối Vận hành, vì chịu trách nhiệm xác định tiêu chí thế nào là một chuyến đi hợp lệ. |
| Custodian | Trưởng bộ phận Data Engineering, vì chịu trách nhiệm vận hành, lưu trữ và xử lý dữ liệu kỹ thuật. | Trưởng bộ phận Data Engineering, vì chịu trách nhiệm lưu trữ và quản lý dữ liệu trong kho. |
| Consumer | Ban điều hành và Trưởng bộ phận Marketing, vì sử dụng bảng doanh thu qua dashboard. | Khối Vận hành và nhóm Phân tích kinh doanh. Đối tác bảo hiểm chưa được tính là consumer chính thức vì mới đang xin dữ liệu, chưa được cấp quyền sử dụng. |
| Thuật ngữ Luật Dữ liệu tương ứng (chủ sở hữu, chủ quản) | Chủ sở hữu: Trưởng Khối Tài chính. Chủ quản: Trưởng bộ phận Data Engineering, vì Data Engineering vận hành và khai thác dữ liệu theo yêu cầu nghiệp vụ. | Chủ sở hữu: Trưởng Khối Vận hành. Chủ quản: Trưởng bộ phận Data Engineering, vì bộ phận này lưu trữ và vận hành dữ liệu chuyến đi. |
| Vai trò theo Luật 91/2025, nếu là dữ liệu cá nhân | Không áp dụng. Bảng không phải dữ liệu cá nhân, vì chỉ chứa doanh thu tổng hợp theo kênh và ngày, không xác định hoặc giúp xác định một cá nhân cụ thể. | CaseCo là bên kiểm soát và xử lý, vì vừa quyết định mục đích, phương tiện xử lý, vừa trực tiếp lưu trữ và xử lý dữ liệu cá nhân. Điểm đón và trả là dữ liệu vị trí, vì được ứng dụng lấy thông qua công nghệ định vị, giúp xác định vị trí của hành khách cụ thể theo Điều 31 Luật 91/2025. CaseCo chỉ được cung cấp dữ liệu cá nhân cho đối tác khi có sự đồng ý của chủ thể dữ liệu theo Điều 15 khoản 2 điểm b. Đối tác bảo hiểm là bên kiểm soát, vì tự quyết định mục đích sử dụng dữ liệu để thiết kế gói bảo hiểm chuyến đi. |
| Dữ liệu này của ai? | Trưởng Khối Tài chính có quyền quyết định; dữ liệu phản ánh doanh thu của CaseCo theo từng kênh và ngày. | CaseCo có quyền quyết định mục đích và phương tiện xử lý; hành khách là người được dữ liệu phản ánh và có quyền đối với dữ liệu cá nhân của mình. |
| Ai được dùng, vào mục đích gì? | Ban điều hành dùng để đánh giá hiệu quả kinh doanh và ra quyết định; Marketing dùng để đánh giá hiệu quả từng kênh và điều chỉnh chiến dịch. | Khối Vận hành dùng để quản lý chuyến đi; nhóm Phân tích dùng để phân tích hoạt động kinh doanh. Không mặc nhiên được dùng để huấn luyện mô hình giá nếu chưa xác định mục đích và căn cứ xử lý phù hợp. |
| Thế nào là đúng? | Tổng doanh thu trên dashboard theo tháng phải khớp với sổ cái kế toán, sai lệch tối đa 0%. | Một chuyến hợp lệ phải có mã chuyến duy nhất, số điện thoại đúng định dạng, điểm đón và trả hợp lệ, giá chuyến đi lớn hơn hoặc bằng 0. |
| Hỏng thì ai sửa, ai ký? | Trưởng bộ phận Data Engineering chịu trách nhiệm sửa lỗi xử lý; Trưởng Khối Tài chính kiểm tra và ký xác nhận kết quả. | Trưởng bộ phận Data Engineering chịu trách nhiệm sửa lỗi dữ liệu; Trưởng Khối Vận hành kiểm tra và ký xác nhận tính hợp lệ nghiệp vụ. |
| Câu nào nhóm chưa trả lời được? | Khi doanh thu một kênh đột ngột giảm 18%, ai có quyền kết luận số liệu sai và yêu cầu tạm ngừng sử dụng dashboard? | Hành khách đã đồng ý cho sử dụng dữ liệu vào những mục đích nào? Ai chịu trách nhiệm lưu trữ và cung cấp bằng chứng về sự đồng ý đó? |

### Ghi chú của nhóm

- **Thế nào là đúng (bảng doanh thu):** cần phân biệt độ chính xác dữ liệu và độ lệch do thời điểm ghi nhận. Ngưỡng sai lệch 0% là đề xuất ban đầu, cần Khối Tài chính phê duyệt, và chỉ phù hợp nếu hai nguồn đã thống nhất kỳ ghi nhận. Phải thống nhất quy tắc đối soát giữa dữ liệu theo ngày và sổ cái theo tháng, bao gồm hoàn tiền và giao dịch cuối kỳ. Đây cũng là một vấn đề governance: ai có quyền định nghĩa quy tắc đối soát và phê duyệt ngưỡng sai lệch?
- **Ai được dùng (bảng chuyến đi):** không nên kết luận rằng cứ có dữ liệu chuyến đi là được huấn luyện mô hình giá. Phải xác định mục đích xử lý, căn cứ pháp lý và quyền sử dụng dữ liệu.
- **Câu chưa trả lời được (bảng chuyến đi):** đây là khoảng trống governance quan trọng nhất: chưa biết ai quản lý bằng chứng đồng ý và phạm vi đồng ý của hành khách.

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
