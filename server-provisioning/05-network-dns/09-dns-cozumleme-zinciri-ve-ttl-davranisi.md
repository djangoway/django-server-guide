<div id="content" class="doc" role="main">

# DNS çözümleme zinciri ve TTL davranışı

Alan adının doğru kayda işaret etmesi için yetkili ve özyinelemeli DNS katmanları anlaşılmalıdır.

## Amaç ve teknik bağlam

Recursive resolver istemci adına kayıt arar; authoritative DNS sunucusu bölge kayıtları için yetkili yanıt verir. TTL, önbellekte tutulabilecek süreyi belirtir. DNS kaydının değişmesi, bütün istemcilerin aynı anda yeni değeri göreceği anlamına gelmez.

## Uygulama yaklaşımı

NS, A, AAAA ve CAA kayıtlarını dig ile sorgulayın. Yetkili sunucu yanıtıyla genel çözümleyicilerin yanıtını karşılaştırın. AAAA kaydını yalnızca çalışan IPv6 hizmeti için yayımlayın.

<div class="callout">

**Uygulama sırası**

1.  Ön koşulları ve sistemin mevcut durumunu kaydedin.
2.  Gereken araç ve sağlayıcı özelliklerini doğrulayın.
3.  İşlemi kontrollü uygulayın veya mimari kararı belgeleyin.
4.  Sonucu test edip geri dönüş yolunu kaydedin.

</div>

## Kabul ölçütü

Beklenen adresler ve yetkili isim sunucuları tutarlıdır.

<div class="callout warn">

**Sık hata**

DNS çözümlemesinin başarılı olmasını HTTPS hizmetinin sağlıklı olduğuna kanıt saymayın.

</div>

## Hata ve geri dönüş

Beklenen sonuç elde edilmezse son değişikliği ve günlükleri inceleyin. Erişim veya veri kaybı riski varsa önceden hazırlanmış kurtarma ve yedek prosedürünü kullanın. Sorunun kaynağı belirlenmeden aynı değişikliği tekrarlamayın.

</div>

---

## Uygulama öncesi karar ve risk değerlendirmesi

**Bu sayfanın odağı:** DNS çözümleme zinciri ve TTL davranışı. Kullanıcının gördüğü sonuç; DNS çözümlemesi, ağ yönlendirmesi, TLS, ters vekil ve uygulama yanıtının birleşimidir. Bir katmandaki hata diğer katmanların sağlıklı olmasına rağmen hizmeti erişilemez gösterebilir.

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

Önce ad çözümlemesini, ardından hedef IP ve portu, sonra TLS doğrulamasını, son olarak uygulama yanıtını ayrı ayrı kontrol edin.

Bu konu, yalnızca bir komutun sıfır çıkış koduyla bitmesiyle tamamlanmış sayılmaz. Beklenen işlevin gerçekten çalıştığı ve önceki işlevlerin bozulmadığı gösterilmelidir.

### Sık gözden kaçan risk

DNS değişikliğini anlık kabul etmeyin; TTL ve önbellekleri hesaba katın. TLS anahtarlarını günlüklerde veya depoda paylaşmayın.

### DNS için özel ayrıntı

Yetkili DNS sunucusundaki değişiklik ile istemci önbelleğindeki yanıt aynı anda değişmeyebilir.

**Ek doğrulama:** A/AAAA, CNAME ve TTL ilişkilerini; özellikle IPv6 hedefinin gerçekten çalışıp çalışmadığını kontrol edin.

### Öğrenme kontrolü

- Bu ayar neden gerekli ve hangi sorunu çözüyor?
- Yanlış yapılandırılırsa hangi belirtiyi görürüz?
- Çalıştığını hangi bağımsız testle doğrularız?
- Geri alma sırasında hangi erişim veya veri kaybı riski var?
