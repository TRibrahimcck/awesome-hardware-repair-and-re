# 02-uart-i2c-spi-tools

UART, I2C, SPI ve JTAG araçları.

| Proje | Lisans | Dil / Donanım | Özet | Not |
|---|---|---|---|---|
| [ESP32 Bit Pirate](https://github.com/geo-tp/ESP32-Bit-Pirate) | MIT | C++ / M5 Cardputer, M5 Cardputer ADV, M5 AtomS3 Lite, M5 StampS3, M5 Stick S3, LILYGO T-Display, LILYGO T-Embed, LILYGO T-Embed CC1101 | I2C, UART, SPI ve 1-Wire hatlarını dinleyen ve bu hatlara veri gönderen ESP32 firmware'i; seri terminal veya web CLI ile kullanılır. | Son push: 2026-12-26. JTAG/SWD taraması ile SPI EEPROM ve flash işlemleri README'de listelenir. Donanım listesi kısmidir. |
| [Bus Pirate 5 Firmware](https://github.com/DangerousPrototypes/BusPirate5-firmware) | MIT | C / Bus Pirate 5, Bus Pirate 6, RP2040, RP2350 | Bus Pirate 5 ve 6 için firmware; terminal komutlarıyla 1-Wire, I2C, SPI, UART ve MIDI üzerinden çiplerle haberleşir. | Son push: 2026-12-22. README, 1.2-5 V aralığında 8 IO pini ve pinlerde analog voltaj ölçümü belirtir. |
| [tio](https://github.com/tio/tio) | GPL-2.0-or-later | C / Seri TTY cihazları | Seri TTY cihazlarına bağlanmak için komut satırı aracı; zaman damgası, hex modu, dosyaya kayıt ve RS-485 modu içerir. | Son push: 2026-01-22. X-modem ve Y-modem ile dosya gönderimini destekler. GitHub lisansı otomatik tanımıyor; LICENSE metni GPLv2+ belirtir. |
| [DirtyJTAG](https://github.com/dirtyjtag/DirtyJTAG) | MIT | C / STM32F101, STM32F103, Blue Pill, ST-Link v2 klonları, Olimex STM32-H103, Raspberry Pi Pico, Tang Nano 20k | ST-Link klonlarını ve STM32 geliştirme kartlarını JTAG adaptörüne dönüştüren firmware. | Son push: 2026-10-10. UrJTAG ve openFPGALoader destekler; OpenOCD desteği harici bir fork üzerindendir. RP2040 ve BL616 sürümleri port olarak belirtilir. |
| [JTAG Boundary Scanner](https://github.com/viveris/jtag-boundary-scanner) | GPL-3.0 | C / FTDI FT2232H tabanlı JTAG probları, J-Link, Paralel port JTAG probları | JTAG arayüzlü elektronik kartlarda hata ayıklama ve test yapan boundary-scan yazılımı. | Son push: 2026-09-20. BSDL dosyalarını destekler, JTAG üzerinden I2C ve SPI emülasyonu yapar. J-Link için JLinkARM.dll dosyasının ayrıca kopyalanması gerekir. |

[Ana sayfa](../README.md)
