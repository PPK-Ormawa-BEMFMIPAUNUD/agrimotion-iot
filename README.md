<div align="center">

# :seedling: AGRI-MOTION IoT Firmware

**Sistem Pertanian Presisi Berbasis IoT — Monitoring Lingkungan & Tanah Multi-Demplot serta Otomasi Fertigasi, Penyemprotan, dan Auto-Refill Air Terdistribusi (ESP32)**

[![Platform](https://img.shields.io/badge/Platform-ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)](https://www.espressif.com/)
[![Framework](https://img.shields.io/badge/Framework-Arduino%20C%2B%2B-00979D?style=for-the-badge&logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![Protocol](https://img.shields.io/badge/Protocol-MQTT%20%7C%20ESP--NOW%20%7C%20Modbus%20RTU-660066?style=for-the-badge&logo=eclipse-mosquitto&logoColor=white)](https://mqtt.org/)
[![Organization](https://img.shields.io/badge/PPK%20Ormawa-BEM%20FMIPA%20UNUD-2E7D32?style=for-the-badge)](https://github.com/PPK-Ormawa-BEMFMIPAUNUD/agrimotion-iot)

</div>

**AGRI-MOTION IoT** adalah repositori firmware mikrokontroler **ESP32** yang menjadi tulang punggung perangkat keras (*edge layer*) dalam ekosistem pertanian pintar **AGRI-MOTION** oleh **PPK Ormawa BEM FMIPA Universitas Udayana**. Sistem ini mengintegrasikan **6 node ESP32 terdistribusi** yang bekerja secara terkoordinasi untuk memantau kondisi tanah & mikroklimat di **3 demplot pertanian** secara *real-time*, sekaligus mengendalikan sistem **penyiraman air, fertigasi (pupuk cair), penyemprotan pestisida, dan pengisian air tandon otomatis (*auto-refill*)** dengan perlindungan keamanan (*safety watchdog & interlock*) berlapis.

---

## :ledger: Index

- [About](#beginner-about)
  - [Arsitektur & Topologi Sistem](#arsitektur--topologi-sistem)
  - [Komponen & Teknologi yang Digunakan](#komponen--teknologi-yang-digunakan)
  - [Alur Kerja & Proses Sistem](#alur-kerja--proses-sistem)
  - [Mekanisme Keamanan (Safety & Fail-Safe)](#mekanisme-keamanan-safety--fail-safe)
  - [Pemetaan Pin Perangkat Keras (Pinout)](#pemetaan-pin-perangkat-keras-pinout)
- [Usage](#zap-usage)
  - [Installation](#electric_plug-installation)
  - [Commands](#package-commands)
- [Development](#wrench-development)
  - [Pre-Requisites](#notebook-pre-requisites)
  - [Development Environment](#nut_and_bolt-development-environment)
  - [File Structure](#file_folder-file-structure)
  - [Build](#hammer-build)
  - [Deployment](#rocket-deployment)
- [Community](#cherry_blossom-community)
  - [Contribution](#fire-contribution)
  - [Branches](#cactus-branches)
  - [Guideline](#exclamation-guideline)
- [FAQ](#question-faq)
- [Resources](#page_facing_up-resources)
- [Gallery](#camera-gallery)
- [Credit/Acknowledgment](#star2-creditacknowledgment)
- [License](#lock-license)

---

## :beginner: About

Proyek **AGRI-MOTION IoT** dirancang untuk menyelesaikan permasalahan irigasi, pemupukan, pemantauan nutrisi tanah, dan ketersediaan pasokan air di lahan pertanian dengan pendekatan **modular dan terdistribusi**. Alih-alih membebankan seluruh sensor dan aktuator pada satu mikrokontroler, beban kerja dibagi ke dalam **2 subsistem utama** yang terdiri dari **6 unit ESP32**:

1. **Subsistem Pemantauan Lingkungan & Tanah (`agrimotion-demplot1`, `demplot2`, `demplot3`)**
   - Terdiri dari **3 node sensor** (`node-1a`, `node-2a`, `node-3a`) yang ditempatkan di masing-masing demplot.
   - Membaca parameter tanah (**Kelembaban Tanah, Suhu Tanah, EC, pH, Nitrogen, Fosfor, Kalium**) menggunakan sensor **NPK 7-in-1 RS485 (Modbus RTU)**, intensitas cahaya (**BH1750**), serta suhu dan kelembaban udara (**DHT22** pada Demplot 1; **SHT31** pada Demplot 2 & 3).
   - Mengirimkan data telemetri dalam format **JSON** ke MQTT Broker VPS setiap **10 detik** menggunakan *non-blocking state machine*.
   - **Peran Ganda Node 3A**: Selain memantau Demplot 3, `node-3a` juga berfungsi sebagai **jembatan (*bridge/relay*) MQTT-ke-ESP-NOW** untuk meneruskan perintah pengisian air (*auto-refill*) dari `Pumps-A` menuju `Pumps-C` yang berada jauh di area parit/sumber air.

2. **Subsistem Kontrol Aktuator, Fertigasi & Auto-Refill (`agrimotion-pumps`)**
   - **`Pumps-A` (`agrimotion-esp-a`)**: Pengendali **4 Pompa Trifoo** (1 Master Air + 3 Booster Demplot), pembaca **Water Level Float Sensor** dengan filter *debouncing*, pengatur **Auto-Refill Jerigen 10L**, serta penjadwal **Rutin Pengecekan Air Pagi otomatis pukul 06:00 WITA** tersinkronisasi NTP.
   - **`Pumps-B` (`agrimotion-esp-b`)**: Pengendali **6 Pompa Peristaltik Dosing** (Pupuk & Pestisida untuk 3 Demplot) dan **6 Solenoid Valve**. Berlangganan (*subscribe*) pada topik MQTT yang sama dengan `Pumps-A` untuk mengeksekusi sekuens buka/tutup katup dan pembilasan pipa (*pipe flushing*) secara tersinkronisasi.
   - **`Pumps-C` (`agrimotion-esp-c`)**: Pengendali **Pompa Parit (Bilge Pump)** yang bekerja **tanpa koneksi router Wi-Fi/MQTT**, melainkan menerima perintah dan *heartbeat* secara nirkabel melalui protokol **ESP-NOW** dengan sistem pengaman *fail-safe* mandiri.

---

### Arsitektur & Topologi Sistem

```mermaid
flowchart TB
    subgraph CLOUD["VPS / Cloud Infrastructure"]
        BROKER["MQTT Broker (Port 1883)"]
        APP["Backend / Web & Mobile Dashboard"]
        NTP["NTP Server (pool.ntp.org - WITA GMT+8)"]
        APP <--> BROKER
    end

    subgraph ROUTER["Jaringan Lokal Lahan"]
        AP["Wi-Fi Router / Modem (Channel Terkunci)"]
    end

    BROKER <--> AP
    NTP -.-> AP

    subgraph DEMPLOT["Subsistem Monitoring (3 Demplot)"]
        N1["Node 1A (Demplot 1)\nNPK RS485 + BH1750 + DHT22"]
        N2["Node 2A (Demplot 2)\nNPK RS485 + BH1750 + SHT31"]
        N3["Node 3A (Demplot 3 + Relay Bridge)\nNPK RS485 + BH1750 + SHT31"]
    end

    subgraph PUMPS["Subsistem Aktuator & Fertigasi"]
        PA["ESP Pumps-A\n4x Pompa Trifoo + Float Sensor\nAuto-Refill & NTP Morning Check"]
        PB["ESP Pumps-B\n6x Pompa Peristaltik\n6x Solenoid Valve"]
    end

    subgraph PARIT["Area Sumber Air / Parit (Di Luar Jangkauan Wi-Fi)"]
        PC["ESP Pumps-C\n1x Bilge Pump (Auto-Refill)\nFail-Safe Heartbeat & Max-Runtime"]
    end

    N1 -- "MQTT Telemetry (10s)" --> AP
    N2 -- "MQTT Telemetry (10s)" --> AP
    N3 -- "MQTT Telemetry (10s)" --> AP
    AP -- "MQTT refill/cmd" --> N3

    AP <-- "MQTT pumps/cmd & status" --> PA
    AP <-- "MQTT pumps/cmd & status" --> PB

    N3 == "ESP-NOW Broadcast (Primary Relay)" ==> PC
    PA -. "ESP-NOW Broadcast (Redundant Direct)" .-> PC
```

---

### Komponen & Teknologi yang Digunakan

#### 1. Perangkat Keras (*Hardware*)

| Kategori | Komponen | Jumlah / Node | Fungsi Utama |
| :--- | :--- | :--- | :--- |
| **Mikrokontroler** | ESP32 DevKit (Dual-Core Wi-Fi + ESP-NOW) | 6 Unit | Node 1A, 2A, 3A, Pumps-A, Pumps-B, Pumps-C |
| **Sensor Tanah** | Soil Sensor NPK 7-in-1 (RS485 Modbus RTU) | 3 Unit (Node 1A, 2A, 3A) | Mengukur kelembaban tanah, suhu tanah, EC, pH, N, P, K |
| **Transceiver Serial** | Modul MAX485 (TTL to RS485) | 3 Unit (Node 1A, 2A, 3A) | Konversi komunikasi half-duplex UART `Serial2` ke RS485 |
| **Sensor Cahaya** | BH1750 (I2C, High-Res Mode) | 3 Unit (Node 1A, 2A, 3A) | Mengukur intensitas cahaya lingkungan (Lux) |
| **Sensor Udara** | DHT22 *(Node 1A)* & SHT31 *(Node 2A, 3A)* | 1 DHT22 + 2 SHT31 | Mengukur suhu udara (°C) dan kelembaban relatif (%) |
| **Sensor Level Air** | Water Level Float Switch (Active-Low) | 1 Aktif (+1 Cadangan) di Pumps-A | Mendeteksi status penuh/kurang pada tandon jerigen 10L |
| **Sensor Cadangan** | Capacitive Soil Moisture Sensor | Terdefinisi di GPIO 34 | Jalur analog cadangan (saat ini digantikan probe RS485) |
| **Pompa Utama** | Pompa Trifoo (1 Master Air + 3 Booster D1–D3) | 4 Unit (Pumps-A) | Distribusi air bertekanan ke masing-masing demplot |
| **Pompa Dosing** | Pompa Peristaltik (Pupuk & Pestisida D1–D3) | 6 Unit (Pumps-B) | Injeksi larutan pupuk cair dan pestisida secara presisi |
| **Katup Pipa** | Solenoid Valve (Jalur D1–D3) | 6 Unit (Pumps-B) | Membuka/menutup jalur fluida per demplot & jenis cairan |
| **Pompa Sumber Air** | Bilge Pump (Pompa Parit, ~5 L/menit) | 1 Unit (Pumps-C) | Mengisi ulang air dari parit ke tandon jerigen 10L |
| **Driver Aktuator** | Modul Relay Active-Low (4-Ch, 12-Ch, 1-Ch) | Pada Pumps-A, B, C | Isolasi & pensaklaran daya pompa dan solenoid valve |

#### 2. Perangkat Lunak, Protokol & Library

| Lapisan | Teknologi / Library | Digunakan Pada | Keterangan |
| :--- | :--- | :--- | :--- |
| **Bahasa & Framework** | C++ / Arduino Core for ESP32 | Seluruh Node | Pemrograman firmware *embedded* |
| **Protokol Komunikasi** | **MQTT** (`PubSubClient`) | Node 1A–3A, Pumps-A, Pumps-B | Telemetri sensor & perintah kendali *real-time* via VPS |
| **Protokol Jarak Jauh** | **ESP-NOW** (`esp_now.h`, `esp_wifi.h`) | Node 3A, Pumps-A, Pumps-C | Komunikasi *peer-to-peer* rendah latensi tanpa router ke Pumps-C |
| **Protokol Sensor Industri** | **Modbus RTU** (4800 baud, `8N1`) | Node 1A–3A | Pembacaan 7 register sensor NPK 7-in-1 secara *non-blocking* |
| **Bus Sensor Digital** | **I2C Dual-Bus** (`Wire` & `TwoWire(1)`) | Node 2A, 3A *(Node 1A 1-Bus)* | Isolasi bus BH1750 (Bus 1) dan SHT31 `0x44` (Bus 2) |
| **Format Data** | **JSON** (`ArduinoJson` v6) | Node 1A–3A | Serialisasi payload telemetri (`StaticJsonDocument<256>`) |
| **Sinkronisasi Waktu** | **NTP** (`time.h` / `pool.ntp.org`) | Pumps-A | Penjadwalan rutin pengecekan air pagi zona **WITA (GMT+8)** |

---

### Alur Kerja & Proses Sistem

#### Proses 1: Akuisisi & Pengiriman Telemetri Sensor (Node 1A, 2A, 3A)

Setiap node demplot menjalankan *non-blocking polling loop* dengan interval **10 detik** (`PUBLISH_INTERVAL = 10000 ms`) menggunakan *state machine* (`IDLE` ↔ `WAITING_RESPONSE`):

1. **Inisialisasi (`setup`)**: Mengatur pin `RE_DE_PIN` ke `LOW` (mode terima RS485), memulai `Serial2` (4800 baud), menginisialisasi BH1750 (I2C Bus 1) dan DHT22/SHT31 (GPIO 14 / I2C Bus 2), menghubungkan Wi-Fi (`WIFI_STA`), dan mengatur MQTT Broker. Khusus `Node 3A`, juga menginisialisasi ESP-NOW Broadcast Peer (`FF:FF:FF:FF:FF:FF`) dan *subscribe* ke topik `agrimotion/device/pumps/refill/cmd`.
2. **Trigger Request Modbus (`triggerModbusRead`)**: Saat interval 10 detik tercapai, buffer `Serial2` dikosongkan, pin `RE_DE` diset `HIGH` (mode kirim), lalu 8 byte *request frame* Modbus RTU dikirim:
   ```text
   Frame Request: [0x01] [0x03] [0x00 0x00] [0x00 0x07] [0x04 0x08]
                    │      │         │           │          └── CRC-16 Modbus
                    │      │         │           └── Jumlah Register: 7
                    │      │         └── Alamat Register Awal: 0x0000
                    │      └── Function Code: 0x03 (Read Holding Registers)
                    └── Slave ID: 0x01
   ```
   Setelah `Serial2.flush()` dan jeda `500 µs`, `RE_DE` dikembalikan ke `LOW` (mode terima) dan state berubah ke `WAITING_RESPONSE`.
3. **Parsing Respon Modbus (`processModbusResponse`)**: Setelah jendela tunggu **400 ms** (`MODBUS_WINDOW`), node membaca respon dari `Serial2`. Jika panjang frame `>= 19 byte` dengan header `0x01 0x03`, 7 nilai diekstrak secara *Big-Endian*:
   - `byte[3..4] * 0.1` → Kelembaban Tanah (%)
   - `byte[5..6] * 0.1` → Suhu Tanah (°C) *(tersimpan internal)*
   - `byte[7..8]` → Konduktivitas Listrik / EC (µS/cm) *(tersimpan internal)*
   - `byte[9..10] * 0.1` → pH Tanah
   - `byte[11..12]` → Nitrogen / N (mg/kg)
   - `byte[13..14]` → Fosfor / P (mg/kg)
   - `byte[15..16]` → Kalium / K (mg/kg)
4. **Pembacaan Sensor Sekunder & Publish MQTT (`publishData`)**: Node membaca intensitas cahaya dari BH1750 serta suhu & kelembaban udara dari DHT22 (`node-1a`) atau SHT31 (`node-2a`, `node-3a`), menyusun JSON 256-byte, lalu memublikasikannya ke `agrimotion/device/node-{1a|2a|3a}/telemetry`.

---

#### Proses 2: Sinkronisasi Fertigasi, Penyemprotan & Pembilasan Pipa (Pumps-A + Pumps-B)

Karena `Pumps-A` (pompa air bertekanan) dan `Pumps-B` (katup solenoid & pompa dosis) berlangganan pada topik MQTT yang sama (`agrimotion/device/pumps/cmd`), keduanya menggunakan **koordinasi berbasis waktu (*time-coordinated sequencing*)** untuk mencegah tekanan balik (*dead-heading*), *water hammer*, serta pengendapan sisa pupuk/pestisida di dalam pipa:

```mermaid
sequenceDiagram
    participant App as Dashboard / MQTT Broker
    participant PB as ESP Pumps-B (Valve & Peristaltik)
    participant PA as ESP Pumps-A (Pompa Trifoo)

    Note over App,PA: === SEKUENS MENYALA (Contoh: D1_PUPUK_ON) ===
    App->>PB: Publish "D1_PUPUK_ON"
    App->>PA: Publish "D1_PUPUK_ON"

    PB->>PB: t = 0 ms: Buka Solenoid Valve (LOW)
    Note right of PA: t = 0..800 ms: Cek Interlock & tunggu valve terbuka
    PA->>PA: t = 800 ms: Nyalakan Master Air Trifoo (LOW)
    PA->>PA: t = 1100 ms: Nyalakan Booster Demplot Trifoo (LOW)
    PB->>PB: t = 1600 ms: Nyalakan Pompa Peristaltik (LOW)
    Note over PB,PA: Fertigasi berlangsung (injeksi larutan ke aliran air aktif)

    Note over App,PA: === SEKUENS MATI + FLUSHING (Contoh: D1_PUPUK_OFF) ===
    App->>PB: Publish "D1_PUPUK_OFF"
    App->>PA: Publish "D1_PUPUK_OFF"

    PB->>PB: t = 0 ms: Matikan Pompa Peristaltik (HIGH)
    Note over PB,PA: t = 0..3000 ms: PIPE FLUSHING (air bersih membilas sisa larutan)
    PA->>PA: t = 3000 ms: Matikan Trifoo Demplot & Master Air (HIGH)
    PA->>PA: Set checkRefill = true (picu evaluasi auto-refill)
    PB->>PB: t = 3800 ms: Tutup Solenoid Valve (HIGH) setelah tekanan reda
```

> **Catatan Mode Penyiraman Air Saja (`D{1..3}_AIR_ON` / `D{1..3}_AIR_OFF`)**:
> `Pumps-B` memanfaatkan jalur katup pupuk (`PIN_VALVE_1` untuk D1, `PIN_VALVE_3` untuk D2, `PIN_VALVE_5` untuk D3) **tanpa menyalakan pompa peristaltik**. Saat dimatikan (`_OFF`), katup tetap menunggu `3800 ms` agar `Pumps-A` mematikan pompa Trifoo (di `3000 ms`) dan membuang sisa tekanan pipa terlebih dahulu.

---

#### Proses 3: Pengisian Air Otomatis (*Auto-Refill*), Relay ESP-NOW & Rutin Pagi NTP

Tandon jerigen 10 liter di pos pompa dipantau terus-menerus oleh `Pumps-A` dan diisi ulang dari parit menggunakan `Pumps-C` (Bilge Pump):

```mermaid
sequenceDiagram
    participant PA as ESP Pumps-A (Float Sensor + NTP)
    participant Broker as MQTT Broker
    participant N3 as ESP Node-3A (Bridge Relay)
    participant PC as ESP Pumps-C (Bilge Pump Parit)

    Note over PA: Pemicu: Setelah penyiraman selesai, tandon kurang, atau Jadwal 06:00 WITA
    PA->>PA: Debounce Float Sensor (1.500 ms filter riak air)
    alt Tandon Tidak Penuh & Tidak Ada Error Timeout
        loop Setiap 2.000 ms (Heartbeat Ping) selama Refilling
            PA->>Broker: Publish "CMD_PUMP_ON" (pumps/refill/cmd)
            Broker->>N3: Forward "CMD_PUMP_ON"
            N3->>PC: ESP-NOW Broadcast "CMD_PUMP_ON"
            PA-->>PC: Redundant Direct ESP-NOW "CMD_PUMP_ON"
            PC->>PC: Reset Heartbeat Timer & Nyalakan Bilge Pump
        end
        alt Sensor Pelampung Stabil PENUH (1.500 ms)
            PA->>Broker: Publish "CMD_PUMP_OFF"
            Broker->>N3: Forward "CMD_PUMP_OFF"
            N3->>PC: ESP-NOW Broadcast "CMD_PUMP_OFF"
            PA-->>PC: Redundant Direct ESP-NOW "CMD_PUMP_OFF"
            PC->>PC: Matikan Bilge Pump
            PA->>Broker: Publish "STATUS: TANDON PENUH (REFILL SELESAI)"
        else Waktu Pengisian >= 3 Menit (180 detik)
            PA->>PA: Aktifkan Interlock (isRefillTimeoutError = true)
            PA->>Broker: Publish "CMD_PUMP_OFF" & "ERROR_TIMEOUT_REFILL"
            PC->>PC: Matikan Bilge Pump (Auto-Cutoff)
        end
    end
```

- **Penjadwalan Rutin Pagi WITA (`checkMorningRoutine`)**: Setiap hari pukul **06:00 WITA (GMT+8)** via NTP (`pool.ntp.org`), `Pumps-A` memeriksa kondisi tandon secara otomatis (1 kali per hari). Rutin ini dilengkapi **3 lapis interlock** — otomatis ditunda jika sistem sedang dalam status `ERROR_TIMEOUT_REFILL`, ada siklus penyiraman aktif, atau proses *refill* sedang berjalan.

---

### Mekanisme Keamanan (Safety & Fail-Safe)

Keandalan di lapangan dijamin oleh **6 lapisan proteksi** di tingkat *edge*:

| Lapisan Proteksi | Node | Parameter | Cara Kerja |
| :--- | :--- | :--- | :--- |
| **1. Safety Boot Relay** | Pumps-A, B, C | Saat *Power-On / Reset* | Pin relay diset `HIGH` → `OUTPUT_OPEN_DRAIN` → `HIGH` → `OUTPUT` agar relay Active-Low tidak berkedip/aktif sesaat saat ESP32 *booting*. |
| **2. Watchdog Pompa Utama** | Pumps-A & Pumps-B | `MAX_PUMP_TIMEOUT_MS = 180.000 ms` (3 Menit) | Jika koneksi MQTT putus saat pompa/valve menyala dan tidak ada perintah `_OFF` selama 3 menit, semua aktuator dimatikan otomatis + kirim alert `[SAFETY EWS]`. |
| **3. Float Sensor Debouncing** | Pumps-A | `FLOAT_DEBOUNCE_MS = 1.500 ms` | Status pelampung (penuh/kurang) harus stabil minimal 1,5 detik untuk menyaring gelombang/riak air saat pengisian. |
| **4. Calculated Refill Timeout** | Pumps-A | `MAX_REFILL_TIMEOUT_MS = 180.000 ms` (3 Menit) | Dikalibrasi dari kapasitas jerigen 10L & debit bilge pump ~5 L/menit. Jika >3 menit belum penuh (air parit kering / selang lepas / sensor macet), pengisian dihentikan paksa. |
| **5. Dry-Run Interlock** | Pumps-A | `isRefillTimeoutError` | Jika terjadi `ERROR_TIMEOUT_REFILL`, **seluruh perintah `*_ON` ditolak** agar pompa Trifoo tidak menyala dalam kondisi tandon kosong. Pulih otomatis saat tandon penuh atau via `REFILL_RESET` / `ALL_OFF`. |
| **6. Autonomous Fail-Safe Bilge** | Pumps-C | Heartbeat `30 s` & Max-Runtime `180 s` | Jika sinyal ESP-NOW hilang >30 detik **atau** pompa menyala >3 menit tanpa menerima `CMD_PUMP_OFF`, `Pumps-C` mematikan pompa parit secara mandiri (anti-meluap). |

---

### Pemetaan Pin Perangkat Keras (Pinout)

#### A. Node Monitoring Demplot (`node1a`, `node2a`, `node3a`)

| Komponen / Bus | Pin / Sinyal | Node 1A | Node 2A | Node 3A | Keterangan |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **MAX485 (RS485 NPK)** | `RE` & `DE` | `GPIO 4` | `GPIO 4` | `GPIO 4` | Kontrol arah TX (`HIGH`) / RX (`LOW`) |
| **MAX485 (RS485 NPK)** | `RO` (`RX2`) | `GPIO 16` | `GPIO 16` | `GPIO 16` | Serial2 RX (4800 baud, 8N1) |
| **MAX485 (RS485 NPK)** | `DI` (`TX2`) | `GPIO 17` | `GPIO 17` | `GPIO 17` | Serial2 TX (4800 baud, 8N1) |
| **BH1750 (I2C Bus 1)** | `SDA` / `SCL` | `GPIO 21` / `22` | `GPIO 21` / `22` | `GPIO 21` / `22` | `Wire`, mode `CONTINUOUS_HIGH_RES_MODE` |
| **DHT22 (Udara)** | `DATA` | `GPIO 14` | — | — | `INPUT_PULLUP` (Khusus Node 1A) |
| **SHT31 (I2C Bus 2)** | `SDA` / `SCL` | — | `GPIO 25` / `26` | `GPIO 25` / `26` | `TwoWire(1)`, alamat `0x44` (Node 2A & 3A) |
| **Soil Moisture Analog** | `ADC` | `GPIO 34` | `GPIO 34` | `GPIO 34` | Cadangan (`SOIL_DRY=3500`, `SOIL_WET=1200`) |

#### B. Node Kontrol Pompa (`agrimotion-pumps-a`, `pumps-b`, `pumps-c`)

| Node | Nama Konstanta | GPIO | Jenis Aktuator / Sensor | Logika |
| :--- | :--- | :---: | :--- | :--- |
| **Pumps-A** | `PIN_TRIFOO_AIR` | `GPIO 32` | Pompa Master Air Trifoo | Active-Low (`LOW` = ON) |
| **Pumps-A** | `PIN_TRIFOO_D1` | `GPIO 33` | Pompa Booster Trifoo Demplot 1 | Active-Low (`LOW` = ON) |
| **Pumps-A** | `PIN_TRIFOO_D2` | `GPIO 25` | Pompa Booster Trifoo Demplot 2 | Active-Low (`LOW` = ON) |
| **Pumps-A** | `PIN_TRIFOO_D3` | `GPIO 26` | Pompa Booster Trifoo Demplot 3 | Active-Low (`LOW` = ON) |
| **Pumps-A** | `PIN_FLOAT_1` | `GPIO 18` | Float Switch Utama (`INPUT_PULLUP`) | Active-Low (`LOW` = Penuh) |
| **Pumps-A** | `PIN_FLOAT_2` | `GPIO 19` | Float Switch Cadangan (`INPUT_PULLUP`) | Nonaktif (`USE_SINGLE_FLOAT_SENSOR = true`) |
| **Pumps-B** | `PIN_PERI_1` / `PIN_PERI_2` | `GPIO 32` / `33` | Peristaltik Pupuk D1 / Pestisida D1 | Active-Low (`LOW` = ON) |
| **Pumps-B** | `PIN_PERI_3` / `PIN_PERI_4` | `GPIO 25` / `26` | Peristaltik Pupuk D2 / Pestisida D2 | Active-Low (`LOW` = ON) |
| **Pumps-B** | `PIN_PERI_5` / `PIN_PERI_6` | `GPIO 23` / `22` | Peristaltik Pupuk D3 / Pestisida D3 | Active-Low (`LOW` = ON) |
| **Pumps-B** | `PIN_VALVE_1` / `PIN_VALVE_2` | `GPIO 21` / `19` | Solenoid Valve Pupuk+Air D1 / Pesti D1 | Active-Low (`LOW` = Buka) |
| **Pumps-B** | `PIN_VALVE_3` / `PIN_VALVE_4` | `GPIO 4` / `27` | Solenoid Valve Pupuk+Air D2 / Pesti D2 | Active-Low (`LOW` = Buka) |
| **Pumps-B** | `PIN_VALVE_5` / `PIN_VALVE_6` | `GPIO 14` / `12` | Solenoid Valve Pupuk+Air D3 / Pesti D3 | Active-Low (`LOW` = Buka) |
| **Pumps-C** | `PIN_BILGE_PUMP` | `GPIO 32` | Pompa Bilge Parit (`IN1 Relay 5`) | Active-Low (`LOW` = ON) |

---

## :zap: Usage

Bagian ini menjelaskan cara memasang firmware ke masing-masing perangkat ESP32 serta daftar topik dan perintah MQTT yang digunakan untuk mengoperasikan sistem.

### :electric_plug: Installation

1. **Clone repositori ini** ke komputer lokal Anda:
   ```bash
   git clone https://github.com/PPK-Ormawa-BEMFMIPAUNUD/agrimotion-iot.git
   cd agrimotion-iot
   ```

2. **Siapkan Arduino IDE (2.x direkomendasikan)** dan tambahkan **ESP32 Board Manager URL**:
   - Buka `File` → `Preferences` → `Additional Boards Manager URLs`, tambahkan:
     ```text
     https://espressif.github.io/arduino-esp32/package_esp32_index.json
     ```
   - Buka `Tools` → `Board` → `Boards Manager...`, cari **esp32 by Espressif Systems**, lalu klik **Install**.

3. **Install Library yang Dibutuhkan** melalui `Sketch` → `Include Library` → `Manage Libraries...`:
   - `PubSubClient` *(by Nick O'Leary)*
   - `ArduinoJson` *(by Benoit Blanchon — gunakan versi **6.x** karena firmware menggunakan `StaticJsonDocument`)*
   - `BH1750` *(by Christopher Laws)*
   - `DHT sensor library` & `Adafruit Unified Sensor` *(by Adafruit — wajib untuk Node 1A)*
   - `Adafruit SHT31 Library` *(by Adafruit — wajib untuk Node 2A & Node 3A)*

4. **Sesuaikan Konfigurasi Jaringan & Channel Wi-Fi** di masing-masing file `.ino` sebelum *upload*:
   - `ssid` & `password`: Kredensial Access Point lokal lahan.
   - `mqtt_server` & `mqtt_port`: Alamat IP/domain MQTT Broker VPS (default port `1883`).
   - **Khusus `agrimotion-pumps-c.ino`**: Pastikan konstanta `WIFI_CHANNEL` (default `1`) **sama persis** dengan kanal Wi-Fi router/modem yang ditampilkan di Serial Monitor `Node 3A` atau `Pumps-A` (`WiFi.channel()`).

5. **Upload Firmware ke 6 Board ESP32**:
   - Pilih board `ESP32 Dev Module` dan port COM/Serial yang sesuai.
   - Buka dan *upload* masing-masing sketch `.ino` ke board target sesuai perannya.
   - Buka Serial Monitor pada baud rate **`115200`** untuk memverifikasi *booting* sensor, koneksi Wi-Fi, koneksi MQTT, serta nomor channel Wi-Fi.

---

### :package: Commands

Seluruh kontrol operasional dan pemantauan dilakukan melalui **MQTT Broker**.

#### 1. Daftar Topik MQTT

| Topik MQTT | Arah (Node) | Format | Keterangan |
| :--- | :--- | :--- | :--- |
| `agrimotion/device/node-1a/telemetry` | Publish (`node-1a`) | JSON | Telemetri Demplot 1 setiap 10 detik |
| `agrimotion/device/node-2a/telemetry` | Publish (`node-2a`) | JSON | Telemetri Demplot 2 setiap 10 detik |
| `agrimotion/device/node-3a/telemetry` | Publish (`node-3a`) | JSON | Telemetri Demplot 3 setiap 10 detik |
| `agrimotion/device/pumps/cmd` | Subscribe (`esp-a`, `esp-b`) | Plain Text | Perintah kendali penyiraman, dosing, darurat, reset, cek pagi |
| `agrimotion/device/pumps/status` | Publish (`esp-a`, `esp-b`) | Plain Text | Laporan status, peringatan watchdog, interlock, dan auto-refill |
| `agrimotion/device/pumps/refill/cmd` | Publish (`esp-a`) → Sub (`node-3a`) | Plain Text | Jalur relay internal (`CMD_PUMP_ON` / `CMD_PUMP_OFF`) ke `Pumps-C` |

#### 2. Contoh Payload Telemetri JSON

```json
{
  "deviceId": "node-1a",
  "temperature": 29.4,
  "humidity": 76.8,
  "soilMoisture": 48.5,
  "ph": 6.6,
  "nitrogen": 42,
  "phosphorus": 19,
  "potassium": 55,
  "lux": 14320.5
}
```

#### 3. Daftar Perintah Kontrol (`agrimotion/device/pumps/cmd`)

Semua perintah bersifat *case-insensitive* (otomatis di-`trim()` dan di-`toUpperCase()` oleh firmware):

| Kategori | Perintah ON / Trigger | Perintah OFF | Efek pada `Pumps-A` & `Pumps-B` |
| :--- | :--- | :--- | :--- |
| **Demplot 1 — Pupuk** | `D1_PUPUK_ON` | `D1_PUPUK_OFF` | Valve 1 + Trifoo Master & D1 + Peristaltik 1 *(+3s flushing saat OFF)* |
| **Demplot 1 — Pestisida** | `D1_PESTI_ON` | `D1_PESTI_OFF` | Valve 2 + Trifoo Master & D1 + Peristaltik 2 *(+3s flushing saat OFF)* |
| **Demplot 1 — Air Saja** | `D1_AIR_ON` | `D1_AIR_OFF` | Valve 1 + Trifoo Master & D1 *(tanpa peristaltik)* |
| **Demplot 2 — Pupuk** | `D2_PUPUK_ON` | `D2_PUPUK_OFF` | Valve 3 + Trifoo Master & D2 + Peristaltik 3 *(+3s flushing saat OFF)* |
| **Demplot 2 — Pestisida** | `D2_PESTI_ON` | `D2_PESTI_OFF` | Valve 4 + Trifoo Master & D2 + Peristaltik 4 *(+3s flushing saat OFF)* |
| **Demplot 2 — Air Saja** | `D2_AIR_ON` | `D2_AIR_OFF` | Valve 3 + Trifoo Master & D2 *(tanpa peristaltik)* |
| **Demplot 3 — Pupuk** | `D3_PUPUK_ON` | `D3_PUPUK_OFF` | Valve 5 + Trifoo Master & D3 + Peristaltik 5 *(+3s flushing saat OFF)* |
| **Demplot 3 — Pestisida** | `D3_PESTI_ON` | `D3_PESTI_OFF` | Valve 6 + Trifoo Master & D3 + Peristaltik 6 *(+3s flushing saat OFF)* |
| **Demplot 3 — Air Saja** | `D3_AIR_ON` | `D3_AIR_OFF` | Valve 5 + Trifoo Master & D3 *(tanpa peristaltik)* |
| **Darurat (Kill Switch)** | `ALL_OFF` | — | Mematikan **seluruh** pompa & valve segera + reset interlock refill |
| **Reset Interlock Refill** | `REFILL_RESET` atau `RESET_REFILL_ERROR` | — | Menghapus status `ERROR_TIMEOUT_REFILL` & memicu ulang pengecekan refill |
| **Uji Rutin Air Pagi** | `MORNING_CHECK_NOW` atau `CHECK_WATER` | — | Memicu pengecekan level air tandon & auto-refill secara manual |

#### 4. Contoh Pengujian Menggunakan Mosquitto CLI

```bash
# Memantau seluruh telemetri dan status pompa secara real-time
mosquitto_sub -h <MQTT_BROKER_IP> -p 1883 -t "agrimotion/device/#" -v

# Menyalakan penyiraman air saja pada Demplot 1
mosquitto_pub -h <MQTT_BROKER_IP> -p 1883 -t "agrimotion/device/pumps/cmd" -m "D1_AIR_ON"

# Mematikan penyiraman Demplot 1
mosquitto_pub -h <MQTT_BROKER_IP> -p 1883 -t "agrimotion/device/pumps/cmd" -m "D1_AIR_OFF"

# Menguji pengecekan level air tandon secara manual
mosquitto_pub -h <MQTT_BROKER_IP> -p 1883 -t "agrimotion/device/pumps/cmd" -m "CHECK_WATER"

# Emergency Stop seluruh sistem pompa
mosquitto_pub -h <MQTT_BROKER_IP> -p 1883 -t "agrimotion/device/pumps/cmd" -m "ALL_OFF"
```

---

## :wrench: Development

Jika Anda ingin memodifikasi firmware, menambah sensor, atau berkontribusi pada pengembangan AGRI-MOTION IoT, ikuti panduan pengembangan di bawah ini.

### :notebook: Pre-Requisites

- **Arduino IDE** ≥ 2.0 (atau **Arduino CLI** / PlatformIO)
- **ESP32 Arduino Core** (`esp32` by Espressif Systems, v2.x direkomendasikan agar kompatibel dengan callback `esp_now_register_recv_cb` pada `agrimotion-pumps-c.ino`)
- Driver USB-to-Serial untuk board ESP32 (**CP2102** atau **CH340**)
- **MQTT Broker** (mis. Eclipse Mosquitto / EMQX) yang dapat diakses dari jaringan lokal
- **Mosquitto Clients** (`mosquitto_pub` / `mosquitto_sub`) atau **MQTTX** untuk *debugging* topik

### :nut_and_bolt: Development Environment

1. **Unduh repositori dan cek branch aktif**:
   ```bash
   git clone https://github.com/PPK-Ormawa-BEMFMIPAUNUD/agrimotion-iot.git
   cd agrimotion-iot
   git status
   ```

2. **Install dependensi library melalui Arduino CLI (opsional, alternatif GUI)**:
   ```bash
   arduino-cli core update-index
   arduino-cli core install esp32:esp32
   arduino-cli lib install "PubSubClient"
   arduino-cli lib install "ArduinoJson@6.21.5"
   arduino-cli lib install "BH1750"
   arduino-cli lib install "DHT sensor library"
   arduino-cli lib install "Adafruit Unified Sensor"
   arduino-cli lib install "Adafruit SHT31 Library"
   ```

3. **Catatan Kompatibilitas ESP32 Core v3.x**:
   - Pada `agrimotion-pumps-c.ino`, tanda tangan callback `OnDataRecv(const uint8_t * mac, const uint8_t *incomingData, int len)` mengikuti API **ESP32 Core v2.x**. Jika menggunakan **ESP32 Core v3.x**, perbarui parameter pertama menjadi `const esp_now_recv_info_t *info`.

---

### :file_folder: File Structure

```text
agrimotion-iot/
├── agrimotion-demplot1/
│   └── node1a/
│       └── node1a.ino                 # Firmware Demplot 1 (NPK RS485 + BH1750 + DHT22)
├── agrimotion-demplot2/
│   └── node2a/
│       └── node2a.ino                 # Firmware Demplot 2 (NPK RS485 + BH1750 + SHT31)
├── agrimotion-demplot3/
│   └── node3a/
│       └── node3a.ino                 # Firmware Demplot 3 (NPK RS485 + BH1750 + SHT31 + Relay ESP-NOW)
├── agrimotion-pumps/
│   ├── agrimotion-pumps-a/
│   │   └── agrimotion-pumps-a.ino     # Master Pompa Trifoo, Float Sensor, Auto-Refill & NTP Morning Check
│   ├── agrimotion-pumps-b/
│   │   └── agrimotion-pumps-b.ino     # Pengendali 6x Pompa Peristaltik & 6x Solenoid Valve
│   └── agrimotion-pumps-c/
│       └── agrimotion-pumps-c.ino     # Pengendali Pompa Bilge Parit (ESP-NOW Receiver + Dual Fail-Safe)
├── .gitignore                         # Daftar file & artefak build yang diabaikan Git
├── README-Fancy-Template.md           # Template referensi struktur dokumentasi
└── README.md                          # Dokumentasi utama proyek AGRI-MOTION IoT
```

| No | File Name | Client ID / Peran | Details |
| :-: | :--- | :--- | :--- |
| 1 | `agrimotion-demplot1/node1a/node1a.ino` | `agrimotion-node-1a` | Monitoring Demplot 1: NPK 7-in-1 (Modbus RS485), BH1750 (I2C), DHT22 (GPIO 14) |
| 2 | `agrimotion-demplot2/node2a/node2a.ino` | `agrimotion-node-2a` | Monitoring Demplot 2: NPK 7-in-1 (Modbus RS485), BH1750 (I2C Bus 1), SHT31 (I2C Bus 2) |
| 3 | `agrimotion-demplot3/node3a/node3a.ino` | `agrimotion-node-3a` | Monitoring Demplot 3 + Jembatan Relay MQTT (`pumps/refill/cmd`) ke ESP-NOW Broadcast |
| 4 | `agrimotion-pumps/agrimotion-pumps-a/agrimotion-pumps-a.ino` | `agrimotion-esp-a` | Kontrol 4 Pompa Trifoo, sensor pelampung + debouncing, auto-refill, jadwal 06:00 WITA (NTP), watchdog & interlock |
| 5 | `agrimotion-pumps/agrimotion-pumps-b/agrimotion-pumps-b.ino` | `agrimotion-esp-b` | Kontrol 6 Pompa Peristaltik + 6 Solenoid Valve, sekuens dosing/flushing, watchdog 3 menit |
| 6 | `agrimotion-pumps/agrimotion-pumps-c/agrimotion-pumps-c.ino` | `ESP-NOW Only` | Kontrol Bilge Pump parit via ESP-NOW (Channel 1), *fail-safe* heartbeat 30 detik & *max-runtime* 3 menit |

---

### :hammer: Build

Untuk memverifikasi kompilasi seluruh sketch secara cepat menggunakan **Arduino CLI** (atau gunakan tombol **Verify ✓** di Arduino IDE):

```bash
# Kompilasi Node Monitoring Demplot
arduino-cli compile --fqbn esp32:esp32:esp32 agrimotion-demplot1/node1a
arduino-cli compile --fqbn esp32:esp32:esp32 agrimotion-demplot2/node2a
arduino-cli compile --fqbn esp32:esp32:esp32 agrimotion-demplot3/node3a

# Kompilasi Node Kontrol Pompa
arduino-cli compile --fqbn esp32:esp32:esp32 agrimotion-pumps/agrimotion-pumps-a
arduino-cli compile --fqbn esp32:esp32:esp32 agrimotion-pumps/agrimotion-pumps-b
arduino-cli compile --fqbn esp32:esp32:esp32 agrimotion-pumps/agrimotion-pumps-c
```

---

### :rocket: Deployment

Prosedur *deployment* ke lapangan (*field commissioning*) agar seluruh node terhubung tanpa kendala:

1. **Kunci Channel Wi-Fi Router/Modem Lahan**:
   - Atur pengaturan Wi-Fi router `"AGRI-MOTION"` ke kanal statis (misalnya **Channel 1**, hindari mode *Auto Channel*).
   - Hal ini **wajib** dilakukan karena `Pumps-C` bekerja menggunakan ESP-NOW pada kanal tetap (`WIFI_CHANNEL`).
2. **Flash & Verifikasi Node Monitoring (`node-1a`, `node-2a`, `node-3a`)**:
   - Pastikan setiap board memakai `mqtt_client_id` dan `deviceId` yang unik.
   - Cek Serial Monitor (`115200 baud`): pastikan BH1750, DHT22/SHT31, dan respon Modbus NPK tidak menampilkan *Timeout*, serta payload JSON muncul di MQTT Broker.
   - Pada `node-3a`, catat log `[Node-3A] WiFi Channel Terkunci: X` dan pastikan *subscribed* ke `agrimotion/device/pumps/refill/cmd`.
3. **Flash & Verifikasi `Pumps-C` (Pos Parit)**:
   - Pastikan `WIFI_CHANNEL` di `agrimotion-pumps-c.ino` sama dengan channel yang tercatat pada langkah 2.
   - Uji jarak jangkauan ESP-NOW dari posisi `node-3a` ke `Pumps-C`.
4. **Flash & Verifikasi `Pumps-A` dan `Pumps-B` (Pos Pompa Utama)**:
   - Cek polaritas *float switch* pada `GPIO 18` (`LOW` saat pelampung naik/penuh).
   - Pastikan akses internet tersedia pada router lahan agar sinkronisasi waktu **NTP (`pool.ntp.org`, GMT+8 WITA)** berhasil.
   - Lakukan uji kering (*dry-test* relay tanpa beban air) untuk `D1_AIR_ON/OFF`, `D1_PUPUK_ON/OFF`, `CHECK_WATER`, dan `ALL_OFF` sebelum mengaktifkan suplai daya pompa sebenarnya.

---

## :cherry_blossom: Community

Proyek ini dikembangkan dalam kerangka program pengabdian masyarakat **PPK Ormawa BEM FMIPA Universitas Udayana**. Diskusi teknis, pelaporan kendala lapangan, dan pengembangan lanjutan dikelola melalui repositori GitHub resmi organisasi.

### :fire: Contribution

Kontribusi dari anggota tim maupun komunitas sangat terbuka dan diapresiasi. Berikut hal-hal yang dapat Anda lakukan:

1. **Report a bug** <br>
   Jika menemukan anomali sensor, masalah koneksi MQTT/ESP-NOW, atau bug pada logika pompa, silakan buat laporan melalui [GitHub Issues](https://github.com/PPK-Ormawa-BEMFMIPAUNUD/agrimotion-iot/issues).

2. **Request a feature** <br>
   Usulkan fitur baru (misalnya OTA Update, dukungan sensor EC/suhu tanah pada payload JSON, atau kalibrasi jarak jauh via MQTT) melalui [GitHub Issues](https://github.com/PPK-Ormawa-BEMFMIPAUNUD/agrimotion-iot/issues).

3. **Create a pull request** <br>
   Pilih *issue* yang terbuka, lakukan perbaikan pada branch fitur, dan ajukan [Pull Request](https://github.com/PPK-Ormawa-BEMFMIPAUNUD/agrimotion-iot/pulls).

> Jika Anda baru mengenal kontribusi *open-source*, pelajari panduannya di [An Introduction to Open Source](https://www.digitalocean.com/community/tutorial_series/an-introduction-to-open-source) dan [How to Create a Pull Request on GitHub](https://www.digitalocean.com/community/tutorials/how-to-create-a-pull-request-on-github).

---

### :cactus: Branches

Pengembangan repositori ini menggunakan alur kerja berbasis fitur (*feature-branch workflow*):

1. **`main`** adalah branch utama (*production-ready*) yang berisi firmware teruji untuk lapangan.
2. **Branch fitur (`feat/<nama-fitur>`)** digunakan untuk pengembangan fitur baru atau perbaikan (contoh pada repositori ini: `feat/safety-watchdog-sensor-fixes`).

**Langkah bekerja dengan branch fitur:**
1. Buat branch baru dari `main` dengan prefiks `feat/`, `fix/`, atau `refactor/` (misalnya `feat/ota-firmware-update`).
2. Lakukan pengujian kompilasi dan uji *hardware* pada board target.
3. Buat Pull Request ke `main` dengan deskripsi perubahan dan hasil log Serial Monitor.

---

### :exclamation: Guideline

- **Keamanan Relay (Active-Low)**: Selalu pertahankan urutan *Safety Boot* (`HIGH` → `OUTPUT_OPEN_DRAIN` → `HIGH` → `OUTPUT`) pada seluruh pin relay agar aktuator tidak menyala saat *reboot*.
- **Non-Blocking Loop**: Hindari penggunaan `delay()` panjang di dalam `loop()` utama (kecuali sekuens kritikal pendek yang terkendali) agar *watchdog*, *heartbeat* MQTT, dan *debouncing* sensor tetap responsif.
- **Konvensi Commit**: Gunakan format *Conventional Commits* (`feat:`, `fix:`, `refactor:`, `docs:`), sesuai riwayat commit repositori.
- **Keamanan Kredensial**: Hindari menaruh kata sandi Wi-Fi atau kredensial broker produksi yang sensitif secara terbuka apabila repositori dipublikasikan secara umum; pertimbangkan pemisahan file `secrets.h` (dan daftarkan di `.gitignore`).
- **Sinkronisasi Timing Pumps-A & Pumps-B**: Setiap perubahan durasi *valve open* (`800 ms` / `1600 ms`) atau *pipe flushing* (`3000 ms` / `3800 ms`) wajib disesuaikan secara berpasangan di `agrimotion-pumps-a.ino` dan `agrimotion-pumps-b.ino`.

---

## :question: FAQ

<details>
<summary><strong>1. Mengapa Pumps-C tidak langsung terhubung ke Wi-Fi dan MQTT seperti node lainnya?</strong></summary>

Karena `Pumps-C` mengendalikan pompa parit (*bilge pump*) yang letaknya di sumber air jauh dari router Wi-Fi lahan. Protokol **ESP-NOW** memiliki jangkauan lebih baik dan latensi rendah tanpa perlu terhubung ke Access Point, dengan `Node 3A` berperan sebagai jembatan (*relay*) dari MQTT Broker ke `Pumps-C`.
</details>

<details>
<summary><strong>2. Mengapa Pumps-C tidak merespons sinyal dari Node 3A / Pumps-A?</strong></summary>

Penyebab paling umum adalah **ketidakcocokan kanal Wi-Fi (*Wi-Fi Channel mismatch*)**. ESP-NOW hanya dapat berkomunikasi pada kanal yang sama. Periksa output Serial Monitor `Node 3A` atau `Pumps-A` (`WiFi.channel()`), pastikan router tidak menggunakan *Auto Channel*, lalu samakan konstanta `WIFI_CHANNEL` di `agrimotion-pumps-c.ino`.
</details>

<details>
<summary><strong>3. Mengapa seluruh perintah penyiraman (`*_ON`) tiba-tiba ditolak oleh Pumps-A?</strong></summary>

Artinya **Interlock `ERROR_TIMEOUT_REFILL`** sedang aktif karena proses pengisian jerigen 10L sebelumnya melebihi batas 3 menit tanpa mencapai status penuh (kemungkinan air parit habis, pompa bilge terhambat, atau *float sensor* bermasalah). Periksa sumber air & pelampung, lalu kirim perintah `REFILL_RESET` (atau `ALL_OFF`) ke topik `agrimotion/device/pumps/cmd` untuk memulihkan sistem.
</details>

<details>
<summary><strong>4. Mengapa Node 1A menggunakan DHT22 sedangkan Node 2A dan 3A menggunakan SHT31?</strong></summary>

Hal ini menyesuaikan ketersediaan modul sensor udara di masing-masing demplot lapangan. Pada Node 2A dan 3A, sensor SHT31 dipisahkan ke **I2C Bus 2 (`TwoWire(1)` di GPIO 25 & 26)** agar tidak bentrok atau mengganggu pembacaan sensor cahaya BH1750 pada I2C Bus 1 (`GPIO 21 & 22`).
</details>

<details>
<summary><strong>5. Mengapa sensor NPK RS485 menampilkan pesan Timeout?</strong></summary>

Periksa empat hal utama: (1) pastikan catu daya sensor NPK sesuai spesifikasi (umumnya 5V–12V DC dengan **GND terhubung bersama/common ground** ke ESP32), (2) cek kabel A/B RS485 agar tidak terbalik, (3) pastikan pin `RO→GPIO16`, `DI→GPIO17`, `RE+DE→GPIO4`, dan (4) pastikan *baud rate* sensor memang `4800 bps` dengan alamat slave `0x01`.
</details>

---

## :page_facing_up: Resources

- [Espressif ESP32 Arduino Core Documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
- [ESP-NOW Protocol Reference — Espressif](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/network/esp_now.html)
- [PubSubClient MQTT Library Documentation](https://pubsubclient.knolleary.net/)
- [ArduinoJson v6 Documentation](https://arduinojson.org/v6/doc/)
- [BH1750 Digital Light Sensor Library](https://github.com/claws/BH1750)
- [Adafruit SHT31 Library](https://github.com/adafruit/Adafruit_SHT31) & [Adafruit DHT Sensor Library](https://github.com/adafruit/DHT-sensor-library)
- [Modbus RTU Protocol Specification](https://modbus.org/specs.php)

---

## :camera: Gallery

> *Dokumentasi foto perangkat keras, panel kontrol pompa, instalasi sensor di Demplot 1–3, dan diagram skematik wiring dapat ditambahkan di folder `assets/` dan ditampilkan pada bagian ini.*

<!-- Contoh penambahan gambar:
| Panel Kontrol Pompa (Pumps A & B) | Node Sensor Demplot (NPK + BH1750 + SHT31) |
| :---: | :---: |
| ![Panel Pompa](assets/panel-pompa.jpg) | ![Node Sensor](assets/node-sensor.jpg) |
-->

---

## :star2: Credit/Acknowledgment

Proyek ini dikembangkan dan dipelihara oleh:

- **Tim PPK Ormawa BEM FMIPA Universitas Udayana (AGRI-MOTION 2026)**
- **Atha FajriPutra** — *IoT Firmware Architecture & Development*
- Seluruh anggota tim lapangan, mitra petani demplot, serta dosen pembimbing PPK Ormawa BEM FMIPA UNUD.

---

## :lock: License

Repositori ini dikembangkan untuk keperluan program **PPK Ormawa BEM FMIPA Universitas Udayana — AGRI-MOTION**. Silakan hubungi pengelola repositori atau tambahkan file `LICENSE` (misalnya [MIT License](https://opensource.org/licenses/MIT)) sesuai kebijakan distribusi proyek.
