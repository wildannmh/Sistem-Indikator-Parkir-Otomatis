# Sistem Parkir Otomatis Berbasis Arduino

## Deskripsi Proyek

**Sistem Parkir Otomatis Berbasis Arduino** adalah sistem manajemen parkir cerdas yang dirancang untuk mengotomatisasi proses kendaraan masuk dan keluar area parkir menggunakan sensor ultrasonik, motor servo, LCD I2C, LED indikator, buzzer, dan sensor cahaya (LDR).

Proyek ini merupakan implementasi nyata (real hardware) dari simulasi Tinkercad yang telah dikembangkan sebelumnya. Sistem mampu mendeteksi kendaraan secara otomatis, menghitung kapasitas slot parkir secara real-time, mengontrol palang otomatis, serta menyediakan mode darurat untuk evakuasi.

---

## Fitur Utama

- Deteksi kendaraan otomatis menggunakan sensor ultrasonik HC-SR04
- Sistem palang otomatis menggunakan motor servo
- Monitoring jumlah slot parkir secara real-time pada LCD I2C
- Indikator LED hijau dan merah
- Mode darurat dengan sirine buzzer dan palang terbuka otomatis
- Lampu otomatis berbasis sensor cahaya (LDR)
- Kontrol manual palang menggunakan push button
- Update slot parkir manual melalui Serial Monitor
- Sistem interrupt untuk tombol darurat
- Penutupan palang otomatis berbasis timer

---

# Dokumentasi Proyek

## Link Simulasi Tinkercad

https://www.tinkercad.com/things/dYwf132GiWC-sistem-indikator-kapasitas-parkir-otomatis?sharecode=lcrc7gmavFSwcXQfQI9msCLo-CvpQElX4j-LYubi71M

## Link Video Demonstrasi

https://youtu.be/kXOhVmy5K78

---

# Spesifikasi Hardware

| Komponen | Jumlah | Fungsi |
|---|---|---|
| Arduino Uno | 1 | Mikrokontroler utama |
| Sensor Ultrasonik HC-SR04 | 2 | Deteksi kendaraan masuk & keluar |
| Servo SG90 | 2 | Penggerak palang otomatis |
| LCD 16x2 I2C | 1 | Menampilkan status parkir |
| LED Hijau | 1 | Indikator slot tersedia |
| LED Merah | 1 | Indikator parkir penuh/darurat |
| Buzzer 5V | 1 | Alarm sirine mode darurat |
| Sensor LDR | 1 | Sensor cahaya otomatis |
| Push Button | 3 | Kontrol manual & darurat |
| Lampu LED | 1 | Lampu otomatis area parkir |

---

# Konfigurasi Pin Arduino

## Sensor Ultrasonik

| Fungsi | Pin |
|---|---|
| Trigger Masuk | 4 |
| Echo Masuk | 5 |
| Trigger Keluar | 6 |
| Echo Keluar | 7 |

---

## Servo

| Servo | Pin |
|---|---|
| Servo Palang Masuk | 9 |
| Servo Palang Keluar | 10 |

---

## LED dan Buzzer

| Komponen | Pin |
|---|---|
| LED Hijau | 8 |
| LED Merah | 11 |
| Buzzer | 12 |

---

## Sensor dan Tombol

| Komponen | Pin |
|---|---|
| LDR | A0 |
| Tombol Masuk | A1 |
| Tombol Keluar | A2 |
| Tombol Darurat | 2 |

---

## Lampu Otomatis

| Komponen | Pin |
|---|---|
| Lampu PWM | 3 |

---

# Library yang Digunakan

## 1. Wire.h

```cpp
#include <Wire.h>
```

Digunakan untuk komunikasi I2C antara Arduino dan LCD I2C.

---

## 2. LiquidCrystal_I2C.h

```cpp
#include <LiquidCrystal_I2C.h>
```

Digunakan untuk mengontrol tampilan LCD 16x2 berbasis I2C.

Fitur yang digunakan:

- `lcd.init()`
- `lcd.backlight()`
- `lcd.clear()`
- `lcd.setCursor()`
- `lcd.print()`

---

## 3. Servo.h

```cpp
#include <Servo.h>
```

Digunakan untuk mengontrol motor servo sebagai palang otomatis.

Fitur yang digunakan:

- `servo.attach(pin)`
- `servo.write(sudut)`

---

# Cara Kerja Sistem

## 1. Deteksi Kendaraan Masuk

- Sensor ultrasonik mendeteksi kendaraan pada gerbang masuk
- Jika jarak kendaraan kurang dari 3 cm dan slot masih tersedia:
  - Servo palang masuk terbuka
  - Slot parkir berkurang 1
  - LCD diperbarui
  - Palang otomatis tertutup setelah 3 detik

---

## 2. Deteksi Kendaraan Keluar

- Sensor ultrasonik mendeteksi kendaraan pada gerbang keluar
- Jika kendaraan keluar:
  - Servo palang keluar terbuka
  - Slot parkir bertambah 1
  - LCD diperbarui
  - Palang tertutup otomatis setelah 3 detik

---

## 3. Indikator Slot Parkir

### LED Hijau

Menyala saat slot parkir masih tersedia.

### LED Merah

Menyala saat parkir penuh.

### LCD I2C

Menampilkan:

```text
Slot: 5
SILAHKAN MASUK
```

Saat penuh:

```text
Slot: 0
PARKIR PENUH
```

---

# Mode Darurat

Mode darurat diaktifkan menggunakan tombol interrupt pada pin 2.

## Saat Mode Darurat Aktif

- Palang masuk dan keluar terbuka otomatis
- LED merah berkedip
- Buzzer mengeluarkan sirine
- LCD menampilkan:

```text
MODE DARURAT
EVAKUASI KELUAR
```

- Sistem normal dihentikan sementara

## Saat Mode Darurat Dimatikan

- Palang kembali tertutup
- Buzzer berhenti
- Slot direset ke kapasitas maksimal
- Sistem kembali normal

---

# Lampu Otomatis Berbasis LDR

Sensor LDR digunakan untuk mendeteksi intensitas cahaya.

## Kondisi:

| Kondisi Cahaya | Lampu |
|---|---|
| Gelap (nilai < 150) | Menyala |
| Terang | Mati |

Lampu dikontrol menggunakan PWM pada pin 3.

---

# Kontrol Manual Palang

## Tombol Masuk (A1)

- Tekan sekali → Palang masuk terbuka
- Tekan lagi → Palang masuk tertutup

## Tombol Keluar (A2)

- Tekan sekali → Palang keluar terbuka
- Tekan lagi → Palang keluar tertutup

---

# Update Slot Manual via Serial Monitor

Sistem mendukung kontrol jumlah slot melalui Serial Monitor.

## Baud Rate

```text
9600
```

## Perintah Serial

| Perintah | Fungsi |
|---|---|
| `+` | Menambah slot |
| `-` | Mengurangi slot |
| `r` | Reset slot |

Contoh:

```text
+
```

Output:

```text
Slot ditambah manual (+1)
Slot saat ini: 4
```

---

# Penjelasan Fungsi Utama

## Fungsi `darurat()`

```cpp
void darurat(){
  modeDarurat = !modeDarurat;
}
```

Fungsi interrupt untuk mengaktifkan atau menonaktifkan mode darurat.

---

## Fungsi `tampilkanStatus()`

Digunakan untuk memperbarui tampilan LCD berdasarkan jumlah slot parkir.

---

## Fungsi `bacaJarak()`

Digunakan untuk membaca jarak dari sensor ultrasonik.

Rumus perhitungan:

```text
Jarak = (Durasi × 0.034) / 2
```

---

# Alur Sistem

```text
START
  |
  v
Inisialisasi Sistem
  |
  v
Cek Mode Darurat?
  |
  +-- YA --> Aktifkan Sirine + Buka Palang
  |
  +-- TIDAK --> Cek Sensor Ultrasonik
                      |
                      +-- Mobil Masuk --> Slot--
                      |
                      +-- Mobil Keluar --> Slot++
                      |
                      v
                Update LCD & LED
                      |
                      v
                    LOOP
```

---

# Cara Penggunaan

## 1. Persiapan

- Hubungkan seluruh komponen sesuai wiring
- Sambungkan Arduino ke laptop menggunakan kabel USB
- Upload program menggunakan Arduino IDE

---

## 2. Menjalankan Sistem

Setelah sistem menyala:

- LCD akan menampilkan jumlah slot tersedia
- LED hijau menyala jika slot tersedia
- Sistem siap mendeteksi kendaraan

---

## 3. Simulasi Kendaraan Masuk

Dekatkan objek ke sensor masuk:

- Palang terbuka otomatis
- Slot berkurang
- LCD diperbarui

---

## 4. Simulasi Kendaraan Keluar

Dekatkan objek ke sensor keluar:

- Palang keluar terbuka
- Slot bertambah
- LCD diperbarui

---

## 5. Aktivasi Darurat

Tekan tombol darurat:

- Sistem masuk mode evakuasi
- Sirine aktif
- Semua palang terbuka

Tekan kembali untuk menonaktifkan mode darurat.

---

# Keunggulan Sistem

- Otomatis dan real-time
- Hemat energi dengan lampu otomatis
- Memiliki sistem keamanan darurat
- Dapat dikontrol manual
- Mudah dikembangkan lebih lanjut
- Monitoring kapasitas parkir secara langsung

---

# Pengembangan Selanjutnya

Beberapa pengembangan yang dapat ditambahkan:

- Integrasi IoT menggunakan ESP32/NodeMCU
- Monitoring parkir berbasis web/mobile
- RFID atau kartu akses otomatis
- Kamera pendeteksi plat nomor
- Database kendaraan
- Sistem pembayaran parkir otomatis

---

# Tim Pengembang

Proyek Sistem Parkir Otomatis Berbasis Arduino

Dikembangkan sebagai implementasi sistem embedded dan otomasi parkir menggunakan mikrokontroler Arduino.

---

# Lisensi

Project ini dibuat untuk kebutuhan pembelajaran, penelitian, dan pengembangan sistem embedded berbasis Arduino.