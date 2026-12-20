# 02 · Çekirdek, ayrıcalık seviyeleri ve sistem çağrıları

## Bir sistem çağrısı neden var?

Uygulama, çekirdeğin yönettiği kaynaklara sınırsız erişemez. Sistem çağrısı, kullanıcı alanının tanımlı bir arayüz üzerinden çekirdekten hizmet istemesini sağlar. Donanım mimarisine göre özel bir talimat ve geçiş mekanizması kullanılır.

## Kavramsal akış: dosya okuma

Aşağıdaki akış bir öğretim modelidir; her işletim sisteminin gerçek fonksiyon adlarını temsil etmez.

```text
Uygulama
  |
  | read(fd, buffer, length)
  v
Kütüphane / sistem çağrısı sarmalayıcısı
  |
  | kullanıcı-kernel geçişi
  v
Sistem çağrısı dağıtıcısı
  |
  v
Dosya tanıtıcısı ve yetki kontrolü
  |
  v
Sanal dosya sistemi / dosya sistemi
  |
  v
Önbellek veya depolama sürücüsü
  |
  v
Sonuç / hata kodu
  |
  v
Kullanıcı alanına dönüş
```

### Bu sırada neler olur?

1. Uygulama bir dosya tanıtıcısı ve hedef tampon verir.
2. Sistem çağrısı arayüzü parametreleri ABI kurallarına göre aktarır.
3. Çekirdek çağrı numarasını ve argümanları değerlendirir.
4. Tanıtıcının geçerli olup olmadığı ve erişim hakları denetlenir.
5. Dosya sistemi katmanı isteği uygun nesneye yönlendirir.
6. Veri önbellekten gelebilir veya depolama aygıtından okunabilir.
7. Sonuç ya da hata bilgisi kullanıcı alanına döner.

Gerçek akış; sayfalama, asenkron I/O, güvenlik modülleri, dosya sistemi türü, ağ dosya sistemi ve sürücü durumuna göre değişebilir.

## Neden her OS aynı sistem çağrılarını kullanmıyor?

Sistem çağrısı numaraları, ABI ve parametre kuralları işletim sistemi/ mimari kombinasyonuna bağlıdır. POSIX, taşınabilir bir kullanıcı alanı arayüzü tanımlar; tüm işletim sistemlerinin çekirdek içi ABI'sini aynı yapmaz.

## Güvenlik açısından kritik noktalar

- Kullanıcı işaretçilerinin doğrulanması
- Tampon boyutu ve taşma kontrolleri
- Yetki ve nesne erişim denetimi
- Zaman-of-check / time-of-use (TOCTOU) yarışları
- Hata yollarında kaynakların bırakılması
- Çekirdek yüzeyinin gereksiz büyütülmemesi

## Kaynak kodu çalışma önerisi

- Linux: [kernel kaynak ağacı](https://github.com/torvalds/linux), özellikle `arch/`, `kernel/`, `fs/` ve `mm/` alanları. Seçilen tag sabitlenmeden satır numarası veya fonksiyon davranışı iddiası yazma.
- Windows: [Windows drivers documentation](https://learn.microsoft.com/en-us/windows-hardware/drivers/). NT çekirdeğinin tamamı açık kaynak değildir; iç kod varmış gibi alıntı yapılmaz.
- XNU: [Apple OSS Distributions](https://github.com/apple-oss-distributions) içindeki yayımlanmış XNU sürümleri. macOS/iOS'un tamamı XNU deposunda değildir.

