# 🧩 BLOCKS MAIN: Code Blocks & Logic cho Screen 1

**Thêm logic và interactivity cho ứng dụng Speed Monitor**

---

## 📌 Mục lục

1. [Global Variables (Biến toàn cục)](#1-global-variables-biến-toàn-cục)
2. [Button Clicks (Sự kiện nút bấm)](#2-button-clicks-sự-kiện-nút-bấm)
3. [Timer & Updates (Cập nhật dữ liệu)](#3-timer--updates-cập-nhật-dữ-liệu)
4. [Speed Alert Logic (Logic cảnh báo)](#4-speed-alert-logic-logic-cảnh-báo)
5. [Screen Navigation (Điều hướng)](#5-screen-navigation-điều-hướng)

---

## 1️⃣ Global Variables (Biến toàn cục)

### Bước 1.1: Tạo Global Variables

Nhấp tab **"Blocks"** rồi làm theo:

```
1. Palette (trái) → Variables
2. Drag "initialize global name to" vào workspace
3. Tạo các biến sau:
```

### Biến 1: Current Speed
```
Tên: global_currentSpeed
Giá trị khởi tạo: 0
Mục đích: Lưu tốc độ hiện tại
```

### Biến 2: Average Speed
```
Tên: global_averageSpeed
Giá trị khởi tạo: 0
Mục đích: Lưu tốc độ trung bình
```

### Biến 3: Max Speed Recorded
```
Tên: global_maxSpeedRecorded
Giá trị khởi tạo: 0
Mục đích: Lưu tốc độ cao nhất ghi được
```

### Biến 4: Min Speed Recorded
```
Tên: global_minSpeedRecorded
Giá trị khởi tạo: 1000
Mục đích: Lưu tốc độ thấp nhất ghi được
```

### Biến 5: Max Speed Allowed
```
Tên: global_maxSpeedAllowed
Giá trị khởi tạo: 100
Mục đích: Tốc độ tối đa cho phép
```

### Biến 6: Warning Speed Level
```
Tên: global_warningLevel
Giá trị khởi tạo: 80
Mục đích: Ngưỡng cảnh báo
```

### Biến 7: Is Running
```
Tên: global_isRunning
Giá trị khởi tạo: false
Mục đích: Trạng thái đang chạy/tạm dừng
```

### Biến 8: Start Time
```
Tên: global_startTime
Giá trị khởi tạo: 0
Mục đích: Thời gian bắt đầu chạy
```

### Biến 9: Total Distance
```
Tên: global_distance
Giá trị khởi tạo: 0
Mục đích: Tổng khoảng cách
```

### Biến 10: Is Connected
```
Tên: global_isConnected
Giá trị khởi tạo: false
Mục đích: Trạng thái kết nối Bluetooth
```

---

## 2️⃣ Button Clicks (Sự kiện nút bấm)

### Bước 2.1: Block START Button

```
1. Palette (trái) → Screen1
2. Drag "when Btn_Start.Click" vào workspace
3. Thêm logic bên trong:

Logic:
├─ set global_isRunning to true
├─ set global_startTime to Clock1.SystemTime
├─ call Notifier1.ShowAlert "Timer Started!"
├─ set Btn_Start.Enabled to false
├─ set Btn_Pause.Enabled to true
└─ set Lbl_Duration.Text to "Duration: 00:00:00"
```

**Code visual:**
```
when Btn_Start.Click
  do set global_isRunning to true
  do set global_startTime to Clock1.SystemTime
  do call Notifier1.ShowAlert "Timer Started!"
  do set Btn_Start.Enabled to false
  do set Btn_Pause.Enabled to true
  do set Lbl_Duration.Text to "Duration: 00:00:00"
```

### Bước 2.2: Block PAUSE Button

```
1. Drag "when Btn_Pause.Click" vào workspace
2. Logic:

Logic:
├─ set global_isRunning to false
├─ call Notifier1.ShowAlert "Timer Paused!"
├─ set Btn_Start.Enabled to true
└─ set Btn_Pause.Enabled to false
```

### Bước 2.3: Block STOP Button

```
1. Drag "when Btn_Stop.Click" vào workspace
2. Logic:

Logic:
├─ set global_isRunning to false
├─ call Notifier1.ShowAlert "Trip Saved!"
├─ set Btn_Start.Enabled to true
├─ set Btn_Pause.Enabled to false
└─ (Lưu dữ liệu vào file - phần nâng cao)
```

### Bước 2.4: Block RESET Button

```
1. Drag "when Btn_Reset.Click" vào workspace
2. Logic:

Logic:
├─ set global_currentSpeed to 0
├─ set global_averageSpeed to 0
├─ set global_maxSpeedRecorded to 0
├─ set global_minSpeedRecorded to 1000
├─ set global_distance to 0
├─ set Lbl_CurrentSpeed.Text to "0 km/h"
├─ set Lbl_Current.Text to "Current Speed: 0 km/h"
├─ set Lbl_Average.Text to "Average Speed: 0 km/h"
├─ set Lbl_Max.Text to "Max Speed: 0 km/h"
├─ set Lbl_Min.Text to "Min Speed: 0 km/h"
├─ set Lbl_Duration.Text to "Duration: 00:00:00"
├─ set Lbl_Distance.Text to "Distance: 0 km"
├─ set Prog_SpeedBar.Progress to 0
└─ call Notifier1.ShowAlert "Reset Complete!"
```

### Bước 2.5: Block SETTINGS Button

```
1. Drag "when Btn_Settings.Click" vào workspace
2. Logic:

Logic:
└─ open another screen screenName "Screen2"
```

### Bước 2.6: Block HISTORY Button

```
1. Drag "when Btn_History.Click" vào workspace
2. Logic:

Logic:
└─ open another screen screenName "Screen3"
```

---

## 3️⃣ Timer & Updates (Cập nhật dữ liệu)

### Bước 3.1: Timer Block

```
1. Palette → Screen1 → Clock1
2. Drag "when Clock1.Timer" vào workspace
3. Đây là block chạy mỗi 100ms (0.1 giây)
```

### Bước 3.2: Logic bên trong Timer

```
when Clock1.Timer
  do if global_isRunning then
    do
      # Simulate: Nhận dữ liệu từ Arduino/Bluetooth (giả lập với số ngẫu nhiên)
      # Sau này sẽ thay bằng dữ liệu thực từ Arduino
      set global_currentSpeed to (random integer from 0 to 120)
      
      # Cập nhật hiển thị tốc độ hiện tại
      set Lbl_CurrentSpeed.Text to (join global_currentSpeed " km/h")
      set Lbl_Current.Text to (join "Current Speed: " global_currentSpeed " km/h")
      
      # Cập nhật Max Speed
      if global_currentSpeed > global_maxSpeedRecorded then
        do set global_maxSpeedRecorded to global_currentSpeed
      set Lbl_Max.Text to (join "Max Speed: " global_maxSpeedRecorded " km/h")
      
      # Cập nhật Min Speed
      if global_currentSpeed < global_minSpeedRecorded then
        do set global_minSpeedRecorded to global_currentSpeed
      set Lbl_Min.Text to (join "Min Speed: " global_minSpeedRecorded " km/h")
      
      # Cập nhật Progress Bar
      set Prog_SpeedBar.Progress to global_currentSpeed
      
      # Cập nhật Duration
      set global_duration to (Clock1.SystemTime - global_startTime) / 1000 # convert to seconds
      set Lbl_Duration.Text to (join "Duration: " (format time global_duration))
      
      # Cập nhật Distance (giả lập: tốc độ * thời gian / 3600)
      set global_distance to (global_distance + (global_currentSpeed / 3.6) / 10) # 0.1s interval
      set Lbl_Distance.Text to (join "Distance: " (round global_distance to 1 decimal) " km")
```

### Bước 3.3: Color Change dựa trên tốc độ

Thêm logic thay đổi màu progress bar:

```
Thêm vào trong Timer block:

if global_currentSpeed < 50 then
  do set Prog_SpeedBar.ProgressColor to #00d084 (xanh)
else if global_currentSpeed < 80 then
  do set Prog_SpeedBar.ProgressColor to #ffa500 (vàng)
else
  do set Prog_SpeedBar.ProgressColor to #e74c3c (đỏ)

Tương tự cho Lbl_CurrentSpeed:

if global_currentSpeed < 50 then
  do set Lbl_CurrentSpeed.TextColor to #00d084
else if global_currentSpeed < 80 then
  do set Lbl_CurrentSpeed.TextColor to #ffa500
else
  do set Lbl_CurrentSpeed.TextColor to #e74c3c
```

---

## 4️⃣ Speed Alert Logic (Logic cảnh báo)

### Bước 4.1: Alert khi vượt Warning

Thêm vào trong Timer block:

```
if global_currentSpeed > global_warningLevel and global_currentSpeed < global_maxSpeedAllowed then
  do call Notifier1.ShowAlert (join "⚠️ WARNING\nSpeed: " global_currentSpeed " km/h\nWarning: " global_warningLevel " km/h")
```

### Bước 4.2: Alert khi vượt Danger

```
if global_currentSpeed >= global_maxSpeedAllowed then
  do call Notifier1.ShowAlert (join "🚨 DANGER\nSpeed: " global_currentSpeed " km/h\nMax: " global_maxSpeedAllowed " km/h")
```

---

## 5️⃣ Screen Navigation (Điều hướng)

### Bước 5.1: Update Connection Status

```
Thêm block cập nhật trạng thái kết nối:

khi app khởi động:
- Nếu Bluetooth connected → set Lbl_Connection.Text to "🟢 Connected"
- Nếu Bluetooth disconnected → set Lbl_Connection.Text to "🔴 Offline"
```

---

## 📝 Code Structure Complete

```
┌─ Initialize Globals
├─ When Screen1.Initialize
│  ├─ Set up initial values
│  └─ Load settings
├─ When Button Clicks
│  ├─ Btn_Start → Start timer
│  ├─ Btn_Pause → Pause timer
│  ├─ Btn_Stop → Stop & save
│  ├─ Btn_Reset → Reset all
│  ├─ Btn_Settings → Go to Screen2
│  └─ Btn_History → Go to Screen3
├─ When Clock1.Timer (every 100ms)
│  ├─ Read speed data
│  ├─ Update displays
│  ├─ Change colors
│  └─ Check alerts
└─ Alert Functions
   ├─ Speed warning
   ├─ Speed danger
   └─ Connection status
```

---

## ✅ Hoàn thành!

Bạn đã hoàn thành:
- ✅ Tạo 10 global variables
- ✅ Block cho 6 nút bấm
- ✅ Timer logic (cập nhật mỗi 100ms)
- ✅ Color change logic
- ✅ Alert logic
- ✅ Screen navigation

**Bước tiếp theo:**
1. Test ứng dụng trên điện thoại
2. Xây dựng Screen 2 (Settings)
3. Xây dựng Screen 3 (History)
4. Kết nối Bluetooth với Arduino

---

## 🔗 Tham khảo thêm

- Components: [01_DESIGNER_COMPONENTS.md](01_DESIGNER_COMPONENTS.md)
- Giao diện: [02_SCREEN1_MAIN.md](02_SCREEN1_MAIN.md)
- Bluetooth: [09_BLUETOOTH_SETUP.md](09_BLUETOOTH_SETUP.md)
