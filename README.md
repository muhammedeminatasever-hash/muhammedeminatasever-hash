# Muhammet Emin Atasever

**Elektrik-Elektronik Mühendisliği Öğrencisi | Gömülü Sistemler**

Bursa Uludağ Üniversitesi Elektrik-Elektronik Mühendisliği 2. sınıf öğrencisiyim. STM32 (ARM Cortex-M) ekosisteminde C diliyle çalışıyor, çevre birimlerinin çalışma prensiplerini öğrenmeye ve projelerle pekiştirmeye çalışıyorum. Savunma sanayii ve otomotiv alanlarında gömülü sistemler üzerine çalışmak istiyorum.

---

## Teknik Yetkinlikler

### Diller ve Araçlar

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![STM32CubeIDE](https://img.shields.io/badge/STM32CubeIDE-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

Gömülü C (`pointer`, `volatile`, bit işlemleri) · Donanım & Ölçüm: Dijital Multimetre, Logic Analyzer, THT prototipleme.

### Mikrodenetleyiciler

![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)

| Aile | Kartlar / Modeller |
| :--- | :--- |
| STM32 F0 | `STM32F072RB` |
| STM32 F1 | `STM32F103C8T6` |
| STM32 F4 | `STM32F446RE` |

### Haberleşme Protokolleri

| Protokol | Deneyim |
| :--- | :--- |
| **UART / USART** | Master-Slave uygulamaları, kesme tabanlı RX, DMA + IDLE Line algılama, hata bayrakları (`ORE`, `NE`, `FE`, `PE`) |
| **CAN-BUS** | 250 kbps, 11-bit ID, donanımsal maske filtresi, TJA1051 fiziksel katmanı |
| **SPI** | Mode 3, BNO085 IMU sürücü entegrasyonu (CEVA SH-2) |
| **I2C** | Teorik bilgi |

---

## Seçili Çalışmalar

**[CAN-BUS Röle Kontrol Düğümü](https://github.com/muhammedeminatasever-hash/STM32F103C8Tx-4-Channel-Relay-Control-Board-CAN-Bus-Slave)** — `STM32F103C8T6`

CAN üzerinden gelen bir mesajla dört yükü kontrol eden bir slave düğüm geliştirdim. Projede donanımsal maske filtresi, eksik veri durumunda mevcut durumu koruyan fail-safe ayrıştırma mantığı ve Sleep (`WFI`) modundan CAN kesmesiyle uyanma uyguladım.

**[Master-Slave Servo Kontrolü (DMA + UART IDLE Line)](https://github.com/muhammedeminatasever-hash/Dual-STM32-Potentiometer-to-Servo-Controller-DMA-UART-IDLE-Line)** — `STM32F446RE` + `STM32F072RB`

Potansiyometre verisini `ADC + DMA` ile sürekli okuyup UART üzerinden aktaran, alıcı tarafta `UART DMA + IDLE Line` algılama ile paketleri işleyip `TIM2` (50 Hz) donanımsal PWM ile SG90 servo süren dağıtık kontrol mimarisi geliştirdim.

**[Master-Slave Servo Kontrolü ve Telemetri](https://github.com/muhammedeminatasever-hash/Stm32-Distributed-Servo-Pot-TelemetrywithTermite)** — `STM32F446RE` + `STM32F072RB`

Analog veriyi 12-bit ADC ile okuyup UART üzerinden ikinci mikrodenetleyiciye aktaran, alıcı tarafta 50 Hz donanımsal PWM (`TIM3`) ile servo süren ve Termite üzerinden canlı telemetri veren bir sistem geliştirdim. Kesme tabanlı veri alımı ve `ORE/NE/FE/PE` hata kurtarma uyguladım (reponun içinde donanım demo videosu yer alır).

**[BNO085 IMU Sürücüsü](https://github.com/muhammedeminatasever-hash/stm32_bno085)** — `STM32F446RE`

BNO085 IMU sensörünü SPI2 (Mode 3) üzerinden CEVA SH-2 kütüphanesiyle okuyan bir sürücü yazdım. İvme, jiroskop ve 6-DoF yönelim verisini 100 Hz'de senkron toplayıp STM32CubeIDE Live Expressions üzerinden doğruladım. Kapsam sensör okuma katmanıyla sınırlıdır.

**TEKNOFEST Robotaksi — OTAGG**

Bursa Uludağ Üniversitesi Otonom Sistemler Topluluğu'nda (OTAGG) Gömülü Sistemler Ekip Sorumlusu olarak görev alıyorum. Takımımız `OTAGG-01` aracıyla TEKNOFEST 2026 Robotaksi yarışmasında finale kalmıştır.

---

## Eğitim ve Sertifikalar

- **Bursa Uludağ Üniversitesi** — Elektrik ve Elektronik Mühendisliği (Lisans), 2025–2029 (Beklenen)
- **STM32 ile İleri Seviye Gömülü Yazılım Geliştirme** — BTK Akademi, Ağustos 2026
- **EF SET İngilizce Sertifikası** — B2 Upper Intermediate, Şubat 2026

---

## İletişim ve Bağlantılar

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhammeteminatasever)
[![E-posta](https://img.shields.io/badge/E--posta-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:muhammedeminatasever@gmail.com)

**Konum:** Bursa, Türkiye
