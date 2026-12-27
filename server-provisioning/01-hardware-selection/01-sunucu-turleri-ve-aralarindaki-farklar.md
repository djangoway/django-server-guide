<div id="content" class="doc" role="main">

# Sunucu türleri ve aralarındaki farklar

Sunucuları tek bir VPS–VDS–fiziksel sunucu sıralamasına indirgemek doğru değildir. Bir sunucuyu donanım sahipliği, sanallaştırma, hizmet modeli, işletim sistemi yönetimi, dağıtım biçimi ve kullanım amacı gibi birbirinden bağımsız eksenlerde değerlendirmek gerekir.

## Sunucu kavramı

Sunucu, başka sistemlerin isteklerine yanıt veren yazılımı veya bu yazılımı çalıştıran fiziksel/sanal bilgisayarı ifade edebilir. Bir Django uygulamasını yayımlarken çoğunlukla bir işletim sistemi, uygulama süreci, ağ erişimi ve kalıcı depolama gerekir. Bu bileşenlerin tamamını kendimiz yönetebileceğimiz gibi bir kısmını hizmet sağlayıcıya devredebiliriz.

<div class="callout">

**Önemli ayrım**

“VPS”, “bulut sunucusu”, “yönetilen sunucu” ve “web sunucusu” aynı sınıflandırmanın birbirini dışlayan seçenekleri değildir. Örneğin bulut altyapısındaki bir sanal makine aynı zamanda yönetilen hizmet olabilir; üzerinde Nginx çalıştırılıyorsa web sunucusu görevi de görür.

</div>

## Sunucuları sınıflandırmanın altı ekseni

| Eksen | Örnek türler | Asıl soru |
|----|----|----|
| Donanım tahsisi | Paylaşımlı, ayrılmış fiziksel | Fiziksel kaynaklar kimlerle paylaşılıyor? |
| Çalışma ortamı | Fiziksel makine, sanal makine, konteyner | İzolasyon hangi katmanda sağlanıyor? |
| Hizmet modeli | IaaS, PaaS, FaaS/serverless, SaaS | Hangi katmanı kim yönetiyor? |
| Yönetim sorumluluğu | Yönetilmeyen, yönetilen | Güncellemeleri ve arızaları kim ele alıyor? |
| Yerleşim | Yerinde (on-premises), barındırma, genel/özel/hibrit bulut | Altyapı nerede ve kimin denetiminde? |
| Hizmet amacı | Web, uygulama, veritabanı, dosya, DNS, proxy | Sunucu hangi görevi yerine getiriyor? |

## 1. Fiziksel donanım ve kaynak tahsisine göre

### Fiziksel sunucu (bare metal)

İşletim sisteminin fiziksel donanım üzerinde çalıştığı modeldir. Ayrılmış fiziksel sunucuda donanım belirli müşteriye tahsis edilir. Bu model, özel donanım ihtiyacı veya yüksek ve sürekli yükler için uygun olabilir. Ancak kapasite yükseltme, donanım arızası ve yedeklilik tasarımı daha fazla operasyon gerektirebilir.

### Paylaşımlı barındırma (shared hosting)

Birden fazla müşteri aynı işletim sistemi veya hizmet altyapısının belirli kaynaklarını paylaşabilir. Sağlayıcı genellikle web sunucusunu ve sistem yönetimini üstlenir. Düşük maliyetli olabilir fakat root erişimi, Python sürümü, süreç yönetimi ve Django dağıtım seçenekleri kısıtlanabilir.

### VPS (Virtual Private Server)

Sanallaştırılmış altyapıda sunulan sunucu ortamıdır. Genellikle işletim sistemi üzerinde yönetici yetkisi, belirli vCPU/RAM/disk kaynakları ve ağ bağlantısı sağlanır. Kaynaklar altta yatan fiziksel makineyle paylaşılabilir. Paylaşım ve performans garantileri sağlayıcının planına bağlıdır.

### VDS (Virtual Dedicated Server)

“Virtual Dedicated Server” adı bazı sağlayıcılarca daha ayrılmış kaynaklı sanal sunucular için kullanılır. Ancak VPS ve VDS arasındaki ayrım evrensel bir teknik standart değildir. CPU rezervasyonu, aşırı tahsis politikası, disk I/O sınırları ve sözleşme koşulları yazılı olarak incelenmelidir.

### Dedicated server

Fiziksel donanımın tek müşteriye ayrıldığı kiralama modelidir. Bare metal ile çoğu bağlamda örtüşür; ancak sağlayıcının sunduğu yönetim hizmetleri farklı olabilir.

## 2. Sanallaştırma ve izolasyon modeline göre

### Sanal makine (VM)

Hypervisor aracılığıyla sanal CPU, RAM, disk ve ağ kaynakları sağlanır. KVM, Hyper-V ve VMware ESXi örnek teknolojilerdir. Sanal makine kendi işletim sistemi çekirdeğini çalıştırabilir. Debian 13 kurulumunu bütünüyle yönetmek istediğimizde uygun bir modeldir.

### Konteyner

Linux konteynerleri çoğunlukla ana sistemin çekirdeğini paylaşır; süreç ve dosya sistemi izolasyonu gibi mekanizmalardan yararlanır. Docker ve Podman konteyner çalıştırma araçlarıdır. Konteyner, kendi başına fiziksel sunucunun veya sanal makinenin yerini alan bir donanım türü değildir.

### Paylaşımlı konteyner platformu

Kubernetes gibi platformlar uygulama konteynerlerini birden fazla makine üzerinde planlayabilir. Bu seçenek, orkestrasyon ve operasyon maliyeti nedeniyle tek bir küçük Django projesinin başlangıcında zorunlu değildir.

## 3. Hizmet sunum modeline göre

| Model | Sağlayıcı tipik olarak ne sunar? | Kullanıcı ne yönetir? |
|----|----|----|
| IaaS | Sanal makine, disk, ağ | İşletim sistemi, paketler, uygulama ve çoğu güvenlik ayarı |
| PaaS | Uygulama çalıştırma platformu | Uygulama kodu, yapılandırma, veri ve platformun bıraktığı sorumluluklar |
| FaaS / serverless | Olayla tetiklenen çalışma ortamı | Fonksiyon kodu, izinler, bağımlılıklar, veri ve maliyet kontrolü |
| SaaS | Hazır kullanılan yazılım hizmeti | Kullanıcılar, veriler, erişim politikaları ve hizmete özgü ayarlar |

“Serverless”, fiziksel sunucu bulunmadığı anlamına gelmez. Sunucunun işletilmesiyle ilgili belirli sorumlulukların kullanıcıdan soyutlandığını anlatır. Her Django projesi FaaS üzerinde aynı kolaylıkla çalışmaz; çalışma süresi, bağlantı yönetimi ve kalıcı dosya gereksinimleri değerlendirilmelidir.

## 4. Yerleşim ve bulut modeline göre

- **On-premises:** Donanım kurumun kendi ortamındadır; enerji, ağ, fiziksel güvenlik ve donanım bakımı kurumun sorumluluğunda olabilir.
- **Colocation:** Müşteriye ait donanım üçüncü taraf veri merkezinde barındırılır.
- **Public cloud:** Genel kullanıma sunulan sağlayıcı altyapısından hizmet alınır.
- **Private cloud:** Belirli kuruma ayrılmış bulut yönetim altyapısıdır.
- **Hybrid cloud:** Farklı yerleşim ve bulut ortamları bütünleşik kullanılır.
- **Edge:** İşlem kaynakları veri üretim veya tüketim noktasına yakın konumlandırılır.

## 5. Yönetim sorumluluğuna göre

**Yönetilmeyen (unmanaged)** hizmette işletim sistemi güncellemeleri, SSH, güvenlik duvarı, uygulama ve yedekleme sorumluluğu büyük ölçüde müşteridedir. **Yönetilen (managed)** hizmette sağlayıcı belirli görevleri üstlenir; kapsam sözleşmeye göre değişir. “Managed” etiketi, Django uygulamasındaki bütün güvenlik sorunlarının sağlayıcı tarafından çözüleceği anlamına gelmez.

## 6. Üstlenilen göreve göre

- **Web sunucusu:** HTTP isteklerini karşılar; Nginx ve Apache örneklerdir.
- **Uygulama sunucusu:** Django gibi uygulamaların kodunu çalıştırır; Gunicorn veya ASGI sunucuları kullanılabilir.
- **Veritabanı sunucusu:** PostgreSQL gibi veritabanı hizmetlerini çalıştırır.
- **Dosya sunucusu:** Dosyaları ağ üzerinden sunar.
- **DNS sunucusu:** Alan adlarıyla ilişkili DNS sorgularını yanıtlar.
- **Proxy/reverse proxy:** Ağ isteklerini başka hizmetlere iletir.

Aynı makine bu görevlerden birden fazlasını üstlenebilir. Ancak iş yükü, güvenlik ve ölçeklendirme gereksinimleri büyüdükçe görevlerin ayrılması yararlı olabilir.

## Django projeleri için seçim yöntemi

1.  İşletim sistemi üzerinde root/sudo erişimi gerekiyor mu?
2.  Birden fazla Django projesi ve servis çalışacak mı?
3.  PostgreSQL aynı sunucuda mı çalışacak?
4.  CPU, RAM ve disk performansı ölçülüp artırılabilecek mi?
5.  Sağlayıcı web konsolu, kurtarma ve yedekleme sunuyor mu?
6.  Uygulamanın çalışma modeli PaaS ile uyumlu mu?
7.  Bakım sorumluluğu ve toplam maliyet kabul edilebilir mi?

<div class="callout">

**Bu kılavuz için çalışma varsayımı**

Debian 13 üzerinde işletim sistemi seviyesinde kontrol istediğimiz için başlangıç hedefi, yönetilmeyen veya sorumlulukları açıkça tanımlanmış bir sanal makine/VPS olabilir. Bu bir zorunluluk değil, kılavuzun SSH, APT ve sistem güvenliği adımlarını uygulayabilmek için seçtiği kapsamdır.

</div>

<div class="callout warn">

**Sık hata**

“Bulut daha güvenlidir”, “VDS her zaman ayrılmış çekirdektir” veya “fiziksel sunucu mutlaka daha hızlıdır” gibi genellemelerle karar vermeyin. Kaynak tahsis modelini, arıza alanlarını, ağ sınırlarını ve yönetim sorumluluğunu sağlayıcının belgeleriyle doğrulayın.

</div>

## Kabul ölçütleri

- Fiziksel, sanal ve konteyner çalışma ortamları ayırt edilebiliyor.
- VPS/VDS adlarının tek başına kaynak garantisi vermediği biliniyor.
- IaaS, PaaS ve serverless arasındaki sorumluluk farkları açıklanabiliyor.
- Django için seçilen altyapının gerekçesi belgelenmiş.
- Sağlayıcı konsolu, yedek ve yükseltme seçenekleri kontrol edilmiş.

</div>

---

## Uygulama öncesi karar ve risk değerlendirmesi

**Bu sayfanın odağı:** Sunucu türleri ve aralarındaki farklar. Bu seçim uygulamanın gerçek iş yükü, beklenen büyüme, sağlayıcı sözleşmesi ve geri dönüş maliyetiyle birlikte değerlendirilmelidir. Aynı sayısal kapasiteyi sunan iki hizmet farklı kaynak garantileri taşıyabilir.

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
