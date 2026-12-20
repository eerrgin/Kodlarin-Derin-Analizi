# Apple platformları · Darwin, XNU ve kapalı bileşenler

- **Kapsam:** macOS, iOS, iPadOS ve diğer Apple platformlarının ortak mimari kökenleri.
- **Kaynak erişimi:** Darwin/XNU ve bazı açık kaynak bileşenler yayımlanır; platformun tamamı açık kaynak değildir.
- **Kaynaklar:** https://github.com/apple-oss-distributions ve https://developer.apple.com/documentation/
- **Kanıt düzeyi:** Yayımlanmış kaynak kodu ve Apple belgeleri. Kapalı servislerin iç uygulaması hakkında tahmin yapılmaz.

## 1. Darwin ve XNU

Darwin, Apple işletim sistemlerinin açık kaynak temellerinden biridir. XNU çekirdeği; Mach kökenli mekanizmalar, BSD bileşenleri ve I/O Kit gibi bileşenleri bir araya getirir. Bu nedenle XNU çoğunlukla hibrit çekirdek olarak anlatılır.

XNU deposu, macOS veya iOS'un tamamı değildir. Grafik arayüz, uygulama çerçeveleri, servisler, güvenlik özellikleri ve cihazlara özgü bileşenlerin önemli bir bölümü ayrı kaynaklara veya kapalı dağıtımlara dayanabilir.

## 2. Mach ve BSD mirası

- Mach kökenli taraf: görevler, iş parçacıkları, sanal bellek ve IPC gibi mekanizmalar.
- BSD tarafı: Unix süreç ve kullanıcı alanı arayüzleri, ağ ve dosya sistemi bileşenleri.
- I/O Kit: donanım sürücüsü çerçevesi.

Bu bölümler tarihsel olarak farklı kökenlere sahip olsa da güncel XNU'da tek bir sistem içinde birlikte çalışırlar.

## 3. macOS ile iOS aynı mı?

Aynı çekirdek ailesi ve birçok altyapı fikrini paylaşırlar; ancak ürün hedefleri, donanım, güvenlik politikaları, uygulama dağıtımı, güç yönetimi ve API kullanılabilirliği farklıdır. “iOS, macOS'un küçültülmüş hâlidir” demek doğru bir mimari açıklama değildir.

## 4. Kod analizi

- XNU kaynakları: https://github.com/apple-oss-distributions/xnu
- Darwin açık kaynak sürümleri: https://github.com/apple-oss-distributions
- Platform güvenliği: https://support.apple.com/guide/security/welcome/web
- Geliştirici API'leri: https://developer.apple.com/documentation/

Bir analizde kullanılan XNU sürümünü sabitle. Apple'ın yayımladığı kaynak paketi, ilgili ticari sürümün tüm özel kodunu içerdiği varsayılmamalıdır.

## 5. Linux ile karşılaştırma

Her ikisi de Unix benzeri kullanıcı alanı kavramlarını, süreç/iş parçacığı ve sanal bellek gibi temel OS mekanizmalarını sağlar. Linux çekirdeği açık geliştirilirken Apple platformlarının çekirdek ve kullanıcı alanı sürümleme/yayın modeli farklıdır. XNU'nun Mach/BSD bileşimi ile Linux'un tasarımı aynı değildir.

