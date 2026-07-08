# 🎨 SCREEN 1 MAIN: Hướng dẫn Xây Dựng Màn Hình Chính

**Xây dựng giao diện chiếc chính (Speed Monitor & Control)**

---

## 📌 Mục lục

1. [Header (Tiêu đề)](#1-header-tiêu-đề)
2. [Status Panel (Trạng thái)](#2-status-panel-trạng-thái)
3. [Speed Display (Hiển thị tốc độ)](#3-speed-display-hiển-thị-tốc-độ)
4. [Data Panel (Dữ liệu)](#4-data-panel-dữ-liệu)
5. [Control Buttons (Nút điều khiển)](#5-control-buttons-nút-điều-khiển)
6. [Navigation Bar (Thanh điều hướng)](#6-navigation-bar-thanh-điều-hướng)
7. [Hidden Components (Components vô hình)](#7-hidden-components-components-vô-hình)

---

## 1️⃣ Header (Tiêu đề)

### Bước 1.1: Tạo Container

```
1. Đảm bảo bạn đang ở tab "Designer"
2. Từ Palette (trái) → Built-in → Layout
3. Kéo "VerticalArrangement" vào Screen1
```

### Bước 1.2: Cấu hình VerticalArrangement

```
Tên: Arr_Header

Properties:
├─ Width: Fill parent (100%)
├─ Height: 60 pixels
├─ BackgroundColor: #0f3460 (xanh đậm)
├─ AlignHorizontal: Center
├─ AlignVertical: Center
├─ Padding: 0
└─ Spacing: 0
```

### Bước 1.3: Thêm Label Tiêu đề

```
1. Kéo Label vào Arr_Header
2. Tên: Lbl_Title

Properties:
├─ Text: "🚗 SPEED MONITOR"
├─ TextSize: 24
├─ TextColor: #ffffff (trắng)
├─ Bold: ✓ (checked)
├─ FontFamily: Monospace
├─ Width: Fill parent
├─ Height: 60 pixels
└─ BackgroundColor: transparent
```

**Kết quả:** Một header xanh với text trắng "🚗 SPEED MONITOR"

---

## 2️⃣ Status Panel (Trạng thái kết nối)

### Bước 2.1: Tạo Container

```
1. Kéo VerticalArrangement vào Screen1 (dưới Arr_Header)
2. Tên: Arr_Status

Properties:
├─ Width: Fill parent
├─ Height: 70 pixels
├─ BackgroundColor: #1a1a2e (đen)
├─ AlignHorizontal: Center
├─ Padding: 10
└─ Spacing: 5
```

### Bước 2.2: Thêm Label Trạng thái kết nối

```
1. Kéo Label vào Arr_Status
2. Tên: Lbl_Connection

Properties:
├─ Text: "🔴 Offline"
├─ TextSize: 16
├─ TextColor: #e74c3c (đỏ)
├─ Bold: ✓
├─ FontFamily: Monospace
└─ Width: Fill parent
```

### Bước 2.3: Thêm Label Tên thiết bị

```
1. Kéo Label thứ 2 vào Arr_Status
2. Tên: Lbl_DeviceName

Properties:
├─ Text: "Device: None"
├─ TextSize: 12
├─ TextColor: #95a5a6 (xám)
├─ FontFamily: Monospace
└─ Width: Fill parent
```

**Kết quả:** Một panel hiển thị "🔴 Offline" (đỏ) và tên thiết bị

---

## 3️⃣ Speed Display (Hiển thị tốc độ)

### Bước 3.1: Tạo Container

```
1. Kéo VerticalArrangement vào Screen1
2. Tên: Arr_Speed

Properties:
├─ Width: Fill parent
├─ Height: 200 pixels
├─ BackgroundColor: #1a1a2e
├─ AlignHorizontal: Center
├─ AlignVertical: Center
├─ Padding: 20
└─ Spacing: 10
```

### Bước 3.2: Thêm Label Tốc độ (Số lớn)

```
1. Kéo Label vào Arr_Speed
2. Tên: Lbl_CurrentSpeed

Properties:
├─ Text: "0 km/h"
├─ TextSize: 72
├─ TextColor: #00d084 (xanh)
├─ Bold: ✓
├─ FontFamily: Monospace
├─ Width: Fill parent
└─ Height: 100 pixels
```

### Bước 3.3: Thêm ProgressBar

```
1. Kéo ProgressBar vào Arr_Speed
2. Tên: Prog_SpeedBar

Properties:
├─ Width: Fill parent
├─ Height: 20 pixels
├─ Max: 100
├─ Progress: 0
├─ ProgressColor: #00d084 (xanh)
└─ BackgroundColor: #0f3460
```

### Bước 3.4: Thêm Label Max Speed

```
1. Kéo Label vào Arr_Speed
2. Tên: Lbl_MaxLabel

Properties:
├─ Text: "Max: 100 km/h"
├─ TextSize: 14
├─ TextColor: #95a5a6
├─ Width: Fill parent
└─ Height: auto
```

**Kết quả:** Panel hiển thị số tốc độ lớn (72), progress bar, và tốc độ max

---

## 4️⃣ Data Panel (Dữ liệu chi tiết)

### Bước 4.1: Tạo Container

```
1. Kéo VerticalArrangement vào Screen1
2. Tên: Arr_Data

Properties:
├─ Width: Fill parent
├─ Height: 220 pixels
├─ BackgroundColor: #1a1a2e
├─ Padding: 15
└─ Spacing: 5
```

### Bước 4.2: Thêm 6 Label cho dữ liệu

**Label 1 - Current Speed:**
```
Tên: Lbl_Current
Text: "Current Speed: 0 km/h"
TextSize: 14
TextColor: #ffffff
Width: Fill parent
```

**Label 2 - Average Speed:**
```
Tên: Lbl_Average
Text: "Average Speed: 0 km/h"
TextSize: 14
TextColor: #ffffff
Width: Fill parent
```

**Label 3 - Max Speed:**
```
Tên: Lbl_Max
Text: "Max Speed: 0 km/h"
TextSize: 14
TextColor: #ffffff
Width: Fill parent
```

**Label 4 - Min Speed:**
```
Tên: Lbl_Min
Text: "Min Speed: 0 km/h"
TextSize: 14
TextColor: #ffffff
Width: Fill parent
```

**Label 5 - Duration:**
```
Tên: Lbl_Duration
Text: "Duration: 00:00:00"
TextSize: 14
TextColor: #ffffff
Width: Fill parent
```

**Label 6 - Distance:**
```
Tên: Lbl_Distance
Text: "Distance: 0 km"
TextSize: 14
TextColor: #ffffff
Width: Fill parent
```

**Kết quả:** Panel hiển thị 6 dòng dữ liệu chi tiết

---

## 5️⃣ Control Buttons (Nút điều khiển)

### Bước 5.1: Tạo Container chính

```
1. Kéo VerticalArrangement vào Screen1
2. Tên: Arr_Buttons

Properties:
├─ Width: Fill parent
├─ Height: 150 pixels
├─ BackgroundColor: #1a1a2e
├─ AlignHorizontal: Center
├─ Padding: 10
└─ Spacing: 8
```

### Bước 5.2: Row 1 - START & PAUSE

**Tạo HorizontalArrangement:**
```
1. Kéo HorizontalArrangement vào Arr_Buttons
2. Tên: Arr_ButtonRow1

Properties:
├─ Width: Fill parent
├─ Height: 50 pixels
└─ Spacing: 10
```

**Button START:**
```
1. Kéo Button vào Arr_ButtonRow1
2. Tên: Btn_Start

Properties:
├─ Text: "▶ START"
├─ Width: Fill parent
├─ Height: 50 pixels
├─ BackgroundColor: #00d084 (xanh)
├─ TextColor: #ffffff
├─ TextSize: 16
└─ Bold: ✓
```

**Button PAUSE:**
```
1. Kéo Button vào Arr_ButtonRow1
2. Tên: Btn_Pause

Properties:
├─ Text: "⏸ PAUSE"
├─ Width: Fill parent
├─ Height: 50 pixels
├─ BackgroundColor: #ffa500 (cam)
├─ TextColor: #ffffff
├─ TextSize: 16
└─ Bold: ✓
```

### Bước 5.3: Row 2 - STOP & RESET

**Tạo HorizontalArrangement:**
```
1. Kéo HorizontalArrangement vào Arr_Buttons
2. Tên: Arr_ButtonRow2

Properties:
├─ Width: Fill parent
├─ Height: 50 pixels
└─ Spacing: 10
```

**Button STOP:**
```
1. Kéo Button vào Arr_ButtonRow2
2. Tên: Btn_Stop

Properties:
├─ Text: "⏹ STOP"
├─ Width: Fill parent
├─ Height: 50 pixels
├─ BackgroundColor: #e74c3c (đỏ)
├─ TextColor: #ffffff
├─ TextSize: 16
└─ Bold: ✓
```

**Button RESET:**
```
1. Kéo Button vào Arr_ButtonRow2
2. Tên: Btn_Reset

Properties:
├─ Text: "🔄 RESET"
├─ Width: Fill parent
├─ Height: 50 pixels
├─ BackgroundColor: #95a5a6 (xám)
├─ TextColor: #000000
├─ TextSize: 16
└─ Bold: ✓
```

**Kết quả:** 4 nút điều khiển (START, PAUSE, STOP, RESET) với màu sắc khác nhau

---

## 6️⃣ Navigation Bar (Thanh điều hướng)

### Bước 6.1: Tạo Container

```
1. Kéo HorizontalArrangement vào Screen1 (dưới cùng)
2. Tên: Arr_Nav

Properties:
├─ Width: Fill parent
├─ Height: 50 pixels
├─ BackgroundColor: #0f3460 (xanh đậm)
├─ AlignHorizontal: Center
└─ Spacing: 10
```

### Bước 6.2: Button Settings

```
1. Kéo Button vào Arr_Nav
2. Tên: Btn_Settings

Properties:
├─ Text: "⚙️ SETTINGS"
├─ Width: Fill parent
├─ Height: 50 pixels
├─ BackgroundColor: #0f3460
├─ TextColor: #ffffff
├─ TextSize: 14
└─ Bold: ✓
```

### Bước 6.3: Button History

```
1. Kéo Button vào Arr_Nav
2. Tên: Btn_History

Properties:
├─ Text: "📊 HISTORY"
├─ Width: Fill parent
├─ Height: 50 pixels
├─ BackgroundColor: #0f3460
├─ TextColor: #ffffff
├─ TextSize: 14
└─ Bold: ✓
```

**Kết quả:** Navigation bar với 2 nút ở dưới màn hình

---

## 7️⃣ Hidden Components (Components vô hình)

Thêm các components không hiển thị nhưng cần thiết:

### Bước 7.1: Clock

```
1. Từ Palette → Built-in → Sensor
2. Kéo Clock vào Screen1
3. Tên: Clock1

Properties:
├─ TimerEnabled: ✓
└─ TimerInterval: 100 (milliseconds)
```

### Bước 7.2: Notifier

```
1. Từ Palette → Built-in → Control
2. Kéo Notifier vào Screen1
3. Tên: Notifier1
```

### Bước 7.3: ListPicker

```
1. Từ Palette → Built-in → Input
2. Kéo ListPicker vào Screen1
3. Tên: ListPicker_Device

Properties:
└─ Text: "Select Device"
```

---

## ✅ Hoàn thành!

Bạn đã xây dựng xong giao diện Screen 1 với:
- ✅ Header (tiêu đề)
- ✅ Status Panel (trạng thái kết nối)
- ✅ Speed Display (hiển thị tốc độ lớn + progress bar)
- ✅ Data Panel (6 dòng dữ liệu)
- ✅ Control Buttons (4 nút điều khiển)
- ✅ Navigation Bar (2 nút điều hướng)
- ✅ Hidden Components (Clock, Notifier, ListPicker)

**Bước tiếp theo:** Xem [05_BLOCKS_MAIN.md](05_BLOCKS_MAIN.md) để thêm logic!
