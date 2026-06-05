# Flood Early Warning System (FEWS) Using ESP32

## Deskripsi

Flood Early Warning System (FEWS) merupakan sistem peringatan dini banjir sederhana berbasis ESP32 yang memanfaatkan Water Level Sensor dan Rain Drop Sensor untuk memantau kondisi lingkungan secara real-time.

Sistem akan memberikan informasi mengenai kondisi hujan dan ketinggian air melalui Serial Monitor. Selain itu, LED dan buzzer digunakan sebagai indikator visual dan alarm ketika terdeteksi potensi banjir.

---

## Komponen yang Digunakan

### Hardware

* ESP32 Dev Module
* Water Level Sensor
* Rain Drop Sensor Module
* Active Buzzer
* LED Merah
* Kabel Jumper
* Breadboard (Opsional)
* USB Cable

### Software

* Arduino IDE
* ESP32 Board Package by Espressif Systems

---

## Library dan Board yang Dibutuhkan

Proyek ini tidak memerlukan library tambahan.

Namun, pengguna harus menginstal board ESP32 pada Arduino IDE:

1. Buka Arduino IDE.
2. Pilih **File > Preferences**.
3. Pada kolom **Additional Boards Manager URLs**, tambahkan:

```text
https://espressif.github.io/arduino-esp32/package_esp32_index.json
```

4. Pilih **Tools > Board > Boards Manager**.
5. Cari **ESP32 by Espressif Systems**.
6. Klik Install.

Board yang digunakan:

```text
ESP32 Dev Module
```

---

## Konfigurasi Pin

| Komponen                 | Pin ESP32 |
| ------------------------ | --------- |
| Rain Drop Sensor (DO)    | GPIO34    |
| Water Level Sensor (SIG) | GPIO35    |
| LED Merah                | GPIO26    |
| Buzzer                   | GPIO25    |

### Wiring Rain Drop Sensor

| Rain Drop Sensor | ESP32           |
| ---------------- | --------------- |
| VCC              | 3.3V            |
| GND              | GND             |
| DO               | GPIO34          |
| AO               | Tidak digunakan |

### Wiring Water Level Sensor

| Water Level Sensor | ESP32  |
| ------------------ | ------ |
| S / SIG            | GPIO35 |
| VCC                | VIN    |
| GND                | GND    |

### Wiring LED

| LED        | ESP32  |
| ---------- | ------ |
| Anoda (+)  | GPIO26 |
| Katoda (-) | GND    |

### Wiring Buzzer

| Buzzer      | ESP32  |
| ----------- | ------ |
| Positif (+) | GPIO25 |
| Negatif (-) | GND    |

---

## Cara Kerja Sistem

### Rain Drop Sensor

Rain Drop Sensor digunakan untuk mendeteksi adanya hujan.

Kondisi:

* Hujan terdeteksi → LED menyala.
* Tidak hujan → LED mati.

Status cuaca ditampilkan pada Serial Monitor.

Contoh:

```text
STATUS CUACA : HUJAN
```

atau

```text
STATUS CUACA : TIDAK HUJAN
```

---

### Water Level Sensor

Water Level Sensor digunakan untuk mengukur ketinggian air.

Kategori kondisi:

| Kondisi       | Nilai Sensor |
| ------------- | ------------ |
| Aman          | < 2200       |
| Waspada       | ≥ 2200       |
| Bahaya        | ≥ 2300       |
| Bahaya Tinggi | ≥ 2400       |

Ketika kondisi Waspada, Bahaya, atau Bahaya Tinggi:

* LED menyala.
* Buzzer aktif.
* Pesan peringatan ditampilkan pada Serial Monitor.

Contoh:

```text
!!! WASPADA BANJIR (50%) !!!
```

```text
!!! BAHAYA BANJIR (75%) !!!
```

```text
!!! BAHAYA TINGGI (100%) !!!
```

---

## Output Sistem

* Monitoring kondisi hujan.
* Monitoring ketinggian air.
* LED sebagai indikator visual.
* Buzzer sebagai alarm peringatan.
* Informasi kondisi ditampilkan pada Serial Monitor Arduino IDE.

---

## Cara Menjalankan Program

1. Hubungkan ESP32 ke komputer menggunakan kabel USB.
2. Buka file `.ino` pada Arduino IDE.
3. Pilih Board:

```text
ESP32 Dev Module
```

4. Pilih Port yang sesuai.
5. Klik Upload.
6. Buka Serial Monitor.
7. Atur baud rate:

```text
115200
```

8. Amati perubahan nilai sensor dan status sistem.

---

## Pengembangan Selanjutnya

* Integrasi IoT menggunakan WiFi ESP32.
* Monitoring melalui aplikasi mobile.
* Penyimpanan data pada database.
* Notifikasi otomatis melalui Telegram atau Blynk.
* Dashboard monitoring berbasis web.
