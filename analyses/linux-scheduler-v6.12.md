# Vaka 01 · Linux CPU zamanlayıcısı (v6.12)

- **İncelenen kaynak:** Linux v6.12
- **Kaynak depo:** https://github.com/torvalds/linux
- **Lisans:** İncelenen çekirdek dosyaları GPL-2.0-only / GPL-2.0; bu sayfa özgün açıklamadır ve kaynak kodunu yeniden yayımlamaz.
- **Kanıt:** Gerçek kaynak kodu, belirtilen tag üzerinden incelendi.
- **Sürüm sabitleme:** `v6.12`

Bu vaka, bir işletim sisteminin “hangi program CPU'yu kullanacak?” sorusunu gerçek Linux çekirdek kodunun yapısı üzerinden açıklar.

## 1. İncelenen dosyalar

- [kernel/sched/core.c](https://github.com/torvalds/linux/blob/v6.12/kernel/sched/core.c)
- [kernel/sched/fair.c](https://github.com/torvalds/linux/blob/v6.12/kernel/sched/fair.c)
- [include/linux/sched.h](https://github.com/torvalds/linux/blob/v6.12/include/linux/sched.h)

Bu analiz Linux v6.12 içindir. Başka bir sürümde fonksiyon adları, veri yapıları veya kontrol akışı değişmiş olabilir.

## 2. Önce veri modelini anla

Zamanlayıcı açısından önemli yapılar:

- `task_struct`: Bir görev/iş parçacığına ait durumun önemli bölümünü taşır. Başlık dosyası bu yapıyı ve zamanlayıcı arayüzlerini tanımlar.
- `rq`: CPU başına run queue, yani o CPU'nun zamanlama durumunu ve çalıştırılabilir görevlerini yönetir.
- `sched_class`: Zamanlama sınıflarının ortak arayüzüdür. Farklı sınıflar kendi seçim ve kuyruklama davranışlarını sağlar.

Önemli ayrım: Linux'ta süreç ve iş parçacığı kavramları kullanıcı alanındaki anlamlarıyla bire bir ayrı çekirdek nesneleri değildir. Zamanlayıcı yürütülebilir görevleri planlar; paylaşılan kaynaklar ve adres alanı oluşturma seçeneklerine göre süreç/iş parçacığı davranışı oluşur.

## 3. `schedule()` giriş noktası

Kaynak: [core.c, schedule()](https://github.com/torvalds/linux/blob/v6.12/kernel/sched/core.c#L6775)

`schedule()`, çağıran görev çalışmaya devam edemediğinde veya gönüllü olarak CPU'yu bırakmak istediğinde kullanılan ana arayüzlerden biridir.

Fonksiyonun yaptığı iş, “rastgele başka bir süreci çalıştır” kadar basit değildir:
1. Mevcut görevin durumunu dikkate alır.
2. Uykuya geçiş varsa bekleyen workqueue / I/O worker ve blok I/O gibi ilgili işleri ele alır.
3. İç zamanlama döngüsüne girer.
4. Gerekirse yeniden zamanlama ihtiyacını kontrol eder.
5. Dönüşte worker durumunu günceller.

Bu nedenle bir uygulama `sleep` veya bloklanan I/O çağrısı yaptığında CPU'nun boşa bırakılması, zamanlayıcının kontrollü bir durum geçişidir.

## 4. `__schedule()` içindeki ana karar

Kaynak: [core.c, __schedule()](https://github.com/torvalds/linux/blob/v6.12/kernel/sched/core.c#L6548)

Fonksiyonun temel akışı:

1. Çalışan CPU ve o CPU'nun run queue bilgisi bulunur.
2. Mevcut görev (`prev`) belirlenir.
3. Zamanlayıcı hata ayıklama kontrolleri yapılır.
4. Kesme ve kilit düzeni güvenli duruma getirilir.
5. Run queue kilitlenir ve zaman bilgisi güncellenir.
6. Mevcut görevin durumu okunur.
7. Görev uykuya geçiyorsa, sinyal gibi uyanma koşulları değerlendirilir; gerçekten bloklanacaksa run queue'dan çıkarılır.
8. Yeni görev seçilir.
9. Seçim farklı bir görevse bağlam değiştirme başlatılır.

### Neden run queue kilidi var?

Birden fazla CPU aynı anda görev uyandırabilir, görev taşıyabilir veya kuyruk durumunu değiştirebilir. Kilit ve bellek sıralama kuralları, bu eşzamanlı işlemlerin tutarlı görünmesine yardım eder. Zamanlayıcı kodundaki bellek bariyerleri süs değildir; yarış koşullarını önlemeye yönelik protokolün parçasıdır.

## 5. Yeni görev nasıl seçiliyor?

Kaynak: [core.c, pick_next_task()](https://github.com/torvalds/linux/blob/v6.12/kernel/sched/core.c#L5952)

Linux zamanlayıcı sınıflarını tek bir “herkese eşit sırayla CPU ver” kuyruğuna indirgemez. Sınıf önceliği ve sınıfın kendi seçim mekanizması vardır. Kod, belirli koşullarda tüm görevler fair sınıfındaysa hızlı bir seçim yolunu kullanabilir; aksi halde sınıf düzenine göre uygun görev arar.

Bu tasarımın sonucu:
- Normal kullanıcı görevleri ile gerçek zamanlı görevler aynı politika altında değerlendirilmez.
- Boşta çalışma (idle) özel olarak ele alınır.
- Genişletilebilir zamanlayıcı altyapısı seçim akışını etkileyebilir.
- Bir görev seçimi, yalnızca tek bir öncelik sayısını karşılaştırmak değildir.

## 6. Fair zamanlama sınıfı

Kaynak: [kernel/sched/fair.c](https://github.com/torvalds/linux/blob/v6.12/kernel/sched/fair.c)

Linux v6.12'de normal ve batch görevler fair sınıfının kapsamındadır. CFS (Completely Fair Scheduler) tarihsel adı hâlâ kod ve belgelerde görünür; ancak Linux zamanlayıcısı zaman içinde geliştirilmiştir. Bu nedenle tek bir tarihsel algoritma tanımını güncel sürümün tüm ayrıntısı gibi sunmamak gerekir.

Fair sınıfının temel fikri, görevlerin CPU kullanımını ağırlık ve sanal çalışma zamanı gibi kavramlarla dengelemektir. Gerçek uygulamada grup zamanlama, SMP dengeleme, kapasite farkları, enerji farkındalığı ve başka etkenler de vardır.

## 7. Bağlam değiştirme

Kaynak: [core.c, context_switch()](https://github.com/torvalds/linux/blob/v6.12/kernel/sched/core.c#L5272)

Seçilen görev mevcut görevden farklıysa çekirdek bağlam değiştirmeye geçer. Bu işlem yalnızca CPU register'larını kaydedip yüklemek değildir. Adres alanı / bellek bağlamı geçişi, mimariye özgü kod, izleme ve muhasebe işlemleri de devreye girebilir.

Aynı adres alanını paylaşan iş parçacıkları arasında geçiş ile farklı adres alanlarına sahip süreçler arasında geçişin maliyeti aynı olmak zorunda değildir.

## 8. Görev nasıl tekrar çalışabilir hâle gelir?

Kaynak: [core.c, try_to_wake_up()](https://github.com/torvalds/linux/blob/v6.12/kernel/sched/core.c#L4127)

Bir olay gerçekleştiğinde (örneğin I/O tamamlanması veya zamanlayıcı olayı) uyuyan görev uyandırılabilir. Uyandırma yolu:
- Görevin beklenen durumda olup olmadığını kontrol eder.
- Gerekli senkronizasyonu uygular.
- Görevi uygun CPU'nun çalıştırılabilir kuyruğuna geri alabilir.
- Gerekirse yeniden zamanlama isteği oluşturur.

Bu yol ile `__schedule()` birbirinin tersine çalışan basit iki fonksiyon değildir. Aralarında durum bitleri, kilitler, bellek sıralama kuralları ve CPU yerleşimi vardır.

## 9. Uçtan uca senaryo

Bir terminal uygulamasının klavyeden veri beklediğini düşün:

1. Uygulama bir okuma çağrısı yapar.
2. Veri henüz hazır değilse ilgili bekleme mekanizmasına girer.
3. Görev uyku durumuna geçirilir.
4. `schedule()` / `__schedule()` yeni bir görev seçer.
5. Donanım girdisi geldiğinde sürücü ve TTY katmanı veriyi işler.
6. Bekleyen görev uyandırılır.
7. Zamanlayıcı onu çalıştırılabilir hâle getirir.
8. Uygulama yeniden CPU aldığında okuma işlemini sürdürebilir.

Bu, genel bir terminal I/O senaryosudur; her aygıt ve sürücü aynı iç çağrı zincirini kullanmaz.

## 10. Benzerlik analizi

- Windows NT ve BSD de çalışan iş parçacıklarını seçmek için çekirdek zamanlayıcısı ve CPU başına / işlemci grubu düzeyinde veri yapıları kullanır.
- Android, Linux çekirdeğini kullandığı için temel Linux zamanlama altyapısını paylaşır; Android'in üst katman güç ve uygulama politikaları ek davranışlar oluşturur.
- XNU da iş parçacığı öncelikleri ve zamanlama politikaları sunar; iç veri yapıları Linux ile aynı değildir.

**Ortak problem:** CPU süresini güvenli, adil ve düşük gecikmeli biçimde paylaşmak.

**Farklı çözüm:** Kuyruk yapıları, öncelik sınıfları, muhasebe, uyandırma ve çoklu CPU dengeleme algoritmaları sistemden sisteme değişir.

## 11. Öğrenme soruları

1. `schedule()` ile `__schedule()` neden ayrı katmanlardır?
2. Uyuyan görev neden hemen CPU'ya alınmaz?
3. Run queue kilidi kaldırılırsa hangi yarış koşulları doğabilir?
4. Bir iş parçacığının uyanması, o anda çalışacağı anlamına gelir mi?
5. Aynı adres alanını paylaşan iki iş parçacığı arasında geçiş hangi işleri azaltabilir?

## 12. Lisans ve atıf

İncelenen Linux çekirdeği dosyaları kendi SPDX başlıklarında GPL-2.0 / GPL-2.0-only lisanslarını belirtir. Bu sayfa kaynak kodu kopyalamadan, belirtilen sürümün kontrol akışını özgün ifadelerle açıklar. Kodun yeniden dağıtımı veya değiştirilmiş kopyası için Linux kaynak ağacındaki lisans bildirimleri ve ilgili lisans koşulları izlenmelidir.
