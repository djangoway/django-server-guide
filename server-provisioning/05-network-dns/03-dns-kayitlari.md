<div id="content" class="doc" role="main">

# DNS kayıtları

A kaydını IPv4 için, AAAA kaydını yalnızca çalışan IPv6 için oluştur.

## Amaç ve bağlam

A kaydını IPv4 için, AAAA kaydını yalnızca çalışan IPv6 için oluştur.

Bu başlık, **ağ, dns ve https hazırlığı** kapsamındaki hazırlık kararlarından biridir. Yapılacak işlem, sistemin mevcut durumuna göre uygulanmalıdır; komutların bir bölümünün yalnızca bilgi topladığı, diğerlerinin kalıcı değişiklik yaptığı unutulmamalıdır.

## Ön koşullar

- Hedef sunucu ve işletim sistemi sürümü bilinmeli.
- İşlem için gerekli hesap ve yetkiler doğrulanmalı.
- Yapılandırma değiştirilecekse mevcut değerler kaydedilmeli.
- Bağlantıyı veya sistemi etkileyebilecek işlemlerde kurtarma erişimi hazır olmalı.

## İlgili teknik terimler

Bu aşamada sık karşılaşılan kavramlar aşağıdadır. İlgili konuya göre gerekli terimleri öncelikle inceleyin.

DNS  
Alan adlarıyla ilişkili kayıtların sorgulandığı dağıtık sistem.

A  
IPv4 adres kaydı.

AAAA  
IPv6 adres kaydı.

CNAME  
Başka DNS adına takma ad kaydı.

TTL  
DNS kaydının önbellekte tutulabileceği süre.

TLS  
Ağ bağlantısına şifreleme ve kimlik doğrulama sağlayan protokol.

HTTP  
Web istek ve yanıtlarını tanımlayan uygulama protokolü.

HTTPS  
TLS ile korunan HTTP iletişimi.

Reverse proxy  
İstekleri arka uç hizmetlere aktaran sunucu.

ACME  
Sertifika işlemlerinin otomasyonu için protokol.

Nginx  
Web sunucusu ve ters vekil yazılımı.

## Uygulama ve komutlar

Önce komutun çalıştırılacağı ortamı ve hedef dosyaları kontrol edin. `SUNUCU_IP` gibi örnek değerleri gerçek değerlerle değiştirin.

<div class="command">

<div class="cmd-head">

Sunucu / ilgili terminal · Bash

Kopyala

</div>

    dig +short A app.ornek.com
    dig +short AAAA app.ornek.com

</div>

<div class="callout warn">

**Sık karşılaşılan hata**

IPv6 çalışmıyorsa AAAA kaydı ekleme.

</div>

## Doğrulama ve kabul ölçütü

<div class="callout">

**Beklenen sonuç**

dig çıktısı hedef IPv4/IPv6 adresleriyle eşleşmeli.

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

**Bu sayfanın odağı:** DNS kayıtları. Kullanıcının gördüğü sonuç; DNS çözümlemesi, ağ yönlendirmesi, TLS, ters vekil ve uygulama yanıtının birleşimidir. Bir katmandaki hata diğer katmanların sağlıklı olmasına rağmen hizmeti erişilemez gösterebilir.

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
