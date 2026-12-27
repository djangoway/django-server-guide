<div id="content" class="doc" role="main">

# Python bağımlılık kilitleme ve tekrarlanabilir kurulum

Bir projenin yeniden kurulabilir olması sürüm belirsizliğini azaltır.

## Amaç ve teknik bağlam

Python bağımlılıkları doğrudan ve geçişli paketlerden oluşur. venv proje paketlerini sistem Python ortamından ayırır ancak tek başına sürümleri sabitlemez. Kilit dosyası veya sürüm kısıtları, test edilmiş bağımlılıkların yeniden kurulmasına yardımcı olur.

## Uygulama yaklaşımı

Hedef Python/Django uyumluluğunu belirleyin. Paketlerin kaynağını, sürüm kısıtlarını ve güncelleme politikasını kaydedin. Sanal ortamı kaynak kod deposuna eklemeyin; kurulum tarifini sürüm kontrolünde tutun.

<div class="callout">

**Uygulama sırası**

1.  Ön koşulları ve sistemin mevcut durumunu kaydedin.
2.  Gereken araç ve sağlayıcı özelliklerini doğrulayın.
3.  İşlemi kontrollü uygulayın veya mimari kararı belgeleyin.
4.  Sonucu test edip geri dönüş yolunu kaydedin.

</div>

## Kabul ölçütü

Temiz sanal ortamda bağımlılıklar beklenen sürümlerle kurulabilir.

<div class="callout warn">

**Sık hata**

Sistem Python ortamına kontrolsüz pip install uygulamayın.

</div>

## Hata ve geri dönüş

Beklenen sonuç elde edilmezse son değişikliği ve günlükleri inceleyin. Erişim veya veri kaybı riski varsa önceden hazırlanmış kurtarma ve yedek prosedürünü kullanın. Sorunun kaynağı belirlenmeden aynı değişikliği tekrarlamayın.

</div>

---

## Uygulama öncesi karar ve risk değerlendirmesi

**Bu sayfanın odağı:** Python bağımlılık kilitleme ve tekrarlanabilir kurulum. İşletim sisteminin Python ortamı ile uygulamanın bağımlılık ortamı ayrılmalıdır. Dağıtım tekrarlanabilir olmalı, uygulama düşük yetkili hesapla çalışmalı ve geri alma yolu belgelenmelidir.

### Neden bu sırada?

Bu konuya geçmeden önce önceki aşamalardaki erişim, yetki ve kurtarma varsayımlarını doğrulayın. İşlem bir başka servise bağımlıysa o servisin hazır olup olmadığını kontrol edin. Hedef yalnızca komutu çalıştırmak değil, beklenen davranışı kanıtlamaktır.

### Adım adım çalışma yöntemi

1. **Başlangıç durumunu kaydedin.** Hedef sunucu, işletim sistemi sürümü, ilgili servisler ve mevcut ayarları belgeleyin.
2. **Değişikliğin etkisini tanımlayın.** Hangi kullanıcı, bağlantı, dosya veya servis etkilenecek? Kesinti ihtimali var mı?
3. **Geri dönüşü hazırlayın.** Konsol erişimini ve önceki yapılandırmanın güvenli kopyasını doğrulayın.
4. **Tek değişiklik uygulayın.** Aynı anda ilgisiz ayarları değiştirmeyin; önceki bölümdeki komutları mevcut sisteme uyarlayın.
5. **Bağımsız doğrulama yapın.** Çıktı, servis durumu, bağlantı testi ve günlükleri birbiriyle karşılaştırın.
6. **Sonucu belgeleyin.** Beklenen sonuç, gözlenen sonuç, tarih ve geri dönüş yöntemini kaydedin.

### Doğrulama ve kabul ölçütü

Python sürümünü ve bağımlılıkları kaydedin; sanal ortamda kurulum yapın; uygulama başlangıcını, servis yeniden başlatmasını ve günlükleri test edin.

Bu konu, yalnızca bir komutun sıfır çıkış koduyla bitmesiyle tamamlanmış sayılmaz. Beklenen işlevin gerçekten çalıştığı ve önceki işlevlerin bozulmadığı gösterilmelidir.

### Sık gözden kaçan risk

Sistem Python paketlerini rastgele değiştirmeyin; gizli anahtarları kaynak koduna yazmayın; üretim sunucusunda doğrulanmamış bağımlılık yükseltmesi yapmayın.

### Python için özel ayrıntı

Sistem paket yöneticisiyle yönetilen Python ile sanal ortamdaki uygulama paketlerini birbirine karıştırmayın.

**Ek doğrulama:** Bağımlılıkların hangi Python yorumlayıcısına kurulduğunu doğrulayın.

### Öğrenme kontrolü

- Bu ayar neden gerekli ve hangi sorunu çözüyor?
- Yanlış yapılandırılırsa hangi belirtiyi görürüz?
- Çalıştığını hangi bağımsız testle doğrularız?
- Geri alma sırasında hangi erişim veya veri kaybı riski var?
