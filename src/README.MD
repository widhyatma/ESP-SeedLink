# Dokumentasi Arsitektur Dual-Mode & WiFi Terminal ESP32-SeedLink

Berkas ini mendokumentasikan sistem arsitektur **Dual-Mode (WiFi Terminal vs WebServer)** pada node sensor ESP32-SeedLink:
1. **Node Magnetometer HMC5883L / QMC5883L** ([`ExampleHMC5883L.cpp`](file:///d:/Github/ESP-SeedLink/src/ExampleHMC5883L.cpp)) - Saluran FDSN `BFZ`, `BFN`, `BFH` @ 50 Hz.
2. **Node Akselerometer MPU6050** ([`ExampleMPU6050.cpp`](file:///d:/Github/ESP-SeedLink/src/ExampleMPU6050.cpp)) - Saluran FDSN Strong-Motion `BNZ`, `BNN`, `BNE` @ 50 Hz.

Dokumentasi ini menjelaskan konfigurasi build flags pada [`platformio.ini`](file:///d:/Github/ESP-SeedLink/platformio.ini), penanganan alamat I2C bersama RTC DS3231, serta panduan operasional lengkap menggunakan aplikasi Android **Serial WiFi Terminal** karya **Kai Morich**.

---

## 🚀 1. Mengapa Mode WiFi Terminal Lebih Ringan?

Pada sistem seismologi dan pengamatan gempa/geomagnetik real-time dengan laju cuplik **50 Hz** ($dt = 20.000\ \mu\text{s}$), beban prosesor dan fragmentasi memori RAM (*Heap Memory*) adalah faktor kritis penentu stabilitas stasiun jangka panjang (bulan hingga tahun tanpa reboot).

| Parameter | Mode WebServer (`-D Webserver`) | Mode Terminal (`-D Terminal`) | Penghematan / Keuntungan |
| :--- | :---: | :---: | :--- |
| **Pustaka Digunakan** | `<WebServer.h>`, Buffer HTTP, Chunked HTML | `WiFiServer` (TCP murni port 23) | **Nol overhead HTTP parser** |
| **Konsumsi Flash ROM** | $\approx 1.246\text{ KB}$ ($63,4\%$) | $\approx 1.179\text{ KB}$ ($60,0\%$) | **Hemat $\approx 67\text{ KB}$ Flash** |
| **Sisa Free Heap RAM** | $\approx 178\text{ KB} - 190\text{ KB}$ | $\approx 210\text{ KB} - 225\text{ KB}$ | **Hemat $>20\text{ KB}$ Heap RAM** |
| **Jitter Loop Sampling** | Ada potensi micro-jitter saat browser refresh | Mutlak $0\ \mu\text{s}$ jitter (stabil murni) | **Presisi waktu Steim-2 MiniSEED** |
| **Konsumsi Daya & CPU** | Lebih tinggi (rendering DOM/HTML streaming) | Sangat rendah (stream karakter teks) | **Suhu chip ESP32 lebih dingin** |

> **Kesimpulan Arsitektur:** Seluruh fungsionalitas yang sebelumnya ada pada dashboard web (status perangkat, tabel klien streaming, pembacaan akselerasi/magnetik, kalibrasi baseline DC-blocker gravitasi, sinkronisasi waktu epoch, dan remote reboot) **telah dipindahkan 100% ke perintah teks WiFi Terminal**. Dengan mode `-D Terminal`, node stasiun menjadi jauh lebih tangguh, efisien, dan hemat sumber daya.

---

## ⚡ 2. Arsitektur Hardware & Penanganan Konflik Alamat I2C

Koleksi sensor seismologi ini menggunakan satu bus I2C bersama pada **SDA: GPIO 21** dan **SCL: GPIO 22** (kecepatan 400 kHz Fast Mode):

| Perangkat / Sensor | Alamat I2C Baku | Solusi Bebas Konflik Alamat |
| :--- | :---: | :--- |
| **RTC DS3231** | `0x68` | Alamat fisik permanen (tidak dapat diubah di software) |
| **MPU6050 Akselerometer** | `0x68` (AD0=GND) | **Sambungkan pin AD0 ke 3.3V (VCC)** $\rightarrow$ Alamat bergeser ke **`0x69`** secara otomatis! |
| **HMC5883L Magnetometer** | `0x1E` | Bebas konflik secara langsung |
| **QMC5883L Magnetometer** | `0x0D` | Bebas konflik secara langsung |

Driver [`src/LightMPU6050.h`](file:///d:/Github/ESP-SeedLink/src/LightMPU6050.h) secara pintar memindai alamat `0x69` terlebih dahulu, lalu beralih ke `0x68` jika `0x69` tidak merespons, memastikan kompatibilitas penuh tanpa mengubah kode sumber.

---

## 🛠️ 3. Pengaturan Build Flags di `platformio.ini`

Firmware mendukung pemilihan mode secara deklaratif melalui compiler build flag `-D MODE_TERMINAL` (`-D Terminal`) atau `-D MODE_WEBSERVER` (`-D Webserver`).

Di dalam [`platformio.ini`](file:///d:/Github/ESP-SeedLink/platformio.ini), telah disediakan lingkungan terpisah untuk masing-masing sensor dan mode:

```ini
; ==============================================================================
; LINGKUNGAN MAGNETOMETER HMC5883L (BFZ, BFN, BFH @ 50 Hz)
; ==============================================================================
[env:esp32dev_hmc5883l_terminal]
build_src_filter = +<ExampleHMC5883L.cpp>
build_flags = -D MODE_TERMINAL -D Terminal

[env:esp32dev_hmc5883l_webserver]
build_src_filter = +<ExampleHMC5883L.cpp>
build_flags = -D MODE_WEBSERVER -D Webserver

; ==============================================================================
; LINGKUNGAN AKSELEROMETER MPU6050 (BNZ, BNN, BNE @ 50 Hz)
; ==============================================================================
[env:esp32dev_mpu6050_terminal]
build_src_filter = +<ExampleMPU6050.cpp>
build_flags = -D MODE_TERMINAL -D Terminal

[env:esp32dev_mpu6050_webserver]
build_src_filter = +<ExampleMPU6050.cpp>
build_flags = -D MODE_WEBSERVER -D Webserver
```

### Perintah Kompilasi & Flash:
```powershell
# Kompilasi & Upload Node MPU6050 Mode Terminal:
pio run -e esp32dev_mpu6050_terminal
pio run -e esp32dev_mpu6050_terminal -t upload

# Upload Nirkabel OTA MPU6050 Mode Terminal:
pio run -e esp32dev_mpu6050_terminal_ota -t upload

# Kompilasi & Upload Node HMC5883L Mode Terminal:
pio run -e esp32dev_hmc5883l_terminal
pio run -e esp32dev_hmc5883l_terminal_ota -t upload
```

---

## 📱 4. Panduan Koneksi: Serial WiFi Terminal (Kai Morich)

Aplikasi **"Serial WiFi Terminal"** karya Kai Morich adalah aplikasi terminal komunikasi TCP/Telnet standar industri untuk perangkat IoT berbasis Android.

### Langkah Konfigurasi Aplikasi:
1. Hubungkan smartphone ke jaringan Wi-Fi stasiun (`JERUKAGUNG SEISMOLOGI` atau SoftAP darurat `ESP32-ACCELEROMETER` / `ESP32-MAGNETOMETER`).
2. Buka aplikasi **Serial WiFi Terminal**.
3. Buka menu samping $\rightarrow$ **Settings** $\rightarrow$ **Connection**:
   - **Connection Mode**: Pilih **`Telnet`** atau **`Raw TCP`** *(keduanya didukung penuh)*.
   - **Host**: Masukkan IP node `192.168.18.13` (atau domain mDNS `esp32-accel.local` / `esp32-mag.local`).
   - **Port**: Masukkan `23` *(port default Telnet/Raw)*.
4. Kembali ke layar utama aplikasi dan tekan tombol **Connect** pada toolbar atas.
5. Node akan membalas dengan banner stasiun dan prompt perintah interaktif:
   ```text
   esp32-accel> 
   ```

---

## 📋 5. Daftar Perintah Interaktif WiFi Terminal (Port 23)

Semua perintah berikut dapat dikirimkan baik melalui **WiFi Terminal** (smartphone) maupun kabel **Serial Monitor USB** (baud 115200):

### A. Diagnostik Sistem & Hardware
- **`s`** atau **`status`**:
  Menampilkan ringkasan status stasiun, uptime sistem, mode firmware aktif, kapasitas free heap RAM, min free heap, frekuensi CPU, informasi Wi-Fi, kekuatan sinyal RSSI, IP, gateway, subnet, port OTA, tipe sensor akselerometer/magnetometer, total paket transmisi SeedLink, status streaming, dan sinkronisasi jam RTC DS3231 vs NTP.
- **`clients`** atau **`klien`**:
  Menampilkan tabel format ASCII detail seluruh klien SeedLink yang sedang terhubung ke port `18000`:
  ```text
  Slot | Remote Client IP | Port  | Status    | Channel Mask
  -----+------------------+-------+-----------+-------------
   #0  | 192.168.18.10    | 60796 | STREAMING | 0x007
  ```

### B. Sensor Akselerometer (MPU6050) & Magnetometer (HMC5883L)
- **`a`** atau **`acc`** atau **`accel`** *(Khusus MPU6050)*:
  Mencetak data mentah LSB sensor akselerometer (X, Y, Z), akselerasi nyata dalam satuan milli-g ($mg$), suhu internal chip MPU6050 dalam °C, baseline statis gravitasi filter DC-Blocker, serta counts digital MiniSEED (`BNZ`, `BNN`, `BNE`).
- **`m`** atau **`mag`** *(Khusus HMC5883L)*:
  Mencetak data mentah LSB sensor magnetometer (X, Y, Z), besar magnitudo horisontal ($H$), rata-rata baseline statis filter DC-Blocker, counts digital variometer MiniSEED (`BFZ`, `BFN`, `BFH`), serta arah kompas derajat & mata angin.
- **`c`** atau **`cal`** atau **`calibrate`**:
  Nolkan / kalibrasi ulang baseline filter DC-Blocker secara instan. Offset gravitasi bumi statis $1\text{g}$ (~16384 LSB pada sumbu Z) langsung diserap sebagai baseline nol baru tanpa memerlukan reboot.
- **`gain <1-1000>`** atau **`gain`** *(Khusus MPU6050)*:
  Melihat atau mengubah digital gain multiplier sinyal MiniSEED secara langsung (default: `16x`). Contoh: `gain 16`, `gain 32`.
- **`range <2|4|8|16>`** *(Khusus MPU6050)*:
  Mengubah rentang skala akselerometer MPU6050 ($\pm 2\text{g}$, $\pm 4\text{g}$, $\pm 8\text{g}$, atau $\pm 16\text{g}$) secara dinamis tanpa reboot.
- **`diag`** *(Khusus MPU6050)*:
  Menampilkan inspeksi register internal I2C chip MPU6050 (`WHO_AM_I`, `PWR_MGMT_1`, `CONFIG/DLPF`, `ACCEL_CONFIG`, `SMPLRT_DIV`), pembacaan raw LSB tiap sumbu, dan gain aktif.

### C. Manajemen Waktu & Jam RTC DS3231
- **`t`** atau **`time`**:
  Memeriksa waktu jam internal ESP32 UTC vs waktu perangkat fisik RTC DS3231, status drift, dan status sinkronisasi NTP internet.
- **`n`** atau **`ntp`**:
  Memaksa sinkronisasi jam manual ke server internet SNTP seketika, dan otomatis mengalibrasi waktu modul RTC DS3231.
- **`epoch <timestamp>`** atau **`sync <timestamp>`**:
  *(Pengganti fitur 1-klik sinkronisasi browser web)*. Menyetel jam RTC DS3231 dan ESP32 langsung dari nilai UNIX Epoch (contoh: `epoch 1730811600`).
- **`DD MM YY HH MM`**:
  Menyetel tanggal dan waktu RTC DS3231 secara manual dalam format human-readable (contoh: `05 11 26 14 30` untuk tanggal 5 November 2026 jam 14:30:00 UTC).

### D. Streaming Telemetri & Kontrol Node
- **`v`** atau **`live`**:
  **Toggle Live Acceleration / Variometer Stream**: Mengaktifkan pengiriman data kontinu 50 Hz setiap 500 ms langsung ke layar aplikasi:
  ```text
  [LIVE 50Hz] BNZ:    -4 | BNN:    +2 | BNE:    -1 | mg:(   +2,   -1, +998) | Temp:28.4 C
  [LIVE 50Hz] BNZ:    +1 | BNN:    -3 | BNE:    +0 | mg:(   +1,   -2, +999) | Temp:28.4 C
  ```
  Ketik `v` atau `live` kembali untuk menghentikan aliran data.
- **`restart`** atau **`reboot`**:
  Merestart / me-reboot node ESP32 dari jarak jauh secara aman.
- **`help`** atau **`?`**:
  Mencetak kembali seluruh menu panduan perintah.
- **`exit`** atau **`quit`**:
  Menutup sesi koneksi soket terminal nirkabel.


