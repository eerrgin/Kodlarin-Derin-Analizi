# Üçüncü taraf kaynak bildirimleri

Bu depo, üçüncü taraf kaynak kodunu varsayılan olarak kopyalamaz; resmî kaynak depolarına ve belgelere bağlantı verir. Bağlantı verilmesi, üçüncü taraf içeriğinin bu depoya ait olduğu veya bu deponun lisansı altında dağıtıldığı anlamına gelmez.

## İncelenen başlıca projeler

| Proje | Kaynak | Lisans yaklaşımı | Bu depodaki kullanım |
|---|---|---|---|
| Linux kernel | https://github.com/torvalds/linux | Genel lisans GPL-2.0-only; dosya bazlı SPDX bildirimleri/istisnaları olabilir | Kaynak bağlantısı ve özgün açıklama; kod kopyası yok |
| Apple XNU | https://github.com/apple-oss-distributions/xnu | APSL 2.0 ve dosya bazında farklı bildirimler olabilir; her dosya kontrol edilmeli | Kaynak bağlantısı ve özgün açıklama; kod kopyası yok |
| Android Open Source Project | https://android.googlesource.com/ | Depo ve bileşen bazında farklı lisanslar; ayrı kontrol gerekir | Resmî belge/kaynak bağlantısı ve özgün açıklama |
| Windows | https://learn.microsoft.com/windows/ | Kapalı Windows bileşenleri Microsoft şartlarına tabidir; açık örnek depolar ayrı lisanslanır | Resmî API/mimari belgelerine bağlantı; kapalı kaynak kodu yok |
| ReactOS | https://github.com/reactos/reactos | Proje ve dosya bazındaki lisans bildirimleri kontrol edilir | Bağımsız açık kaynak NT uyumluluk uygulaması olarak referans |

## Lisans doğrulama notları

- Linux çekirdeği GPL-2.0-only genel lisansını ve dosya bazlı SPDX işaretlerini açıklar: https://www.kernel.org/doc/html/latest/process/license-rules.html
- XNU deposunda LICENSE ve her kaynak dosyasının başlığı kontrol edilmelidir: https://github.com/apple-oss-distributions/xnu
- Apple Public Source License 2.0 metni: https://opensource.apple.com/apsl/
- Windows mimari ve API belgeleri: https://learn.microsoft.com/windows/
- Android platform mimarisi: https://source.android.com/docs/core/architecture

## Kapsam sınırı

Bu tablo tam bir yazılım bileşeni envanteri değildir. Her yeni kaynak dosyası, örnek kod, görsel, font, veri seti veya bağımlılık eklenirse ayrıca kaydedilmelidir. Lisanslar zaman içinde değişebilir; eski sürümün lisansı ile güncel sürümün lisansı aynı varsayılmamalıdır.
