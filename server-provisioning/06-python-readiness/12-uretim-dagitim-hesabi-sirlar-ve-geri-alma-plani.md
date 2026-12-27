<div id="content" class="doc" role="main">

# Üretim dağıtım hesabı, sırlar ve geri alma planı

Uygulamanın çalışma yetkisi ile dağıtım yetkisi ayrılmalıdır.

## Amaç ve teknik bağlam

Uygulama servis hesabı en az yetkiyle kodu okumalı ve yalnızca gerekli veri dizinlerine yazmalıdır. Dağıtım hesabının kod güncelleme yetkisi daha farklı olabilir. SECRET_KEY ve veritabanı parolası Git deposunda tutulmamalıdır. Dağıtım geri alma yöntemi kod sürümü, yapılandırma ve veritabanı değişikliklerini birlikte ele almalıdır.

## Uygulama yaklaşımı

Servis ve dağıtım hesaplarını ayırın. Dizin sahipliği, gizli bilgi erişimi, sürüm etiketi, sağlık kontrolü ve önceki sürüme dönüş adımlarını yazın.

<div class="callout">

**Uygulama sırası**

1.  Ön koşulları ve sistemin mevcut durumunu kaydedin.
2.  Gereken araç ve sağlayıcı özelliklerini doğrulayın.
3.  İşlemi kontrollü uygulayın veya mimari kararı belgeleyin.
4.  Sonucu test edip geri dönüş yolunu kaydedin.

</div>

## Kabul ölçütü

Uygulama root yetkisi olmadan çalışabilecek biçimde planlanmıştır; sırlar yalnızca gerekli hesaplarca okunabilir.

<div class="callout warn">

**Sık hata**

Kod sürümünü geri almanın her veritabanı şeması değişikliğini otomatik geri alacağını varsaymayın.

</div>

## Hata ve geri dönüş

Beklenen sonuç elde edilmezse son değişikliği ve günlükleri inceleyin. Erişim veya veri kaybı riski varsa önceden hazırlanmış kurtarma ve yedek prosedürünü kullanın. Sorunun kaynağı belirlenmeden aynı değişikliği tekrarlamayın.

</div>

---

## Uygulama öncesi karar ve risk değerlendirmesi

**Bu sayfanın odağı:** Üretim dağıtım hesabı, sırlar ve geri alma planı. İşletim sisteminin Python ortamı ile uygulamanın bağımlılık ortamı ayrılmalıdır. Dağıtım tekrarlanabilir olmalı, uygulama düşük yetkili hesapla çalışmalı ve geri alma yolu belgelenmelidir.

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

### Öğrenme kontrolü

- Bu ayar neden gerekli ve hangi sorunu çözüyor?
- Yanlış yapılandırılırsa hangi belirtiyi görürüz?
- Çalıştığını hangi bağımsız testle doğrularız?
- Geri alma sırasında hangi erişim veya veri kaybı riski var?
