# Android · Linux çekirdeğinden uygulama sandbox'ına

- **Kapsam:** Android platform mimarisi; AOSP ve cihaz üreticisi uzantıları ayrımı.
- **Kaynak erişimi:** AOSP'nin önemli bölümleri açık; Google servisleri, firmware ve üretici bileşenleri kapalı olabilir.
- **Kaynaklar:** https://source.android.com/ ve https://android.googlesource.com/
- **Kanıt düzeyi:** AOSP kodu ve resmî Android belgeleri.

## 1. Katmanlar

Android tipik olarak şu katmanlarla açıklanır:
1. Linux kernel
2. Hardware Abstraction Layer (HAL)
3. Native libraries ve Android Runtime (ART)
4. Java/Kotlin framework API'leri ve system services
5. Uygulamalar

Bu katmanlar kesin bir “her çağrı her zaman bu sıradan geçer” çizgisi değildir. Farklı servisler Binder, JNI, HAL ve doğrudan çekirdek arayüzlerini farklı biçimlerde kullanır.

## 2. Binder IPC

Android uygulamaları ve sistem servisleri süreçler arasında Binder üzerinden iletişim kurabilir. Binder, yalnızca fonksiyon çağrısı gibi düşünülmemelidir: süreç sınırı, kimlik bilgileri, nesne referansları ve serileştirme/taşıma kuralları vardır.

Örnek: Bir uygulama konum servisi istediğinde framework API'si sistem hizmetiyle iletişim kurar. İzin kontrolü, servis uygulaması ve donanım sağlayıcısı zinciri devreye girebilir.

## 3. Uygulama yalıtımı

Android uygulamaları ayrı Linux UID'leri ve süreçleriyle yalıtılır. SELinux zorunlu erişim denetimi, izin modeli, sandbox, Verified Boot ve diğer güvenlik katmanları birlikte çalışır. Sürüm ve cihaz yapılandırması önemlidir.

## 4. ART ve çalışma zamanı

ART, DEX bytecode'u çalıştırma, derleme ve bellek yönetimi gibi görevlerde rol oynar. Java/Kotlin uygulama kodu doğrudan Linux çekirdeğinde çalışmaz. Native kod JNI veya NDK üzerinden platformla etkileşebilir.

## 5. Kod nereden okunur?

- AOSP manifest ve proje: https://android.googlesource.com/
- Platform mimarisi: https://source.android.com/docs/core/architecture
- Binder: https://source.android.com/docs/core/architecture/ipc/binder-overview
- Güvenlik: https://source.android.com/docs/security
- Linux çekirdeği: https://github.com/torvalds/linux

Android kaynak ağacındaki modüller ayrı lisanslara sahip olabilir. Her bileşenin lisansı ayrıca kontrol edilmelidir.

## 6. Linux masaüstü ile benzerlik ve fark

Benzerlik: Linux çekirdeği, süreçler, sanal bellek, scheduler, ağ ve sürücü altyapısı.

Fark: Android'in kullanıcı alanı, Binder IPC, ART, uygulama yaşam döngüsü, izin modeli ve SELinux politikaları masaüstü dağıtımlarından farklıdır. “Android sadece Linux temasıdır” ifadesi ciddi ölçüde eksiktir.

