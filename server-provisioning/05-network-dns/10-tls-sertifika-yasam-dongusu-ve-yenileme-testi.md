<div id="content" class="doc" role="main">

# TLS sertifika yaşam döngüsü ve yenileme testi

HTTPS güvenliği sertifika alındıktan sonra da bakım gerektirir.

## Amaç ve teknik bağlam

TLS sertifikasının alan adı kapsamı, geçerlilik süresi, anahtar koruması ve zinciri doğru olmalıdır. ACME istemcileri HTTP-01 veya DNS-01 doğrulamasıyla otomasyon sağlayabilir. Yenileme işlemi, DNS ve ağ erişimi değişikliklerinden etkilenebilir.

## Uygulama yaklaşımı

Sertifika yöntemi ve otomatik yenileme mekanizmasını belirleyin. Sertifika kapsamını, sona erme tarihini, yenileme testini ve hata bildirimini planlayın.

<div class="callout">

**Uygulama sırası**

1.  Ön koşulları ve sistemin mevcut durumunu kaydedin.
2.  Gereken araç ve sağlayıcı özelliklerini doğrulayın.
3.  İşlemi kontrollü uygulayın veya mimari kararı belgeleyin.
4.  Sonucu test edip geri dönüş yolunu kaydedin.

</div>

## Kabul ölçütü

Yenileme denemesi başarılıdır; alan adı ve sertifika zinciri doğrulanır.

<div class="callout warn">

**Sık hata**

Bir kez sertifika almakla uzun vadeli HTTPS bakımının tamamlandığını düşünmeyin.

</div>

## Hata ve geri dönüş

Beklenen sonuç elde edilmezse son değişikliği ve günlükleri inceleyin. Erişim veya veri kaybı riski varsa önceden hazırlanmış kurtarma ve yedek prosedürünü kullanın. Sorunun kaynağı belirlenmeden aynı değişikliği tekrarlamayın.

</div>

---

## Uygulama öncesi karar ve risk değerlendirmesi

**Bu sayfanın odağı:** TLS sertifika yaşam döngüsü ve yenileme testi. Kullanıcının gördüğü sonuç; DNS çözümlemesi, ağ yönlendirmesi, TLS, ters vekil ve uygulama yanıtının birleşimidir. Bir katmandaki hata diğer katmanların sağlıklı olmasına rağmen hizmeti erişilemez gösterebilir.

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

### TLS için özel ayrıntı

Sertifika zinciri, alan adı eşleşmesi, özel anahtar ve yenileme mekanizması ayrı doğrulama konularıdır.

**Ek doğrulama:** Sertifika süresini izlemek tek başına yetmez; otomatik yenilemenin ve web sunucusuna yüklemenin çalıştığını test edin.

### Öğrenme kontrolü

- Bu ayar neden gerekli ve hangi sorunu çözüyor?
- Yanlış yapılandırılırsa hangi belirtiyi görürüz?
- Çalıştığını hangi bağımsız testle doğrularız?
- Geri alma sırasında hangi erişim veya veri kaybı riski var?
