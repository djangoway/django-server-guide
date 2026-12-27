<div id="content" class="doc" role="main">

# Değişiklik yönetimi ve sistem envanteri

Yapılandırma değişikliklerinin nedeni ve geri dönüş yolu izlenebilmelidir.

## Amaç ve teknik bağlam

Sistem envanteri sağlayıcı, IP, OS sürümü, paket kaynakları, açık portlar, servisler, yönetici hesapları ve yedek hedeflerini kaydeder. Değişiklik kaydı, neyin ne zaman neden değiştirildiğini ve nasıl doğrulandığını gösterir. Gizli anahtarlar ve parolalar envantere düz metin olarak eklenmemelidir.

## Uygulama yaklaşımı

Her kritik değişiklik için önceki durum, uygulanan işlem, bakım penceresi, doğrulama ve geri alma adımını kaydedin. Envanteri yeniden başlatma ve yükseltmeler sonrasında güncelleyin.

<div class="callout">

**Uygulama sırası**

1.  Ön koşulları ve sistemin mevcut durumunu kaydedin.
2.  Gereken araç ve sağlayıcı özelliklerini doğrulayın.
3.  İşlemi kontrollü uygulayın veya mimari kararı belgeleyin.
4.  Sonucu test edip geri dönüş yolunu kaydedin.

</div>

## Kabul ölçütü

Son yapılandırmanın sorumlusu, amacı ve doğrulama sonucu bulunabilir.

<div class="callout warn">

**Sık hata**

Komut geçmişini tek başına güvenilir değişiklik kaydı saymayın.

</div>

## Hata ve geri dönüş

Beklenen sonuç elde edilmezse son değişikliği ve günlükleri inceleyin. Erişim veya veri kaybı riski varsa önceden hazırlanmış kurtarma ve yedek prosedürünü kullanın. Sorunun kaynağı belirlenmeden aynı değişikliği tekrarlamayın.

</div>

---

## Uygulama öncesi karar ve risk değerlendirmesi

**Bu sayfanın odağı:** Değişiklik yönetimi ve sistem envanteri. Bir kontrolün yapılandırılmış olması, arıza anında çalışacağını kanıtlamaz. Kurtarma hedefleri iş ihtiyacına göre belirlenmeli ve geri yükleme testleri üretimden ayrı bir ortamda gerçekleştirilmelidir.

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

Sorumluyu, ölçüm sıklığını, beklenen sonucu ve başarısızlık durumunda izlenecek geri dönüş yolunu kaydedin. Bir testin tarihini ve sonucunu saklayın.

Bu konu, yalnızca bir komutun sıfır çıkış koduyla bitmesiyle tamamlanmış sayılmaz. Beklenen işlevin gerçekten çalıştığı ve önceki işlevlerin bozulmadığı gösterilmelidir.

### Sık gözden kaçan risk

Snapshot ile bağımsız yedeği eşdeğer saymayın; yedeğin gerçekten açılıp uygulamayı çalıştırabildiğini test edin.

### Öğrenme kontrolü

- Bu ayar neden gerekli ve hangi sorunu çözüyor?
- Yanlış yapılandırılırsa hangi belirtiyi görürüz?
- Çalıştığını hangi bağımsız testle doğrularız?
- Geri alma sırasında hangi erişim veya veri kaybı riski var?
