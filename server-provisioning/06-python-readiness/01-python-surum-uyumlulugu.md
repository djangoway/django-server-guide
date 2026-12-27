<div id="content" class="doc" role="main">

# Python sürüm uyumluluğu

Python sürümünü hedef Django sürümünün resmi uyumluluk tablosuyla karşılaştır.

## Amaç ve bağlam

Python sürümünü hedef Django sürümünün resmi uyumluluk tablosuyla karşılaştır.

Bu başlık, **python ve django öncesi hazırlık** kapsamındaki hazırlık kararlarından biridir. Yapılacak işlem, sistemin mevcut durumuna göre uygulanmalıdır; komutların bir bölümünün yalnızca bilgi topladığı, diğerlerinin kalıcı değişiklik yaptığı unutulmamalıdır.

## Ön koşullar

- Hedef sunucu ve işletim sistemi sürümü bilinmeli.
- İşlem için gerekli hesap ve yetkiler doğrulanmalı.
- Yapılandırma değiştirilecekse mevcut değerler kaydedilmeli.
- Bağlantıyı veya sistemi etkileyebilecek işlemlerde kurtarma erişimi hazır olmalı.

## İlgili teknik terimler

Bu aşamada sık karşılaşılan kavramlar aşağıdadır. İlgili konuya göre gerekli terimleri öncelikle inceleyin.

Python  
Django uygulamalarının geliştirildiği programlama dili.

venv  
Proje Python bağımlılıklarını ayıran sanal ortam aracı.

pip  
Python paket yükleme aracı.

Git  
Dağıtık sürüm kontrol sistemi.

Deploy key  
Belirli depoya erişim için kullanılan anahtar.

CI/CD  
Test ve dağıtım işlemlerinin otomasyon süreçleri.

SECRET_KEY  
Django imzalama mekanizmalarında kullanılan gizli anahtar.

Servis hesabı  
Belirli uygulama sürecine ayrılan kullanıcı kimliği.

PostgreSQL  
Açık kaynak ilişkisel veritabanı yönetim sistemi.

WSGI  
Python web uygulamaları için sunucu arayüzü.

ASGI  
Asenkron Python web uygulamaları için arayüz.

## Uygulama ve komutlar

Önce komutun çalıştırılacağı ortamı ve hedef dosyaları kontrol edin. `SUNUCU_IP` gibi örnek değerleri gerçek değerlerle değiştirin.

<div class="command">

<div class="cmd-head">

Sunucu / ilgili terminal · Bash

Kopyala

</div>

    python3 --version

</div>

<div class="callout warn">

**Sık karşılaşılan hata**

En yeni Python sürümünün her Django sürümüyle uyumlu olduğunu varsayma.

</div>

## Doğrulama ve kabul ölçütü

<div class="callout">

**Beklenen sonuç**

python3 --version hedef Django sürümüyle uyumlu olmalı.

</div>

1.  İşlem öncesi ve sonrası durumu karşılaştırın.
2.  İlgili komut hata verdiyse ilerlemeyi tamamlandı olarak işaretlemeyin.
3.  Bağlantı veya servis ayarı değiştiyse yeni oturum ve yeniden başlatma davranışını gerektiğinde test edin.
4.  Doğrulama sonucunu sunucu envanterine kaydedin.

## Hata ve geri dönüş

İşlem başarısızsa önce hata çıktısını ve sistem günlüklerini inceleyin. Değişiklik yapılmışsa önceki yapılandırmayı geri yükleyin; SSH veya ağ erişimi kaybolduysa sağlayıcının konsol/kurtarma kanalını kullanın. Sorunun nedeni belirlenmeden aynı değişikliği tekrar tekrar uygulamayın.

</div>

---

## Uygulama öncesi karar ve risk değerlendirmesi

**Bu sayfanın odağı:** Python sürüm uyumluluğu. İşletim sisteminin Python ortamı ile uygulamanın bağımlılık ortamı ayrılmalıdır. Dağıtım tekrarlanabilir olmalı, uygulama düşük yetkili hesapla çalışmalı ve geri alma yolu belgelenmelidir.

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
