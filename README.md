# Kodların Derin Analizi

**İşletim sistemlerini kaynak kod, mimari, algoritma ve tasarım kararları üzerinden öğreten açık eğitim atlası.**

Bu depo; masaüstü, sunucu, mobil, gömülü ve tarihî işletim sistemlerini tek bir karşılaştırmalı çerçevede inceler. Amaç yalnızca “bu kod ne yapıyor?” sorusunu yanıtlamak değil; **neden böyle tasarlandığını, hangi alternatiflerin bulunduğunu, hangi bedellerin ödendiğini ve sistemler arasındaki benzerliklerin nereden geldiğini** açıklamaktır.

> **Kapsam notu:** Tarih boyunca geliştirilmiş her işletim sisteminin tüm kaynak kodunu eksiksiz açıklamak gerçekçi değildir. Proje, önemli sistem ailelerini ve temsilci sürümleri kapsayan, kaynakları izlenebilir bir araştırma atlası olarak sürekli genişletilir. Her analiz kanıt düzeyini ve sürüm kapsamını belirtir.

## Öğrenme rotası

1. [İşletim sistemi nedir?](docs/00-temeller/README.md)
2. [Kaynak kodu nasıl okunur?](docs/01-kod-okuma-yontemi/README.md)
3. [Çekirdek ve sistem çağrıları](docs/02-cekirdek-ve-sistem-cagrilari/README.md)
4. [İşletim sistemi aileleri](systems/README.md)
5. [Derin vaka analizleri](analyses/README.md)
6. [Benzerlikler ve farklar matrisi](comparisons/README.md)
7. [Özgün eğitim laboratuvarları](labs/README.md)
8. [Kaynak ve lisans politikası](SOURCES-AND-LICENSES.md)
9. [Telif güvenliği yayın kuralları](docs/COPYRIGHT-SAFETY-POLICY.md)
10. [Üçüncü taraf kaynak ve lisans kaydı](THIRD-PARTY-NOTICES.md)

## Kapsam haritası

| Aile | Temsilci sistemler |
|---|---|
| Windows NT | Windows 10/11, Windows Server |
| Linux | GNU/Linux dağıtımları, gömülü Linux |
| Google | Android, ChromeOS, ChromiumOS |
| Apple | macOS, iOS, iPadOS, watchOS, tvOS, visionOS |
| Unix ve BSD | FreeBSD, OpenBSD, NetBSD, illumos, Solaris, AIX, HP-UX |
| Tarihî masaüstü | CP/M, MS-DOS, Classic Mac OS, AmigaOS, BeOS, OS/2, Windows 9x |
| Ana bilgisayar | OS/360, z/OS, IBM i, Multics, OpenVMS |
| Gerçek zamanlı / gömülü | QNX, VxWorks, FreeRTOS, Zephyr, RTEMS, seL4 |
| Araştırma / özel amaçlı | Haiku, ReactOS, GNU Hurd, MINIX 3, Plan 9, Fuchsia |

Bu liste tam tarihsel envanter iddiası taşımaz. Yeni sistemler kaynak ve sürüm doğrulaması yapılarak eklenir.

## Her sistem için analiz standardı

- Tarihçe, hedef kullanım ve sürüm kapsamı
- Mimari ve bileşen haritası
- Önyükleme ve başlatma zinciri
- Sistem çağrısı / kullanıcı-kernel sınırı
- Süreçler, iş parçacıkları ve zamanlayıcı
- Sanal bellek, sayfalama ve bellek koruması
- Dosya sistemi, depolama ve önbellek
- Sürücü modeli ve donanım erişimi
- IPC, ağ ve güvenlik modeli
- Kod incelemesi: dosya, fonksiyon, veri akışı ve hata yolları
- Tasarım tercihleri, ödünleşimler ve diğer sistemlerle karşılaştırma
- Kaynaklar, lisans ve doğrulama tarihi

## Önemli ilkeler

- Kapalı kaynak kodu varmış gibi davranmayız ve kaynak kodu tahmin ederek alıntılamayız.
- Açık kaynak kodunu kendi lisansına uygun biçimde inceleriz.
- Eğitim için yazılan örnek kodlar özgün olur ve gerçek çekirdek koduymuş gibi sunulmaz.
- Performans iddiaları ölçüm yöntemi olmadan kesin hüküm olarak yazılmaz.
- Her analizde sürüm, kaynak ve kanıt düzeyi belirtilir.

## Katkı

Hatalı veya eski bilgi bulursan ilgili dosya ve kaynak bağlantısıyla Issue aç. Yeni analizlerde [katkı rehberini](CONTRIBUTING.md) izle.

## Lisans

Özgün dokümantasyon ve özgün eğitim kodlarının kapsamı [kaynak ve lisans politikasında](SOURCES-AND-LICENSES.md) açıklanır. Üçüncü taraf materyalleri, markaları ve kodları otomatik olarak bu deponun lisansına dahil değildir.

**Eğitim ve araştırma amaçlıdır; hukuki görüş veya güvenlik sertifikası değildir.**
