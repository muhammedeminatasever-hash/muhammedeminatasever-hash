# Muhammet Emin Atasever

**Elektrik-Elektronik Mühendisliği Öğrencisi | Gömülü Sistemler**

Bursa Uludağ Üniversitesi Elektrik-Elektronik Mühendisliği 2. sınıf öğrencisiyim. STM32 (ARM Cortex-M) ekosisteminde C diliyle çalışıyor, çevre birimlerinin çalışma prensiplerini öğrenmeye ve küçük projelerle pekiştirmeye çalışıyorum. Savunma sanayii ve otomotiv alanlarında gömülü sistemler üzerine çalışmak istiyorum.

---

## Teknik Yetkinlikler

### Diller ve Araçlar

![C](https://img.shields.io/badge/C-00599C?style=flat-square\&logo=c\&logoColor=white)
![STM32CubeIDE](https://img.shields.io/badge/STM32CubeIDE-03234B?style=flat-square\&logo=stmicroelectronics\&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square\&logo=github\&logoColor=white)

Gömülü C: pointer, bit işlemleri ve bellek haritası temelleri.

### Mikrodenetleyiciler

![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square\&logo=stmicroelectronics\&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square\&logo=espressif\&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square\&logo=arduino\&logoColor=white)

| Aile     | Kartlar / Modeller |
| -------- | ------------------ |
| STM32 F0 | STM32F072RB        |
| STM32 F1 | STM32F103C8T6      |
| STM32 F4 | STM32F446RE        |
| Diğer    | ESP32, Arduino     |


### Haberleşme Protokolleri

| Protokol         | Deneyim                                                                      |
| ---------------- | ---------------------------------------------------------------------------- |
| **UART / USART** | Master-Slave uygulamaları, kesme tabanlı RX, hata bayrakları (ORE, NE, FE)   |
| **CAN-BUS**      | 11-bit ID, donanımsal maske filtresi, TJA1051 fiziksel katmanı               |
| **SPI**          | BNO085 IMU sürücü projesinde uygulama                                        |
| **I2C**          | Teorik bilgi                                                                 |

---

## Seçili Çalışmalar

**CAN-BUS Röle Kontrol Düğümü** — `STM32F103C8T6`

CAN üzerinden gelen bir mesajla dört yükü kontrol eden bir slave düğüm geliştirdim. Projede donanımsal maske filtresi, eksik veri durumunda mevcut durumu koruyan veri ayrıştırma mantığı ve Sleep modundan CAN kesmesiyle uyanma uyguladım.

**Master-Slave Servo Kontrolü ve Telemetri** — `STM32F446RE` + `STM32F072RB`

Analog veriyi 12-bit ADC ile okuyup UART üzerinden ikinci mikrodenetleyiciye aktaran, alıcı tarafta 50 Hz donanımsal PWM ile servo süren bir sistem geliştirdim. Kesme tabanlı veri alımı ve hata callback'leri kullandım.

**BNO085 IMU Sürücüsü** — `STM32F446RE`

BNO085 IMU sensörünü SPI2 üzerinden CEVA SH-2 kütüphanesiyle okuyan bir sürücü yazdım. İvme, jiroskop ve yönelim verisini 100 Hz'de senkron toplayıp STM32CubeIDE Live Expressions üzerinden doğruladım. Kapsam sensör okuma katmanıyla sınırlıdır.

**TEKNOFEST Robotaksi — OTAGG**

Takımın Gömülü Sistemler ekibinde yer alıyorum. Takımımız yarışmada finale kalmıştır.

---

## Eğitim ve Sertifikalar

* **Bursa Uludağ Üniversitesi** — Elektrik ve Elektronik Mühendisliği (Lisans), 2025–2029 (Beklenen)
* **STM32 ile İleri Seviye Gömülü Yazılım Geliştirme** — BTK Akademi, Ağustos 2026
* **EF SET İngilizce Sertifikası** — B2 Upper Intermediate, Şubat 2026

---

## İletişim ve Bağlantılar

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge\&logo=linkedin\&logoColor=white)](https://www.linkedin.com/in/muhammeteminatasever)

[![Gmail](https://img.shields.io/badge/E--posta-D14836?style=for-the-badge\&logo=gmail\&logoColor=white)](mailto:muhammedeminatasever@gmail.com)

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge\&logo=github\&logoColor=white)](https://github.com/muhammedeminatasever-hash)

**Konum:** Bursa, Türkiye
