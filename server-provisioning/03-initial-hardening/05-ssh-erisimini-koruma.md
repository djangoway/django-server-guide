<div id="content" class="doc" role="main">

# SSH erişimini koruma

Anahtar kullanımı, ayrı hesap ve günlük takibi birincil SSH korumalarıdır.

## Amaç ve bağlam

Anahtar kullanımı, ayrı hesap ve günlük takibi birincil SSH korumalarıdır.

Bu başlık, **i̇şletim sistemi güvenliği** kapsamındaki hazırlık kararlarından biridir. Yapılacak işlem, sistemin mevcut durumuna göre uygulanmalıdır; komutların bir bölümünün yalnızca bilgi topladığı, diğerlerinin kalıcı değişiklik yaptığı unutulmamalıdır.

## Ön koşullar

- Hedef sunucu ve işletim sistemi sürümü bilinmeli.
- İşlem için gerekli hesap ve yetkiler doğrulanmalı.
- Yapılandırma değiştirilecekse mevcut değerler kaydedilmeli.
- Bağlantıyı veya sistemi etkileyebilecek işlemlerde kurtarma erişimi hazır olmalı.

## İlgili teknik terimler

Bu aşamada sık karşılaşılan kavramlar aşağıdadır. İlgili konuya göre gerekli terimleri öncelikle inceleyin.

APT  
Debian paket yönetim altyapısı.

dpkg  
Debian paketlerinin düşük seviyeli yönetim aracı.

CVE  
Bilinen güvenlik açıklarına verilen ortak tanımlayıcı.

nftables  
Linux ağ paket filtreleme kurallarının yönetim altyapısı.

Netfilter  
Linux çekirdeğinin paket işleme çerçevesi.

UFW  
Güvenlik duvarı kurallarını kolaylaştıran yönetim aracı.

TCP  
Bağlantı odaklı taşıma protokolü.

UDP  
Bağlantısız datagram taşıma protokolü.

Fail2ban  
Günlük kayıtlarına göre geçici erişim engeli uygulayabilen araç.

NTP  
Saatleri ağ üzerinden eşzamanlamak için kullanılan protokol.

journalctl  
systemd journal kayıtlarını sorgulayan araç.

## Uygulama ve komutlar

Önce komutun çalıştırılacağı ortamı ve hedef dosyaları kontrol edin. `SUNUCU_IP` gibi örnek değerleri gerçek değerlerle değiştirin.

<div class="command">

<div class="cmd-head">

Sunucu / ilgili terminal · Bash

Kopyala

</div>

    sudo journalctl -u ssh -n 50

</div>

<div class="callout warn">

**Sık karşılaşılan hata**

Sadece port numarasını değiştirerek güvenlik sağlandığını düşünme.

</div>

## Doğrulama ve kabul ölçütü

<div class="callout">

**Beklenen sonuç**

SSH günlüklerinde beklenmedik kimlik doğrulama hataları incelenmeli.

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

**Bu sayfanın odağı:** SSH erişimini koruma. İlk sertleştirme işlemleri bağımlılık sırasına tabidir. Önce mevcut durum ve kurtarma yolu belgelenmeli; ardından küçük değişiklikler tek tek uygulanmalı, her değişiklikten sonra erişim ve servis sağlığı doğrulanmalıdır.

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

### SSH için özel ayrıntı

Kimlik doğrulama başarısı, yetki seviyesi ve sunucu anahtarının doğruluğu ayrı ayrı kontrol edilmelidir.

**Ek doğrulama:** Bağlantı reddi, zaman aşımı ve kimlik doğrulama reddini farklı hata sınıfları olarak inceleyin.

### Öğrenme kontrolü

- Bu ayar neden gerekli ve hangi sorunu çözüyor?
- Yanlış yapılandırılırsa hangi belirtiyi görürüz?
- Çalıştığını hangi bağımsız testle doğrularız?
- Geri alma sırasında hangi erişim veya veri kaybı riski var?
