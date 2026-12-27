<div id="content" class="doc" role="main">

# Yedekleme stratejisi

3-2-1 yedek yaklaşımını, şifrelemeyi, saklama süresini ve RPO/RTO hedeflerini belirle.

## Amaç ve bağlam

3-2-1 yedek yaklaşımını, şifrelemeyi, saklama süresini ve RPO/RTO hedeflerini belirle.

Bu başlık, **i̇zleme, bakım ve kurtarma** kapsamındaki hazırlık kararlarından biridir. Yapılacak işlem, sistemin mevcut durumuna göre uygulanmalıdır; komutların bir bölümünün yalnızca bilgi topladığı, diğerlerinin kalıcı değişiklik yaptığı unutulmamalıdır.

## Ön koşullar

- Hedef sunucu ve işletim sistemi sürümü bilinmeli.
- İşlem için gerekli hesap ve yetkiler doğrulanmalı.
- Yapılandırma değiştirilecekse mevcut değerler kaydedilmeli.
- Bağlantıyı veya sistemi etkileyebilecek işlemlerde kurtarma erişimi hazır olmalı.

## İlgili teknik terimler

Bu aşamada sık karşılaşılan kavramlar aşağıdadır. İlgili konuya göre gerekli terimleri öncelikle inceleyin.

systemd  
Linux üzerinde servisleri ve başka sistem birimlerini yöneten altyapı.

Unit  
systemd tarafından yönetilen yapılandırma birimi.

inode  
Dosya sistemi meta verisiyle ilişkili kayıt yapısı.

ACL  
Klasik sahip/grup/diğer izinlerini genişletebilen erişim listesi.

RPO  
Kabul edilebilir veri kaybının zaman hedefi.

RTO  
Hizmetin geri dönüş süresi hedefi.

Snapshot  
Depolamanın belirli andaki durum görüntüsü.

Swap  
Bellek yönetiminde kullanılabilen disk tabanlı alan.

OOM  
Bellek yetersizliği durumu.

journalctl  
Sistem günlüklerini sorgulayan araç.

## Uygulama yaklaşımı

Bu konu bir karar veya mimari değerlendirme gerektirir. Sağlayıcı belgelerini ve sistem envanterini kullanarak seçeneğinizi kaydedin. İlgili yapılandırmayı sonraki uygulama adımına geçmeden doğrulayın.

<div class="callout warn">

**Sık karşılaşılan hata**

Aynı sunucudaki tek kopyayı yedek sayma.

</div>

## Doğrulama ve kabul ölçütü

<div class="callout">

**Beklenen sonuç**

En az bir sunucu dışı yedek hedefi ve geri yükleme hedefi tanımlanmalı.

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

**Bu sayfanın odağı:** Yedekleme stratejisi. Bir kontrolün yapılandırılmış olması, arıza anında çalışacağını kanıtlamaz. Kurtarma hedefleri iş ihtiyacına göre belirlenmeli ve geri yükleme testleri üretimden ayrı bir ortamda gerçekleştirilmelidir.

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

### Yedekleme için özel ayrıntı

RPO kabul edilebilir veri kaybı aralığıdır; RTO hizmetin geri gelmesi için hedeflenen süredir.

**Ek doğrulama:** Aynı sağlayıcıdaki snapshot ile farklı erişim alanındaki geri yüklenebilir kopyayı ayırın.

### Öğrenme kontrolü

- Bu ayar neden gerekli ve hangi sorunu çözüyor?
- Yanlış yapılandırılırsa hangi belirtiyi görürüz?
- Çalıştığını hangi bağımsız testle doğrularız?
- Geri alma sırasında hangi erişim veya veri kaybı riski var?
