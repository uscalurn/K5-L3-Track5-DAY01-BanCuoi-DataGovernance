# Báo cáo nhóm · Mổ xẻ một sự cố

Chép tệp này thành `capstone/<ten-nhom>/REPORT.md` rồi thay mọi dấu "…" bằng nội dung của nhóm. Mỗi kết luận trỏ tới một chi tiết có ngày hoặc nguồn trong hồ sơ. Chấm theo [`Rubric.md`](Rubric.md).

- **Nhóm:** …
- **Thành viên:** …
- **Ca được giao:** …

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

- **Kết luận từ A1–A3:** Nhóm đã ghi nhận Mars Climate Orbiter bị mất ngày 23/09/1999 và bất thường được nhận thấy từ tháng 4/1999 (NASA, [tr. 6](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=6), [tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18)); kết luận về quyết định bị thiếu chờ nhóm chốt bản nháp A4: …
- **Con số đáng chú ý nhất:** Từ tín hiệu bất thường trong tháng 4 đến lúc xác định nguyên nhân ngày 29/09/1999 là **152–181 ngày**, khoảng suy ra từ các mốc của NASA ([tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18), [tr. 14](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=14)), khác với thời gian từ lúc lỗi khởi phát.
- **Đề nghị theo định hướng Người 1:** Đối chiếu kết quả điều hướng độc lập trong quá trình vận hành, cảnh báo và yêu cầu xác minh khi vượt ngưỡng; ngưỡng, chức danh phê duyệt, hạn thực hiện và việc nhóm có chọn Thẻ 1 hay không còn **CHỜ XÁC NHẬN**: …

## Dòng thời gian

Từ lúc lỗi bắt đầu đến lúc được phát hiện và xử lý. Khoảng cách giữa "bắt đầu" và "phát hiện" là thời gian phát hiện; ghi rõ nó.

Nguồn đối chiếu: NASA, *Mars Climate Orbiter Mishap Investigation Board Phase I Report*, 10/11/1999 ([bản gốc](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf)). Số trang bên dưới là số in trên báo cáo, trùng thứ tự trang PDF của bản này. Đây là các mốc bằng chứng; chưa xác định được ngày lỗi bắt đầu.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| Trước tháng 4/1999 | Tệp AMD chưa được dùng để xác định quỹ đạo trong bốn tháng đầu hành trình. | Kỹ sư điều hướng vận hành | NASA, tr. 17–18, mục 5, đoạn nối hai trang ([tr. 17](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=17)) |
| Tháng 4/1999, chưa rõ ngày | Bắt đầu dùng tệp đã sửa định dạng; nhận thấy bất thường trong vòng một tuần. | Kỹ sư điều hướng vận hành tại JPL | NASA, tr. 18, mục 5, hai đoạn đầu ([tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18)) |
| 23/09/1999 | Mất tín hiệu lúc 09:04:52 UTC; không thu lại được sau khoảng che khuất dự kiến. | Nguồn mô tả ở cấp vận hành, không chỉ định một chức danh riêng cho mốc này | NASA, tr. 13, mục 2, đoạn cuối ([tr. 13](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13)) |
| Đến 25/09/1999 | Tiếp tục thử thu lại tín hiệu nhưng không thành công. | Nguồn không chỉ định chức danh riêng cho mốc này | NASA, tr. 13, mục 2, đoạn cuối ([tr. 13](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13)) |
| 27/09/1999 | Trao đổi kỹ thuật về các sai lệch điều hướng. | Kỹ sư điều hướng vận hành và kỹ sư tàu | NASA, tr. 14, mục 2, đoạn đầu ([tr. 14](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=14)) |
| 29/09/1999 | Mốc xác định nguyên nhân sau sự cố; xem nội dung phát hiện tại nguồn. | Nguồn không chỉ định một chức danh riêng cho phát hiện ngày này | NASA, tr. 14, mục 2, đoạn đầu ([tr. 14](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=14)) |
| 10/11/1999 | Công bố báo cáo Phase I. | Ban điều tra MIB (cơ quan công bố) | NASA, trang bìa ([trang bìa](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=1)) |

**Độ trễ và cách chọn mốc**

| Khoảng cần phân biệt | Kết quả | Căn cứ và giới hạn |
|---|---|---|
| Lúc lỗi khởi phát → lần đầu nhận thấy bất thường | Chưa tính được | Các đoạn đã đối chiếu không xác định ngày khởi phát lỗi; không lấy ngày phóng hoặc ngày bắt đầu dùng tệp làm ngày phát sinh lỗi. |
| Bắt đầu dùng tệp đã sửa định dạng → nhận thấy bất thường | Trong vòng một tuần | NASA nêu trực tiếp ở tr. 18; đây là thời gian từ lúc sử dụng tệp, không phải từ lúc lỗi khởi phát ([tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18)). |
| Nhận thấy bất thường trong tháng 4 → xác định nguyên nhân ngày 29/09/1999 | **152–181 ngày** | Khoảng tính theo ngày, không cộng thêm ngày đầu: 29/09 − 30/04 = 152; 29/09 − 01/04 = 181; dùng toàn bộ 01–30/04 vì nguồn không nêu ngày cụ thể (NASA, tr. 18 và 14). |
| Mất tàu ngày 23/09 → xác định nguyên nhân ngày 29/09/1999 | **6 ngày** | Hiệu hai ngày trong NASA, tr. 13–14; không phải khoảng từ tín hiệu bất thường đầu tiên. |

Mốc 10/11/1999 là ngày báo cáo, không được dùng làm ngày phát hiện hoặc ngày khôi phục tàu. Các khoảng tính ngày ở trên là phép suy ra từ nguồn, không phải số đo được NASA công bố sẵn; nguồn ở [tr. 13–14](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13), [tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18) và [trang bìa](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=1).

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Tàu Mars Climate Orbiter của NASA bị mất ngày 23/09/1999 do dữ liệu xung lực không tuân thủ đơn vị đo đạc trong đặc tả giao tiếp, dẫn đến sai lệch tính toán quỹ đạo | Báo cáo NASA, ngày 10/11/1999, trang 6-7 và 16; mục Executive Summary và mục 4 ([tr. 6](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=6), [tr. 16](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=16)) |
| 2 | Lỗi gì tồn tại? | Phần mềm mặt đất SM_FORCES xuất dữ liệu xung lực trong tệp AMD theo đơn vị lbf·s thay vì N·s như quy định trong Software Interface Specification (SIS). Phần mềm điều hướng sử dụng dữ liệu này với giả định rằng đơn vị đã đúng, khiến ảnh hưởng của lực đẩy lên quỹ đạo bị đánh giá thấp khoảng 4.45 lần | Báo cáo NASA, trang 16-17; mục 4 và mục 5, Contributing Cause No. 1 ([tr. 16](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=16), [tr. 17](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=17)) |
| 3 | Ai đã thấy, khi nào? | Tháng 4/1999, các kỹ sư điều hướng vận hành tại JPL nhận thấy dữ liệu AMD đánh giá thấp ảnh hưởng của lực đẩy lên quỹ đạo, trong vòng khoảng 1 tuần kể từ khi bắt đầu sử dụng các tệp đã chỉnh sửa định dạng. Những mâu thuẫn dữ liệu được trao đổi qua email thay vì quy trình xử lý bất thường chính thức ISA | Báo cáo NASA, trang 18 và 22; mục 5: Contributing Cause No. 1, hai đoạn đầu tr. 18; Communications Among Project Elements, đoạn về email và ISA tr. 22 ([tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18), [tr. 22](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22)) |
| 4 | Quyết định nào đã không được ra? | Quyết định chính thức việc đưa bất thường dữ liệu AMD vào quy trình ISA để điều tra, xác minh sự tuân thủ đặc tả SIS và xác nhận dữ liệu đủ tin cậy trước khi tiếp tục sử dụng cho các quyết định quỹ đạo quan trọng | Báo cáo NASA, trang 22-23, mục `Communications Among Project Elements` |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | Người tạo dữ liệu, người sử dụng dữ liệu và người chịu trách nhiệm bảo đảm dữ liệu đáng tin cậy không nhất thiết là cùng một người: nhóm phát triển phần mềm mặt đất của Lockheed Martin Astronautics (LMA) tạo dữ liệu AMD qua phần mềm SM_FORCES; nhóm điều hướng (Navigation Team) tại JPL dùng dữ liệu AMD để tính quỹ đạo; quản lý dự án và hệ thống kỹ thuật của JPL phải bảo đảm quy trình tích hợp, xác minh và chất lượng dữ liệu trước khi sử dụng.<br>**Vai trò: Steward. Chức danh: Mission Assurance Manager (Quản lý đảm bảo nhiệm vụ).** Lý do: người này phải theo dõi việc tuân thủ SIS, quản lý các ISA và bảo đảm bất thường được xử lý chính thức trước khi dữ liệu tiếp tục được sử dụng. | Báo cáo NASA, trang 6–7, 9–10 (các bên tạo, dùng, chịu trách nhiệm); trang 27–28 (Mission Assurance Manager có thể bảo đảm tệp AMD đáp ứng SIS và theo dõi việc giải quyết ISA); trang 22–23 (nhóm điều hướng dùng email thay vì quy trình ISA chính thức) |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | **Kiểu 2: Chính sách không ai thực thi.** Quy trình ISA đã tồn tại, nhưng khi phát hiện xung đột dữ liệu, nhóm vẫn giải quyết qua email thay vì đưa vấn đề vào hệ thống theo dõi chính thức. Đây là thất bại trong thực thi quy trình, không đơn thuần là thiếu chính sách.<br>**Dấu hiệu đo được từ trước:** tháng 4/1999, chỉ trong vòng một tuần sau khi bắt đầu sử dụng các tệp AMD đã sửa định dạng, nhóm nhận thấy dữ liệu bất thường; AMD xảy ra thường xuyên gấp 10–14 lần dự kiến của nhóm điều hướng; sai lệch đơn vị gây chênh lệch hệ số 4,45 lần. | Báo cáo NASA, trang 17–18 và 22 |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | **Trực tiếp:** báo cáo giai đoạn I không nêu giá trị bằng tiền của tàu MCO hoặc tổng chi phí sứ mệnh, vì vậy không tự gán một con số cho thiệt hại trực tiếp.<br>**Làm lại:** thành lập hai nhóm điều tra tại JPL trước khi có ban điều tra NASA; thành lập Mishap Investigation Board ngày 15/10/1999; họp điều tra tại JPL trong 5 ngày, từ 18–22/10/1999; rà soát phần mềm, quy trình xác minh, giao tiếp giữa các nhóm và xây dựng khuyến nghị phòng ngừa. Ước tính: 45 ngày công cho riêng ban điều tra, giả định 9 thành viên làm việc đủ 5 ngày (9 × 5). Đây chỉ là ước tính tối thiểu, chưa tính thời gian chuẩn bị, nhân sự kỹ thuật và hai nhóm điều tra JPL; không phải số liệu chi phí NASA công bố.<br>**Cơ hội bị lỡ:** mất nhiệm vụ vệ tinh thời tiết liên hành tinh đầu tiên của NASA tại sao Hỏa; mất vai trò chuyển tiếp thông tin liên lạc cho Mars Polar Lander; mất giai đoạn lập bản đồ khoa học dự kiến từ tháng 3/2000 đến tháng 1/2002, khoảng 22 tháng. Báo cáo giai đoạn I không có số liệu định giá bằng tiền cho những cơ hội này. | Báo cáo NASA, trang 6, 9–13 (trực tiếp, cơ hội bị lỡ); trang 15–16 (làm lại) |

## Phần B · Thẻ kiểm soát

### Thẻ 1

> **Bản nháp từ định hướng Người 1 đã cung cấp.** Nội dung dưới đây trình bày lựa chọn của người học; đây là kiểm soát đề xuất, chưa phải kiểm soát NASA đã thực hiện hay quyết định được cả nhóm phê duyệt. Các mục **CHỜ NGƯỜI 1 XÁC NHẬN** chưa đủ để coi thẻ đã hoàn thành.

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Đối chiếu kết quả điều hướng độc lập để phát hiện sớm sai lệch dữ liệu |
| Đặt ở đâu | Trong quá trình tính toán và xác minh quỹ đạo khi vận hành |
| Ngưỡng hoặc điều kiện | Khi vượt ngưỡng: cảnh báo và yêu cầu xác minh trước khi tiếp tục sử dụng kết quả cho quyết định quan trọng, theo định hướng Người 1; **CHỜ NGƯỜI 1 XÁC NHẬN:** đại lượng đối chiếu, đơn vị và ngưỡng cụ thể: … |
| Người ký (một chức danh) | **CHỜ NGƯỜI 1 XÁC NHẬN:** đúng một chức danh có thẩm quyền phê duyệt việc tiếp tục sử dụng kết quả sau xác minh: … |
| Tự động thế nào | Phương pháp Người 1 đã chọn: đối chiếu kết quả từ các nguồn hoặc phương pháp điều hướng độc lập; **CHỜ NGƯỜI 1 XÁC NHẬN:** chọn nguồn/phương pháp cụ thể, cách bảo đảm tính độc lập, thời điểm chạy và cơ chế tự động đối chiếu, cảnh báo, yêu cầu xác minh: … |
| Bằng chứng để lại | Kết quả đối chiếu, nhật ký cảnh báo, trạng thái xử lý và bản ghi phê duyệt, theo định hướng Người 1 |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | **CHỜ NGƯỜI 1 XÁC NHẬN:** tham số, nguồn, khoảng ước tính và giả định cho hai vế của phép so sánh: …; A7 của Người 3 trên main đã có nội dung nhưng chưa định giá thiệt hại bằng tiền, các giả định riêng cho Thẻ 1 vẫn do Người 1 chốt; chưa có căn cứ để kết luận kiểm soát đáng làm hoặc rẻ nhất |

**Đối chiếu rubric:** bằng chứng để lại đã được mô tả; ngưỡng chưa định lượng, người ký chưa có chức danh và tự động hóa chưa có cách chạy cụ thể, nên Thẻ 1 chưa đạt đủ bốn tiêu chí. Mục đáng làm không cũng còn thiếu tham số và giả định.

**Đối chiếu mục đích:** định hướng Thẻ 1 đối chiếu kết quả điều hướng độc lập trong vận hành; Thẻ 2 trên main kiểm tra đơn vị và giá trị tại giao tiếp AMD; Thẻ 3 trên main quản lý việc mở ISA và phê duyệt xử lý bất thường. Mục đích phát hiện sai lệch bằng đối chiếu độc lập của Thẻ 1 được giữ riêng; phần cảnh báo và yêu cầu xác minh còn cần Người 1 xác nhận cách phối hợp với quy trình ở Thẻ 3 để tránh chồng chéo.

**Bằng chứng để người học tự lựa chọn nguồn đối chiếu:** NASA, tr. 18, đoạn MPL Recommendation ([tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18)) và tr. 22, đoạn về so sánh dữ liệu ([tr. 22](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22)). Khuyến nghị cho MPL là tài liệu tham khảo khi thiết kế đề xuất, không chứng minh MCO đã có thẻ kiểm soát này.

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Kiểm tra đơn vị và giá trị xung lực của tệp AMD |
| Đặt ở đâu | Điểm trao đổi dữ liệu giữa SM_FORCES và phần mềm điều hướng |
| Ngưỡng hoặc điều kiện | Dữ liệu phải sử dụng N·s; bộ kiểm thử với giá trị chuẩn phải đạt 100%, sai số quy đổi không vượt quá 0.1% |
| Người ký (một chức danh) | Kỹ sư trưởng hệ thống (Chief Systems Engineer) |
| Tự động thế nào | Chạy kiểm thử giá trị chuẩn khi cập nhật phần mềm; kiểm tra đặc tả dữ liệu khi tiếp nhận tệp AMD. Nếu không đạt, đánh dấu dữ liệu chưa được xác minh và tự động tạo báo cáo ISA để xử lý |
| Bằng chứng để lại | Nhật ký kiểm thử, phiên bản phần mềm, giá trị đầu vào và đầu ra, trạng thái PASS/FAIL, mã ISA và bản ghi phê duyệt |
| Đáng làm không | So sánh chi phí triển khai và vận hành với mức thiệt hại kỳ vọng có thể tránh được |

### Thẻ 3

Thẻ 2 phát hiện lỗi kỹ thuật; Thẻ 3 bảo đảm mọi bất thường đã được phát hiện phải được đưa vào quy trình ISA và có người chịu trách nhiệm phê duyệt trước khi tiếp tục sử dụng dữ liệu.

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Kiểm soát bắt buộc mở ISA và phê duyệt bất thường dữ liệu trước khi sử dụng dữ liệu điều hướng. |
| Đặt ở đâu | Chặn ở bước 3 – quyết định chính thức. Tại hệ thống quản lý nhiệm vụ và quy trình ISA của JPL, trước mỗi lần phần mềm điều hướng tiếp nhận và sử dụng tệp AMD. |
| Ngưỡng hoặc điều kiện | Tự động kích hoạt khi một trong hai điều kiện xảy ra:<br>• Số lần xuất hiện AMD vượt quá 2 lần mức dự kiến trong một chu kỳ xử lý.<br>• Có bất kỳ sai lệch nào giữa dữ liệu AMD và đặc tả SIS.<br>Con số 10–14 lần trong báo cáo NASA có thể dùng làm bằng chứng để xây dựng ngưỡng, nhưng không nên lấy chính 10–14 làm ngưỡng cảnh báo vì khi đạt mức đó thì bất thường đã quá nghiêm trọng. Ngưỡng 2 lần là giả định thiết kế, cần được phê duyệt. |
| Người ký (một chức danh) | Mission Assurance Manager (Quản lý đảm bảo nhiệm vụ). Khớp với câu 5: người chịu trách nhiệm giám sát tuân thủ và bảo đảm bất thường được xử lý chính thức. Chỉ người giữ chức danh này được quyền phê duyệt đóng ISA. |
| Tự động thế nào | Khi phát hiện bất thường, hệ thống:<br>1. Tự động tạo phiếu ISA, gắn mã tệp AMD và thông tin bất thường.<br>2. Tự động chuyển trạng thái dữ liệu sang `BLOCKED`.<br>3. Gửi thông báo cho Mission Assurance Manager.<br>4. Chỉ chuyển sang `APPROVED` khi người này ký xác nhận ISA đã được xử lý.<br>5. Nếu chưa được phê duyệt, phần mềm điều hướng không được phép tiếp nhận tệp AMD.<br>Không phụ thuộc vào việc kỹ sư có nhớ gửi email hay không. |
| Bằng chứng để lại | • Phiếu ISA có mã định danh duy nhất.<br>• Tệp AMD và kết quả kiểm tra đi kèm.<br>• Thời điểm phát hiện, người được thông báo.<br>• Trạng thái chặn và thời điểm chặn.<br>• Chữ ký điện tử của Mission Assurance Manager.<br>• Lịch sử thay đổi trạng thái và thời điểm cho phép sử dụng lại dữ liệu. |
| Đáng làm không | **Chi phí kiểm soát (giả định):** xây dựng kiểm soát 40 giờ; bảo trì 2 giờ mỗi tháng; thời gian đánh giá 24 tháng; tổng công sức 88 giờ; đơn giá nhân công giả định 100 USD/giờ; **tổng chi phí 8.800 USD**.<br>**Thiệt hại kỳ vọng (giả định):** xác suất sự cố trong 24 tháng 1%; thiệt hại nếu xảy ra 100 triệu USD; **thiệt hại kỳ vọng 1 triệu USD**.<br>**So sánh:** thiệt hại kỳ vọng 1.000.000 USD so với 8.800 USD chi phí kiểm soát → **đáng đầu tư**. |

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

…

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| … | … | … | … |
