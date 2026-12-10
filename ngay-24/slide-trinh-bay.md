# Ba slide trình bày · Nhiệm vụ 5

## Slide 1 · Kết luận

**Thử nghiệm nhỏ** SổSạch với 12 văn phòng trong 2 tháng, giá 1.990.000 đồng/tháng gồm 1.000 hoá đơn và 2.200 đồng/hoá đơn vượt gói, vì NPV cơ sở dương 935,5 triệu đồng nhưng kịch bản xấu hết tiền ở tháng 7.

- SổSạch đọc hoá đơn đầu vào, đối chiếu mã số thuế và ghi dữ liệu vào phần mềm kế toán. Mỗi hoá đơn tốn 704 đồng: gọi AI 254 đồng, nhỉnh hơn kiểm tra thủ công 250 đồng.
- Văn phòng nhỏ trả 24,9% lương một nhân viên nhập liệu. Văn phòng lớn trả 107,4% lương một người, nhưng 4.000 hoá đơn/tháng cần khoảng 2 nhân viên (giả định 5 phút/hoá đơn, sẽ đo khi thử nghiệm), nên thực chất chỉ bằng 53,7% lương 2 người.
- Chỉ mở rộng khi cả hai tháng thử đều có doanh thu bình quân từ 3.713.926 đồng/khách và biên gộp từ 62,3%. Trượt ngưỡng thì ngừng chi bán hàng mới, bỏ tích hợp riêng, cắt chi cố định từ 200 xuống 160 triệu/tháng rồi dừng, vì khoản cắt chỉ bù khoảng 825 triệu NPV, không đủ cứu kịch bản xấu (tiền mặt thấp nhất âm 3.088,7 triệu).

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu".

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704 đồng | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,8% | Sheet 4, C7 |
| LTV ÷ CAC | 10,1 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,6 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,3 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,0 tháng | Sheet 4, D12 |
| NPV 24 tháng | 935,5 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | −5.001,5 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 7 | Sheet 5, D47 |

## Slide 3 · Rủi ro

Doanh thu bình quân là biến nhạy nhất. Giảm 20% làm NPV mất 2.900,6 triệu đồng. Khách dùng nhiều đóng góp 64,9% doanh thu. Nếu nhóm này được thay hết bằng khách thường, NPV xuống âm 3.827,4 triệu đồng (sheet 2, B21 và sheet 5, dòng 58, 66, 68).

- **NẾU** doanh thu bình quân dưới 3.713.926 đồng/khách/tháng
- **TRONG** 2 tháng liên tiếp trên ít nhất 12 văn phòng trả phí
- **THÌ** dừng mở rộng và phỏng vấn khách lớn để thiết kế lại hạn mức
- **KHÔNG THÌ** cấm giảm phí vượt dưới giá sàn 2.113 đồng/hoá đơn (sheet 1, B26).

Phụ trách tài chính rà hằng tuần. Mức nguy gồm doanh thu dưới ngưỡng trên, biên gộp dưới 62,3%, CAC trên 11.097.587 đồng, dưới 10,1 khách mới tháng đầu (tức 10 văn phòng trở xuống), chi cố định trên 245.357.465 đồng/tháng hoặc chia đối tác trên 6,45%. Doanh thu giảm hai tuần liền dù còn trên ngưỡng là mức đáng lo (sheet 5, dòng 72–77).
