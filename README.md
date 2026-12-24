# ESP32-ST7789-WiFi-Dashboard
ESP32 38-pin WiFi Web Dashboard &amp; Clock using ST7789 1.54" 240x240 IPS TFT display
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

Dự án xây dựng một màn hình hiển thị thông tin nhỏ gọn trên bàn làm việc dựa trên **ESP32 (bản 38 chân)** kết hợp với module **LCD TFT IPS 1.54 inch ST7789**. ESP32 đóng vai trò đồng thời là vi điều khiển đồ họa qua chuẩn **SPI** và là một **HTTP Web Server** nội bộ, cho phép điện thoại hoặc máy tính cùng mạng WiFi điều khiển chế độ hiển thị, gửi nội dung chữ và điều chỉnh độ sáng màn hình trực tiếp trên trình duyệt.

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

| STT | Linh kiện | Thông số kỹ thuật chính | Số lượng |
| :---: | :--- | :--- | :---: |
| 1 | Board **ESP32 DevKit (38 chân)**<img width="452" height="250" alt="image" src="https://github.com/user-attachments/assets/4153a028-fd38-492d-893b-0dc89847c430" />
 | WiFi 2.4 GHz, Bluetooth, logic 3.3V, hỗ trợ VSPI phần cứng | 1 |
| 2 | Module **LCD TFT IPS 1.54" ST7789** | 240 × 240 pixel, màu RGB565 (16-bit), giao tiếp SPI 8 chân (`GND`, `VCC`, `SCL`, `SDA`, `RST`, `DC`, `CS`, `BL`) | 1 |
| 3 | Dây cắm test (Jumper wires) | Dây cái – cái hoặc đực – cái (nếu dùng breadboard) | 8 sợi |
| 4 | Breadboard + cáp USB | Cấp nguồn 5V và nạp firmware cho ESP32 | 1 bộ |

### Hình ảnh linh kiện

<!-- ==================== KHU VỰC CHÈN ẢNH LINH KIỆN ==================== -->
<table align="center">
  <tr>
    <td align="center" width="33%">
      <img src="images/lk-esp32-38pin.jpg" width="220" alt="Board ESP32 38 chân">
      <br>
      <sub><b>ESP32 DevKit (38 chân)</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="images/lk-st7789.jpg" width="220" alt="Màn hình LCD ST7789 1.54 inch">
      <br>
      <sub><b>LCD TFT IPS 1.54" ST7789</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="images/lk-phu-kien.jpg" width="220" alt="Dây cắm và breadboard">
      <br>
      <sub><b>Dây nối & Breadboard</b></sub>
    </td>
  </tr>
</table>

---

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
              | IC Driver ST7789   |                  | Mạch
