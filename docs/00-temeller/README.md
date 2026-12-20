# 00 · İşletim sistemi temelleri

## İşletim sistemi ne yapar?

İşletim sistemi (Operating System, OS), uygulamalar ile donanım arasında kaynakları yöneten ve ortak hizmetler sunan yazılım katmanıdır. Tek bir programdan çok, birlikte çalışan çekirdek, sürücüler, sistem servisleri, kütüphaneler ve kullanıcı arayüzlerinden oluşan bir bütündür.

### Beş temel sorumluluk

1. **Soyutlama:** Uygulama diski blok aygıtı yerine dosya, işlemciyi doğrudan yönetmek yerine iş parçacığı olarak kullanır.
2. **Kaynak paylaşımı:** CPU zamanı, RAM, depolama ve aygıtlar birden çok uygulama arasında paylaştırılır.
3. **Yalıtım:** Bir sürecin hatası veya yetkisiz erişimi diğer süreçleri ve çekirdeği etkilememelidir.
4. **Erişim denetimi:** Kim hangi dosyayı, aygıtı veya hizmeti kullanabilir?
5. **Donanım çeşitliliği:** Aynı API, farklı donanımlarda benzer davranış sağlayabilir.

## Çekirdek ve kullanıcı alanı

Modern genel amaçlı sistemlerde uygulamalar çoğunlukla kullanıcı kipinde çalışır. Ayrıcalıklı işlemler çekirdek kipinde yürütülür. Kullanıcı programı dosya okumak istediğinde sistem çağrısı gibi denetimli bir geçiş kullanır.

Bu ayrım güvenlik sınırı oluşturur; fakat tek başına kusursuz güvenlik sağlamaz. Çekirdek hataları, sürücü hataları, yetki yanlışları ve yan kanallar hâlâ risk yaratır.

## Mimari aileler

- **Monolitik çekirdek:** Birçok temel hizmet çekirdek adres alanında bulunur. Linux bu yaklaşımın modüler örneğidir.
- **Mikroçekirdek:** En küçük çekirdek; zamanlama, temel bellek ve IPC gibi mekanizmaları sağlar, diğer hizmetler kullanıcı alanına taşınabilir. seL4 ve MINIX 3 farklı tasarım örnekleridir.
- **Hibrit yaklaşım:** Mikroçekirdek ve monolitik tasarımlardan fikirleri birleştirir. Windows NT ve XNU çoğu kaynakta hibrit olarak tanımlanır; bu etiket tek başına uygulama ayrıntılarını açıklamaz.
- **Modüler çekirdek:** İşlevler yüklenebilir modüllerle genişletilebilir. Modülerlik, mikroçekirdek olmakla aynı şey değildir.

## Önemli kavramlar

| Kavram | Anlamı |
|---|---|
| Süreç | Kaynak ve adres alanı bağlamı olan çalışan program örneği |
| İş parçacığı | Süreç içinde zamanlanan yürütme akışı |
| Zamanlayıcı | Hangi iş parçacığının ne zaman CPU alacağını belirler |
| Sanal bellek | Süreçlere korumalı, mantıksal adres alanı sunar |
| Sayfa | Sanal bellek yönetiminin tipik sabit boyutlu birimi |
| Sistem çağrısı | Kullanıcı alanından çekirdek hizmetine kontrollü geçiş |
| IPC | Süreçler arası iletişim |
| Sürücü | Donanım veya sanal aygıtla iletişim kuran yazılım |

## Öğrenme soruları

1. Bir uygulama neden diske doğrudan erişmek yerine işletim sistemi hizmeti kullanır?
2. Süreç ve iş parçacığı neden aynı kavram değildir?
3. Monolitik çekirdek, otomatik olarak “tek dosyalı” veya “modülsüz” anlamına gelir mi?
4. Kullanıcı/çekirdek ayrımı hangi saldırı yüzeylerini azaltır, hangilerini ortadan kaldırmaz?

## İleri okuma

- [Linux kernel documentation](https://docs.kernel.org/)
- [Windows architecture](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/overview-of-windows-components)
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web)
- [Android architecture](https://source.android.com/docs/core/architecture)
