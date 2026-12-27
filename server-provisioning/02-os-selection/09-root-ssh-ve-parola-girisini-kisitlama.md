<div id="content" class="doc" role="main">

# root SSH ve parola girişini kısıtlama

Yalnızca anahtarlı sudo erişimi ve kurtarma konsolu doğrulandıktan sonra root/parola SSH girişini kapat.

## Amaç ve bağlam

Yalnızca anahtarlı sudo erişimi ve kurtarma konsolu doğrulandıktan sonra root/parola SSH girişini kapat.

Bu başlık, **i̇lk erişim ve kullanıcı yönetimi** kapsamındaki hazırlık kararlarından biridir. Yapılacak işlem, sistemin mevcut durumuna göre uygulanmalıdır; komutların bir bölümünün yalnızca bilgi topladığı, diğerlerinin kalıcı değişiklik yaptığı unutulmamalıdır.

## Ön koşullar

- Hedef sunucu ve işletim sistemi sürümü bilinmeli.
- İşlem için gerekli hesap ve yetkiler doğrulanmalı.
- Yapılandırma değiştirilecekse mevcut değerler kaydedilmeli.
- Bağlantıyı veya sistemi etkileyebilecek işlemlerde kurtarma erişimi hazır olmalı.

## İlgili teknik terimler

Bu aşamada sık karşılaşılan kavramlar aşağıdadır. İlgili konuya göre gerekli terimleri öncelikle inceleyin.

SSH  
Şifreli uzak bağlantı protokolü.

Host key  
Bağlanılan SSH sunucusunun kimliğini doğrulamak için kullanılan anahtar.

Public key  
Paylaşılabilen açık anahtar.

Private key  
Gizli tutulması gereken özel anahtar.

root  
Linux üzerinde UID 0 yetkisine sahip süper kullanıcı.

sudo  
Yetkilendirilmiş komutların başka kullanıcı yetkisiyle çalıştırılmasını sağlar.

UID  
Sayısal kullanıcı kimliği.

GID  
Sayısal grup kimliği.

authorized_keys  
SSH kullanıcı girişine izin verilen açık anahtarların listesi.

sshd  
OpenSSH sunucu süreci.

PAM  
Linux kimlik doğrulama ve oturum politikalarında kullanılabilen modüler altyapı.

## Uygulama ve komutlar

Önce komutun çalıştırılacağı ortamı ve hedef dosyaları kontrol edin. `SUNUCU_IP` gibi örnek değerleri gerçek değerlerle değiştirin.

<div class="command">

<div class="cmd-head">

Sunucu / ilgili terminal · Bash

Kopyala

</div>

    sudoedit /etc/ssh/sshd_config.d/99-hardening.conf
    # Dosyaya yazılacak ayarlar:
    # PermitRootLogin no
    # PasswordAuthentication no
    sudo sshd -t && sudo systemctl reload ssh

</div>

<div class="callout critical">

**Sık karşılaşılan hata**

Alternatif erişim olmadan parola ve root girişini aynı anda kapatma.

</div>

## Doğrulama ve kabul ölçütü

<div class="callout">

**Beklenen sonuç**

Anahtarlı yönetici oturumu ve sudo çalışırken root/parola girişi reddedilmeli.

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

**Bu sayfanın odağı:** root SSH ve parola girişini kısıtlama. Sunucuda ilk erişim, kimlik doğrulama ve yetkilendirme ayrı katmanlardır. Yönetici hesabını veya SSH politikasını değiştirirken ikinci bir oturumla yeni erişim yolunu doğrulamak, kendinizi dışarıda bırakma riskini azaltır.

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

Önce sağlayıcı konsolunu bulun, mevcut SSH oturumunu açık tutun, yeni erişimi bağımsız ikinci oturumdan sınayın; başarısızsa eski oturumdan geri alın.

Bu konu, yalnızca bir komutun sıfır çıkış koduyla bitmesiyle tamamlanmış sayılmaz. Beklenen işlevin gerçekten çalıştığı ve önceki işlevlerin bozulmadığı gösterilmelidir.

### Sık gözden kaçan risk

Yeni SSH anahtarıyla giriş doğrulanmadan parola veya root girişini kapatmayın; özel anahtarı sunucuya veya sağlayıcı paneline yüklemeyin.

### SSH için özel ayrıntı

Kimlik doğrulama başarısı, yetki seviyesi ve sunucu anahtarının doğruluğu ayrı ayrı kontrol edilmelidir.

**Ek doğrulama:** Bağlantı reddi, zaman aşımı ve kimlik doğrulama reddini farklı hata sınıfları olarak inceleyin.

### Öğrenme kontrolü

- Bu ayar neden gerekli ve hangi sorunu çözüyor?
- Yanlış yapılandırılırsa hangi belirtiyi görürüz?
- Çalıştığını hangi bağımsız testle doğrularız?
- Geri alma sırasında hangi erişim veya veri kaybı riski var?
