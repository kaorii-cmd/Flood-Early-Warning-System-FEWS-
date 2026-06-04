# Flood Detection System Using ESP32

## Deskripsi

Proyek ini merupakan sistem deteksi banjir sederhana berbasis ESP32 yang memanfaatkan Water Level Sensor dan Rain Drop Sensor untuk memantau kondisi lingkungan.

Sistem akan memberikan peringatan ketika ketinggian air mencapai batas tertentu serta mendeteksi kondisi hujan secara real-time.

## Komponen yang Digunakan

* ESP32 Dev Module
* Water Level Sensor
* Rain Drop Sensor Module
* Active Buzzer
* LED Merah
* Kabel Jumper
* USB Cable

## Cara Kerja

### Rain Drop Sensor

* Mendeteksi adanya hujan.
* Jika hujan terdeteksi:

  * LED menyala.
  * Status "HUJAN" ditampilkan pada Serial Monitor.

### Water Level Sensor

Sistem membagi kondisi ketinggian air menjadi beberapa level:

| Kondisi       | Nilai Sensor |
| ------------- | ------------ |
| Aman          | < 2200       |
| Waspada       | ≥ 2200       |
| Bahaya        | ≥ 2300       |
| Bahaya Tinggi | ≥ 2400       |

Saat kondisi Waspada, Bahaya, atau Bahaya Tinggi:

* LED menyala.
* Buzzer aktif.
* Status peringatan ditampilkan pada Serial Monitor.

## Konfigurasi Pin

| Komponen              | ESP32  |
| --------------------- | ------ |
| Rain Drop Sensor (DO) | GPIO34 |
| Water Level Sensor    | GPIO35 |
| LED                   | GPIO26 |
| Buzzer                | GPIO25 |

## Output Sistem

* Monitoring kondisi hujan.
* Monitoring ketinggian air.
* Indikator visual menggunakan LED.
* Alarm peringatan menggunakan buzzer.
* Informasi kondisi ditampilkan pada Serial Monitor Arduino IDE.

## Pengembangan Selanjutnya

* Integrasi IoT menggunakan WiFi ESP32.
* Monitoring melalui website atau aplikasi mobile.
* Notifikasi otomatis ketika terjadi potensi banjir.
