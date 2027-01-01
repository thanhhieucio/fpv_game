# Sân Tập Bay

Cảm ơn anh em nhóm đã giúp đỡ và cùng góp công xây dựng game này.

**MY TEAMS:** Đá Tảng · Bố Trẻ Con · Quoc Vuong · Vuong Nguyen · Thạch Nguyễn · Bình Minh · Tùng Lâm · Nguyễn Văn Sơn

**Cùng góp công:** Nguyễn Trung Kiên · Trần Xuân Chiến

Cảm ơn cả những anh em đã bay thử và góp ý mà chưa kịp ghi tên ở đây.

---

Game tập bay **FPV** và **cánh bằng** cho anh em Việt Nam, bay ngay trên những địa danh quen thuộc của mình. **Miễn phí hoàn toàn.**

### [Tải game cho Windows (SanTapBay.exe)](https://github.com/thanhhieucio/fpv_game/releases/latest/download/SanTapBay.exe)

### [Tải game cho Linux (SanTapBay-linux-x64.tar.gz)](https://github.com/thanhhieucio/fpv_game/releases/latest/download/SanTapBay-linux-x64.tar.gz)

![Cầu Rồng, Đà Nẵng](anh/da-nang.jpg)

## Vì sao có game này

Game do anh em nhóm **"Ăn nhậu Bay"** cùng nhau làm, với sự hỗ trợ của AI. Bọn tôi bay thì gà nhưng vui, nhậu là chính.

Người mới chơi nên tập SIM trước, việc này rất quan trọng. Rơi trong game thì bấm một phím là bay lại, rơi ngoài đời là mất tiền. Tập SIM còn giúp tay quen với TX trước khi cầm máy bay thật.

Hồi mới tập, tôi thấy các game SIM trước đây khá phức tạp và phiền toái, chưa kịp bay đã nản vì cài đặt. Nên tôi làm một cái đơn giản hết sức: cắm TX, vào game chỉnh các cần cho đúng là bay được.

Theo chúng tôi biết, đây có lẽ là game đầu tiên của Việt Nam giúp cộng đồng tập bay cả FPV lẫn cánh bằng. Nó không phải là tốt nhất, nhưng mỗi lần mở lên, thấy Hồ Gươm, cầu Long Biên hay Mã Pí Lèng, tôi thấy thân thuộc.

![Cầu Long Biên, Hà Nội](anh/long-bien.jpg)

| | |
|---|---|
| ![Cột cờ Lũng Cú, Hà Giang](anh/ha-giang.jpg) | ![Tam Cốc, Ninh Bình](anh/ninh-binh.jpg) |
| Cột cờ Lũng Cú, Hà Giang | Tam Cốc, Ninh Bình |
| ![Ngồi trong buồng lái F-16](anh/buong-lai.jpg) | ![Sân tập lúc trời mưa](anh/troi-mua.jpg) |
| Ngồi trong buồng lái cánh bằng | Ngoài trời mưa thì trong game cũng mưa |

## Bắt đầu bay

1. Tải [SanTapBay.exe](https://github.com/thanhhieucio/fpv_game/releases/latest/download/SanTapBay.exe) rồi bấm đúp. Game mở trong Chrome hoặc Edge, không cần cài gì thêm.
2. Cắm TX vào máy tính bằng cáp USB, chọn chế độ **USB Joystick (HID)** trên TX.
3. Trong game, mở mục **TX**, bấm **Calibrate TX** rồi gạt theo hình, giữ yên là tự sang bước sau. Các cần chạy đúng là bay được.

TX dùng ELRS còn nối được qua WiFi hoặc Bluetooth nếu module phát hỗ trợ. Chưa có TX thì bay thử bằng bàn phím hoặc chuột.

Exe chưa có chữ ký số nên Windows có thể cảnh báo lúc mở lần đầu: bấm **More info**, rồi **Run anyway**. Game chạy trên Windows 10 và 11 64-bit, những lần sau tự cập nhật khi mở.

### Trên Linux

Cần Linux 64-bit (x86_64) và Chrome hoặc Chromium. Tải [SanTapBay-linux-x64.tar.gz](https://github.com/thanhhieucio/fpv_game/releases/latest/download/SanTapBay-linux-x64.tar.gz), mở terminal ở thư mục vừa tải rồi chạy:

```bash
tar xzf SanTapBay-linux-x64.tar.gz
./SanTapBay/san-tap-bay.sh
```

Giữ terminal mở trong lúc chơi, bấm `Ctrl+C` để tắt game. Những lần sau game cũng tự cập nhật khi mở.

Đây là bản Linux đầu tiên, mới chạy thử trên Ubuntu và chưa thử với TX thật. TX cắm USB được đọc qua trình duyệt, chưa đọc thẳng cổng USB như bản Windows. Anh em dùng Linux bay thử rồi góp ý giúp nhé.

## Trong game có gì

**Tập FPV**
- 11 bài từ dễ đến khó: treo tại chỗ, qua cổng, hạ cánh, Acro, lộn vòng, đường đua.
- Các skill cơ bản tôi thấy cần thiết khi đi bay: Matty Flip, Powerloop, Split-S, Trippy Spin, Juicy Flick. Bấm `B` khi bay tự do để xem máy bay mẫu rồi tập theo.
- Chọn drone, chỉnh Rate và PID ngay trong game.

**Tập cánh bằng**
- 13 bài: cất cánh, hạ cánh, trim, thất tốc, gió ngang, tắt máy hạ khẩn cấp, loop và roll.
- 6 bài riêng cho tàu lượn: bắt khí nóng, bay sườn đồi.
- Nhìn từ dưới đất như bay RC ngoài sân, bám đuôi máy bay, hoặc ngồi trong buồng lái.

**Giống ngoài sân bay**
- **Thời tiết thật:** mưa, gió, mây, sương ở mỗi bản đồ theo đúng thời tiết đang có ở nơi đó.
- **Máy bay thật ở gần:** hiện các chuyến bay có thật quanh bản đồ bạn đang bay, kèm khoảng cách và độ cao. Bật trong **Cài đặt > Máy bay thật**.
- **Bài nhường đường:** trực thăng, máy bay nhỏ bay thấp cắt ngang, để quen với việc hạ thấp và tránh ra.

## Rủ nhau bay chung

Anh em tạo **phòng riêng** để bay cùng nhau cho vui, tối đa 8 người một phòng:

1. Mở mục **Bay chung**, chọn **Phòng riêng** rồi tạo phòng ở bản đồ mình thích.
2. Gửi mã phòng cho anh em. Ai có mã là vào được.

Chưa hẹn được ai thì vào phòng công khai của từng bản đồ, gặp ai đang bay thì bay cùng.

## Các bản đồ

Một số bản đồ tôi dựng theo những chỗ mình từng được bay. Anh em vào xem có giống chỗ mình hay bay không nhé.

| Khu vực | Bản đồ |
|---|---|
| Hà Nội | Sân tập (Đồi Bù), Hồ Gươm, Long Biên, Cầu Nhật Tân, Linh Đàm, Chu Văn An, BanDo (biệt thự bỏ hoang) |
| Miền Bắc | Hạ Long, Ninh Bình, Hà Giang, Bãi bay mẫu (cột cờ Lũng Cú và cảnh tập skill) |
| Miền Trung | Huế, Đà Nẵng |
| TP.HCM | Khu dân cư T30, Công viên Lô P2 |

Núi dựng theo số liệu độ cao vệ tinh. Nhà cửa, cây cối và đường sá là mô phỏng, có chỗ tự xếp, nên không khớp từng mét với ngoài thật.

**Muốn có chỗ của bạn trong game?** Gửi cho tôi tên địa điểm hoặc link Google Maps, tôi sẽ thêm vào.

## Góp ý

Có gì chưa ổn, chưa giống, hay muốn thêm gì, anh em cứ [viết góp ý ở đây](https://github.com/thanhhieucio/fpv_game/issues/new). Chúng tôi đọc và sửa dần. Báo lỗi thì ghi giúp: đang bay bản đồ nào, máy bay nào, dùng TX gì.

## Nói rõ

- Game **hoàn toàn miễn phí**, không quảng cáo, không cần tài khoản.
- Đây **chỉ là mô phỏng**. Bay giỏi trong game chưa phải là bay giỏi ngoài đời, nhưng sẽ đỡ rơi hơn nhiều.
- Thời tiết và máy bay thật trong game chỉ để tham khảo, có thể trễ hoặc thiếu. Đừng dựa vào đó để quyết định bay thật.
- Trước khi bay thật, tra vùng cấm và hạn chế bay ở [cambay.mod.gov.vn](https://cambay.mod.gov.vn).

## Nguồn dữ liệu

Thời tiết: [Weather data by RainViewer](https://www.rainviewer.com/), [Open-Meteo](https://open-meteo.com/), [aviationweather.gov](https://aviationweather.gov/). Máy bay thật: [adsb.fi](https://adsb.fi), [adsb.lol](https://www.adsb.lol). Độ cao: Copernicus DEM. Mặt bằng một số bản đồ: © [OpenStreetMap](https://www.openstreetmap.org/copyright). Danh sách đầy đủ: bấm nút **Ghi công** ở cửa sổ khởi động của game, trên Linux là tệp `GHI-CONG.txt`.

Chúc anh em bay vui, ít rơi. Hẹn gặp ngoài sân!
