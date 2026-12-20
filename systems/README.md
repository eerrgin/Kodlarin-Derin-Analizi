# İşletim sistemi aileleri kataloğu

Bu katalog sistemleri pazarlama adına göre değil; çekirdek kökeni, hedef donanım, kullanım modeli ve kaynak erişilebilirliğine göre gruplar.

## Güncel ve yaygın sistem aileleri

| Sistem / aile | Tür | Çekirdek / köken | Kod erişimi |
|---|---|---|---|
| Windows NT ailesi | Masaüstü, sunucu | NT çekirdeği, hibrit tasarım | Çekirdeğin tamamı açık değil |
| GNU/Linux dağıtımları | Masaüstü, sunucu, gömülü | Linux çekirdeği | Çekirdek açık kaynak |
| Android | Mobil, TV, otomotiv, gömülü | Linux + Android kullanıcı alanı | AOSP açık; cihaz bileşenleri değişken |
| ChromeOS / ChromiumOS | Masaüstü | Linux tabanlı | ChromiumOS kaynakları açık; ürün bileşenleri farklı olabilir |
| macOS | Masaüstü | XNU, Darwin temeli | Darwin/XNU bileşenleri yayımlanır; sistemin tamamı açık değil |
| iOS / iPadOS | Mobil / tablet | XNU temeli | Tam platform kaynak kodu açık değil |
| watchOS / tvOS / visionOS | Giyilebilir / TV / uzamsal | Apple platform mimarisi | Tam platform kaynak kodu açık değil |
| FreeBSD | Sunucu, masaüstü, gömülü | BSD | Açık kaynak |
| OpenBSD | Güvenlik odaklı Unix-benzeri | BSD | Açık kaynak |
| NetBSD | Taşınabilir Unix-benzeri | BSD | Açık kaynak |
| illumos / Solaris kökeni | Sunucu | System V / Solaris kökeni | illumos açık; Oracle Solaris farklı |
| Haiku | Masaüstü | BeOS'tan esinlenen özgün çekirdek | Açık kaynak |
| ReactOS | Windows uyumluluk hedefi | Özgün NT-benzeri uygulama | Açık kaynak; üretim Windows'u değildir |
| GNU Hurd | Genel amaçlı | GNU Mach mikroçekirdek üstünde sunucular | Açık kaynak |
| Fuchsia | Çoklu cihaz | Zircon | Açık kaynak |
| MINIX 3 | Eğitim / araştırma | Mikroçekirdek | Açık kaynak |

## Tarihî sistemler ve önemli dönüm noktaları

- Mainframe ve çok kullanıcılı sistemler: IBM OS/360, MVS, z/OS, VM, IBM i, Multics, VMS/OpenVMS.
- Erken kişisel bilgisayarlar: CP/M, MS-DOS, PC DOS.
- Apple ve ev bilgisayarları: Classic Mac OS, System Software, AmigaOS, Atari TOS, RISC OS.
- Microsoft geçmişi: Windows 1.x–3.x, Windows 9x/ME, Windows NT öncesi DOS katmanı.
- Unix tarihi: Research Unix, BSD sürümleri, System V, AIX, HP-UX, Solaris.
- Diğer masaüstü: OS/2, BeOS, NeXTSTEP.
- Gerçek zamanlı ve gömülü: QNX, VxWorks, FreeRTOS, Zephyr, RTEMS, ThreadX/Azure RTOS.
- Araştırma ve özel amaçlı: Plan 9, Inferno, Oberon, EROS, seL4 tabanlı sistemler.

Tarihî sistemlerin kaynak kodu durumu sürüme ve arşive göre değişir. Bir sistemin “tarihî” olması kodunun serbestçe yeniden kullanılabileceği anlamına gelmez.

## Sistem analiz sayfaları

- [Linux](linux.md)
- [Windows NT](windows-nt.md)
- [Android](android.md)
- [Apple platformları / XNU](apple-platforms.md)
- [BSD ve Unix](bsd-unix.md)
- [Tarihî sistemler](historical-systems.md)
- [Sistem analiz şablonu](_TEMPLATE.md)

Yeni sayfalar, kaynak kodu veya resmî belge kanıtı sağlandıkça eklenir.
