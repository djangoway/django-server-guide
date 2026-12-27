<div id="content" class="doc" role="main">

# SSH kimlik doğrulama yöntemleri ve etkin yapılandırma

Parola, açık anahtar ve klavye etkileşimli yöntemler ayrı değerlendirilmelidir.

## Amaç ve teknik bağlam

OpenSSH PasswordAuthentication, PubkeyAuthentication ve KbdInteractiveAuthentication seçeneklerini ayrı kontrol eder. PAM kimlik doğrulama ve oturum kurallarını etkileyebilir. sshd_config.d dosyaları Include ve dosya okuma sırasına göre değerlendirilir; dosya adına 99 eklemek tek başına son sözü söylemek anlamına gelmez.

## Uygulama yaklaşımı

sshd -t ile sözdizimini, sshd -T ile etkin genel ayarları inceleyin. Match blokları için bağlantı bağlamını ayrıca değerlendirin. Yeni oturum açarak istenen yöntemlerin gerçekten çalıştığını veya engellendiğini test edin.

<div class="callout">

**Uygulama sırası**

1.  Ön koşulları ve sistemin mevcut durumunu kaydedin.
2.  Gereken araç ve sağlayıcı özelliklerini doğrulayın.
3.  İşlemi kontrollü uygulayın veya mimari kararı belgeleyin.
4.  Sonucu test edip geri dönüş yolunu kaydedin.

</div>

## Kabul ölçütü

Anahtarlı yönetici erişimi çalışırken istenmeyen kimlik doğrulama yolları kapalıdır.

<div class="callout warn">

**Sık hata**

Tek bir ayarı değiştirmeyi bütün parola benzeri yöntemlerin kapandığına kanıt saymayın.

</div>

## Hata ve geri dönüş

Beklenen sonuç elde edilmezse son değişikliği ve günlükleri inceleyin. Erişim veya veri kaybı riski varsa önceden hazırlanmış kurtarma ve yedek prosedürünü kullanın. Sorunun kaynağı belirlenmeden aynı değişikliği tekrarlamayın.

</div>

---

## Uygulama öncesi karar ve risk değerlendirmesi

**Bu sayfanın odağı:** SSH kimlik doğrulama yöntemleri ve etkin yapılandırma. Sunucuda ilk erişim, kimlik doğrulama ve yetkilendirme ayrı katmanlardır. Yönetici hesabını veya SSH politikasını değiştirirken ikinci bir oturumla yeni erişim yolunu doğrulamak, kendinizi dışarıda bırakma riskini azaltır.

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

Önce sağlayıcı konsolunu bulun, mevcut SSH oturumunu açık tutun, yeni erişimi bağımsız ikinci oturumdan sınayın; başarısızsa eski oturumdan geri alın.

Bu konu, yalnızca bir komutun sıfır çıkış koduyla bitmesiyle tamamlanmış sayılmaz. Beklenen işlevin gerçekten çalıştığı ve önceki işlevlerin bozulmadığı gösterilmelidir.

### Sık gözden kaçan risk

Yeni SSH anahtarıyla giriş doğrulanmadan parola veya root girişini kapatmayın; özel anahtarı sunucuya veya sağlayıcı paneline yüklemeyin.

### SSH için özel ayrıntı

Kimlik doğrulama başarısı, yetki seviyesi ve sunucu anahtarının doğruluğu ayrı ayrı kontrol edilmelidir.

**Ek doğrulama:** Bağlantı reddi, zaman aşımı ve kimlik doğrulama reddini farklı hata sınıfları olarak inceleyin.

### Öğrenme kontrolü

- Bu ayar neden gerekli ve hangi sorunu çözüyor?
- Yanlış yapılandırılırsa hangi belirtiyi görürüz?
- Çalıştığını hangi bağımsız testle doğrularız?
- Geri alma sırasında hangi erişim veya veri kaybı riski var?
