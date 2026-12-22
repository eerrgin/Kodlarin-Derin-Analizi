# Linux · Çekirdeğin derin analizi

- **Kapsam:** Linux çekirdeği; dağıtım kullanıcı alanları ayrıca değerlendirilir.
- **Kaynak erişimi:** Açık kaynak.
- **Kod deposu:** https://github.com/torvalds/linux
- **Resmî belgeler:** https://docs.kernel.org/
- **Kanıt düzeyi:** Bu sayfa mimari rehberdir. Fonksiyon düzeyindeki her vaka, incelenen tag/commit sabitlenerek ayrı eklenmelidir.

## 1. Linux nedir, ne değildir?

Linux, çekirdektir. Ubuntu, Fedora, Debian, Arch ve benzeri dağıtımlar; Linux çekirdeğini GNU araçları, sistem servisleri, paket yöneticileri, masaüstü ortamları ve kendi varsayılan ayarlarıyla birleştirir. Dolayısıyla “Ubuntu'nun kodu” tek bir kod tabanı değildir.

## 2. Mimari

Linux, modüllerle genişletilebilen monolitik çekirdek yaklaşımındadır. Süreç zamanlama, sanal bellek, ağ, VFS, güvenlik altyapısı ve sürücülerin önemli bölümü çekirdek alanında çalışır. Modüller çalışma sırasında yüklenebilir; ancak bu durum çekirdeği mikroçekirdek yapmaz.

## 3. Kod ağacını haritalama

| Dizin | Genel sorumluluk |
|---|---|
| `kernel/` | Süreçler, zamanlama ve çekirdek temel mekanizmaları |
| `mm/` | Bellek yönetimi |
| `fs/` | VFS ve dosya sistemi altyapısı |
| `block/` | Blok I/O katmanı |
| `drivers/` | Aygıt sürücüleri |
| `net/` | Ağ yığını |
| `security/` | Güvenlik altyapısı |
| `arch/` | Mimariye özgü kod |
| `ipc/` | IPC mekanizmaları |
| `init/` | Başlatma kodu |

Dizin isimleri kapsamı anlamaya yarar; bir özelliğin tüm uygulaması tek bir dizinde bulunmayabilir.

## 4. Sistem çağrısından dosya sistemine

Örnek olay: Bir süreç `read()` çağrısı yapar.

1. Mimariye özgü giriş kodu kullanıcı kipinden çekirdek kipine geçişi yönetir.
2. Sistem çağrısı altyapısı çağrı numarasını ilgili işleyiciye yönlendirir.
3. Dosya tanıtıcısı süreçteki dosya nesnesiyle eşleştirilir.
4. VFS, dosya işlemini ilgili dosya sistemi uygulamasına yönlendirir.
5. Veri sayfa önbelleğinde bulunabilir; yoksa alt katmanlardan istenir.
6. Sonuç kullanıcı alanına döndürülür.

Bu, kavramsal zincirdir. Gerçek fonksiyon adları mimariye, çekirdek sürümüne, dosya sistemi ve I/O yoluna göre doğrulanmalıdır.

## 5. Zamanlama ve süreç modeli

Linux'ta zamanlanabilir yürütme birimleri task yapıları üzerinden temsil edilir. Süreçler ve iş parçacıkları ortak çekirdek mekanizmalarını kullanır; paylaşılan adres alanı ve diğer kaynakların nasıl kurulacağı oluşturma seçeneklerine bağlıdır. Zamanlayıcı sınıfları farklı iş yükleri için politikalar uygular.

Öğretici soru: CPU ağırlıklı bir iş ile etkileşimli bir masaüstü iş parçacığının gecikme beklentileri neden farklıdır?

## 6. Bellek

Her süreç sanal adres alanına sahiptir. Sayfa tabloları sanal adresleri fiziksel belleğe eşler. Talep üzerine sayfalama, dosya eşlemeleri, copy-on-write, bellek geri kazanımı ve sayfa önbelleği performans ve bellek kullanımını etkiler.

## 7. Güvenlik

Linux güvenliği tek bir mekanizmadan oluşmaz: kullanıcı/grup izinleri, capabilities, namespaces, cgroups, seccomp, LSM altyapısı ve dağıtıma özgü politikalar birlikte rol oynar. Android, Linux çekirdeği üstüne ek güvenlik ve uygulama modeli getirir.

## 8. Gerçek kodu inceleme protokolü

Örnek çalışma:
1. Resmî Linux deposunu klonla.
2. İncelenecek sürümü tag ile sabitle.
3. Sistem çağrısı girişini mimariye göre bul.
4. Çağrı işleyicisinden VFS katmanına ilerle.
5. İlgili testleri ve belgeleri oku.
6. Dosya yolu, commit SHA ve lisans notunu analiz sayfasına kaydet.

Komutlar:
```bash
git clone https://github.com/torvalds/linux.git
cd linux
git checkout <incelenecek-tag>
rg "SYSCALL_DEFINE.*read" fs
```

Arama komutu sürümdeki sembol isimlerini bulmaya yardımcı olur; tek başına çağrı zincirini kanıtlamaz.

## 9. Benzerlikler

- Windows NT ve BSD de çalışan iş parçacıklarını seçmek için çekirdek zamanlayıcısı ve CPU başına / işlemci grubu düzeyinde veri yapıları kullanır.
- Android, Linux çekirdeğini kullandığı için temel Linux zamanlama altyapısını paylaşır; Android'in üst katman güç ve uygulama politikaları ek davranışlar oluşturur.
- XNU da iş parçacığı öncelikleri ve zamanlama politikaları sunar; iç veri yapıları Linux ile aynı değildir.

**Ortak problem:** CPU süresini güvenli, adil ve düşük gecikmeli biçimde paylaşmak.

**Farklı çözüm:** Kuyruk yapıları, öncelik sınıfları, muhasebe, uyandırma ve çoklu CPU dengeleme algoritmaları sistemden sisteme değişir.

## 10. Uygulamalı öğrenim bağlantısı

Bu sayfa çekirdeğin mimarisini ve kaynak kodu inceleme yaklaşımını ele alır. Terminalden başlayıp Linux üzerinde gerçek araçlar geliştirmek için **[Ergin Linux Lab — 14 modüllük uygulamalı eğitim](https://github.com/eerrgin/ergin-linux-lab/tree/main/egitim)** rotasını takip et. Program Bash, Python, C, systemd, depolama, ağ, performans, namespaces/cgroups ve güvenli işletimi kapsar.

İncelenen Linux çekirdeği sürümünü ve commit'i her vaka için sabitle; farklı sürümlerin davranışını aynıymış gibi sunma.

## Kaynaklar

- https://github.com/torvalds/linux
- https://docs.kernel.org/
- https://man7.org/linux/man-pages/
- https://source.android.com/docs/core/architecture
