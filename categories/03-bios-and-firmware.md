# 03-bios-and-firmware

BIOS, UEFI ve firmware araçları.

| Proje | Lisans | Dil / Donanım | Özet | Not |
|---|---|---|---|---|
| [flashrom](https://github.com/flashrom/flashrom) | GPL-2.0 | C / SPI flash, LPC flash, FWH flash, Paralel flash | Flash çiplerini algılar, okur, yazar, doğrular ve siler; BIOS/EFI/coreboot imajlarını yazmakta kullanılır. | Son push: 2026-12-23. README, dizüstü bilgisayarlarda kullanılmaması konusunda uyarır ve yazmadan önce yedek alınmasını ister. |
| [IMSProg](https://github.com/bigbigmdm/IMSProg) | GPL-3.0 | C++ / CH341A, CH347T, FT232H, 24xxx EEPROM, 25xxx flash, 93xxx EEPROM | I2C, MicroWire ve SPI EEPROM/flash çiplerini okuyup yazan programlayıcı yazılımı. | Son push: 2026-12-21. Çip veritabanı düzenleyicisi ve veritabanı güncelleme aracı içerir. |
| [UEFITool](https://github.com/LongSoft/UEFITool) | BSD-2-Clause | C++ / Belirtilmemiş | UEFI firmware imajlarını ağaç yapısına ayrıştıran, bütünlüğünü doğrulayan görüntüleyici ve düzenleyici. | Son push: 2026-12-26. C++/Qt ile yazılmıştır. Donanım: Belirtilmemiş. |
| [Binwalk](https://github.com/ReFirmLabs/binwalk) | MIT | Rust / Belirtilmemiş | Firmware ve diğer dosyaların içine gömülü dosya ve verileri tanımlar, istenirse çıkarır; entropi analizi yapar. | Son push: 2026-08-11. v3 sürümü Rust ile yeniden yazılmıştır. Docker imajı veya Rust paket yöneticisi ile kurulabilir. Donanım: Belirtilmemiş. |
| [CHIPSEC](https://github.com/chipsec/chipsec) | GPL-2.0 | Python / PC platformları | PC donanımı, BIOS/UEFI firmware'i ve platform bileşenlerinin güvenliğini analiz eden çerçeve. | Son push: 2026-12-22. Eski Intel platformları için chipsec1 dalı kullanılır. README, kullanımdan önce WARNING.txt dosyasının okunmasını ister. |

[Ana sayfa](../README.md)
