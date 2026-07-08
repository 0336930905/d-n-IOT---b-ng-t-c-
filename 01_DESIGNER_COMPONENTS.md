# 📋 DESIGNER COMPONENTS: Danh sách Components cần dùng

**Tất cả components bạn cần để xây dựng Speed Monitor App**

---

## 📱 Screen 1: Main (Màn hình chính)

### Layout & Container

| # | Component | Tên | Mục đích | Số lượng |
|---|-----------|-----|---------|----------|
| 1 | **VerticalArrangement** | Arr_Header | Chứa tiêu đề | 1 |
| 2 | **VerticalArrangement** | Arr_Status | Chứa trạng thái kết nối | 1 |
| 3 | **VerticalArrangement** | Arr_Speed | Chứa hiển thị tốc độ | 1 |
| 4 | **VerticalArrangement** | Arr_Data | Chứa dữ liệu chi tiết | 1 |
| 5 | **VerticalArrangement** | Arr_Buttons | Chứa nút điều khiển | 1 |
| 6 | **HorizontalArrangement** | Arr_ButtonRow1 | Dòng 1 nút (START/PAUSE) | 1 |
| 7 | **HorizontalArrangement** | Arr_ButtonRow2 | Dòng 2 nút (STOP/RESET) | 1 |
| 8 | **HorizontalArrangement** | Arr_Nav | Navigation bar | 1 |

### Display Components

| # | Component | Tên | Text | FontSize | Màu |
|---|-----------|-----|------|----------|-----|
| 9 | **Label** | Lbl_Title | 🚗 SPEED MONITOR | 24 | #ffffff |
| 10 | **Label** | Lbl_Connection | 🔴 Offline | 16 | #e74c3c |
| 11 | **Label** | Lbl_DeviceName | Device: None | 12 | #95a5a6 |
| 12 | **Label** | Lbl_CurrentSpeed | 0 km/h | 72 | #00d084 |
| 13 | **ProgressBar** | Prog_SpeedBar | - | - | #00d084 |
| 14 | **Label** | Lbl_MaxLabel | Max: 100 km/h | 14 | #95a5a6 |
| 15 | **Label** | Lbl_Current | Current Speed: 0 km/h | 14 | #ffffff |
| 16 | **Label** | Lbl_Average | Average Speed: 0 km/h | 14 | #ffffff |
| 17 | **Label** | Lbl_Max | Max Speed: 0 km/h | 14 | #ffffff |
| 18 | **Label** | Lbl_Min | Min Speed: 0 km/h | 14 | #ffffff |
| 19 | **Label** | Lbl_Duration | Duration: 00:00:00 | 14 | #ffffff |
| 20 | **Label** | Lbl_Distance | Distance: 0 km | 14 | #ffffff |

### Control Components

| # | Component | Tên | Text | BackgroundColor | TextColor |
|---|-----------|-----|------|-----------------|----------|
| 21 | **Button** | Btn_Start | ▶ START | #00d084 | #ffffff |
| 22 | **Button** | Btn_Pause | ⏸ PAUSE | #ffa500 | #ffffff |
| 23 | **Button** | Btn_Stop | ⏹ STOP | #e74c3c | #ffffff |
| 24 | **Button** | Btn_Reset | 🔄 RESET | #95a5a6 | #000000 |
| 25 | **Button** | Btn_Settings | ⚙️ SETTINGS | #0f3460 | #ffffff |
| 26 | **Button** | Btn_History | 📊 HISTORY | #0f3460 | #ffffff |

### Sensor & System

| # | Component | Tên | Mục đích |
|---|-----------|-----|---------|----------|
| 27 | **Clock** | Clock1 | Timer & thời gian |
| 28 | **Notifier** | Notifier1 | Cảnh báo & notification |
| 29 | **ListPicker** | ListPicker_Device | Chọn thiết bị Bluetooth |

---

## ⚙️ Screen 2: Settings (Cấu hình)

### Layout

| # | Component | Tên | Mục đích |
|---|-----------|-----|----------|
| 1 | **VerticalArrangement** | Arr_Main | Container chính |

### Display & Input

| # | Component | Tên | Mục đích |
|---|-----------|-----|----------|
| 2 | **Label** | Lbl_Title | Tiêu đề "⚙️ SETTINGS" |
| 3 | **Label** | Lbl_Device | "📡 Bluetooth Device:" |
| 4 | **ListPicker** | ListPicker_Devices | Chọn thiết bị |
| 5 | **Label** | Lbl_Status | Hiển thị trạng thái kết nối |
| 6 | **Label** | Lbl_MaxSpeed | "Max Speed (km/h):" |
| 7 | **TextBox** | TxtBox_MaxSpeed | Nhập tốc độ tối đa |
| 8 | **Label** | Lbl_WarningSpeed | "Warning Speed (km/h):" |
| 9 | **TextBox** | TxtBox_WarningSpeed | Nhập mức cảnh báo |
| 10 | **Label** | Lbl_Unit | "Unit:" |
| 11 | **Spinner** | Spinner_Unit | Chọn đơn vị (km/h, mph, m/s) |
| 12 | **CheckBox** | ChkBox_Alert | Bật/tắt cảnh báo |
| 13 | **Button** | Btn_Back | Quay lại |

---

## 📊 Screen 3: History (Lịch sử)

### Layout

| # | Component | Tên | Mục đích |
|---|-----------|-----|----------|
| 1 | **VerticalArrangement** | Arr_Main | Container chính |

### Display & Input

| # | Component | Tên | Mục đích |
|---|-----------|-----|----------|
| 2 | **Label** | Lbl_Title | Tiêu đề "📊 HISTORY" |
| 3 | **ListView** | ListView_History | Danh sách hành trình |
| 4 | **Label** | Lbl_TripDetails | Chi tiết hành trình được chọn |
| 5 | **Button** | Btn_Delete | Xoá hành trình |
| 6 | **Button** | Btn_Export | Xuất dữ liệu CSV |
| 7 | **Button** | Btn_Back | Quay lại |

---

## 🎨 Bảng màu sắc được đề xuất

| Tên | Hex Code | RGB | Mục đích |
|-----|----------|-----|----------|
| **Primary Dark** | #1a1a2e | 26, 26, 46 | Background chính |
| **Header** | #0f3460 | 15, 52, 96 | Header & nav |
| **Success** | #00d084 | 0, 208, 132 | Tốc độ bình thường (xanh) |
| **Warning** | #ffa500 | 255, 165, 0 | Cảnh báo (vàng cam) |
| **Danger** | #e74c3c | 231, 76, 60 | Nguy hiểm (đỏ) |
| **Text** | #ffffff | 255, 255, 255 | Text chính |
| **Secondary** | #95a5a6 | 149, 165, 166 | Text phụ (xám) |

---

## 📊 Tổng kết

**Tổng số components:**
- Screen 1: 29 components
- Screen 2: 13 components
- Screen 3: 7 components
- **Cộng:** 49 components

---

## ✅ Bước tiếp theo

Xem chi tiết cách xây dựng từng Screen:
- 🎨 [02_SCREEN1_MAIN.md](02_SCREEN1_MAIN.md) - Xây dựng Screen 1
- 🧩 [05_BLOCKS_MAIN.md](05_BLOCKS_MAIN.md) - Code blocks
