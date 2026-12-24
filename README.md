<div align="center">

# ESP32 ST7789 WiFi Web Dashboard

**Bảng điều khiển hiển thị mini qua WiFi sử dụng ESP32 (38 chân) và màn hình LCD TFT IPS 1.54 inch ST7789 (240×240)**

![Hardware](https://img.shields.io/badge/Hardware-ESP32%2038--Pin-00979D?style=flat-square&logo=espressif&logoColor=white)
![Display](https://img.shields.io/badge/Display-ST7789%20240x240%20IPS-blue?style=flat-square)
![Interface](https://img.shields.io/badge/Interface-SPI%20%7C%20Web%20Server-success?style=flat-square)
![Framework](https://img.shields.io/badge/Framework-Arduino%20IDE-00878F?style=flat-square&logo=arduino&logoColor=white)

<br>

<!-- ==================== CHÈN ẢNH BÌA / DEMO TỔNG THỂ ==================== -->
<img src="images/banner-demo.jpg" width="600" alt="Ảnh tổng thể dự án ESP32 ST7789">
<br>
<sub><i>Hình 1: Toàn cảnh mạch ESP32 ST7789 WiFi Web Dashboard khi hoạt động (thay bằng ảnh của bạn)</i></sub>

</div>

---

## Mục lục
1. [Giới thiệu tổng quan](#1-giới-thiệu-tổng-quan)
2. [Tính năng chính](#2-tính-năng-chính)
3. [Linh kiện phần cứng](#3-linh-kiện-phần-cứng)
4. [Lý thuyết mạch và nguyên lý hoạt động](#4-lý-thuyết-mạch-và-nguyên-lý-hoạt-động)
5. [Sơ đồ đấu nối dây](#5-sơ-đồ-đấu-nối-dây)
6. [Cấu trúc thư mục](#6-cấu-trúc-thư-mục)
7. [Hướng dẫn cài đặt và nạp code](#7-hướng-dẫn-cài-đặt-và-nạp-code)
8. [Kết quả thực tế](#8-kết-quả-thực-tế)
9. [Xử lý sự cố thường gặp](#9-xử-lý-sự-cố-thường-gặp)
10. [Hướng phát triển tiếp theo](#10-hướng-phát-triển-tiếp-theo)

---

## 1. Giới thiệu tổng quan

Dự án xây dựng một màn hình hiển thị thông tin nhỏ gọn trên bàn làm việc dựa trên **ESP32 (bản 38 chân)** kết hợp với module **LCD TFT IPS 1.54 inch ST7789**, được lắp ráp và hàn cố định trên **mạch lỗ PCB (perfboard)**. ESP32 đóng vai trò đồng thời là vi điều khiển đồ họa qua chuẩn **SPI** và là một **HTTP Web Server** nội bộ, cho phép điện thoại hoặc máy tính cùng mạng WiFi điều khiển chế độ hiển thị, gửi nội dung chữ và điều chỉnh độ sáng màn hình trực tiếp trên trình duyệt.

---

## 2. Tính năng chính

| Chế độ / Chức năng | Mô tả hoạt động |
| :--- | :--- |
| **Đồng hồ số NTP** | Tự động đồng bộ ngày giờ thực tế qua máy chủ `pool.ntp.org` theo múi giờ Việt Nam (UTC+7). |
| **Thông báo tùy chỉnh** | Nhập nội dung từ giao diện web trên điện thoại/PC để đẩy trực tiếp lên màn hình TFT. |
| **Trạng thái hệ thống** | Theo dõi địa chỉ IP, cường độ tín hiệu WiFi (RSSI), dung lượng RAM (Heap) trống và Uptime. |
| **Điều chỉnh độ sáng** | Kéo thanh trượt trên web để thay đổi độ rộng xung **PWM** xuất ra chân `BL` của màn hình. |

---

## 3. Linh kiện phần cứng

| STT | Linh kiện / Vật tư | Thông số kỹ thuật / Vai trò | Số lượng |
| :---: | :--- | :--- | :---: |
| 1 | Board **ESP32 DevKit (38 chân)** | WiFi 2.4 GHz, Bluetooth, logic 3.3V, hỗ trợ VSPI phần cứng | 1 |
| 2 | Module **LCD TFT IPS 1.54" ST7789** | 240 × 240 pixel, màu RGB565 (16-bit), giao tiếp SPI 8 chân (`GND`, `VCC`, `SCL`, `SDA`, `RST`, `DC`, `CS`, `BL`) | 1 |
| 3 | **Mạch lỗ PCB (Perfboard / phíp đồng đục lỗ)** | Tấm mạch đục lỗ khoảng cách chân `2.54 mm` để lắp và hàn cố định linh kiện | 1 tấm |
| 4 | **Dây câu mạch** (dây đồng đơn / dây bẹ) | Đi dây mặt sau mạch lỗ cho 8 đường nguồn và tín hiệu SPI | 8 đoạn |
| 5 | **Vật tư hàn** (thiếc hàn, nhựa thông, mỏ hàn) | Hàn cố định các chân linh kiện và đường nối trên mạch lỗ | 1 bộ |
| 6 | **Thanh rào cái (Female Header)** *(khuyến nghị)* | Hàn lên mạch lỗ để cắm/tháo ESP32 và màn hình dễ dàng khi cần sửa chữa hoặc nạp lại | 1 bộ |
| 7 | **Cáp USB** | Cấp nguồn 5V và nạp firmware cho ESP32 | 1 sợi |

### Hình ảnh linh kiện

<!-- ==================== KHU VỰC CHÈN ẢNH LINH KIỆN ==================== -->
<table align="center">
  <tr>
    <td align="center" width="33%">
      <img src="https://github.com/user-attachments/assets/64532f39-65d2-48f3-935b-5e3ef35e1906" width="240" alt="Board ESP32 38 chân">
      <br>
      <sub><b>ESP32 DevKit (38 chân)</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="https://github.com/user-attachments/assets/425ad307-fa3c-4c37-b6f1-b068c7578642" width="240" alt="Màn hình LCD ST7789 1.54 inch">
      <br>
      <sub><b>LCD TFT IPS 1.54" ST7789</b></sub>
    </td>
    <td align="center" width="33%">
      <![Uploading image.png…]()
]()
">
      ![Uploading image.png…]()

      <br>
      <sub><b>Mạch lỗ PCB &amp; Vật tư hàn</b></sub>
    </td>
  </tr>
</table>

---
![Uploading image.png…]()


## 4. Lý thuyết mạch và nguyên lý hoạt động

### 4.1. Sơ đồ khối hệ thống

```text
+-------------------+       WiFi (HTTP)       +----------------------+
| Điện thoại / PC   | <---------------------> |   ESP32 (38 chân)    |
| (Trình duyệt Web) |                         | Web Server + NTP     |
+-------------------+                         +----------+-----------+
                                                         |
                         SPI (SCL, SDA, CS) + DC, RST    |    PWM (BL)
                         +-------------------------------+------+
                         v                                      v
              +--------------------+                  +-------------------+
              | IC Driver ST7789   |                  | Mạch đèn nền LED  |
              | (Bộ nhớ GRAM nội)  |                  |   (Backlight)     |
              +---------+----------+                  +-------------------+
                        | Quét hàng / cột
                        v
              +--------------------+
              | Tấm nền TFT IPS    |
              |   240 × 240 RGB    |
              +--------------------+
```

### 4.2. Giao tiếp SPI 1 chiều và cơ chế chân `DC`
* Module sử dụng giao tiếp **SPI 1 chiều (Write-only)**: chỉ có `SDA (MOSI)` để nhận dữ liệu và `SCL (SCK)` để nhận xung nhịp từ ESP32; không có đường `MISO` đọc ngược dữ liệu.
* Chân **`CS` (Chip Select)** kích hoạt ở mức thấp (`LOW`) để chọn thiết bị trên bus SPI (thường chạy ổn định ở chế độ **SPI Mode 0** với các module tách sẵn chân `CS`).
* Do chuẩn SPI gốc không phân biệt giữa mã lệnh và dữ liệu màu, mạch sử dụng thêm chân **`DC` (Data/Command)**:

| Trạng thái `DC` | Chế độ | Ví dụ hoạt động |
| :---: | :--- | :--- |
| **`LOW` (0)** | Gửi **lệnh (Command)** | `0x2A` (đặt vùng cột), `0x2B` (đặt vùng hàng), `0x2C` (bắt đầu ghi bộ nhớ GRAM) |
| **`HIGH` (1)** | Gửi **dữ liệu (Data)** | Truyền liên tiếp các byte mã màu pixel vào vùng đã chọn |

### 4.3. Chuẩn màu RGB565 và tính toán băng thông khung hình
Màn hình sử dụng không gian màu **RGB565 (16-bit/pixel)** — mỗi điểm ảnh chiếm đúng **2 byte**:
* **Đỏ (R):** 5 bit (32 mức)
* **Xanh lá (G):** 6 bit (64 mức — mắt người nhạy hơn với màu xanh lá)
* **Xanh dương (B):** 5 bit (32 mức)

Với độ phân giải `240 × 240` pixel:
* Tổng số điểm ảnh: `240 × 240 = 57.600 pixel`
* Dung lượng dữ liệu 1 khung hình toàn màn hình: `57.600 × 2 = 115.200 byte` (`112,5 KB`)
* Tổng số bit truyền qua đường `SDA`: `115.200 × 8 = 921.600 bit`
* Khi cấu hình xung nhịp `SCL` ở mức **40 MHz** (`40.000.000 bit/s`), thời gian truyền lý thuyết cho 1 khung hình toàn màn hình vào khoảng `~23 ms` (tối đa khoảng 43 FPS trên lý thuyết; thực tế thường thấp hơn do độ trễ xử lý CPU và lệnh SPI).

### 4.4. Tấm nền TFT IPS, bộ nhớ GRAM và đèn nền PWM
* **IC Driver ST7789:** Tích hợp sẵn **GRAM (Graphic RAM)** lưu trạng thái màu của toàn bộ điểm ảnh. ESP32 chỉ cần ghi dữ liệu khi nội dung thay đổi; ST7789 tự quét hàng/cột liên tục để giữ hình ảnh ổn định.
* **Tấm nền TFT IPS:** Mỗi pixel được điều khiển bởi một transistor màng mỏng (TFT). Cấu trúc **IPS** sắp xếp tinh thể lỏng song song với mặt kính nên giữ được góc nhìn rộng và hạn chế biến màu khi nhìn nghiêng.
* **Chân `BL` (Backlight):** Tấm nền LCD không tự phát sáng mà cần hệ thống LED trắng phía sau. Chân `BL` thường điều khiển đèn nền qua transistor/mạch hạn dòng trên module; cấp xung **PWM** từ `GPIO 21` (giá trị `0–255`) giúp điều chỉnh độ sáng mượt mà thay vì hút dòng lớn trực tiếp từ vi điều khiển.

### 4.5. Lưu ý điện áp và mức logic
* Cả ESP32 và IC ST7789 đều làm việc ở mức logic **3.3V** nên nối trực tiếp được các chân tín hiệu.
* Đa số module ST7789 1.54 inch phổ thông không tích hợp IC ổn áp 5V → 3.3V hoặc mạch chuyển mức logic, do đó cần cấp đúng **3.3V** vào chân `VCC` (tránh cấp nhầm 5V gây hỏng IC).

---

## 5. Sơ đồ đấu nối dây

Sử dụng bus **VSPI phần cứng mặc định** trên board ESP32 38 chân để đạt tốc độ xung nhịp cao:

| Chân ST7789 | Chân ESP32 (38 chân) | Chức năng trên mạch | Ghi chú |
| :---: | :---: | :--- | :--- |
| **GND** | **GND** | Mass chung (0V) | Bắt buộc nối chung với ESP32 |
| **VCC** | **3V3** | Nguồn cấp 3.3V | Không cấp 5V |
| **SCL** | **GPIO 18** | `VSPI_CLK` (Xung nhịp SPI) | Cố định theo VSPI |
| **SDA** | **GPIO 23** | `VSPI_MOSI` (Dữ liệu ra) | Cố định theo VSPI |
| **RST** | **GPIO 4** | Reset cứng màn hình | Có thể đổi sang GPIO khác |
| **DC** | **GPIO 2** | Data / Command | Strapping pin — xem mục 9 nếu lỗi nạp |
| **CS** | **GPIO 15** | `VSPI_CS0` (Chọn chip) | Có thể đổi sang GPIO 5 |
| **BL** | **GPIO 21** | Điều khiển đèn nền (PWM) | Hoặc nối thẳng `3V3` nếu muốn sáng tối đa |

> **Lưu ý trước khi cấp nguồn:** Sau khi hàn xong trên mạch lỗ PCB, nên dùng đồng hồ vạn năng đo thông mạch để đảm bảo **`3V3` không bị chập với `GND`** và 8 đường nối đều ăn thiếc chắc chắn.

### Hình ảnh đấu nối thực tế

<!-- ==================== CHÈN ẢNH MẠCH ĐÃ HÀN ==================== -->
<div align="center">
  <img src="images/mach-dau-noi-thuc-te.jpg" width="520" alt="Mạch ESP32 hàn với màn hình ST7789 trên mạch lỗ PCB">
  <br>
  <sub><i>Hình 2: Mạch thực tế sau khi hàn 8 đường nối giữa ESP32 (38 chân) và LCD ST7789 trên phíp đồng đục lỗ</i></sub>
</div>

---

## 6. Cấu trúc thư mục

```text
ESP32-ST7789-WiFi-Dashboard/
├── src/
│   └── main.ino                  # Mã nguồn chính (Web Server + NTP + ST7789)
├── images/
│   ├── banner-demo.jpg           # Ảnh bìa tổng thể
│   ├── lk-phu-kien.jpg           # Ảnh mạch lỗ PCB / dây câu / vật tư hàn
│   ├── mach-dau-noi-thuc-te.jpg  # Ảnh mạch thực tế sau khi hàn
│   ├── kq-dong-ho.jpg            # Ảnh kết quả chế độ Đồng hồ NTP
│   ├── kq-thong-bao.jpg          # Ảnh kết quả chế độ gửi chữ tùy chỉnh
│   ├── kq-he-thong.jpg           # Ảnh kết quả chế độ System Status
│   └── kq-web-ui.jpg             # Ảnh giao diện Web điều khiển trên điện thoại/PC
└── README.md                     # Tài liệu dự án
```

---

## 7. Hướng dẫn cài đặt và nạp code

### Bước 1: Cài đặt thư viện (Arduino IDE)
Vào **Sketch → Include Library → Manage Libraries...** và cài đặt:
* **Adafruit GFX Library** (của Adafruit)
* **Adafruit ST7735 and ST7789 Library** (của Adafruit)

### Bước 2: Cấu hình WiFi trong mã nguồn
Mở file `src/main.ino` và điền thông tin mạng WiFi (2.4 GHz) của bạn:

```cpp
const char* ssid     = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";
```

> **Lưu ý bảo mật:** Khi đẩy mã nguồn lên GitHub công khai, hãy thay lại mật khẩu bằng chuỗi mẫu `"YOUR_WIFI_PASSWORD"` để tránh lộ thông tin mạng cá nhân.

### Bước 3: Nạp chương trình và truy cập Web Server
1. Chọn board **ESP32 Dev Module** và đúng cổng **COM** của board.
2. Nhấn **Upload** để nạp chương trình.
3. Mở **Serial Monitor** ở tốc độ `115200 baud` để lấy địa chỉ IP nội bộ (ví dụ: `http://192.168.1.xxx`).
4. Mở địa chỉ IP đó bằng trình duyệt trên điện thoại hoặc máy tính đang dùng chung mạng WiFi.

---

## 8. Kết quả thực tế

<!-- ==================== KHU VỰC CHÈN ẢNH KẾT QUẢ (2 × 2) ==================== -->
<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="images/kq-dong-ho.jpg" width="320" alt="Kết quả chế độ Đồng hồ NTP">
      <br>
      <sub><b>1. Chế độ Đồng hồ số (NTP)</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="images/kq-thong-bao.jpg" width="320" alt="Kết quả hiển thị chữ từ Web">
      <br>
      <sub><b>2. Hiển thị thông báo tùy chỉnh từ Web</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="images/kq-he-thong.jpg" width="320" alt="Kết quả chế độ System Status">
      <br>
      <sub><b>3. Thông tin hệ thống (IP, RSSI, RAM, Uptime)</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="images/kq-web-ui.jpg" width="320" alt="Giao diện Web trên điện thoại hoặc máy tính">
      <br>
      <sub><b>4. Giao diện Web điều khiển trên điện thoại / PC</b></sub>
    </td>
  </tr>
</table>

---

## 9. Xử lý sự cố thường gặp

| Hiện tượng | Nguyên nhân khả năng cao | Cách khắc phục |
| :--- | :--- | :--- |
| Màn hình chỉ sáng nền trắng/xám | Mối hàn lạnh, hở mạch chân `RST`/`CS`, hàn nhầm `SCL` ↔ `SDA`, hoặc sai chân khai báo trong code | Dùng đồng hồ vạn năng đo thông mạch từng đường `GPIO 18` (`SCL`), `GPIO 23` (`SDA`), `GPIO 4` (`RST`), `GPIO 15` (`CS`) và hàn lại các mối mờ, nứt hoặc thiếu thiếc |
| Mạch không lên nguồn, IC nóng bất thường hoặc ESP32 tự reset | Cầu thiếc dính chập giữa các pad kề nhau trên mạch lỗ (đặc biệt giữa `3V3` ↔ `GND` hoặc các chân tín hiệu liền kề) | Ngắt cáp USB ngay, soi kỹ mặt hàn dưới ánh sáng và đo thông mạch `3V3` – `GND`; gỡ phần thiếc thừa bằng mỏ hàn hoặc dây hút thiếc |
| Màn hình chập chờn / reset khi WiFi phát xung | Mối hàn chân `3V3`/`GND` tiếp xúc kém hoặc dây nguồn quá mảnh gây sụt áp cục bộ | Hàn bồi lại mối `3V3`, `GND` bằng dây chắc hơn; có thể hàn thêm tụ lọc khoảng `100 µF` giữa `3V3` và `GND` gần chân nguồn màn hình |
| Màu bị đảo ngược (đen thành trắng) | Một số lô tấm nền IPS đảo pha màu mặc định | Thêm `tft.invertDisplay(true);` (hoặc `false`) trong hàm `setup()` |
| Không nạp được code xuống ESP32 | `GPIO 2` là chân strapping bị ảnh hưởng khi boot/flash qua đường nối màn hình | Nếu có hàn thanh rào cái, rút tạm màn hình khi nạp; nếu hàn cố định, chuyển dây và khai báo `TFT_DC` sang chân trống như `GPIO 16` hoặc `GPIO 17` |
| Báo `Loi lay gio NTP` | WiFi không có internet hoặc tường lửa chặn cổng NTP | Kiểm tra mạng WiFi (2.4 GHz) hoặc thử dùng hotspot từ điện thoại |

---

## 10. Hướng phát triển tiếp theo

- [ ] Tích hợp hệ thống tệp **LittleFS** để tải lên và lưu ảnh động **GIF (240×240)** trực tiếp từ giao diện Web.
- [ ] Gọi API thời tiết theo thời gian thực để hiển thị nhiệt độ, độ ẩm và biểu tượng thời tiết.
- [ ] Bổ sung **mDNS** để truy cập bằng tên miền nội bộ (ví dụ: `http://esp32-display.local`) thay vì nhớ địa chỉ IP.
- [ ] Tối ưu tốc độ khung hình bằng thư viện `TFT_eSPI` và DMA.

---

<div align="center">
  <sub>Thực hiện bởi <b>Nguyễn Huỳnh Khang</b> (<a href="https://github.com/Khangniny">@Khangniny</a>)</sub>
</div>
