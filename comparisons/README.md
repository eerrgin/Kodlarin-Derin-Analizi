# İşletim sistemleri benzerlik ve fark analizi

Bu tablo, tüm sürümlerin her ayrıntısını tek hükme indirgemez. Amaç aynı problemi farklı sistemlerin nasıl çözdüğünü karşılaştırmaktır.

## 1. Kavramsal karşılaştırma

| Mekanizma | Linux | Windows NT | Android | Apple XNU platformları | BSD |
|---|---|---|---|---|---|
| Kullanıcı/çekirdek ayrımı | Var | Var | Var | Var | Var |
| Süreç ve iş parçacığı | Var | Var | Var | Var | Var |
| Sanal bellek | Var | Var | Var | Var | Var |
| Sistem çağrısı arayüzü | Linux ABI | NT arayüzleri | Linux syscall + Android katmanları | Mach/BSD arayüzleri | BSD syscall ABI |
| Dosya sistemi soyutlaması | VFS | I/O ve dosya sistemi altyapısı | Linux VFS + Android katmanları | BSD kökenli VFS | VFS |
| Sürücü modeli | Kernel driver model | WDM/KMDF/UMDF | Linux sürücüleri + HAL | I/O Kit ve diğer katmanlar | Projeye özgü |
| IPC | pipe, socket, shared memory vb. | ALPC ve diğer IPC | Binder ve Linux IPC | Mach IPC ve BSD IPC | pipe, socket vb. |
| Kaynak açıklığı | Çekirdek açık | Çekirdeğin tamamı açık değil | AOSP önemli ölçüde açık | Kısmi | Çekirdekler açık |

## 2. Gerçek benzerlikler

### A. Ayrıcalık sınırı
Genel amaçlı sistemler uygulama kodunu çekirdekten ayırır. Bu, bellek koruması ve kontrollü sistem hizmeti erişimi sağlar.

### B. Sanal bellek
Süreçlere adres alanı ve sayfa koruması sunulur. Uygulama fiziksel RAM yerleşimini doğrudan yönetmek zorunda kalmaz.

### C. Zamanlama
Birden çok yürütme akışı işlemci kaynaklarını paylaşır. Öncelik, adalet, gecikme ve güç tüketimi arasında tasarım ödünleşimleri vardır.

### D. Dosya ve I/O soyutlaması
Uygulama, aygıtın fiziksel protokolünü bilmeden dosya veya akış benzeri arayüzler kullanabilir. Soyutlama biçimi sistemler arasında farklılaşır.

## 3. Yüzeysel benzerlik sanılmaması gerekenler

- Aynı POSIX API'si, aynı çekirdek kodu anlamına gelmez.
- Hepsinde “process” bulunması, süreç veri yapılarının aynı olduğu anlamına gelmez.
- Hibrit/monolitik/mikroçekirdek etiketleri tek başına performans veya güvenlik sıralaması vermez.
- Android'in Linux kullanması onu masaüstü Linux dağıtımı yapmaz.
- XNU'nun BSD ve Mach kökenli olması, macOS'un tümünün açık kaynak olduğu anlamına gelmez.

## 4. Derin karşılaştırma soruları

1. Aynı dosya okuma isteği hangi katmanlardan geçiyor?
2. IPC mekanizması kopyalama, bağlam değiştirme ve yetki kontrolü maliyetlerini nasıl etkiliyor?
3. Sürücüleri çekirdek alanında çalıştırmanın avantaj ve riskleri neler?
4. Mobil sistemlerde güç yönetimi zamanlayıcı ve arka plan politikalarını nasıl etkiliyor?
5. Güncelleme ve uygulama imzalama modelleri güven zincirini nasıl kuruyor?

## 5. Kanıt standardı

Her yeni satır, sistem sürümü ve kaynak bağlantısı ile doğrulanmalı. Bu tablo mimari genel bakıştır; sürüme özgü istisnalar ayrıca belgelenir.
