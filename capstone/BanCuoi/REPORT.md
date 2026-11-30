# Báo cáo nhóm · Mổ xẻ một sự cố

- **Nhóm:** BanCuoi
- **Thành viên:** 3 thành viên; định danh và phân công tại [TEAM.md](../../TEAM.md#thành-viên-và-phân-công).
- **Ca được giao:** Ca 1 — Mars Climate Orbiter (NASA, 1999)

## Tóm tắt cho lãnh đạo

- MCO bị mất ngày 23/09/1999; quyết định quản trị còn thiếu là đưa bất thường AMD vào ISA để xác minh tuân thủ SIS trước khi tiếp tục sử dụng dữ liệu điều hướng (A1, A4; NASA, [tr. 6](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=6), [tr. 22–23](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22)).
- Từ dấu hiệu bất thường tháng 4 đến khi xác định nguyên nhân ngày 29/09/1999 là **152–181 ngày** (NASA, [tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18), [tr. 14](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=14)).
- Đề xuất ưu tiên Thẻ 3: Mission Assurance Manager chủ trì triển khai cơ chế ISA và chặn dữ liệu bất thường trong 30 ngày kể từ khi kế hoạch được phê duyệt.

## Dòng thời gian

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| Giai đoạn phát triển | Chưa xác định chính xác ngày lỗi được đưa vào mã nguồn | Nguồn không nêu chức danh cá nhân đưa lỗi vào mã | NASA, tr. 24–25 |
| 11/12/1998 | Phóng tàu MCO | Nguồn không nêu một chức danh thực hiện việc phóng | NASA, tr. 6, 9 |
| Bốn tháng đầu hành trình | Tệp AMD gặp lỗi định dạng, chưa được dùng để xác định quỹ đạo | Nhóm điều hướng vận hành; nguồn không nêu chức danh cá nhân | NASA, tr. 17–18 |
| Tháng 4/1999 | Nhận thấy bất thường trong vòng một tuần sau khi dùng tệp đã sửa định dạng | Kỹ sư điều hướng vận hành tại JPL | NASA, tr. 18 |
| Quá trình vận hành | Trao đổi bất thường qua email thay vì quy trình ISA chính thức | Nhóm điều hướng vận hành; nguồn không nêu chức danh cá nhân | NASA, tr. 22 |
| 23/09/1999 | Mất tàu; tín hiệu cuối lúc 09:04:52 UTC, không thu lại sau khoảng che khuất dự kiến | Nguồn mô tả sự kiện, không nêu một chức danh phát hiện | NASA, [tr. 13](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13) |
| Đến 25/09/1999 | Các lần thử thu lại tín hiệu tiếp tục nhưng không thành công. | Nguồn không chỉ định chức danh cá nhân | NASA, tr. 13, đoạn cuối ([tr. 13](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13)) |
| 27/09/1999 | Trao đổi về sai lệch trong mô hình tính biến thiên vận tốc | Đội điều hướng vận hành và các kỹ sư tàu vũ trụ; nguồn không nêu chức danh cá nhân | NASA, tr. 14 |
| 29/09/1999 | Xác định chính xác dữ liệu xung lực trong tệp AMD sử dụng sai đơn vị, khiến biến thiên vận tốc bị đánh giá thấp theo hệ số 4,45 | Nguồn không nêu chức danh cá nhân xác định lỗi | NASA, tr. 14 |
| 10/11/1999 | Báo cáo điều tra Phase I | Ban điều tra MIB; Chủ tịch ban ký báo cáo | NASA, bìa và tr. 3 |

Nguồn: [NASA, *Mars Climate Orbiter Mishap Investigation Board Phase I Report*](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf). Các trang dẫn ở đây trùng số thứ tự trang PDF tính từ 1; bìa là trang PDF 1, không in số trang. Nguồn có chỗ chỉ nêu nhóm, chưa đủ căn cứ gán một chức danh cá nhân.

Khoảng một tuần là thời gian từ khi dùng tệp đã sửa định dạng đến khi thấy dấu hiệu bất thường, không phải thời gian từ lúc lỗi được đưa vào mã nguồn. Dấu hiệu tháng 4/1999 khác với việc xác định lỗi đơn vị ngày 29/09/1999; công bố báo cáo ngày 10/11/1999 cũng không phải thời điểm khôi phục nhiệm vụ. Chưa đủ căn cứ tính chính xác độ trễ từ lúc lỗi bắt đầu hoặc đến khi xử lý xong.

**Độ trễ và cách chọn mốc**

| Khoảng cần phân biệt | Kết quả | Căn cứ và giới hạn |
|---|---|---|
| Lúc lỗi khởi phát → lần đầu nhận thấy bất thường | Chưa tính được | Các đoạn đã đối chiếu không xác định ngày khởi phát lỗi; không lấy ngày phóng hoặc ngày bắt đầu dùng tệp làm ngày phát sinh lỗi. |
| Bắt đầu dùng tệp đã sửa định dạng → nhận thấy bất thường | Trong vòng một tuần | NASA nêu trực tiếp ở tr. 18; đây là thời gian từ lúc sử dụng tệp, không phải từ lúc lỗi khởi phát ([tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18)). |
| Nhận thấy bất thường trong tháng 4 → xác định nguyên nhân ngày 29/09/1999 | **152–181 ngày** | Khoảng tính theo ngày, không cộng thêm ngày đầu: 29/09 − 30/04 = 152; 29/09 − 01/04 = 181; dùng toàn bộ 01–30/04 vì nguồn không nêu ngày cụ thể (NASA, tr. 18 và 14). |
| Mất tàu ngày 23/09 → xác định nguyên nhân ngày 29/09/1999 | **6 ngày** | Hiệu hai ngày trong NASA, tr. 13–14; không phải khoảng từ tín hiệu bất thường đầu tiên. |

**Liên kết đọc kèm A1–A3:** A1 — Executive Summary và mục 4 ([tr. 6–7](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=6), [tr. 16](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=16)); A2 — mục 4 và mục 5, Contributing Cause No. 1 ([tr. 16–17](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=16)); A3 — Contributing Cause No. 1 ([tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18)), Communications Among Project Elements ([tr. 22](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22)) và mốc xác định nguyên nhân ([tr. 14](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=14)).

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Tàu Mars Climate Orbiter của NASA bị mất ngày 23/09/1999 do dữ liệu xung lực không tuân thủ đơn vị đo đạc trong đặc tả giao tiếp, dẫn đến sai lệch tính toán quỹ đạo | Báo cáo NASA, ngày 10/11/1999, trang 6-7 và 16 |
| 2 | Lỗi gì tồn tại? | Phần mềm mặt đất SM_FORCES xuất dữ liệu xung lực trong tệp AMD theo đơn vị lbf·s thay vì N·s như quy định trong Software Interface Specification (SIS). Phần mềm điều hướng sử dụng dữ liệu này với giả định rằng đơn vị đã đúng, khiến ảnh hưởng của lực đẩy lên quỹ đạo bị đánh giá thấp khoảng 4.45 lần | Báo cáo NASA, trang 16-17 |
| 3 | Ai đã thấy, khi nào? | Tháng 4/1999, các kỹ sư điều hướng vận hành tại JPL nhận thấy dấu hiệu bất thường: dữ liệu AMD đánh giá thấp ảnh hưởng của lực đẩy lên quỹ đạo, trong vòng khoảng 1 tuần kể từ khi bắt đầu sử dụng các tệp đã chỉnh sửa định dạng. Đây là phát hiện dấu hiệu bất thường, chưa phải xác định chính xác lỗi đơn vị tại thời điểm đó. Những mâu thuẫn dữ liệu được trao đổi qua email thay vì quy trình xử lý bất thường chính thức ISA | Báo cáo NASA, trang 18 và 22; đối chiếu mốc xác định lỗi tại trang 14 |
| 4 | Quyết định nào đã không được ra? | **Phân tích dưới góc độ quản trị của nhóm, không phải nguyên văn kết luận NASA:** Quyết định chính thức việc đưa bất thường dữ liệu AMD vào quy trình ISA để điều tra, xác minh sự tuân thủ đặc tả SIS và xác nhận dữ liệu đủ tin cậy trước khi tiếp tục sử dụng cho các quyết định quỹ đạo quan trọng | Báo cáo NASA, trang 22-23, mục `Communications Among Project Elements` |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | Người tạo dữ liệu, người sử dụng dữ liệu và người chịu trách nhiệm bảo đảm dữ liệu đáng tin cậy không nhất thiết là cùng một người: nhóm phát triển phần mềm mặt đất của Lockheed Martin Astronautics (LMA) tạo dữ liệu AMD qua phần mềm SM_FORCES; nhóm điều hướng (Navigation Team) tại JPL dùng dữ liệu AMD để tính quỹ đạo; quản lý dự án và hệ thống kỹ thuật của JPL phải bảo đảm quy trình tích hợp, xác minh và chất lượng dữ liệu trước khi sử dụng.<br>**Vai trò: Steward. Chức danh: Mission Assurance Manager (Quản lý đảm bảo nhiệm vụ).** Lý do: người này phải theo dõi việc tuân thủ SIS, quản lý các ISA và bảo đảm bất thường được xử lý chính thức trước khi dữ liệu tiếp tục được sử dụng. | Báo cáo NASA, trang 6–7, 9–10 (các bên tạo, dùng, chịu trách nhiệm); trang 28 (Mission Assurance Manager có thể bảo đảm tệp AMD đáp ứng SIS và theo dõi việc giải quyết ISA); trang 22–23 (nhóm điều hướng dùng email thay vì quy trình ISA chính thức) |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | **Kiểu 2: Chính sách không ai thực thi.** Quy trình ISA đã tồn tại, nhưng khi phát hiện xung đột dữ liệu, nhóm vẫn giải quyết qua email thay vì đưa vấn đề vào hệ thống theo dõi chính thức. Đây là thất bại trong thực thi quy trình, không đơn thuần là thiếu chính sách.<br>**Dấu hiệu đo được từ trước:** tháng 4/1999, chỉ trong vòng một tuần sau khi bắt đầu sử dụng các tệp AMD đã sửa định dạng, nhóm nhận thấy dữ liệu bất thường; AMD xảy ra thường xuyên gấp 10–14 lần dự kiến của nhóm điều hướng; sai lệch đơn vị gây chênh lệch hệ số 4,45 lần. | Báo cáo NASA, trang 6 (AMD xảy ra 10–14 lần dự kiến), 17–18 và 22 |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | **Trực tiếp:** báo cáo giai đoạn I không nêu giá trị bằng tiền của tàu MCO hoặc tổng chi phí sứ mệnh, vì vậy không tự gán một con số cho thiệt hại trực tiếp.<br>**Làm lại:** thành lập hai nhóm điều tra tại JPL; thành lập Mishap Investigation Board ngày 15/10/1999; họp điều tra tại JPL trong 5 ngày, từ 18–22/10/1999; rà soát phần mềm, quy trình xác minh, giao tiếp giữa các nhóm và xây dựng khuyến nghị phòng ngừa. Ước tính: 45 ngày công cho riêng ban điều tra, giả định 9 thành viên làm việc đủ 5 ngày (9 × 5). Đây chỉ là ước tính tối thiểu, chưa tính thời gian chuẩn bị, nhân sự kỹ thuật và hai nhóm điều tra JPL; không phải số liệu chi phí NASA công bố.<br>**Cơ hội bị lỡ:** mất nhiệm vụ vệ tinh thời tiết liên hành tinh đầu tiên của NASA tại sao Hỏa; mất vai trò chuyển tiếp thông tin liên lạc cho Mars Polar Lander; mất giai đoạn lập bản đồ khoa học dự kiến từ tháng 3/2000 đến tháng 1/2002, khoảng 22 tháng. Báo cáo giai đoạn I không có số liệu định giá bằng tiền cho những cơ hội này. | Báo cáo NASA, trang 6, 9–13 (trực tiếp, cơ hội bị lỡ); trang 15–16 (làm lại); trang 3 (9 thành viên ban điều tra ký báo cáo); trang 47 (hai nhóm điều tra JPL) |

## Phần B · Thẻ kiểm soát

### Thẻ 1

Ngưỡng, phân quyền, chi phí và hiệu lực là giả định thiết kế, cần kiểm định trước khi áp dụng thực tế.

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Đối chiếu kết quả điều hướng độc lập |
| Đặt ở đâu | Quy trình tính toán và xác minh quỹ đạo trong vận hành |
| Ngưỡng hoặc điều kiện | Đối chiếu cùng thời điểm, hệ quy chiếu và đơn vị; cảnh báo khi sai lệch vị trí **> 1 km** hoặc vận tốc **> 0,01 m/s**. |
| Người ký (một chức danh) | Kỹ sư trưởng điều hướng — xác nhận kỹ thuật; quyền đóng ISA thuộc Mission Assurance Manager theo Thẻ 3. |
| Tự động thế nào | Sau mỗi chu kỳ cập nhật quỹ đạo, đối chiếu Range + Doppler với NST qua luồng xử lý độc lập; kiểm tra tính độc lập của nguồn đo, phần mềm, cấu hình và mô hình lực. Khi vượt ngưỡng, cảnh báo, yêu cầu xác minh trước khi dùng kết quả cho quyết định quan trọng và chuyển bất thường sang Thẻ 3. Nếu thiếu nguồn đối chiếu hoặc căn cứ xác minh, ghi trạng thái `UNVERIFIED` và chuyển yêu cầu xác minh sang Thẻ 3. |
| Bằng chứng để lại | Log đối chiếu, sai lệch, ngưỡng, phiên bản cấu hình, thời điểm cảnh báo, trạng thái và lý do xử lý, xác nhận kỹ thuật, mã bất thường liên kết ISA. |
| Đáng làm không | **Giả định:** 24 tháng, 100 USD/giờ, xác suất sự cố 1%, thiệt hại 100 triệu USD, hiệu lực giảm rủi ro 50%.<br>Triển khai: (40 + 16) × 100 = 5.600 USD.<br>Vận hành: 24 × (1 + 0,5) × 100 + 24 × 10 = 3.840 USD (bảo trì, rà cảnh báo và hạ tầng).<br>**Tổng chi phí: 9.440 USD**, giả định đã có bộ giải độc lập và dữ liệu.<br>Thiệt hại kỳ vọng tránh được: 1% × 100 triệu × 50% = 500.000 USD; lợi ích ròng **490.560 USD**. Đáng đầu tư theo giả định, chưa kiểm chứng hiệu lực. |

**Nguồn:** NASA [tr. 13](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13), [tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18) và [tr. 31](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=31). NST là phương án tham khảo từ khuyến nghị cho MPL, không phải phương pháp đã được xác nhận sử dụng trên MCO; các số liệu kinh tế không phải số liệu NASA.

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Kiểm tra đơn vị và giá trị xung lực của tệp AMD |
| Đặt ở đâu | Điểm trao đổi dữ liệu giữa SM_FORCES và phần mềm điều hướng |
| Ngưỡng hoặc điều kiện | Dữ liệu phải sử dụng N·s; bộ kiểm thử với giá trị chuẩn phải đạt 100%. Với giá trị chuẩn khác 0, sai số tương đối = abs(giá trị thực tế − giá trị chuẩn) / abs(giá trị chuẩn) × 100%, không vượt quá 0,1%. Với bộ kiểm thử tổng hợp có đầu vào bằng 0 và kết quả biểu diễn chính xác, yêu cầu đầu ra bằng 0. Với dữ liệu thực tế có sai số làm tròn, dùng dung sai tuyệt đối theo N·s dựa trên độ phân giải dữ liệu, được Chief Systems Engineer phê duyệt; đặc biệt khi giá trị chuẩn bằng 0, so abs(giá trị thực tế − giá trị chuẩn) với dung sai này, không chia cho 0. Dung sai phải được ghi cụ thể và phê duyệt trước khi áp dụng; nếu chưa có căn cứ xác minh thì đánh dấu chưa xác minh. **Đây là các giả định thiết kế của nhóm, không phải ngưỡng NASA công bố; không tự đặt thêm ngưỡng vật lý chưa có căn cứ.** |
| Người ký (một chức danh) | Kỹ sư trưởng hệ thống (Chief Systems Engineer), chức danh phê duyệt kỹ thuật do nhóm đề xuất; không khẳng định đây là phân quyền lịch sử của NASA. |
| Tự động thế nào | Chạy kiểm thử khi cập nhật phần mềm với bộ chuẩn xây dựng từ phép quy đổi vật lý độc lập, không dùng lại hàm chuyển đổi đang được kiểm thử để tạo kết quả kỳ vọng. Bộ kiểm thử gồm trường hợp bằng 0, các giá trị khác 0 và dữ liệu mang nhãn N·s nhưng chưa được quy đổi; so sánh giá trị số với kết quả kỳ vọng, không chỉ kiểm tra nhãn. Bộ chuẩn được xác minh độc lập và quản lý phiên bản; kết quả kiểm thử liên kết với đúng phiên bản phần mềm tạo dữ liệu. Khi nhận tệp AMD thực tế, tự động kiểm tra đặc tả và đối chiếu với nguồn đầu vào hoặc kết quả tính toán độc lập nếu đủ dữ liệu. Nếu thiếu căn cứ xác minh, đánh dấu chưa xác minh, không tự kết luận dữ liệu đúng. Khi phát hiện lỗi hoặc chưa thể xác minh, lưu bằng chứng và chuyển thông tin sang Thẻ 3 bằng mã bất thường dùng chung, tránh tạo ISA trùng lặp. Thẻ 3 quản lý ISA, chặn dữ liệu và phê duyệt xử lý, sử dụng lại; Thẻ 2 không tự động dừng hoạt động của tàu. |
| Bằng chứng để lại | Nhật ký kiểm thử; phiên bản phần mềm và bộ dữ liệu chuẩn; phép quy đổi vật lý và bản ghi xác minh độc lập của bộ chuẩn; mã tệp AMD; nguồn đầu vào hoặc kết quả tính toán độc lập dùng đối chiếu; giá trị đầu vào, đầu ra và kỳ vọng; sai số; độ phân giải dữ liệu, dung sai áp dụng và bản ghi phê duyệt kỹ thuật; trạng thái PASS/FAIL hoặc chưa xác minh cùng lý do; mã bất thường dùng chung liên kết ISA của Thẻ 3. |
| Đáng làm không | **Toàn bộ đầu vào sau là giả định thiết kế của nhóm, không phải số liệu NASA:** thời gian đánh giá 24 tháng; xây dựng H = 60 giờ; bảo trì h = 3 giờ/tháng; đơn giá 100 USD/giờ; K = 0 USD do tận dụng hạ tầng hiện có; xác suất sự cố trong 24 tháng 1%; thiệt hại nếu xảy ra 100 triệu USD; hiệu quả giảm thiệt hại kỳ vọng 50%, chưa được kiểm chứng thực tế.<br>**Kết quả tính toán từ giả định:** bảo trì 24 × 3 = 72 giờ; tổng công sức 60 + 72 = 132 giờ; chi phí 132 × 100 + 0 = **13.200 USD**. Thiệt hại kỳ vọng ban đầu 1% × 100.000.000 = **1.000.000 USD**; tránh được 50% × 1.000.000 = **500.000 USD**; còn lại **500.000 USD**; lợi ích ròng kỳ vọng 500.000 − 13.200 = **486.800 USD**.<br>Theo các giả định này, lợi ích ròng kỳ vọng dương nên đáng triển khai về mặt kinh tế; cần kiểm chứng hiệu quả trước khi áp dụng thực tế. Không cộng lợi ích Thẻ 2 và Thẻ 3 nếu cả hai cùng giảm một rủi ro. |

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

**Đề xuất trình nhóm:** Ưu tiên **Thẻ 3** vì giải quyết trực tiếp khoảng trống tại A4, nhất quán với A5 và có chi phí thấp nhất trong ba phương án theo kịch bản giả định 24 tháng. Thẻ 1 và Thẻ 2 hỗ trợ phát hiện bất thường.

| Thẻ | Chức năng | Chi phí giả định trong 24 tháng | Hiệu quả và giới hạn |
|---|---|---|---|
| 1 | Đối chiếu kết quả điều hướng độc lập trong vận hành | **9.440 USD** | Với hiệu lực giả định 50%, tránh được 500.000 USD; lợi ích ròng 490.560 USD; cần dữ liệu và phương pháp độc lập khả dụng. |
| 2 | Kiểm tra đơn vị, giá trị và bộ chuẩn tại giao tiếp AMD | **13.200 USD**, theo Thẻ 2 mới nhất | Với hiệu lực giả định 50%, tránh được 500.000 USD; lợi ích ròng 486.800 USD; chuyển bất thường sang Thẻ 3 bằng mã dùng chung. |
| 3 | Bắt buộc ISA, chặn dữ liệu bất thường và phê duyệt xử lý | **8.800 USD**, theo Thẻ 3 | Giao rõ quyền quyết định sử dụng lại dữ liệu; chưa định lượng riêng hiệu lực giảm rủi ro. |

Thẻ 3 tiết kiệm **640 USD** so với Thẻ 1 và **4.400 USD** so với Thẻ 2. Cần kiểm chứng hiệu lực và chuẩn hóa phạm vi chi phí trước khi triển khai; không cộng trùng lợi ích giảm rủi ro. Đề xuất chưa được cả nhóm xác nhận.

| Việc cần làm | Chủ trì (một chức danh) | Hạn đề xuất | Ưu tiên |
|---|---|---|---|
| Triển khai cơ chế bắt buộc mở ISA, chặn dữ liệu bất thường và phê duyệt trước khi tiếp tục sử dụng. | Mission Assurance Manager | Trong 30 ngày kể từ khi kế hoạch được phê duyệt | Cao |
