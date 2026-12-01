# Aturan I: Manajemen Wi-Fi Multi-AP Berprioritas & Failover

## Deskripsi & Tujuan
Mengatur strategi konektivitas jaringan nirkabel (Wi-Fi) untuk mikrokontroler IoT/ESP32 seismometer agar menjamin ketahanan koneksi, radio Wi-Fi berdaya penuh (tanpa lag/jitter), serta kemampuan pemulihan darurat di lapangan.

## Pedoman Implementasi

1. **Strategi Konfigurasi Wi-Fi (Single Wi-Fi Default & Multi-AP Fleksibel):**
   - Secara default untuk kemudahan konfigurasi dan keringkasan sketsa pengguna, kredensial Wi-Fi didefinisikan sebagai string tunggal (`const char* const WIFI_SSID` dan `WIFI_PASS`).
   - Untuk penerapan khusus multi-router atau observatorium besar, opsi array multi-AP terurut tetap didukung.

2. **Koneksi Sekuensial & Zero Modem Sleep:**
   - Firmware mencoba menghubungkan ke SSID dengan batas waktu (*timeout*) per titik akses.
   - **Wajib menonaktifkan Wi-Fi Modem Sleep** (`WiFi.setSleep(false)`). Radio Wi-Fi harus tetap aktif 100% untuk menghindari fluktuasi latensi paket (jitter) dan pemutusan koneksi sepihak oleh klien seismologi (SWARM/ObsPy).
   - Mengaktifkan fitur auto-reconnect (`WiFi.setAutoReconnect(true)`).

3. **Emergency SoftAP Fallback:**
   - Apabila seluruh jaringan Wi-Fi cadangan dalam daftar gagal terhubung, perangkat wajib otomatis beralih ke mode Access Point (`WiFi.mode(WIFI_AP)`) dengan SSID e.g. `ESP32-SEISMOMETER` dan IP default `192.168.4.1`.
   - Hal ini memastikan seismometer tetap dapat diakses untuk inspeksi lokal langsung di lapangan tanpa membutuhkan router eksternal.

4. **Konfigurasi IP Statis & Layanan ArduinoOTA:**
   - Untuk stasiun yang membutuhkan alamat tetap (misal `192.168.18.13`), konfigurasi IP statis diterapkan via `WiFi.config(LOCAL_IP, GATEWAY, SUBNET, PRIMARY_DNS)`.
   - Layanan ArduinoOTA dengan mDNS lokal (misal `esp32-mag.local`, port `3232`) dapat diaktifkan berdampingan dengan skema partisi `min_spiffs.csv`.
   - Pemanggilan `ArduinoOTA.handle()` di dalam `loop()` wajib bersifat *non-blocking* (< 20 µs) tanpa mengganggu siklus sampling.

5. **Non-blocking Sampling:**
   - Proses monitoring status jaringan, rekoneksi, penyaluran soket, atau penanganan OTA tidak boleh menggunakan `delay()` panjang yang memblokir timer sampling sensor ($10.000\ \mu\text{s}$ atau $20.000\ \mu\text{s}$).


