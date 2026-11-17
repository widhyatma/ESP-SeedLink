# ESP32 Seismometer SeedLink Server (MiniSEED v2 Real-time)

Proyek firmware seismometer berbasis **ESP32** yang mengimplementasikan **SeedLink Protocol v3.1** (port `18000`) dan memancarkan data getaran tanah (*time-series*) dalam format standar internasional **MiniSEED v2 (512-byte record)** secara *native*, deterministik, dan *real-time*.

Firmware ini mendukung **PlatformIO** dan **Arduino IDE** (kompatibel penuh), serta siap dihubungkan langsung ke software analisis seismologi standar dunia seperti **ObsPy**, **SeisComP**, **USGS SWARM**, **Earthworm**, dan **Jamaseis**.

---

## 🌟 Fitur Utama

1. **Native SeedLink Server (Port 18000)**:
   - Server TCP mandiri langsung di atas mikrokontroler ESP32 tanpa perantara komputer.
   - Siklus negosiasi SeedLink lengkap: `HELLO`, `USERAGENT`, `STATION`, `SELECT`, `DATA`, `FETCH`, `TIME`, `END`, dan `BYE`.
   - Mengemas paket transmisi standar 520 byte (8-byte ASCII header `SL######` + 512-byte MiniSEED).
   - Mendukung hingga 16 koneksi klien simultan dengan filter selektor saluran mandiri.
2. **Kepatuhan Standar FDSN MiniSEED v2**:
   - Fixed Section of Data Header (FSDH, 48 bytes) dengan metadata stasiun (`AM.JERIS.00.EHZ`).
   - Blockette 1000 (8 bytes) encoding `INT32` (Big-Endian).
   - Penjamin kontinuitas matematika (*Zero-Gap BTIME*) via sinkronisasi SNTP UTC.
3. **Dukungan 9 Saluran Multi-Rate FDSN (E, B, S)**:
   - **Band E (100 Hz)**: `EHZ`, `EHN`, `EHE` (Extremely Short Period / High Rate).
   - **Band B (50 Hz)**: `BHZ`, `BHN`, `BHE` (Broadband).
   - **Band S (50 Hz)**: `SHZ`, `SHN`, `SHE` (Short Period).
4. **Empat Mode Utama Hardware: Analog Geophone, Digitizer Serial, Magnetometer, & Akselerometer MPU6050**:
   - **Mode Sensor Analog Riil**: Pembacaan ADC1 ESP32 (GPIO 36/VP, GPIO 39/VN, GPIO 34) dengan 2x/16x oversampling dan filter *DC-Blocker* (zero-baseline).
   - **Mode Digitizer Serial Eksternal**: Penerimaan stream data count seismik dari ADC eksternal/digitizer via UART Serial2 (GPIO 16 RX2) dengan buffer String anti-fragmentasi.
   - **Mode Magnetometer HMC5883L/QMC5883L**: Pengamatan variometer geomagnetik 3-sumbu dengan prefix standar FDSN Magnetometer `F` (`BFZ`, `BFN`, `BFH`) pada sampling rate 50 Hz via bus I2C (GPIO 21 SDA, GPIO 22 SCL) berdampingan dengan RTC DS3231.
   - **Mode Akselerometer MPU6050**: Pengamatan gerak tanah kuat (*strong-motion accelerograph*) 3-sumbu dengan saluran standar FDSN `N` (`BNZ`, `BNN`, `BNE`) pada sampling rate 50 Hz via I2C (AD0 dihubungkan ke 3.3V $\rightarrow$ alamat `0x69` bebas konflik dari RTC DS3231 `0x68`), dilengkapi filter DC-blocker gravitasi bumi 1g dan pembacaan suhu internal chip.
5. **Konektivitas Jaringan Ringkas (Single Wi-Fi + SoftAP Fallback)**:
   - Konfigurasi Wi-Fi tunggal sederhana langsung di dalam berkas sketsa utama.
   - *Fail-safe emergency fallback*: Jika router tidak terhubung, otomatis mengaktifkan Access Point mandiri (`ESP32-SEISMOMETER`, IP: `192.168.4.1`) untuk akses lokal di lapangan.
6. **Dual Compatibility (PlatformIO & Arduino IDE)**:
   - Dilengkapi metadata `library.properties` dan folder sketsa `examples/` mandiri berformat `.ino` siap buka 1-klik di Arduino IDE.
7. **Testing Suite Lengkap (Python)**:
   - `tools/seedlink_test_client.py`: Client terminal pemantau live stream dengan visualisasi ASCII sparkline.
   - `tools/seedlink_mock_server.py`: Simulator SeedLink mandiri pada PC untuk uji software tanpa perangkat fisik.
   - `tools/slink2ringserver.py`: Bridge forwarder ke Central RingServer IRIS/EarthScope (DataLink port 16000).
   - `tools/seedlink_archiver.py`: Perekam kontinu ke struktur file harian SDS (*SeisComP Data Structure*).
   - `tools/verify_packets.py`: Unit test ObsPy validasi biner paket MiniSEED v2 & SeedLink 520-byte.

---

## 📁 Struktur Direktori

```text
ESP-SeedLink/
├── library.properties                    # Metadata resmi Arduino Library
├── platformio.ini                        # Konfigurasi multi-environment PlatformIO
├── src/                                  # Source code utama & library core
│   ├── ExampleAnalog.cpp                 # Sketsa mode Sensor Analog ADC (PlatformIO)
│   ├── ExampleSerial.cpp                 # Sketsa mode Input Serial UART (PlatformIO)
│   ├── ExampleHMC5883L.cpp               # Sketsa mode Magnetometer HMC5883L/QMC5883L (PlatformIO)
│   ├── ExampleMPU6050.cpp                # Sketsa mode Akselerometer MPU6050 50 Hz (PlatformIO)
│   ├── LightHMC5883L.h                   # Driver I2C ringan auto-detect HMC5883L & QMC5883L
│   ├── LightMPU6050.h                    # Driver I2C ringan MPU6050 (0x69/0x68, ±2g, DLPF 44Hz)
│   ├── LightRTC.h                        # Driver I2C ringan RTC DS3231
│   ├── mag_webserver.h                   # WebServer dashboard & REST API untuk Magnetometer
│   ├── mpu_webserver.h                   # WebServer dashboard & REST API untuk Akselerometer
│   ├── miniseed.h                        # Builder biner MiniSEED v2 (FSDH & Blockette 1000)
│   └── seedlink_server.h                 # State machine TCP Server SeedLink v3.1
├── examples/                             # Sketsa siap pakai untuk Arduino IDE
│   ├── ESP32_SeedLink_Analog/
│   │   ├── ESP32_SeedLink_Analog.ino     # Sketsa sensor analog ADC riil (Arduino IDE)
│   │   ├── LightRTC.h
│   │   ├── miniseed.h
│   │   └── seedlink_server.h
│   ├── Seedlink_Serial/
│   │   ├── Seedlink_Serial.ino           # Sketsa input digitizer serial UART (Arduino IDE)
│   │   ├── LightRTC.h
│   │   ├── miniseed.h
│   │   └── seedlink_server.h
│   ├── ESP32_SeedLink_HMC5883L/
│   │   ├── ESP32_SeedLink_HMC5883L.ino   # Sketsa magnetometer I2C riil (Arduino IDE)
│   │   ├── LightHMC5883L.h
│   │   ├── LightRTC.h
│   │   ├── miniseed.h
│   │   └── seedlink_server.h
│   └── ESP32_SeedLink_MPU6050/
│       ├── ESP32_SeedLink_MPU6050.ino    # Sketsa akselerometer MPU6050 riil (Arduino IDE)
│       ├── LightMPU6050.h
│       ├── LightRTC.h
│       ├── miniseed.h
│       ├── seedlink_server.h
│       └── mpu_webserver.h
├── tools/                                # Perkakas uji & integrasi Python
│   ├── seedlink_test_client.py           # Client terminal pemantau live waveform
│   ├── seedlink_mock_server.py           # Server mock standalone di PC
│   ├── slink2ringserver.py               # Forwarder ke Central RingServer (DataLink)
│   ├── seedlink_archiver.py              # Perekam otomatis ke file .mseed harian (SDS)
│   └── verify_packets.py                 # Unit test verifikasi struktur biner MiniSEED
└── README.md
```

---

## ⚙️ 1. Konfigurasi Firmware (Single Wi-Fi & Stasiun)

Semua konfigurasi stasiun dan jaringan sekarang **disatukan langsung di bagian atas berkas sketsa** (`Example.cpp` atau berkas sketsa `.ino`), memudahkan kustomisasi tanpa perlu berpindah-pindah berkas:

```cpp
// 1. Kredensial Wi-Fi Router Anda (Single Wi-Fi)
const char* const WIFI_SSID       = "JERUKAGUNG SEISMOLOGI";
const char* const WIFI_PASS       = "JERIS6467";

// Parameter SoftAP Darurat (Aktif otomatis jika Wi-Fi di atas gagal)
#define AP_SSID                   "ESP32-SEISMOMETER"
#define AP_PASSWORD               "seismo1234"

// 2. Metadata Stasiun Seismologi (Standar FDSN)
#define SEEDLINK_PORT             18000
#define STATION_CODE              "JERIS"   // Kode stasiun (maks 5 karakter)
#define STATION_NAME              "Jerukagung Seismologi"
#define NETWORK_CODE              "AM"      // Kode network (AM = Raspberry Shake / Citizen Science)
#define LOCATION_CODE             "00"      // Kode lokasi ("00" = primary sensor)
#define CHANNEL_CODE              "EHZ"     // Saluran default
```

> **Catatan Darurat:** Jika router Wi-Fi tidak ditemukan atau padam, ESP32 otomatis beralih ke mode Access Point (`ESP32-SEISMOMETER`, password: `seismo1234`). Anda dapat langsung menghubungkan laptop ke Wi-Fi tersebut di IP `192.168.4.1:18000`.

---

## 🚀 2. Panduan Penggunaan: Arduino IDE

1. Buka aplikasi **Arduino IDE** (versi 1.8.x atau 2.x).
2. Klik menu **File** $\rightarrow$ **Open...**
3. Pilih salah satu sketsa di folder `examples/`:
   - **Mode Sensor Analog Riil**: `examples/ESP32_SeedLink_Analog/ESP32_SeedLink_Analog.ino`
   - **Mode Input Serial UART**: `examples/Seedlink_Serial/Seedlink_Serial.ino`
   - **Mode Magnetometer I2C**: `examples/ESP32_SeedLink_HMC5883L/ESP32_SeedLink_HMC5883L.ino`
4. Arduino IDE akan otomatis membuka file `.ino` beserta seluruh berkas header (`miniseed.h`, `seedlink_server.h`, dll.) sebagai **Tabs** di bagian atas editor.
5. Pada menu **Tools** $\rightarrow$ **Board**, pilih **ESP32 Dev Module**.
6. Klik tombol **Verify (Centang)** untuk mengompilasi, lalu **Upload (Panah)** untuk mem-flash ke ESP32.

---

## 💻 3. Panduan Penggunaan: PlatformIO (VS Code)

Buka terminal di root repositori dan jalankan perintah PlatformIO:

```powershell
# Kompilasi mode Sensor Analog ADC (Default):
pio run -e esp32dev_analog

# Kompilasi mode Input Digitizer Serial UART:
pio run -e esp32dev_serial

# Kompilasi mode Sensor Magnet HMC5883L/QMC5883L:
pio run -e esp32dev_hmc5883l

# Upload awal ke ESP32 fisik via kabel USB COM3:
pio run -e esp32dev_hmc5883l -t upload --upload-port COM3

# Upload firmware nirkabel (OTA - Over The Air) via Wi-Fi:
pio run -e esp32dev_hmc5883l -t upload
# atau dengan target eksplisit IP / domain mDNS:
pio run -e esp32dev_hmc5883l -t upload --upload-port 192.168.18.13
pio run -e esp32dev_hmc5883l -t upload --upload-port esp32-mag.local

# Buka Serial Monitor (kecepatan baud 115200):
pio device monitor -b 115200
```

---

## ⌨️ 4. Kontrol Serial Monitor Interaktif

Buka Serial Monitor pada baud rate `115200`:
- Ketik `s` atau `S` lalu Enter: **Menampilkan ringkasan status stasiun**, IP, status klien streaming, dan total paket TX.
- Ketik `t` atau `T` lalu Enter: **Menampilkan status sinkronisasi waktu UTC** (RTC DS3231 vs jam sistem ESP32).
- Ketik `m` atau `M` lalu Enter (*khusus mode magnetometer*): **Mencetak data magnetometer X/Y/Z mentah, counts terfilter, dan arah kompas**.
- Ketik `a` atau `A` lalu Enter (*khusus mode analog*): **Mencetak nilai ADC mentah vs counts terfilter**.
- Ketik `c` atau `C` lalu Enter: **Kalibrasi ulang titik nol baseline DC-Blocker**.
- Ketik format `DD MM YY HH MM` lalu Enter (contoh: `05 11 26 09 30`): **Mengatur waktu RTC DS3231 secara manual**.

---

## 🔬 5. Pengujian & Monitoring Live Stream (Python)

### A. Monitor Seismogram Terminal (Sparkline ASCII)
Gunakan `tools/seedlink_test_client.py` yang ditenagai oleh pustaka ObsPy:

```powershell
# Hubungkan ke IP router ESP32:
python tools/seedlink_test_client.py --host 192.168.1.50 --port 18000

# Atau jika terhubung ke SoftAP ESP32:
python tools/seedlink_test_client.py --host 192.168.4.1 --port 18000
```

Output langsung di terminal:
```text
SEQ      | TIMESTAMP (UTC)          | SMPL  | RATE  | PEAK(counts) | WAVEFORM SPARKLINE                      
--------------------------------------------------------------------------------------------------------------
SL000001 | 2026-11-02 12:30:00      | 100   | 100   | 34           | [:..+-===##*#=+%+:=+@%*+##+*#+::%%:**%=]
SL000002 | 2026-11-02 12:30:01      | 100   | 100   | 29           | [*=:#-=**#=:.:++_=+**.:-=._:  - =+.=- _]
SL000003 | 2026-11-02 12:30:02      | 100   | 100   | 1850         | [::::::==::=::::::==::=:=:=@: :%= -%* .]
         >>> EVENT GEMPA TERDETEKSI! Amplitudo Puncak: 1850 counts <<<
```

### B. Simulasi Tanpa Hardware (PC Mock Server)
```powershell
# Terminal 1: Jalankan server mock
python tools/seedlink_mock_server.py

# Terminal 2: Sambungkan test client
python tools/seedlink_test_client.py --host 127.0.0.1 --port 18000
```

### C. Meneruskan Aliran Data ke Central RingServer (DataLink)
```powershell
python tools/slink2ringserver.py --sl-host 192.168.1.50 --dl-host 127.0.0.1 --dl-port 16000
```

### D. Perekaman Berkas MiniSEED SDS Harian
```powershell
python tools/seedlink_archiver.py --host 192.168.1.50 --outdir archive/
```

### E. Unit Test Validasi Biner MiniSEED v2
```powershell
python tools/verify_packets.py
```

---

## 🔌 6. Panduan Sambungan Pin Analog Sensor (Geophone)

Pada sketsa mode analog ([src/ExampleAnalog.cpp](src/ExampleAnalog.cpp) atau [examples/ESP32_SeedLink_Analog/ESP32_SeedLink_Analog.ino](examples/ESP32_SeedLink_Analog/ESP32_SeedLink_Analog.ino)), sinyal analog dihubungkan ke saluran ADC1:

| Sumbu Sensor | Pin ESP32 | Keterangan |
| :---: | :---: | :--- |
| **Z (Vertikal)** | `GPIO 36` (VP / A0) | Input utama (Geophone Vertikal 1-sumbu atau Triaksial Z) |
| **N (Utara-Selatan)** | `GPIO 39` (VN / A3) | Input Triaksial Horisontal N |
| **E (Timur-Barat)** | `GPIO 34` (A6) | Input Triaksial Horisontal E |

> **Perhatian:** Jangan gunakan pin ADC2 (GPIO 0, 2, 4, 12–15, 25–27) untuk membaca sensor analog saat Wi-Fi menyala, karena ADC2 digunakan bergantian dengan radio Wi-Fi mikrokontroler. Sinyal geophone wajib di-bias pada tegangan tengah ($V_{cc}/2 \approx 1,65\text{ V}$) sebelum masuk ke ADC ESP32.

---

## 🧭 7. Panduan Sambungan Pin I2C (Magnetometer HMC5883L & RTC DS3231)

Pada mode magnetometer ([src/ExampleHMC5883L.cpp](src/ExampleHMC5883L.cpp) atau [examples/ESP32_SeedLink_HMC5883L/ESP32_SeedLink_HMC5883L.ino](examples/ESP32_SeedLink_HMC5883L/ESP32_SeedLink_HMC5883L.ino)), sensor magnet HMC5883L/QMC5883L dan modul RTC DS3231 terhubung secara paralel pada bus I2C bersama:

| Pin Sensor / Modul | Pin ESP32 | Keterangan |
| :---: | :---: | :--- |
| **VCC** | `3.3V` | Catu daya logika 3.3 Volt |
| **GND** | `GND` | Ground bersama |
| **SDA** | `GPIO 21` | Jalur data I2C bersama (DS3231: 0x68, HMC5883L: 0x1E / QMC5883L: 0x0D) |
| **SCL** | `GPIO 22` | Jalur clock I2C bersama (400 kHz Fast Mode) |

Driver otomatis mendeteksi apakah modul sensor menggunakan chip asli **Honeywell HMC5883L (0x1E)** atau clone umum **QMC5883L (0x0D)**.

### Saluran Standar FDSN Magnetometer (50 Hz):
- **`BFZ`**: Sumbu Vertikal $Z$ (Broadband Magnetometer, $50\text{ Hz}$)
- **`BFN`**: Sumbu Utara $N$ ($X$-axis, $50\text{ Hz}$)
- **`BFH`**: Sumbu Horisontal $H$ ($Y$-axis, $50\text{ Hz}$)
Setiap paket MiniSEED dikirim setiap $1,0\text{ detik}$ ($50\text{ sampel}$ per record per saluran).

---

## 🏔️ 8. Panduan Sambungan Pin I2C (Akselerometer MPU6050 & RTC DS3231)

Pada mode akselerometer ([src/ExampleMPU6050.cpp](src/ExampleMPU6050.cpp) atau [examples/ESP32_SeedLink_MPU6050/ESP32_SeedLink_MPU6050.ino](examples/ESP32_SeedLink_MPU6050/ESP32_SeedLink_MPU6050.ino)), sensor akselerometer MPU6050 dan modul RTC DS3231 terhubung pada bus I2C bersama (SDA: GPIO 21, SCL: GPIO 22).

### ⚠️ PENTING: Penanganan Alamat I2C Bebas Konflik
Modul RTC DS3231 memiliki alamat permanen **`0x68`**. Sensor MPU6050 secara default juga beralamat `0x68` jika pin AD0 tidak dihubungkan (floating/GND).
**Solusi:** Sambungkan pin **AD0 modul MPU6050 ke 3.3V (VCC)** agar alamat MPU6050 berpindah ke **`0x69`**!

| Pin Sensor MPU6050 | Pin ESP32 | Keterangan |
| :---: | :---: | :--- |
| **VCC** | `3.3V` | Catu daya logika 3.3 Volt |
| **GND** | `GND` | Ground bersama |
| **SDA** | `GPIO 21` | Jalur data I2C bersama (MPU6050: 0x69, DS3231: 0x68) |
| **SCL** | `GPIO 22` | Jalur clock I2C bersama (400 kHz Fast Mode) |
| **AD0** | `3.3V` | **Wajib dihubungkan ke 3.3V** agar beralamat 0x69 |

### Saluran Standar FDSN Strong-Motion Accelerometer (50 Hz):
- **`BNZ`**: Sumbu Vertikal $Z$ (Broadband Accelerometer, $50\text{ Hz}$)
- **`BNN`**: Sumbu Horisontal Utara $N$ ($X$-axis, $50\text{ Hz}$)
- **`BNE`**: Sumbu Horisontal Timur $E$ ($Y$-axis, $50\text{ Hz}$)
Dilengkapi filter DC-Blocker ($f_c \approx 0.055\text{ Hz}$) untuk menolkan gravitasi bumi statis $1\text{g}$ (~16,384 LSB), pembacaan akselerasi riil ($mg$), serta suhu internal chip (°C).

---

## 📡 9. Panduan Firmware Upload OTA (Over-The-Air)

Khusus sketsa Magnetometer HMC5883L (`esp32dev_hmc5883l`), firmware telah dilengkapi dukungan **ArduinoOTA** nirkabel melalui jaringan Wi-Fi lokal:

- **Alamat IP Statis**: `192.168.18.13`
- **mDNS Hostname**: `esp32-mag.local`
- **Port OTA**: `3232`
- **Skema Partisi**: `min_spiffs.csv` (dua partisi aplikasi ganda masing-masing berkapasitas 1,92 MB untuk swapping update yang aman tanpa risiko bricking).

### Langkah Upload OTA:
1. **Flash Perdana (First-time Flash)**:
   - Hubungkan ESP32 ke PC via kabel USB.
   - Tutup Serial Monitor / program terminal lain agar port COM tidak terkunci.
   - Jalankan:
     ```powershell
     pio run -e esp32dev_hmc5883l -t upload --upload-port COM3
     ```
   - Setelah selesai, ESP32 akan boot, menerapkan partisi `min_spiffs.csv`, terhubung ke Wi-Fi dengan IP `192.168.18.13`, dan mengaktifkan service ArduinoOTA.

2. **Update Firmware Selanjutnya (Wireless OTA via Wi-Fi)**:
   - Cukup pastikan ESP32 dan PC berada di satu jaringan Wi-Fi yang sama.
   - Jalankan perintah:
     ```powershell
     pio run -e esp32dev_hmc5883l -t upload
     ```
     *PlatformIO akan otomatis menghubungi `192.168.18.13:3232` dan mengirimkan file biner baru secara nirkabel.*

---

## 📱 10. Serial WiFi Terminal Nirkabel (Aplikasi Android Kai Morich - Port 23)

Node akselerometer dan magnetometer dilengkapi layanan **Serial WiFi Terminal** pada port **`23`** yang kompatibel langsung dengan aplikasi Android populer **"Serial WiFi Terminal"** karya **Kai Morich**:

### Cara Menghubungkan dari Smartphone:
1. Pasang aplikasi **Serial WiFi Terminal** dari Google Play Store.
2. Buka aplikasi, tap menu **Settings** -> **Connection**:
   - **Connection Mode**: Pilih **`Telnet`** atau **`Raw TCP`**
   - **Host**: `192.168.18.13` (atau `esp32-accel.local` / `esp32-mag.local`)
   - **Port**: `23` (port default Telnet/Raw)
3. Tekan tombol **Connect** pada toolbar atas.
4. Terminal akan menampilkan banner informasi node, status SeedLink, dan prompt interaktif `esp32-accel> ` atau `esp32-mag> `.

### Perintah Interaktif yang Didukung:
- `s` : Menampilkan ringkasan status stasiun, uptime, IP, status klien SeedLink, total paket transmisi, dan status terminal.
- `t` : Menampilkan waktu sistem ESP32 vs waktu RTC DS3231.
- `a` / `acc` : *(Khusus MPU6050)* Mencetak data akselerometer mentah (X/Y/Z LSB), real milli-g ($mg$), suhu internal chip MPU6050 (°C), baseline gravitasi, dan counts MiniSEED.
- `m` / `mag` : *(Khusus HMC5883L)* Mencetak data magnetometer mentah (X/Y/Z), baseline rata-rata, DC-blocked counts, dan arah kompas.
- `c` : Me-reset / mengalibrasi ulang titik nol baseline filter DC-Blocker (menolkan gravitasi bumi $1\text{g}$).
- `n` : Memaksa sinkronisasi manual NTP internet ke RTC DS3231.
- `v` : **Toggle Live Telemetry Stream** — mengalirkan data 50 Hz secara langsung setiap 500 ms ke layar smartphone. Tekan `v` kembali untuk berhenti.
- `DD MM YY HH MM` (misal `05 11 26 14 30`) : Menyetel tanggal dan waktu RTC DS3231 secara langsung dari smartphone.
- `help` / `?` : Menampilkan menu perintah.
- `exit` / `quit` : Menutup sesi terminal nirkabel.

---

## 🌐 11. Web Diagnostic Dashboard (Port 80)

Akses visual telemetri stasiun secara grafis melalui browser pada:
- **URL Akselerometer MPU6050**: `http://192.168.18.13/` atau `http://esp32-accel.local/` (REST API: `/api/status`)
- **URL Magnetometer HMC5883L**: `http://192.168.18.13/` atau `http://esp32-mag.local/` (REST API: `/api/status`)
- Dilengkapi live indicator telemetri, status sensor, suhu chip/kompas, status klien SeedLink, status port 23 WiFi Terminal, dan tombol kalibrasi baseline serta sinkronisasi waktu 1-klik.

---

## 📜 12. Model Lisensi Ganda (Dual-Licensing Model)

Proyek **ESP-SeedLink** dikembangkan dan dimiliki sepenuhnya oleh **JERUKAGUNG SEISMOLOGI** dan didistribusikan menggunakan skema **Dual-Licensing (Lisensi Ganda)**:

### 1. Komunitas & Riset Terbuka (Open-Source Edition — GNU AGPLv3)
* Lisensi ini ditujukan untuk **mahasiswa, peneliti akademis, pengembang individu, dan institusi non-profit**.
* Anda berhak menggunakan, memodifikasi, dan mempelajari kode ini secara gratis di bawah ketentuan [GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE).
* **Ketentuan Copyleft AGPLv3:** Setiap modifikasi, penyebaran ulang, atau pengoperasian firmware ini melalui jaringan (termasuk akses jaringan SeedLink / Web Dashboard) **wajib menyertakan dan mempublikasikan seluruh kode sumber modifikasinya secara terbuka** di bawah lisensi AGPLv3 yang sama.

### 2. Lisensi Komersial & Industri (Commercial / Enterprise Proprietary License)
* Lisensi ini ditujukan untuk **perusahaan komersial, pabrikan perangkat keras (OEM), instansi swasta, atau vendor integrasi sistem** yang:
  - Ingin mengintegrasikan *ESP-SeedLink* ke dalam produk hardware/software komersial berbayar.
  - **TIDAK INGIN** terikat oleh kewajiban merilis kode sumber internal mereka ke publik (*exempt from AGPLv3 copyleft*).
  - Membutuhkan garansi komersial resmi, kustomisasi algoritma, serta *Service Level Agreement (SLA)* dan dukungan teknis langsung dari tim pengembang.

> 💼 **Informasi & Pemesanan Lisensi Komersial:**  
> Untuk konsultasi kemitraan B2B, lisensi OEM, atau pembelian unit hardware siap pakai, silakan hubungi:  
> **JERUKAGUNG SEISMOLOGI**  
> *Inquiries & Commercial Licensing:* Hubungi tim pengembang melalui [GitHub Issues / Discussion](https://github.com/) atau permohonan lisensi resmi.

---

### Hak Cipta & Kepemilikan Intelektual
Hak Cipta © 2026 **JERUKAGUNG SEISMOLOGI**. Seluruh hak dilindungi undang-undang (*All rights reserved*).





