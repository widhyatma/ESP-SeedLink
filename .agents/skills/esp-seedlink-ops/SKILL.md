---
name: esp-seedlink-ops
description: >-
  Panduan operasional dan pengujian sistem ESP-SeedLink: kompilasi firmware PlatformIO multi-environment,
  pembaruan firmware nirkabel Over-The-Air (OTA), integrasi Arduino IDE, pemantauan Serial Monitor & kalibrasi RTC,
  eksekusi PC Mock Server, pengujian stream ObsPy terminal sparkline, forwarding RingServer, dan kepatuhan MiniSEED v2.
---

# ESP-SeedLink Operational & Testing Guide

Gunakan panduan ini untuk mengoperasikan, menguji, memantau, dan mengembangkan firmware ESP-SeedLink beserta seluruh perkakas pendukungnya.

---

## 1. Verifikasi & Kompilasi Firmware ESP32 (PlatformIO)

Proyek ini menyediakan lingkungan PlatformIO siap pakai pada [`platformio.ini`](file:///d:/Github/ESP-SeedLink/platformio.ini):

- **`esp32dev_mpu6050_terminal`** (Akselerometer MPU6050 50 Hz): Mode 3-saluran Strong-Motion FDSN (`BNZ`, `BNN`, `BNE` @ 50 Hz) dengan WiFi Terminal Port 23 ultra-ringan ([`src/ExampleMPU6050.cpp`](file:///d:/Github/ESP-SeedLink/src/ExampleMPU6050.cpp)).
- **`esp32dev_mpu6050_webserver`**: Mode Akselerometer MPU6050 dengan Web Dashboard grafis port 80 & REST API JSON.
- **`esp32dev_hmc5883l_terminal`** (Magnetometer 50 Hz): Mode 3-saluran variometer FDSN (`BFZ`, `BFN`, `BFH` @ 50 Hz) dengan WiFi Terminal Port 23 ([`src/ExampleHMC5883L.cpp`](file:///d:/Github/ESP-SeedLink/src/ExampleHMC5883L.cpp)).
- **`esp32dev_hmc5883l_webserver`**: Mode Magnetometer HMC5883L dengan Web Dashboard grafis port 80 & REST API JSON.
- **`esp32dev_analog`** (Default Analog): Mode 3-saluran broadband FDSN (`BHZ`, `BHN`, `BHE` @ 50 Hz) ADC1 dengan RTClib & sinkronisasi berkala NTP 1 jam ([`src/ExampleAnalog.cpp`](file:///d:/Github/ESP-SeedLink/src/ExampleAnalog.cpp)).
- **`esp32dev_serial`**: Mode digitizer serial UART Serial2 50 Hz ([`src/ExampleSerial.cpp`](file:///d:/Github/ESP-SeedLink/src/ExampleSerial.cpp)).
- **`esp32dev`**: Mode simulator gempa bumi sintetis ([`src/Example.cpp`](file:///d:/Github/ESP-SeedLink/src/Example.cpp)).

```powershell
# Kompilasi lingkungan akselerometer & magnetometer:
pio run -e esp32dev_mpu6050_terminal
pio run -e esp32dev_mpu6050_webserver
pio run -e esp32dev_hmc5883l_terminal
pio run -e esp32dev_hmc5883l_webserver

# Unggah ke ESP32 fisik via kabel USB COM5:
pio run -e esp32dev_mpu6050_terminal -t upload --upload-port COM5
pio run -e esp32dev_hmc5883l_terminal -t upload --upload-port COM5

# Buka Serial Monitor (kecepatan baud 115200):
pio device monitor -b 115200
```

> **Catatan Port Lock (Windows):** Jika muncul galat `PermissionError: [Errno 13] Access is denied` saat upload serial, pastikan Serial Monitor atau program lain yang membuka port COM3 telah ditutup terlebih dahulu.

---

## 2. Unggah Firmware Nirkabel OTA (Over-The-Air)

Khusus lingkungan `esp32dev_hmc5883l`, sistem mendukung update firmware nirkabel melalui jaringan Wi-Fi lokal:

### Parameter Jaringan & OTA:
- **IP Statis**: `192.168.18.13` (Gateway: `192.168.18.1`, Subnet: `255.255.255.0`)
- **mDNS Hostname**: `esp32-mag.local`
- **Port OTA**: `3232`
- **Skema Partisi Wajib**: `board_build.partitions = min_spiffs.csv` (Partisi standar `default.csv` tidak memiliki slot `app1` sehingga menyebabkan `OTA_BEGIN_ERROR: Not Enough Space`).

### Prosedur Upload OTA:
1. **Flash Awal (Via Kabel USB)**: Lakukan flash awal melalui COM3 agar partisi `min_spiffs.csv` terpasang di flash ESP32.
2. **Flash OTA Nirkabel (Via Wi-Fi)**:
   ```powershell
   pio run -e esp32dev_hmc5883l -t upload
   ```
   Atau dengan menentukan target port secara eksplisit:
   ```powershell
   pio run -e esp32dev_hmc5883l -t upload --upload-port 192.168.18.13
   pio run -e esp32dev_hmc5883l -t upload --upload-port esp32-mag.local
   ```

---

## 3. Menjalankan Sketsa di Arduino IDE

Firmware kompatibel penuh dengan **Arduino IDE 1.8.x dan 2.x**:

1. Buka folder sketsa pada [`examples/`](file:///d:/Github/ESP-SeedLink/examples/):
   - `examples/ESP32_SeedLink_Analog/ESP32_SeedLink_Analog.ino`
   - `examples/Seedlink_Serial/Seedlink_Serial.ino`
   - `examples/ESP32_SeedLink_HMC5883L/ESP32_SeedLink_HMC5883L.ino`
   - `examples/ESP32_SeedLink_MPU6050/ESP32_SeedLink_MPU6050.ino`
2. Arduino IDE akan otomatis membuka file `.ino` dan semua berkas header pendukung (`LightRTC.h`, `LightHMC5883L.h`, `miniseed.h`, `seedlink_server.h`) sebagai tab editor.
3. Pilih board **ESP32 Dev Module** dan port COM terkait.
4. Klik tombol **Upload**.

---

## 4. Kontrol Serial Monitor & Sinkronisasi Waktu

Buka Serial Monitor pada baud rate `115200`:
- **`DD MM YY HH MM`** (contoh: `05 11 26 14 30`): Mengatur waktu RTC DS3231 dan jam internal ESP32 secara manual (berguna saat tidak ada koneksi NTP internet di lapangan).
- **`n` atau `N`**: Memaksa sinkronisasi NTP ke RTC DS3231 seketika (menguji fitur sinkronisasi 1 jam secara manual).
- **`s` atau `S`**: Menampilkan ringkasan status stasiun, uptime, IP, status klien SeedLink, total paket TX, dan status OTA.
- **`t` atau `T`**: Menampilkan status waktu RTC DS3231 vs waktu sistem ESP32.
- **`m` atau `M`** (*mode magnetometer*): Mencetak data mentah X/Y/Z, count hasil DC-blocker, dan heading kompas.
- **`a` atau `A`** (*mode analog/serial*): Mencetak nilai data mentah Z/N/E vs counts terfilter.
- **`c` atau `C`**: Kalibrasi ulang titik nol baseline filter DC-Blocker.

---

## 5. Web Diagnostic Dashboard & REST Telemetry API (Port 80)

Pada node yang dilengkapi WebServer (seperti `esp32dev_hmc5883l`), node menyediakan antarmuka web langsung berbasis chunked streaming PROGMEM tanpa membebani heap RAM:

- **Dashboard Visual**: Buka browser di `http://192.168.18.13/` atau `http://esp32-mag.local/`.
- **REST Status JSON**: `http://192.168.18.13/api/status` (menyajikan telemetri live, RSSI, status sensor, SeedLink buffer, dan status waktu).
- **Kalibrasi Jarak Jauh**: `http://192.168.18.13/api/calibrate` (reset DC-Blocker).
- **Sinkronisasi Waktu 1-Klik**: `http://192.168.18.13/api/sync_time?epoch=<timestamp>` (sinkronkan jam browser ke RTC).
- **Restart Remote**: `http://192.168.18.13/restart`.

---

## 6. Serial WiFi Terminal Nirkabel (Aplikasi Kai Morich - Port 23)

Node menyediakan antarmuka **Serial WiFi Terminal** pada TCP **Port 23** yang kompatibel langsung dengan aplikasi Android **"Serial WiFi Terminal"** karya **Kai Morich**:

### Pengaturan Koneksi pada Aplikasi Kai Morich:
1. Buka aplikasi **Serial WiFi Terminal** di smartphone Android.
2. Buka menu samping -> **Settings** -> **Connection**:
   - **Mode**: Pilih **`Telnet`** atau **`Raw TCP`** (keduanya didukung penuh).
   - **Host**: `192.168.18.13` (atau `esp32-mag.local`).
   - **Port**: `23` (port default).
3. Kembali ke layar utama dan tekan ikon **Connect**.
4. Node akan mengirimkan banner stasiun dan prompt interaktif: `esp32-mag> `.

### Perintah Interaktif Nirkabel:
- **`s` atau `S`**: Status stasiun, status klien SeedLink, total paket transmisi, dan status koneksi WiFi terminal.
- **`t` atau `T`**: Status waktu RTC DS3231 vs jam sistem ESP32.
- **`m` atau `M`**: Data mentah magnetometer (X/Y/Z), variasi DC-Blocked counts, dan arah kompas.
- **`c` atau `C`**: Kalibrasi / nolkan baseline DC-Blocker secara nirkabel.
- **`n` atau `N`**: Paksa sinkronisasi NTP internet ke RTC DS3231.
- **`v` atau `V`**: **Toggle Live Telemetry Stream** (mengalirkan data variometer 50 Hz setiap 500 ms secara langsung ke layar aplikasi). Tekan `v` kembali untuk menghentikan aliran data.
- **`DD MM YY HH MM`** (contoh `05 11 26 14 30`): Mengatur tanggal & jam RTC DS3231 secara langsung dari smartphone.
- **`help` atau `?`**: Menampilkan kembali banner bantuan.
- **`exit` atau `quit`**: Menutup sesi koneksi terminal dengan rapi.

### Fitur Penanganan Protokol:
- **Telnet IAC Filter**: Menangani urutan byte negosiasi Telnet (`0xFF`) secara transparan sehingga karakter tidak korup.
- **Live Stream Zero-Jitter**: Pengiriman telemetri live tidak mengganggu presisi loop sampling 50 Hz (20.000 µs).
- **Status Dashboard Web**: Web browser di `http://192.168.18.13/` menampilkan badge real-time status port 23 (`LISTENING` atau `CONNECTED (<IP_Klien>)`).

---

## 7. Pengujian Aliran Data SeedLink (Python Suite)

### A. Monitor Seismogram Terminal (ASCII Sparkline)
```powershell
# Hubungkan ke ESP32 pada IP statis:
python tools/seedlink_test_client.py --host 192.168.18.13 --port 18000

# Atau saat terhubung ke SoftAP darurat ESP32:
python tools/seedlink_test_client.py --host 192.168.4.1 --port 18000
```

### B. Simulasi Tanpa Hardware (PC Mock Server)
```powershell
# Terminal 1: Jalankan server mock
python tools/seedlink_mock_server.py

# Terminal 2: Sambungkan test client
python tools/seedlink_test_client.py --host 127.0.0.1 --port 18000
```

### C. Bridge ke Central RingServer (DataLink Port 16000)
```powershell
python tools/slink2ringserver.py --sl-host 192.168.18.13 --sl-port 18000 --dl-host 127.0.0.1 --dl-port 16000 --station JERIS --network AM --channel BFZ
```

### D. Perekaman Berkas MiniSEED SDS Harian
```powershell
python tools/seedlink_archiver.py --host 192.168.18.13 --port 18000 --outdir archive/
```

### E. Unit Testing Validasi Biner MiniSEED v2
```powershell
python tools/verify_packets.py
```

---

## 7. Standar Rekayasa & Praktik Kode ESP32

1. **Keamanan Alokasi String Heap RAM**:
   - Objek `String` yang dipakai di loop berulang **wajib dialokasikan di awal** dengan `.reserve(64)` pada `setup()` untuk mencegah fragmentasi heap memori mikrokontroler.
2. **Sinkronisasi Berkala NTP ke RTC DS3231 (1 Jam)**:
   - Digunakan timer non-blocking `NTP_SYNC_INTERVAL_MS = 3600000UL` bersamaan dengan `esp_sntp_set_time_sync_notification_cb` untuk mengalibrasi RTC secara berkala tanpa menghentikan atau memperlambat siklus sampling 50 Hz (20.000 µs).
3. **Standar Penamaan Saluran Magnetometer FDSN**:
   - Saluran magnetometer geomagnetik wajib menggunakan instrumen prefix **`F`** (`BFZ`, `BFN`, `BFH`), laju cuplik **50 Hz**, dan paket record **50 sampel/detik** (durasi 1.0 detik per paket).
4. **Format Komentar Kode**:
   - Hindari garis pembatas tebal seperti `// ==========================`. Gunakan komentar penjelas yang bersih, minimalis, dan langsung pada tujuannya.
