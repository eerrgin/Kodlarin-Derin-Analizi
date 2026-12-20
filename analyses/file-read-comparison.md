# Vaka 02 · Bir dosya okunurken işletim sisteminde neler olur?

**Amaç:** Aynı kullanıcı isteğini Linux, Apple XNU, Android ve Windows NT üzerinde karşılaştırmak: bir uygulamanın dosya tanıtıcısından veri okuması.

**Yöntem:** Bu sayfa üçüncü taraf kaynak kodunu kopyalamaz. Gerçek kaynak dosyalarına ve resmî belgelere bağlantı verir; kontrol akışını özgün cümlelerle açıklar. Linux ve XNU için kaynak kodu referansı, Windows için üretici mimari belgeleri kullanılır. Android, Linux çekirdeği ile Android kullanıcı alanının birlikte ele alındığı platform olarak incelenir.

## Kanıt ve sürüm kaydı

| Sistem | Sabitlenen kaynak | Kanıt türü |
|---|---|---|
| Linux | v6.12, commit adc218676eef25575469234709c2d87185ca223a | Gerçek çekirdek kaynak kodu |
| Apple XNU | commit f6217f891ac0bb64f3d375211650a4c1ff8ca1ea | Yayımlanmış XNU kaynak kodu |
| Android | AOSP mimari belgeleri + Linux çekirdeği | Resmî mimari belge; cihaz/vendor ayrıntıları değişebilir |
| Windows NT | Microsoft Windows Internals ve I/O sürücü belgeleri | Resmî mimari belge; NT çekirdeğinin tüm kaynak kodu yayımlanmamıştır |

## 1. Ortak problem

Uygulama “şu açık dosyadan en fazla N bayt oku” der. İşletim sistemi şu sorulara cevap vermelidir:

1. Tanıtıcı geçerli mi ve bu nesne okuma için açılmış mı?
2. İstekteki kullanıcı belleği aralığı erişilebilir mi?
3. Dosya konumu ve istenen uzunluk geçerli mi?
4. Bu nesne normal dosya mı, pipe mı, terminal mi, aygıt mı?
5. Veriyi önbellekten mi, dosya sistemi katmanından mı, aygıttan mı almalı?
6. Okuma kısmi mi tamamlandı, beklemek mi gerekiyor, yoksa hata mı oluştu?
7. Erişim ve güvenlik denetimleri nasıl uygulanıyor?

Bu ortak ihtiyaçlar aynı kodun kullanıldığı anlamına gelmez.

## 2. Linux v6.12: sistem çağrısından dosya işlemi arayüzüne

**Kaynak:** [fs/read_write.c, v6.12](https://github.com/torvalds/linux/blob/v6.12/fs/read_write.c)

İlgili gerçek kod noktaları:
- [vfs_read()](https://github.com/torvalds/linux/blob/v6.12/fs/read_write.c#L549)
- [SYSCALL_DEFINE3(read)](https://github.com/torvalds/linux/blob/v6.12/fs/read_write.c#L720)

### Kontrol akışı

1. Mimariye özgü sistem çağrısı giriş katmanı, read çağrısını Linux sistem çağrısı uygulamasına yönlendirir. Mimari giriş kodu CPU mimarisine göre değişebilir.
2. SYSCALL_DEFINE3(read, ...) bu sürümde ksys_read() yoluna devreder.
3. ksys_read() dosya tanıtıcısını çözümleyip geçerli dosya nesnesine erişir.
4. vfs_read() okuma iznini ve dosyanın okuma yeteneğini denetler; kullanıcı tamponu ve okuma alanı için kontroller uygular.
5. VFS, dosya nesnesinin operasyon tablosundaki uygun okuma yoluna yönelir. Dosya sistemi veya sürücü read ya da read_iter yolu sağlayabilir.
6. Dönen bayt sayısı, hata ve dosya konumu üst katmana aktarılır.

### Neden VFS önemli?

VFS, uygulamaların her dosya sistemi için ayrı bir sistem çağrısı kullanmasını önleyen ortak çekirdek arayüzüdür. ext4, XFS, Btrfs, ağ dosya sistemleri ve özel dosya türleri aynı genel dosya işlemi modeline bağlanabilir; alt uygulamaların ayrıntısı farklıdır.

### Hata ve sınır durumları

- Geçersiz tanıtıcı: dosya nesnesi çözümlenemez.
- Okuma izni yok: erişim reddedilir.
- Kullanıcı tamponu hatalı: bellek erişim hatası dönebilir.
- Pipe/terminal/aygıt: dosya gibi tanıtıcıya sahip olsa da kendi davranışını uygular.
- Kısa okuma: istenen uzunluğun tamamından az veri dönmesi her zaman hata değildir.

## 3. Apple XNU: BSD sistem çağrısı ve UIO/VFS yolu

**Kaynak commit:** [XNU f6217f8](https://github.com/apple-oss-distributions/xnu/commit/f6217f891ac0bb64f3d375211650a4c1ff8ca1ea)

İlgili kaynak:
- [bsd/kern/sys_generic.c](https://github.com/apple-oss-distributions/xnu/blob/f6217f891ac0bb64f3d375211650a4c1ff8ca1ea/bsd/kern/sys_generic.c)

### Kontrol akışı

1. BSD sistem çağrısı katmanında read isteği ilgili işleyiciye ulaşır.
2. read() iptal noktası kontrolünü yaptıktan sonra read_nocancel() yoluna geçer.
3. read_nocancel() ortak read_internal() yolunu çağırır.
4. read_internal() kullanıcı adres alanının türünü dikkate alarak UIO nesnesi hazırlar.
5. readv_internal() ve dosya tanıtıcısı hazırlama yolları, tanıtıcıyı ve okuma erişimini doğrular.
6. VFS/file-operation katmanı üzerinden ilgili nesnenin okuma işlemi yürütülür.
7. UIO kalan uzunluğu ve sonuç bayt sayısını izlemeye yardım eder.

### UIO neden kullanılır?

UIO, kullanıcı veya kernel belleği ile I/O işlemi arasındaki veri aktarımını temsil eden bir soyutlamadır. Vektör I/O gibi birden çok bellek bölgesini tek işlem modeliyle ele almak için de kullanılır.

### Önemli sınır

Bu XNU deposu macOS/iOS'un tamamı değildir. XNU kaynak kodunun yayımlanmış olması, tüm Apple platform servislerinin veya uygulama çerçevelerinin açık olduğu anlamına gelmez.

## 4. Android: Linux çekirdeği + Android kullanıcı alanı

Android'in dosya okuma yolunu tek bir “Android read fonksiyonu” gibi düşünmek hatalıdır.

1. Uygulama Java/Kotlin API'si, NDK veya başka bir framework arayüzü kullanabilir.
2. Kullanılan API, uygulama çalışma zamanı ve kütüphaneler üzerinden dosya tanıtıcısı temelli çekirdek arayüzüne ulaşabilir.
3. Çekirdek tarafında Linux dosya sistemi ve VFS altyapısı çalışır.
4. Erişim, uygulama UID'si, dosya izinleri, SELinux politikası, mount düzeni ve Android'e özgü depolama politikalarıyla sınırlandırılabilir.
5. Dosyanın kaynağı yerel depolama, emüle edilmiş depolama, FUSE benzeri katman veya başka bir dosya sistemi olabilir. Gerçek yol Android sürümüne ve cihaz yapılandırmasına bağlıdır.

**Resmî kaynaklar:**
- [Android platform mimarisi](https://source.android.com/docs/core/architecture)
- [Android güvenliği](https://source.android.com/docs/security)
- [AOSP kaynak ağacı](https://android.googlesource.com/)
- [Linux v6.12 dosya okuma uygulaması](https://github.com/torvalds/linux/blob/v6.12/fs/read_write.c)

Android, Linux çekirdeği mekanizmalarını paylaşır; fakat Android framework, uygulama sandbox'ı, izinler ve üretici katmanları yüzünden masaüstü Linux dağıtımıyla aynı kullanıcı alanı değildir.

## 5. Windows NT: belgelenmiş I/O mimarisi

**Kaynaklar:**
- [Microsoft Windows Internals](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals)
- [Windows I/O ve sürücü geliştirme belgeleri](https://learn.microsoft.com/en-us/windows-hardware/drivers/)
- [Win32 API başvuru kaynağı](https://learn.microsoft.com/en-us/windows/desktop/api)

Windows NT çekirdeğinin tüm kaynak kodu kamuya açık olmadığından burada kapalı iç uygulama hakkında fonksiyon adı veya kaynak satırı uydurulmaz.

Belgelenmiş kavramsal yol:
1. Uygulama Win32 dosya API'sini kullanır.
2. Kullanıcı modu kütüphaneleri ve sistem çağrısı sınırı üzerinden çekirdek hizmetine geçilir.
3. I/O Manager, I/O isteğinin ilgili dosya sistemi ve sürücü yığınına yönlendirilmesinde rol oynar.
4. Dosya sistemi sürücüsü ve depolama sürücüleri isteği işler.
5. Sonuç, durum ve aktarılan bayt bilgisi uygulamaya döner.

Windows'taki I/O Request Packet (IRP), sürücü yığınları ve completion rutinleri I/O modelinin önemli kavramlarıdır. Bu açıklama mimari düzeydedir; belirli bir Windows build'inin yayımlanmamış kaynak kodu incelemesi değildir.

## 6. Benzerlik matrisi

| Konu | Linux | XNU | Android | Windows NT |
|---|---|---|---|---|
| Kullanıcıdan çekirdeğe geçiş | Sistem çağrısı | BSD/Mach sistem çağrısı altyapısı | Linux syscall ve Android API katmanları | Win32/NT sistem hizmeti sınırı |
| Tanıtıcı modeli | File descriptor | File descriptor | Linux file descriptor ve framework nesneleri | HANDLE |
| Ortak dosya katmanı | VFS | BSD VFS | Linux VFS, Android'e özgü ek katmanlar | I/O Manager ve dosya sistemi sürücü yığını |
| Sürücüye yönlendirme | file_operations / alt sistemler | vnode/VFS ve ilgili ops | Linux sürücüleri ve cihaz katmanları | IRP ve sürücü yığını |
| Bellek aktarım modeli | user buffer kontrolleri, iterator yolları | UIO | Linux kullanıcı tamponu + runtime/framework | I/O buffer ve I/O yöntemi seçenekleri |
| Kaynak kanıtı | Açık kaynak kodu | Yayımlanmış XNU kodu | AOSP + Linux kaynakları | Resmî belgeler; kapalı kernel kodu yok |

## 7. Gerçek ortaklıklar ve önemli farklar

### Ortak tasarım ilkeleri
- Kullanıcı girdisi güvenilir kabul edilmez.
- Dosya tanıtıcısı / handle doğrulanır.
- Erişim yetkisi kontrol edilir.
- Veri aktarımı için çekirdek kontrollü bir soyutlama kullanılır.
- Kısmi I/O ve hata dönüşleri normal tasarım durumlarıdır.
- Dosya, pipe, terminal ve aygıt gibi nesnelerin davranışı farklı olabilir.

### Temel farklar
- Linux ve XNU kaynak kodları incelenebilir; Windows NT'nin tam çekirdek uygulaması aynı biçimde yayımlanmamıştır.
- Linux VFS ve XNU BSD VFS benzer soyutlama hedefleri taşır ama aynı veri yapıları değildir.
- Android, Linux çekirdeği yanında framework, sandbox ve SELinux politikalarını ekler.
- Windows I/O Manager, IRP ve handle modeli farklı isimler ve mekanizmalar kullanır.

### Yanlış çıkarımlardan kaçın
- Aynı read adı, aynı uygulama kodu anlamına gelmez.
- POSIX benzerliği, çekirdek içi tasarımın aynı olduğunu göstermez.
- Bir API çağrısı her durumda fiziksel diskten veri okunduğu anlamına gelmez; önbellek, sanal dosya sistemi ve aygıt türü sonucu değiştirir.
- Bu sayfa her cihaz, dosya sistemi veya Windows build'i için eksiksiz çağrı izi iddiası taşımaz.

## 8. Öğrenme deneyleri

1. Linux'ta strace ile bir dosya okuma çağrısını gözlemle. Sistem çağrısı ile gerçek disk I/O'sunun aynı şey olmadığını not et.
2. Linux'ta aynı dosyayı ikinci kez oku; page cache etkisini ölçüm yöntemiyle ayır.
3. macOS'ta dtruss/DTrace kullanılabilirliğinin SIP ve sistem sürümüne göre değiştiğini not ederek sistem çağrılarını gözlemle.
4. Windows'ta Process Monitor ve ETW/WPR ile dosya erişim olaylarını gözlemle.
5. Android'de uygulama sandbox'ı ve scoped storage nedeniyle aynı dosya yolunun farklı uygulamalarda farklı erişim sonucu verebildiğini test et.

## 9. Kaynak ve lisans

Bu sayfa üçüncü taraf kaynak kodunu veya dokümantasyon metnini kopyalamaz. Linux ve XNU için sabit sürüm/commit kaynak bağlantıları, Windows ve Android için resmî belge bağlantıları sunar. Kaynak projelerin kendi lisansları geçerlidir.

- Linux lisans kuralları: https://www.kernel.org/doc/html/latest/process/license-rules.html
- XNU lisans dosyası: https://github.com/apple-oss-distributions/xnu/blob/f6217f891ac0bb64f3d375211650a4c1ff8ca1ea/LICENSE
- Apple APSL: https://opensource.apple.com/apsl/
- Android kaynak ve lisans bilgisi: https://source.android.com/
