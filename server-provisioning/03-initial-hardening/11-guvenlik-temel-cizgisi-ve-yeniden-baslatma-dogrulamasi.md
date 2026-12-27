<div id="content" class="doc" role="main">

# Güvenlik temel çizgisi ve yeniden başlatma doğrulaması

Yapılandırmaların kalıcılığı yeniden başlatma sonrası sınanmalıdır.

## Amaç ve teknik bağlam

Servisin şu anda çalışması, açılışta başlayacağını göstermez. Güvenlik duvarı kurallarının diskte kalıcı olması ve SSH servisinin doğru yapılandırmayla açılması gerekir. Temel çizgi, beklenen servisler, portlar, paket kaynakları ve erişim politikalarının kaydıdır.

## Uygulama yaklaşımı

systemctl is-enabled, ss -tulpn ve nft list ruleset gibi kontrollerle önce/sonra durumunu kaydedin. Yeniden başlatmayı bakım penceresinde ve konsol erişimi hazırken test edin.

<div class="callout">

**Uygulama sırası**

1.  Ön koşulları ve sistemin mevcut durumunu kaydedin.
2.  Gereken araç ve sağlayıcı özelliklerini doğrulayın.
3.  İşlemi kontrollü uygulayın veya mimari kararı belgeleyin.
4.  Sonucu test edip geri dönüş yolunu kaydedin.

</div>

## Kabul ölçütü

Yeniden başlatmadan sonra yönetim erişimi, gerekli servisler ve kurallar korunur.

<div class="callout warn">

**Sık hata**

Tek bir başarılı anlık kontrolü kalıcı yapılandırma kanıtı saymayın.

</div>

## Hata ve geri dönüş

Beklenen sonuç elde edilmezse son değişikliği ve günlükleri inceleyin. Erişim veya veri kaybı riski varsa önceden hazırlanmış kurtarma ve yedek prosedürünü kullanın. Sorunun kaynağı belirlenmeden aynı değişikliği tekrarlamayın.

</div>

---

## Uygulama öncesi karar ve risk değerlendirmesi

**Bu sayfanın odağı:** Güvenlik temel çizgisi ve yeniden başlatma doğrulaması. İlk sertleştirme işlemleri bağımlılık sırasına tabidir. Önce mevcut durum ve kurtarma yolu belgelenmeli; ardından küçük değişiklikler tek tek uygulanmalı, her değişiklikten sonra erişim ve servis sağlığı doğrulanmalıdır.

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

Önce mevcut yapılandırmayı kaydedin. Bir değişiklik yapın, sözdizimini doğrulayın, ikinci bağlantıyla erişimi sınayın, servis günlüklerini inceleyin ve sonucu kayıt altına alın.

Bu konu, yalnızca bir komutun sıfır çıkış koduyla bitmesiyle tamamlanmış sayılmaz. Beklenen işlevin gerçekten çalıştığı ve önceki işlevlerin bozulmadığı gösterilmelidir.

### Sık gözden kaçan risk

SSH erişimini kesebilecek ağ veya kimlik doğrulama kurallarını aynı anda değiştirmeyin; güvenlik duvarını etkinleştirmeden gerekli yönetim trafiğini planlayın.

### Öğrenme kontrolü

- Bu ayar neden gerekli ve hangi sorunu çözüyor?
- Yanlış yapılandırılırsa hangi belirtiyi görürüz?
- Çalıştığını hangi bağımsız testle doğrularız?
- Geri alma sırasında hangi erişim veya veri kaybı riski var?
