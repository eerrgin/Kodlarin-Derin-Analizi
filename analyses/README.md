# Derin vaka analizleri

Bu bölüm, tek bir mekanizmayı farklı işletim sistemlerinde uçtan uca izler. Her vaka, kaynak kodu erişilebilir sistemlerde belirli sürüm ve commit üzerinden gerçek kod incelemesine dönüşür.

## Tamamlanan kaynak kodu vakaları

- [Linux v6.12 CPU zamanlayıcısı](linux-scheduler-v6.12.md): `schedule()`, `__schedule()`, görev seçimi, run queue kilidi, bağlam değiştirme ve uyandırma yolu. Gerçek Linux kaynak dosyalarına sürüm sabitli bağlantılar içerir.

## Tamamlanan karşılaştırmalı vaka

- [Bir dosya okunurken işletim sisteminde neler olur?](file-read-comparison.md): Linux v6.12 ve Apple XNU kaynak kodu, Android AOSP mimari belgeleri ve Windows NT resmî belgeleri üzerinden karşılaştırma. Üçüncü taraf kodu depoya kopyalanmaz.

## Planlanan vaka çalışmaları

1. **Dosya okuma:** sistem çağrısından dosya sistemi ve depolamaya.
2. **Yeni süreç oluşturma:** Linux fork/clone/exec, BSD süreç modeli ve Windows süreç oluşturma kavramları.
3. **Sanal bellek hatası:** page fault, sayfa tabloları ve copy-on-write.
4. **İş parçacığı zamanlama:** CPU yükü, gecikme ve öncelik.
5. **IPC:** Linux pipe/socket, Windows IPC, Android Binder ve Mach mesajları.
6. **Sürücüye I/O:** istek kuyrukları, kesmeler ve DMA kavramı.
7. **Önyükleme zinciri:** firmware, bootloader, kernel ve kullanıcı alanı.
8. **Güvenli başlatma ve güncelleme:** güven zinciri, imza ve geri alma koruması.
9. **Mobil uygulama yaşam döngüsü:** Android ve Apple platformları.
10. **Dosya sistemi dayanıklılığı:** günlükleme, copy-on-write ve çökme tutarlılığı.

## Bir vaka nasıl yazılır?

- Sorunu ve senaryoyu tanımla.
- Her sistem için aynı girdiyi ve varsayımları kullan.
- Kaynak kodu olan sistemde sürüm/commit ve dosya/fonksiyon referansı ver.
- Kapalı sistemde resmî belgeye dayan ve çıkarımları etiketle.
- Veri akışı diyagramı çiz.
- Normal yol, hata yolu ve eşzamanlılık durumunu açıkla.
- Benzerlikleri mekanizma seviyesinde karşılaştır.
- Sonunda test ve öğrenme soruları ekle.
