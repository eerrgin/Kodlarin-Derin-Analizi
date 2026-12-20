# Windows NT · Mimari ve kodun okunabilir sınırları

- **Kapsam:** Windows NT ailesinin genel mimarisi; Windows 10/11 ve Windows Server sürümlerinde ayrıntılar değişebilir.
- **Kaynak erişimi:** NT çekirdeğinin tamamı kamuya açık kaynak kodu değildir.
- **Birincil kaynak:** https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/overview-of-windows-components
- **Kanıt düzeyi:** Resmî mimari ve sürücü belgeleri. Kapalı iç uygulama hakkında kaynak kodu iddiası yapılmaz.

## 1. Katmanlar

Windows NT mimarisinde kullanıcı modu ve kernel modu ayrımı bulunur. Kullanıcı modunda uygulamalar ve çeşitli sistem süreçleri; kernel modunda çekirdek, HAL ve çekirdek sürücüleri gibi bileşenler çalışır.

Önemli kavramlar:
- **Executive:** Nesne, süreç, bellek, I/O ve güvenlik gibi yönetim hizmetlerinin mimari bütünü.
- **Kernel:** Düşük seviyeli zamanlama, kesme ve senkronizasyon mekanizmaları.
- **HAL:** Donanım farklılıklarının belirli yönlerini soyutlayan katman.
- **Object Manager:** Çekirdek nesneleri ve isim alanı yaklaşımı.
- **I/O Manager:** I/O isteklerinin sürücü yığını üzerinden işlenmesine aracılık eder.
- **Windows services:** Kullanıcı modunda çalışan servis süreçleri.

Bu adlar mimari kavramlardır; her sürümdeki gerçek iç uygulama ayrıntısı kamuya açık değildir.

## 2. Bir I/O isteğini düşünmek

Bir uygulama dosyadan veri istediğinde Win32 API ve sistem kütüphaneleri üzerinden çekirdek hizmetlerine ulaşır. I/O Manager, uygun dosya sistemi ve depolama sürücüsü yığınına istek iletiminde rol oynar. Sürücüler isteği tamamlar veya hata döndürür.

Bu akış Linux'taki sistem çağrısı → VFS → dosya sistemi → sürücü zinciriyle aynı kavramsal problemi çözer; arayüzler, veri yapıları ve uygulama kodu aynı değildir.

## 3. Süreç ve nesne modeli

Windows süreçleri adres alanı ve kaynak bağlamını, iş parçacıkları ise zamanlanan yürütme akışını temsil eder. Handle mekanizması süreçlerin nesnelere kontrollü referans vermesinde önemli rol oynar. Erişim denetimi güvenlik tanımlayıcıları ve erişim maskeleri üzerinden yürütülür.

## 4. Sürücü modeli

Windows sürücüleri WDM ve KMDF/UMDF gibi çerçevelerle geliştirilebilir. Kernel-mode sürücüleri yüksek ayrıcalık taşır; hataları tüm sistemi etkileyebilir. User-mode driver yaklaşımı bazı sürücüleri daha fazla yalıtım içinde çalıştırabilir.

## 5. Kaynak kodu yerine neyi inceleyebiliriz?

- Windows Driver Kit örnekleri ve belgeleri
- Win32 ve Native API belgeleri
- ETW izleri, debugger sembolleri ve WinDbg
- ReactOS kaynak kodu: NT uyumluluğu hedefleyen bağımsız açık kaynak uygulama

**Uyarı:** ReactOS kodu Windows kaynak kodu değildir. ReactOS incelemesi, Windows'un iç kodunu göstermez; uyumluluk hedefleyen alternatif bir uygulamayı gösterir.

## 6. Linux ile karşılaştırma

| Konu | Windows NT | Linux |
|---|---|---|
| Kaynak kodu | Tam çekirdek açık değil | Çekirdek açık |
| Çekirdek yaklaşımı | Genellikle hibrit olarak tanımlanır | Modüler monolitik |
| Sürücü modeli | WDM/KMDF/UMDF | Linux driver model ve alt sistemleri |
| Dosya API'si | Win32 ve NT katmanları | POSIX API'leri ve Linux özgü arayüzler |
| Nesne erişimi | Handle ve güvenlik tanımlayıcıları | Dosya tanıtıcısı, izinler, capabilities ve LSM |
| Gözlem araçları | WinDbg, ETW, WPR/WPA | ftrace, perf, eBPF ve debug araçları |

Bu tablo genellemedir; her özellik sürüm ve yapılandırmaya göre değişebilir.

## Kaynaklar

- https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/overview-of-windows-components
- https://learn.microsoft.com/en-us/windows-hardware/drivers/
- https://learn.microsoft.com/en-us/sysinternals/
- https://github.com/reactos/reactos
