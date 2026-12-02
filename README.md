# Xưởng Đấu Dây

Bàn thực hành điện ảo chạy trên trình duyệt: đấu dây tủ điện công nghiệp, đi dây điện nhà và chạy thử sơ đồ nguyên lý.

## Tính năng
- **Linh kiện trông như thật**: mọi thiết bị được vẽ lại bằng chất liệu thật – nhựa trắng bóng, nhựa đen, kim loại xước, vành nút mạ crôm, mũ nút và mắt đèn dạng vòm có điểm sáng, cuộn dây đồng, nắp nhựa trong; đầu cực là vít bắt dây mạ niken (đã đấu dây thì là vít đồng); aptomat có ô luồn dây, rãnh chia cực, cửa sổ báo trạng thái đỏ/xanh; contactor có khe tản nhiệt và nhãn AC-3; rơ le nhiệt có núm chỉnh dòng có vạch; động cơ có chụp quạt, nhãn máy; có bóng đổ mềm dưới thiết bị. Mặt thiết bị trên bàn 3D dùng chung hình vẽ này nên cũng thật hơn
- **Giao diện kiểu công nghệ AI**: nền xanh đen với lưới bản vẽ, khung kính mờ, viền sáng xanh – tím; bàn 3D như sàn hologram có viền phát sáng; trang chủ có dây điện chạy xung dưới tiêu đề và khung nhận diện thiết bị trên bàn 3D; thứ gì có điện hoặc đang chạy thì sáng màu hổ phách. Nút ☀ / ☾ trên thanh trên cùng để chuyển giao diện sáng – tối (mặc định tối)
- **Chuỗi bài "Những mạch điện đầu tiên"** (4 bài, mục Bài mẫu): 1 bóng đèn + công tắc → 2 bóng nối tiếp (mỗi bóng chỉ còn ~110 V · 0,14 A, sáng mờ) → 2 bóng song song (đủ 220 V, dòng cộng dồn) → ổ cắm kéo dài 10 A cắm đèn, quạt, ấm siêu tốc, máy sưởi: vượt định mức là nút bảo vệ quá tải của ổ tự nhảy, rút bớt thiết bị rồi nhấn reset
- **Hoạt hình chuyển bài**: bấm ‹ › trên bảng bài học, mạch cũ biến đổi thành mạch mới – thiết bị và dây giống nhau giữ nguyên, thiết bị thừa thu nhỏ biến mất, thiết bị mới bật vào, camera lướt tới khung mới; công tắc đang bật vẫn giữ trạng thái và mạch chạy tiếp (2D và 3D)
- **Hoạt hình đấu dây**: khi mở bài, thiết bị hiện lần lượt rồi từng sợi dây tự mọc ra như cây bút vẽ, đi từ nguồn qua aptomat, công tắc tới tải rồi dây trung tính quay về nguồn; tự nối dây hay thêm thiết bị cũng có hoạt hình
- **Khung bài học không che mô phỏng**: màn hình ngang thì khung là cột bên trái, bàn mô phỏng (2D/3D) tự thu vào phần còn lại bên phải; màn hình dọc/điện thoại thì khung là tấm dưới đáy, bàn ở nửa trên. Kéo mép khung (cạnh phải hoặc cạnh trên) để đổi kích thước, nút ⤢ để phóng to khung – bàn mô phỏng lướt theo cho vừa vùng trống
- **Bảng Mạch điện trực tiếp**: sơ đồ nguyên lý tự vẽ từ chính mạch trên bàn, có dòng điện chạy theo vòng kín; cắm thêm thiết bị thì sơ đồ thêm nhánh, rút ra thì nhánh mất, công tắc mở thì mạch hở; dưới mỗi thiết bị có điện áp, dòng điện, % tải của aptomat; nút bấm nhanh để bật/tắt từng thiết bị ngay trên bảng
- **Bảng Tính toán**: I = P ÷ U, R = U² ÷ P cho từng thiết bị, nối tiếp (R tổng, I chung, U mỗi tải), song song (I tổng = I₁ + I₂ + …), % định mức aptomat/ổ cắm, tổng công suất và tiền điện 1 giờ; chọn điện áp lưới 110/220/230/240 V để tính lại
- **Quá tải có thật**: aptomat, cầu chì, ổ cắm kéo dài có dòng định mức (C10, C16, C20…); dòng vượt định mức thì sau vài giây sẽ nhảy (vượt càng nhiều nhảy càng nhanh); số đo V · A nổi ngay trên thiết bị ở cả bàn 2D và 3D
- **Bàn thực hành 3D** (nút **3D** trên thanh công cụ): thiết bị nổi khối trên bàn với hình vẽ cập nhật theo trạng thái, dây là cáp tròn có bóng đổ, dòng điện chạy thành các hạt sáng theo chiều dòng điện, đèn toả sáng, động cơ và quạt quay, robot gắp thả và trạm băng tải chuyển động, sự cố toé lửa và bốc khói. Kéo để di chuyển, chụm 2 ngón để phóng to, xoay 2 ngón (hoặc nút ⟲ ⟳, phím Q/E) để quay bàn, ▲▼ (R/F) để nghiêng; vẫn nối dây, kéo thiết bị, nhấn nút và đo điện được ngay trong 3D
- **Mô hình 3D thật cho từng linh kiện** (không còn tấm hình dựng đứng): đèn tháp 3 tầng sáng riêng từng màu, van điện từ có nước chảy, xi lanh khí nén + van 5/2 có ty đẩy ra – thu về, công tắc bàn đạp lún khi nhấn, rơ le mức + bồn nước có mực nước và que dò, phao, đồng hồ áp suất, đủ loại cảm biến (tiệm cận, quang gương, thu – phát, sợi quang, màu, laser, siêu âm, màn chắn an toàn có bàn tay chắn tia, cảm biến từ trên thân xi lanh), biến dòng 3 pha có thanh cái xuyên qua lõi, PT100 / can nhiệt, máy phát xả khói khi chạy, máy biến áp dầu có sứ cao – hạ thế và cánh tản nhiệt, chống sét van, quạt hút, máy lạnh, bình nóng lạnh, linh kiện vi điều khiển (LED, transistor TO-92, servo SG90, HC-SR04, PIR, 7805…). Mỗi thiết bị đặt trên đế có cầu đấu, dây ra chân đúng màu (BN/BK/BU, L/N…) và chuyển động theo trạng thái mô phỏng
- **Trung thế 22 kV / 6 kV**: lưới 22 kV, FCO, chống sét van, tủ máy cắt (dao cách ly + VCB + tiếp địa + khóa liên động), máy biến áp 22/0,4 – 22/6,3 – 6/0,4 kV, động cơ 6 kV, ACB tổng hạ thế
- **Bài PLC băng tải + xi lanh đẩy hàng** (trạm 2 băng tải có hoạt hình) và **bảng tag** đặt tên cho địa chỉ PLC
- **PLC online**: khi đang chạy có thể Force ngõ vào/ra/bit nhớ, chuyển RUN/STOP, xem ET/CV của timer – bộ đếm, sửa chương trình online (Download in RUN)
- 3 chế độ: **Đấu dây công nghiệp**, **Điện dân dụng**, **Sơ đồ nguyên lý** (ký hiệu IEC chạy mô phỏng được)
- 175 linh kiện: aptomat, RCBO, cầu chì, contactor, rơ le nhiệt, timer, biến tần, SSR, động cơ 3 pha / 6 đầu / 2 tốc độ / DC, điện trở nhiệt 3 pha, đèn huỳnh quang, công tơ, ampe kế, vôn kế, biến dòng 3 pha, đồng hồ đa năng…
- Đủ loại cảm biến: tiệm cận cảm ứng / điện dung, quang khuếch tán / gương / thu-phát, sợi quang, màu, laser, siêu âm, cảm biến từ xi lanh, màn chắn an toàn, PT100, can nhiệt K, cảm biến 4–20 mA, báo khói, gas, mưa, rung, dòng chảy, từ cửa…
- **PLC nhiều model**: Siemens S7-1200 (SCL), S7-200 SMART (STL), Mitsubishi FX3U (IL), Delta DVP (IL), Omron CP1E (Mnemonic), LS XBC (IL) và PLC chuẩn IEC (ST / biểu thức) – đúng địa chỉ và chân đấu từng hãng, đổi model tự chuyển chương trình, sơ đồ thang chạy trực tiếp
- **Trình soạn LAD chạm-để-vẽ**: không cần gõ lệnh – chạm để thêm tiếp điểm thường mở/thường đóng, nhánh song song, so sánh analog, cuộn dây, SET/RESET, TON/TOF, CTU; chọn địa chỉ từ danh sách. Sơ đồ vẽ đúng ký hiệu từng hãng (khối TON của TIA Portal, `( T0 K50 )` của GX Works, khối TIM của CX-Programmer, `[TMR]` của Delta, `[TON]` của XG5000, T37 của S7-200 SMART) và tự sinh mã lệnh tương đương (SCL / STL / IL / Mnemonic)
- Bộ điều khiển nhiệt độ, lò sấy mô phỏng nhiệt độ tăng giảm theo điện trở
- Mô phỏng thật: contactor hút, tự giữ, khóa chéo, sao – tam giác, đảo chiều, timer, mất pha, ngắn mạch, cấp sai điện áp
- Hiệu ứng sự cố tại đúng vị trí: nổ khi chập, cháy thiết bị, khói và cảnh báo khi mất pha
- **Đi dây gọn**: dây đi vuông góc, bo góc, tự tránh thân thiết bị và tách làn để không đè lên nhau; chạm một dây hoặc thiết bị thì các dây liên quan nổi lên, dây khác mờ đi; có thể bật đánh số dây theo điểm điện (như số đầu cos) hoặc chuyển về kiểu dây cong
- **Vi điều khiển, vi xử lý**: bàn làm việc mới với 5 bo Arduino Uno, ESP32, 8051 (AT89S52), PIC16F877A, STM32 Blue Pill; viết chương trình C ngay trong app (Arduino, Keil C51, CCS C / XC8, STM32 HAL) và chạy mô phỏng có Serial Monitor; hơn 20 linh kiện: điện trở, LED, LED RGB, nút nhấn, biến trở, transistor, còi, rơ le 5V, servo SG90, LED 7 đoạn, LCD 16x2 I2C, động cơ DC + L298N, HC-SR04, DHT11, quang trở, hồng ngoại, PIR, LM35, nguồn 5V/9V/12V, 7805; 13 bài mẫu
- **Robot gắp thả khí nén điều khiển bằng PLC**: mô hình robot 2 trục có 3 van 5/2, cảm biến vị trí a0 a1 b0 b1 và cảm biến phôi; bài mẫu PLC S7-1200 chạy tuần tự 8 bước bằng LAD, có Start/Stop và dừng khẩn cắt nguồn van
- **Màu dây tự động theo tiêu chuẩn**: chọn IEC 60445 + IEC 60204-1, kiểu dễ học, kiểu cũ ở Việt Nam, Mỹ NEC/NFPA 79 hoặc Trung Quốc GB; app tự nhận ra dây pha, trung tính, tiếp địa, điều khiển AC, +24 V, 0 V, tín hiệu, analog để tô màu, có nút tô lại toàn bộ dây
- **Biến tần cài thông số như máy thật**: chọn hãng (Mitsubishi FR-D700, Siemens V20, Delta VFD-M, LS iG5A, Yaskawa V1000 hoặc chuẩn chung), bàn phím mô phỏng và bảng thông số theo mã của từng hãng; mô phỏng tăng/giảm tốc, đảo chiều, biến trở 0–10 V, 3 cấp tốc độ, relay lỗi và các lỗi quá dòng, quá áp, quá tải
- **Cẩm nang biến tần**: nguyên lý, chọn biến tần, đấu dây động lực và điều khiển, thứ tự cài thông số, cách cài trên bàn phím từng hãng, 5 bài thực hành, bảng lỗi, an toàn và câu hỏi tự kiểm tra
- **Cẩm nang PLC cho người mới**: PLC là gì, chu kỳ quét, đấu dây ngõ vào PNP/NPN và ngõ ra Relay/Transistor, bảng địa chỉ và phần mềm từng hãng, 12 bài sơ đồ thang (tiếp điểm, tự giữ, nút Stop thường đóng, SET/RESET, khóa chéo, TON, TOF, bộ đếm, xung nhấp nháy, sao – tam giác, analog 4–20 mA) có bàn thực hành đấu sẵn, bảng lỗi thường gặp, an toàn và câu hỏi tự kiểm tra
- Hơn 40 bài mẫu có hướng dẫn từng bước (có PLC, lò sấy, bơm theo mức 4–20 mA), chuyển bài trong cùng nhóm bằng ‹ ›
- Màu dây theo IEC 60445 / IEC 60204-1, có màu tùy chỉnh
- Đồng hồ đo điện áp và thông mạch
- Cẩm nang linh kiện, bảng ký hiệu điện
- Tự lưu dự án trong trình duyệt, xuất/nhập mã dự án

## Chạy
Chỉ cần mở `index.html` bằng trình duyệt (Chrome, Safari, Edge). Không cần cài đặt, không cần máy chủ.

## Cài lên điện thoại
Bật GitHub Pages cho repo này, mở đường link trên Safari (iPhone) → nút Chia sẻ → **Thêm vào MH chính**. Trên Android dùng Chrome → **Cài đặt ứng dụng**.

> Công cụ học tập mô phỏng. Khi thi công thật luôn cắt điện, đo kiểm và tuân thủ quy chuẩn an toàn điện.
