Muhammad Annur Akbar    (2309106110)
Erza Nadifa             (2309106093)
Najwan Wi’am Asroshan   (2309106107)
Nelsi                   (2309106120)

Judul studi kasus "Rancang Bangun Sistem Bendungan Pintar Berbasis Sensor Ketinggian Air dan Kendali Pintu Otomatis"

Deskripsi Program ini merupakan sistem monitoring dan kontrol ketinggian air berbasis ESP32 yang terhubung ke MQTT (broker.emqx.io).
Sensor air membaca ketinggian, lalu sistem menentukan status Aman, Waspada, atau Bahaya.
Dalam mode otomatis, servo akan membuka pintu air sesuai level (0°, 90°, 180°) dan buzzer menyala sebagai alarm saat kondisi bahaya. 
Dalam mode manual, pengguna dapat mengontrol servo dan buzzer dari aplikasi (Kodular) melalui MQTT.
Data seperti nilai sensor, status, posisi servo, buzzer, dan mode dikirim secara berkala ke aplikasi untuk monitoring real-time.

Pembagian Tugas : Akbar,Nelsi = Merakit  Wiam = Blok Kodular Kode, Ersa, Akbar, Nelsi = Desain Kodular.

Komponen yang Digunakan : 1 water sensor, kabel water servo 3, 1 esp32, kabel buzzer 2, serfo 1.

Board Schematic Sensor MQ VCC:

ESP32 – Servo & Buzzer

ESP32 5V → VCC Servo
ESP32 GND → GND Servo
ESP32 GPIO 13 → Signal Servo
ESP32 GPIO 26 → (+) Buzzer
ESP32 GND → (–) Buzzer

ESP32 – Sensor Ketinggian Air (Analog)

ESP32 3.3V → VCC Sensor
ESP32 GND → GND Sensor
ESP32 GPIO 35 → AO Sensor (Analog Output)
