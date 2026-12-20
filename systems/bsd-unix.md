# BSD ve Unix · Ortak miras, farklı uygulamalar

- **Kapsam:** Unix tarihî ailesi, BSD soy ağacı, FreeBSD, OpenBSD, NetBSD ve illumos gibi sistemler.
- **Kaynak erişimi:** Sistem ve sürüme göre değişir; FreeBSD/OpenBSD/NetBSD ve illumos açık kaynak kodu sunar.
- **Kaynaklar:** https://github.com/freebsd/freebsd-src, https://github.com/openbsd/src, https://github.com/NetBSD/src, https://github.com/illumos/illumos-gate

## 1. Unix bir ürün mü, aile mi?

Unix hem tarihî bir işletim sistemi kökenini hem de standartlarla tanımlanan uyumluluk dünyasını ifade eder. POSIX, süreçler, dosyalar, sinyaller ve temel kullanıcı alanı API'leri için taşınabilir arayüzler tanımlar. POSIX uyumlu olmak, iki sistemin çekirdek kaynak kodunun aynı olduğu anlamına gelmez.

## 2. BSD ailesi

BSD, Research Unix ile tarihsel ilişkisi olan bir sistem ailesidir. Güncel FreeBSD, OpenBSD ve NetBSD ortak tarihî kökleri paylaşsa da farklı hedefler ve uygulama kararları taşır:
- FreeBSD: genel amaçlı sistem, ağ ve depolama yetenekleri.
- OpenBSD: güvenlik odaklı tasarım ve varsayılanlar.
- NetBSD: taşınabilirlik ve geniş donanım mimarisi desteği.

Bunlar kısa yönelim özetleridir; sürüm bazında doğrulanmalıdır.

## 3. Kaynak ağacında incelenecek alanlar

Her proje kendi dizin ve adlandırma düzenine sahiptir. Çekirdek, VM, VFS, ağ yığını, sürücüler ve kullanıcı alanı araçlarını ayrı incele. Linux dizin adlarını BSD projelerine bire bir uygulama.

## 4. Ortak Unix kavramları

- Dosya tanıtıcıları ve dosya benzeri kaynaklar
- Süreçler, fork/exec modeli ve sinyaller
- Kullanıcı/grup kimliği ve izinler
- Pipe ve socket gibi IPC biçimleri
- Mount ve VFS benzeri dosya sistemi soyutlamaları

Her işletim sistemi bu kavramları aynı iç veri yapılarıyla uygulamaz.

## 5. Kaynaklar

- FreeBSD: https://github.com/freebsd/freebsd-src
- FreeBSD Handbook: https://docs.freebsd.org/en/books/handbook/
- OpenBSD: https://github.com/openbsd/src
- NetBSD: https://github.com/NetBSD/src
- illumos: https://github.com/illumos/illumos-gate
- POSIX / The Open Group: https://pubs.opengroup.org/onlinepubs/9699919799/

