<div id="content" class="doc" role="main">

# IPv4, IPv6 ve erişim bilgileri

IPv4 ve IPv6 adreslerini kaydet; güvenlik duvarı her iki adres ailesini kapsamalı.

## Amaç ve bağlam

IPv4 ve IPv6 adreslerini kaydet; güvenlik duvarı her iki adres ailesini kapsamalı.

Bu başlık, **sunucu ve altyapı seçimi** kapsamındaki hazırlık kararlarından biridir. Yapılacak işlem, sistemin mevcut durumuna göre uygulanmalıdır; komutların bir bölümünün yalnızca bilgi topladığı, diğerlerinin kalıcı değişiklik yaptığı unutulmamalıdır.

## Ön koşullar

- Hedef sunucu ve işletim sistemi sürümü bilinmeli.
- İşlem için gerekli hesap ve yetkiler doğrulanmalı.
- Yapılandırma değiştirilecekse mevcut değerler kaydedilmeli.
- Bağlantıyı veya sistemi etkileyebilecek işlemlerde kurtarma erişimi hazır olmalı.

## İlgili teknik terimler

Bu aşamada sık karşılaşılan kavramlar aşağıdadır. İlgili konuya göre gerekli terimleri öncelikle inceleyin.

VPS  
Virtual Private Server; sanallaştırılmış kaynaklarla sunulan sunucu.

VDS  
Virtual Dedicated Server; kaynak ayrımı sağlayıcıya göre değişebilen ticari ad.

vCPU  
Sanal makineye sunulan mantıksal işlemci kapasitesi.

RAM  
Çalışan programların kullandığı geçici bellek.

NVMe  
Yüksek performanslı depolama erişim protokolü.

IPv4  
32 bitlik IP adresleme sürümü.

IPv6  
128 bitlik IP adresleme sürümü.

CIDR  
IP ağ önekini /24 gibi gösteren adresleme yöntemi.

KVM  
Linux çekirdeği temelli sanallaştırma altyapısı.

İmaj  
Hazır işletim sistemi görüntüsü.

Hypervisor  
Sanal makinelerin kaynaklarını yöneten sanallaştırma katmanı.

## Uygulama ve komutlar

Önce komutun çalıştırılacağı ortamı ve hedef dosyaları kontrol edin. `SUNUCU_IP` gibi örnek değerleri gerçek değerlerle değiştirin.

<div class="command">

<div class="cmd-head">

Sunucu / ilgili terminal · Bash

Kopyala

</div>

    ip -brief address
    ip route
    ip -6 route

</div>

<div class="callout warn">

**Sık karşılaşılan hata**

IPv6 varsa güvenlik duvarını yalnızca IPv4 için ayarlama.

</div>

## Doğrulama ve kabul ölçütü

<div class="callout">

**Beklenen sonuç**

ip çıktısındaki adresler sağlayıcı paneliyle eşleşmeli.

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

**Bu sayfanın odağı:** IPv4, IPv6 ve erişim bilgileri. Bu seçim uygulamanın gerçek iş yükü, beklenen büyüme, sağlayıcı sözleşmesi ve geri dönüş maliyetiyle birlikte değerlendirilmelidir. Aynı sayısal kapasiteyi sunan iki hizmet farklı kaynak garantileri taşıyabilir.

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
