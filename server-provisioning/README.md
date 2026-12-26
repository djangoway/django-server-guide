# Django Sunucu Hazırlığı — GitHub Pages

Debian 13 üzerinde Django kurulumu öncesi altyapı hazırlığı için statik dokümantasyon sitesi.

## Yayınlama

1. Bu paketteki `index.html`, `assets/` ve numaralı klasörleri GitHub deposunun köküne kopyalayın.
2. GitHub deposunda **Settings → Pages** bölümüne gidin.
3. **Build and deployment → Deploy from a branch** seçin.
4. Yayın kaynağı olarak `main` ve `/(root)` seçin.
5. GitHub Pages adresinizde `index.html` otomatik açılır.

Tüm bağlantılar göreli olduğundan proje deposu altında yayınlamaya uygundur. Harici CSS/JS kütüphanesi gerekmez.

## Dizinler

- `01-hardware-selection/`: Sunucu ve altyapı seçimi
- `02-os-selection/`: İlk erişim ve kullanıcı yönetimi (adlandırma geçmiş yapıya uyum için korunmuştur)
- `03-initial-hardening/`: Debian güvenliği
- `04-operations-recovery/`: Bakım ve kurtarma
- `05-network-dns/`: DNS ve ağ
- `06-python-readiness/`: Django öncesi Python

## İçerik ve kalite notu

51 ayrı konu sayfası mevcut kılavuz taslaklarından taşınmıştır. Her sayfada kavramlar, ön koşullar, örnek komut (varsa), kabul ölçütü ve risk notu bulunur. Bunlar bütün sağlayıcı ve hata senaryolarını kapsayan nihai işletim prosedürleri değildir; özellikle SSH, firewall, yedek ve servis ayarları gerçek ortamda doğrulanmalıdır.

## Geliştirme

İçerik sayfaları düz HTML'dir. Görünüm `assets/style.css`, arama ve ilerleme `assets/app.js` içindedir. İlerleme tarayıcı localStorage alanında saklanır.

## Revizyon 1.1
- İlk konu tüm sunucu türlerini kapsayacak şekilde genişletildi.
- Ana sayfaya yol haritasının gerekçesi ve bağımlılık tablosu eklendi.
- Sol menüde etkin sayfa işaretlemesi düzeltildi.
- Eski ilk konu adresi yönlendirme için korundu.

## Revizyon 1.2
- 12 yeni konu eklendi; toplam 63 konu.
- Teknik terimler sözlüğü ve erişilebilir dialog açılır penceresi eklendi.
- Sözlük verileri `assets/glossary.js` içindedir.
- İçerik ve teknik doğrulama hâlâ gerçek sunucuya göre kontrol edilmelidir.
