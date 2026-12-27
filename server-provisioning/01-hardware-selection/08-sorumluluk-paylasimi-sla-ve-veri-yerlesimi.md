<div id="content" class="doc" role="main">

# Sorumluluk paylaşımı, SLA ve veri yerleşimi

Sağlayıcının yönettiği katmanlarla müşterinin yönettiği katmanlar ayrılmalıdır.

## Amaç ve teknik bağlam

IaaS sağlayıcısı fiziksel altyapıyı işletebilir; işletim sistemi güncellemesi, SSH erişimi, uygulama güvenliği ve yedeklerin geri yüklenmesi çoğunlukla müşteriye kalır. SLA bir hizmet düzeyi taahhüdüdür; kesintisiz çalışma garantisi değildir. Veri yerleşimi, yasal ve sözleşmesel yükümlülüklerden etkilenebilir.

## Uygulama yaklaşımı

Sözleşmede destek, güvenlik olayı, yedekleme, snapshot, konsol, veri merkezi bölgesi, IPv4 ücreti ve iptal sonrası veri silme maddelerini inceleyin. Bir sorumluluk matrisi oluşturun.

<div class="callout">

**Uygulama sırası**

1.  Ön koşulları ve sistemin mevcut durumunu kaydedin.
2.  Gereken araç ve sağlayıcı özelliklerini doğrulayın.
3.  İşlemi kontrollü uygulayın veya mimari kararı belgeleyin.
4.  Sonucu test edip geri dönüş yolunu kaydedin.

</div>

## Kabul ölçütü

Her bakım ve kurtarma görevinin sorumlusu belirlenmiştir.

<div class="callout warn">

**Sık hata**

“Managed” etiketinden bütün uygulama bakımının sağlayıcıya ait olduğu sonucunu çıkarmayın.

</div>

## Hata ve geri dönüş

Beklenen sonuç elde edilmezse son değişikliği ve günlükleri inceleyin. Erişim veya veri kaybı riski varsa önceden hazırlanmış kurtarma ve yedek prosedürünü kullanın. Sorunun kaynağı belirlenmeden aynı değişikliği tekrarlamayın.

</div>

---

## Uygulama öncesi karar ve risk değerlendirmesi

**Bu sayfanın odağı:** Sorumluluk paylaşımı, SLA ve veri yerleşimi. Bu seçim uygulamanın gerçek iş yükü, beklenen büyüme, sağlayıcı sözleşmesi ve geri dönüş maliyetiyle birlikte değerlendirilmelidir. Aynı sayısal kapasiteyi sunan iki hizmet farklı kaynak garantileri taşıyabilir.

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

Karar kaydı oluşturun: seçilen seçenek, elenen alternatif, gerekçe, varsayım, yeniden değerlendirme koşulu ve sorumlu kişi.

Bu konu, yalnızca bir komutun sıfır çıkış koduyla bitmesiyle tamamlanmış sayılmaz. Beklenen işlevin gerçekten çalıştığı ve önceki işlevlerin bozulmadığı gösterilmelidir.

### Sık gözden kaçan risk

Sağlayıcının pazarlama ifadesini sözleşme garantisi olarak yorumlamayın; kapasiteyi yalnızca kullanıcı sayısına göre hesaplamayın.

### Öğrenme kontrolü

- Bu ayar neden gerekli ve hangi sorunu çözüyor?
- Yanlış yapılandırılırsa hangi belirtiyi görürüz?
- Çalıştığını hangi bağımsız testle doğrularız?
- Geri alma sırasında hangi erişim veya veri kaybı riski var?
