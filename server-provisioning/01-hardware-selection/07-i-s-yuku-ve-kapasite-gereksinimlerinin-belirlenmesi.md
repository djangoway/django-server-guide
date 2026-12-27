<div id="content" class="doc" role="main">

# İş yükü ve kapasite gereksinimlerinin belirlenmesi

Sunucu kaynağı seçimi uygulamanın iş yüküne dayanmalıdır.

## Amaç ve teknik bağlam

Kayıtlı kullanıcı sayısı, aynı anda işlem yapan kullanıcı sayısı değildir. Django isteğinin CPU süresi, veritabanı sorgusu, ağ beklemesi ve arka plan görevi farklı kaynaklara yük bindirir. Tek sunucuda PostgreSQL çalıştırmak RAM ve disk I/O gereksinimini artırır. Trafik tahminleri ölçümle sınanmalıdır.

## Uygulama yaklaşımı

İstek/saniye, yanıt süresi yüzdelikleri, CPU/RAM zirvesi, veri büyümesi ve yedek kapasitesi için varsayım tablosu oluşturun. Başlangıç kaynaklarını sağlayıcının yükseltme seçenekleriyle eşleştirin.

<div class="callout">

**Uygulama sırası**

1.  Ön koşulları ve sistemin mevcut durumunu kaydedin.
2.  Gereken araç ve sağlayıcı özelliklerini doğrulayın.
3.  İşlemi kontrollü uygulayın veya mimari kararı belgeleyin.
4.  Sonucu test edip geri dönüş yolunu kaydedin.

</div>

## Kabul ölçütü

Tahminler ve büyütme tetikleyicileri yazılıdır; kapasite kararı yalnızca kullanıcı sayısına dayanmamaktadır.

<div class="callout warn">

**Sık hata**

2 vCPU gibi örnek bir sayıyı ölçülmüş performans garantisi saymayın.

</div>

## Hata ve geri dönüş

Beklenen sonuç elde edilmezse son değişikliği ve günlükleri inceleyin. Erişim veya veri kaybı riski varsa önceden hazırlanmış kurtarma ve yedek prosedürünü kullanın. Sorunun kaynağı belirlenmeden aynı değişikliği tekrarlamayın.

</div>

---

## Uygulama öncesi karar ve risk değerlendirmesi

**Bu sayfanın odağı:** İş yükü ve kapasite gereksinimlerinin belirlenmesi. Bu seçim uygulamanın gerçek iş yükü, beklenen büyüme, sağlayıcı sözleşmesi ve geri dönüş maliyetiyle birlikte değerlendirilmelidir. Aynı sayısal kapasiteyi sunan iki hizmet farklı kaynak garantileri taşıyabilir.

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
