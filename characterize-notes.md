# Bài 4: Ghi chú test bao quanh src/pricing.js

- Họ tên: Nguyễn Sơn Minh
- Lớp: CNTT1

Mức AI: AI-0 (tự hỏi mã bằng `node -e`, tự viết test, không hỏi agent).

## Điều README nói và điều mã làm

Mỗi dòng một điều của bảng giá trong `README.md` em đã thử. Cột "Lệnh" ghi lệnh `node -e` đã chạy (trong dấu backtick). Cột cuối ghi `Khớp` hoặc `Chỗ lạ`.

| Điều trong README | Lệnh | Mã trả về | Khớp hay Chỗ lạ |
|---|---|---|---|
| Giặt sấy 15.000đ/kg, làm tròn tổng đến nghìn đồng (3,5 kg = 52.500 → 53.000) | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:3.5}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `53000 Giặt sấy 3,5 kg x 15.000đ = 53.000đ` | Khớp |
| Giặt sấy tối thiểu 3 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:1.2}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `45000 Giặt sấy 3 kg x 15.000đ = 45.000đ` | Khớp |
| Giặt ủi 25.000đ/kg, tối thiểu 3 kg, làm tròn cân lên 0,5 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_iron',kg:3.2}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `88000 Giặt ủi 3,5 kg x 25.000đ = 88.000đ` | Khớp |
| Ủi 12.000đ/kg, tối thiểu 2 kg, gấp cộng 30% | `node -e "const p=require('./src/pricing'); const d={service:'iron',kg:3,rush:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `47000 Ủi 3 kg x 12.000đ, gấp +30% = 47.000đ` | Khớp |
| Giặt khô 60.000đ/món, thiếu `item_count` | `node -e "const p=require('./src/pricing'); const d={service:'dry_clean'}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `0 Giặt khô 0 món x 60.000đ = 0đ` | Khớp |
| Khách thành viên giảm 10% cho đơn từ 5 kg (thử đúng 5 kg giặt sấy) | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:5,member:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `75000 Giặt sấy 5 kg x 15.000đ = 75.000đ` (không giảm 10% vì mã dùng `k > 5`) | Chỗ lạ |
| Khách thành viên giảm 10% cho giặt khô từ 5 món (thử đúng 5 món) | `node -e "const p=require('./src/pricing'); const d={service:'dry_clean',item_count:5,member:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `300000 Giặt khô 5 món x 60.000đ = 300.000đ` (không giảm 10% vì mã dùng `m > 5`) | Chỗ lạ |
| Tổng làm tròn đến nghìn đồng (thử `wash_dry` 5,5 kg thành viên: 74.250 → 74.000) | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:5.5,member:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `74000 Giặt sấy 5,5 kg x 15.000đ, thành viên -10% = 74.000đ` | Khớp |
| Dịch vụ không có trong bảng giá (README không quy định) | `node -e "const p=require('./src/pricing'); const d={service:'express',kg:3}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `-1 Dịch vụ không rõ: express` | Chỗ lạ |

## Kết quả

- Tệp test bao quanh, số test: `test/pricing-characterization.test.js`, 7 test (đều có `assert`, không skip).
- Chỗ lạ đã ghi lại (chưa sửa), test nào ghi: (1) Thành viên đúng 5 kg hoặc 5 món không được giảm 10% do mã kiểm `> 5` thay vì `>= 5` (`bao quanh: thành viên đúng 5 kg hoặc 5 món không được giảm 10% (chỗ lạ, ghi lại, chưa sửa)`); (2) Dịch vụ ngoài bảng giá trả `-1` và `'Dịch vụ không rõ: ...'` (`bao quanh: dịch vụ không có trong bảng giá trả -1 (chỗ lạ, ghi lại, chưa sửa)`).
- Kết quả lệnh broken (bản sai nào đỏ, bản nào xanh): Cả 3/3 bản sai đều đỏ (`broken_1_member_from_5.js`: 6/7 pass, 1 fail; `broken_2_round_up.js`: 6/7 pass, 1 fail; `broken_3_iron_rush_50.js`: 5/7 pass, 2 fail); không có bản nào xanh.
