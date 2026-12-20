# 01 · İşletim sistemi kaynak kodu nasıl okunur?

Bir çekirdek deposunda rastgele dosya açıp satır satır okumak, haritasız bir şehirde sokak isimlerini ezberlemeye benzer. Önce veri akışını ve çağrı zincirini buluruz.

## Analiz yöntemi

1. **Sürümü sabitle:** Etiket veya commit SHA kullan. “Linux kodu” demek yeterli değil; Linux 6.x sürümleri arasında uygulama değişebilir.
2. **Giriş noktasını bul:** Örneğin sistem çağrısı, kesme, önyükleme veya sürücü olayı.
3. **Çağrı zincirini izle:** Giriş fonksiyonundan alt fonksiyonlara ve veri yapılarına ilerle.
4. **Durum değişimini belirle:** Hangi kilit, sayaç, bayrak veya nesne değişiyor?
5. **Eşzamanlılığı incele:** Kilitler, atomik işlemler, kesmeler ve yarış koşulları.
6. **Hata yollarını izle:** Bellek yetersizliği, yetki reddi, aygıt hatası ve iptal.
7. **Test ve belgeyle doğrula:** Yalnızca fonksiyon adına bakarak davranış çıkarma.
8. **Alternatif tasarımı tartış:** Bu yöntem neden seçilmiş, maliyeti ne?

## Her fonksiyon için sorulacak sorular

- Girdileri ve çıktıları nedir?
- Hangi önkoşulları bekler?
- Hangi veri yapılarına sahiplik veya referans alır?
- Hangi kilitlerin tutulması gerekir?
- Başarısızlıkta kaynakları serbest bırakıyor mu?
- Kullanıcı girdisi bu noktaya nasıl ulaşabiliyor?
- Güvenlik sınırı nerede uygulanıyor?
- Hangi test bu davranışı doğruluyor?

## Kanıt etiketleri

- **Kaynak koduyla doğrulandı:** Belirtilen sürümde gerçek kod incelendi.
- **Resmî belge:** Üretici/proje belgesinin açık ifadesi.
- **Davranış gözlemi:** Test veya deney sonucu.
- **Mimari çıkarım:** Kaynaklardan yapılan, kesin olmayan yorum.
- **Bilinmiyor:** Kamuya açık kanıt yok.

## Kod okuma araçları

- Git: `git checkout <tag-or-commit>`, `git log`, `git blame`
- Arama: `rg "symbol_name"`
- C/C++ sembolleri: `ctags`, `clangd`
- Derleme sistemi: Make, CMake, Kbuild ve proje belgeleri
- Hata ayıklama: GDB/LLDB, kernel debug araçları (sisteme göre)
- Statik analiz: proje tarafından desteklenen analiz araçları

Araçların çıktısı kanıt değildir; bulgular kaynak ve testlerle doğrulanmalıdır.
