# 04. İşletim sistemi seçimi

Sunucu türünü, donanım kaynaklarını ve hizmet sağlayıcısını belirledikten sonra sıra, sunucunun hangi işletim sistemiyle çalışacağını seçmeye gelir.

İşletim sistemi seçimi, sunucunun kurulumu sırasında verilen en önemli teknik kararlardan biridir. Çünkü bu karar yalnızca sunucunun nasıl kullanılacağını değil; güvenlik güncellemelerini, yazılım uyumluluğunu, bakım süreçlerini, otomasyon olanaklarını ve uzun vadeli işletme maliyetlerini de etkiler.

Örneğin bir sunucu sağlayıcısı aşağıdaki işletim sistemlerini sunabilir:

- Debian
- Ubuntu Server
- Red Hat Enterprise Linux
- Rocky Linux
- AlmaLinux
- Fedora Server
- openSUSE Leap
- SUSE Linux Enterprise Server
- FreeBSD
- Windows Server

Bu seçeneklerin hepsi aynı amaçlarla geliştirilmemiştir. Bazıları uzun süreli kararlılığı ve öngörülebilir güncelleme süreçlerini önceliklendirirken bazıları daha güncel yazılımları veya belirli kurumsal ekosistemlerle uyumluluğu öne çıkarır.

**En iyi sunucu işletim sistemi diye herkes için geçerli tek bir seçenek yoktur.** Doğru seçim; çalıştırılacak uygulamaların gereksinimlerine, yönetim deneyimine, güvenlik beklentilerine ve bakım kapasitesine bağlıdır.

Bu bölümde önce sunucu işletim sistemlerini sınıflandıracak, ardından temel farklılıklarını inceleyecek ve son olarak Django projeleri için nasıl seçim yapılabileceğini değerlendireceğiz.

---

## 1. Sunucu işletim sistemi nedir?

İşletim sistemi (Operating System, OS), bilgisayarın donanım kaynaklarını yöneten ve uygulamaların çalışması için gerekli ortamı sağlayan yazılım sistemidir.

Bir sunucu üzerinde işletim sistemi temel olarak şu görevleri gerçekleştirir:

- CPU ve bellek kaynaklarını yönetmek
- Diskleri ve dosya sistemlerini kullanıma sunmak
- Ağ bağlantılarını yönetmek
- Kullanıcı ve erişim yetkilerini denetlemek
- Çalışan süreçleri yönetmek
- Sistem servislerini başlatmak ve durdurmak
- Güvenlik mekanizmalarını uygulamak
- Uygulamalara sistem hizmetleri sağlamak

Örneğin Django uygulamamızın çalıştığı bir sunucuda işletim sistemi:

1. Python süreçlerini başlatır.
2. Süreçlerin CPU ve RAM kullanmasını sağlar.
3. Uygulamanın dosyalara erişimini yönetir.
4. Ağ bağlantılarını uygulamalara ulaştırır.
5. Sistem servislerinin çalışmasını denetler.

Bu nedenle işletim sistemi yalnızca uygulamanın kurulduğu bir ortam değildir. Sunucunun bütün çalışma düzeninin temelidir.

### 1.1. İşletim sistemi ile dağıtım arasındaki fark

Linux dünyasında sıkça karşılaşacağımız kavramlardan biri **Linux dağıtımıdır (Linux distribution)**.

Linux, teknik olarak işletim sistemi çekirdeğinin adıdır. Çekirdek (kernel), donanım kaynaklarıyla yazılımlar arasındaki temel iletişimi yönetir.

Debian, Ubuntu ve Fedora gibi sistemler ise Linux çekirdeğini çeşitli sistem araçları, paket yöneticileri ve yapılandırmalarla bir araya getiren dağıtımlardır.

Örneğin Debian dağıtımı:

- Linux çekirdeği
- GNU ve diğer kullanıcı alanı araçları
- APT paket yönetimi
- Sistem servisleri
- Güvenlik güncelleme altyapısı
- Debian paket depoları

bileşenlerinden oluşur.

**İki dağıtım aynı Linux çekirdeği ailesini kullanmasına rağmen farklı yönetim araçlarına, yazılım sürümlerine ve bakım politikalarına sahip olabilir.**

---

## 2. Sunucu işletim sistemlerinin temel aileleri

### 2.1. Linux tabanlı işletim sistemleri

Linux dağıtımları sunucu altyapılarında yaygın olarak kullanılır:

- Debian
- Ubuntu Server
- Red Hat Enterprise Linux
- Rocky Linux
- AlmaLinux
- Fedora Server
- SUSE Linux Enterprise Server
- openSUSE
- Arch Linux

Linux dağıtımlarının önemli avantajları arasında geniş yazılım desteği, otomasyon olanakları ve farklı kullanım senaryolarına uygun seçenekler bulunur.

Ancak bütün Linux dağıtımları aynı şekilde yönetilmez. Debian ve Ubuntu genellikle APT kullanırken RHEL ailesindeki dağıtımlar DNF kullanır. Paket depoları, sürüm politikaları ve güvenlik bakım süreçleri de farklılaşabilir.

### 2.2. BSD tabanlı işletim sistemleri

BSD ailesi, Unix kökenli işletim sistemlerini içerir:

- FreeBSD
- OpenBSD
- NetBSD

BSD sistemleri Linux dağıtımı değildir. Kendi çekirdeklerine ve sistem bileşenlerine sahiptirler.

FreeBSD, işletim sisteminin temel bileşenlerini bütünleşik bir proje yaklaşımıyla geliştirir. OpenBSD ise güvenlik odaklı geliştirme yaklaşımıyla tanınır.

Bu sistemler belirli ağ, güvenlik ve altyapı görevlerinde tercih edilebilir. Ancak bir uygulamanın Linux üzerinde çalışması, BSD üzerinde hiçbir değişiklik gerektirmeden çalışacağını garanti etmez.

### 2.3. Windows Server

Windows Server, Microsoft tarafından geliştirilen sunucu işletim sistemi ailesidir. Özellikle Microsoft teknolojileriyle bütünleşen kurumsal altyapılarda kullanılır.

Örnekler:

- Active Directory Domain Services
- Group Policy
- Windows tabanlı kurumsal uygulamalar
- IIS
- Microsoft ekosistemiyle bütünleşik yönetim

Windows Server, Linux dağıtımlarından farklı lisanslama ve yönetim modellerine sahiptir. İşletim sistemi seçerken teknik uyumluluk yanında lisans maliyetleri ve yönetim deneyimi de dikkate alınmalıdır.

---

## 3. Linux dağıtımları arasındaki temel farklar

### 3.1. Paket yönetimi

Paket yöneticisi, işletim sistemine yazılım kurmak, güncellemek ve kaldırmak için kullanılan araçtır.

| Dağıtım ailesi | Paket biçimi | Yaygın paket yöneticisi |
|---|---|---|
| Debian | `.deb` | APT |
| Ubuntu | `.deb` | APT |
| RHEL | `.rpm` | DNF |
| Rocky Linux | `.rpm` | DNF |
| AlmaLinux | `.rpm` | DNF |
| Fedora | `.rpm` | DNF |
| openSUSE | `.rpm` | Zypper |
| Arch Linux | `.pkg.tar.zst` | Pacman |
| FreeBSD | FreeBSD paket biçimi | pkg |

Örneğin Debian üzerinde:

```bash
sudo apt update
```

komutu yapılandırılmış APT depolarından paket dizini bilgilerini yeniler. RHEL ailesinde benzer paket yönetimi görevleri DNF üzerinden gerçekleştirilir.

Paket yöneticilerinin komutları birebir aynı davranışı göstermeyebilir.

**Önemli:** Bir dağıtım için hazırlanmış kurulum talimatları başka bir dağıtıma doğrudan uygulanmamalıdır.

### 3.2. Yazılım sürümleri

Dağıtımların önemli farklılıklarından biri, paket depolarında hangi yazılım sürümlerini sunduklarıdır.

Bazıları yeni sürümleri hızlı sunar; bazıları belirli bir sürüm boyunca yazılım değişikliklerini kontrollü biçimde gerçekleştirir.

**Kararlılık odaklı yaklaşım:** Büyük sürüm değişiklikleri daha sınırlıdır. Güvenlik düzeltmeleri mevcut paket sürümlerine geri taşınabilir.

**Güncellik odaklı yaklaşım:** Yeni yazılım sürümleri daha hızlı sunulur. Ancak değişiklik sıklığı daha yüksek olabilir.

**Bir paketin sürüm numarasının eski görünmesi, mutlaka güvenlik açıklarının giderilmediği anlamına gelmez.** Dağıtım geliştiricileri güvenlik düzeltmelerini mevcut paket sürümüne uygulayabilir. Bu işleme *backporting* denir.

Güvenlik durumunu yalnızca yazılımın sürüm numarasına bakarak değerlendirmemeliyiz.

### 3.3. Sürüm ve güncelleme politikaları

**Sabit sürümlü dağıtımlar (fixed release):** Belirli aralıklarla ana sürümler yayımlanır. Debian Stable ve Ubuntu LTS örnekleridir.

**Sürekli güncellenen dağıtımlar (rolling release):** Yazılımlar düzenli güncellenir ve sistem sürekli gelişen bir sürüm hattında ilerler. Arch Linux bilinen örneklerdendir.

Rolling release modeli her zaman güvensiz veya kararsız değildir. Ancak üretim sunucularında güncelleme sıklığı, değişiklik yönetimi ve test gereksinimleri açısından farklı bir operasyonel yaklaşım gerektirebilir.

---

## 4. Önemli sunucu işletim sistemlerini tanıyalım

### 4.1. Debian

Debian, topluluk tarafından geliştirilen, özgür yazılım ilkelerini benimseyen köklü bir Linux dağıtımıdır. Stable sürüm hattı, öngörülebilir bakım ve kontrollü yazılım değişiklikleri isteyen sunucularda değerlendirilebilir.

Öne çıkan özellikleri:

- APT paket yönetimi
- Geniş paket depoları
- Topluluk temelli geliştirme
- Kararlılık odaklı Stable sürüm hattı
- Yaygın sunucu yazılımlarıyla uyumluluk

**Hangi durumlarda tercih edilebilir?** Uzun süre çalışacak web sunucuları, Django ve Python uygulamaları, veritabanı sunucuları, kendi altyapısını yöneten ekipler ve kontrollü güncelleme isteyen sistemler.

**Dikkat:** Stable depolarındaki bazı yazılımlar en yeni ana sürümde olmayabilir. Bu her zaman dezavantaj değildir; gerekli yazılım sürümleri önceden kontrol edilmelidir.

### 4.2. Ubuntu Server

Ubuntu, Debian tabanlı bir Linux dağıtımıdır. Canonical tarafından geliştirilir ve sunucu, bulut ve geliştirme ortamlarında yaygın biçimde kullanılır.

Ubuntu Server'ın LTS (Long Term Support) sürümleri, uzun süreli bakım isteyen sistemler için tasarlanır.

Öne çıkan özellikleri:

- APT paket yönetimi
- LTS sürüm modeli
- Geniş dokümantasyon ve topluluk
- Bulut platformlarıyla yaygın bütünleşme
- Canonical tarafından sunulan ticari destek seçenekleri

**Hangi durumlarda tercih edilebilir?** Bulut altyapıları, Django ve Python uygulamaları, Ubuntu ekosistemine alışkın ekipler ve ticari destek isteyen kuruluşlar.

**Dikkat:** LTS desteğinin kapsamı kullanılan depolar ve ek destek hizmetlerine göre değişebilir. Bütün paketlerin aynı süre desteklendiğini varsaymayın.

### 4.3. Red Hat Enterprise Linux

Red Hat Enterprise Linux (RHEL), kurumsal kullanım için geliştirilen Linux dağıtımıdır. Ticari destek, sertifikasyon ve kurumsal yazılım uyumluluğunun önemli olduğu ortamlarda değerlendirilir.

Öne çıkan özellikleri:

- DNF paket yönetimi
- Kurumsal destek seçenekleri
- Güvenlik ve uyumluluk araçları
- Donanım ve yazılım sertifikasyonları
- Kurumsal yaşam döngüsü yönetimi

**Hangi durumlarda tercih edilebilir?** Kurumsal altyapılar, ticari destek gerektiren sistemler, belirli sertifikasyonlara bağımlı uygulamalar ve standartlaştırılmış büyük sunucu ortamları.

**Dikkat:** Abonelik ve destek koşulları kullanım senaryosuna göre incelenmelidir.

### 4.4. Rocky Linux ve AlmaLinux

Rocky Linux ve AlmaLinux, RHEL ekosistemiyle uyumluluğu hedefleyen dağıtımlardır. RHEL ailesindeki araçları ve yönetim yaklaşımını kullanmak isteyen kuruluşlar için değerlendirilebilir.

Öne çıkan özellikleri:

- DNF paket yönetimi
- RHEL ekosistemine yakınlık
- Kurumsal sunucu kullanımına odaklanma
- Topluluk ve kuruluş destekli geliştirme modelleri

Ancak iki projenin yönetişim, uyumluluk ve sürüm politikalarının tamamen aynı olduğu varsayılmamalıdır.

**Önemli:** RHEL ile uyumluluk hedefi, her yazılımın veya donanımın otomatik olarak aynı sertifikasyon kapsamına girdiği anlamına gelmez.

### 4.5. Fedora Server

Fedora Server, daha güncel teknolojileri kullanıma sunmaya odaklanan Linux dağıtımlarından biridir.

Yeni yazılım sürümlerini ve Linux ekosistemindeki gelişmeleri daha erken kullanmak isteyenler için değerlendirilebilir. Ancak daha sık sürüm geçişi ve bakım gereksinimi, uzun süre değişmeden çalışması beklenen sistemlerde ek operasyonel yük oluşturabilir.

### 4.6. SUSE Linux Enterprise Server ve openSUSE

SUSE Linux Enterprise Server (SLES), kurumsal kullanım ve destek seçenekleri sunan Linux dağıtımıdır. openSUSE ise farklı sürüm modelleri bulunan bir Linux projesidir.

Bu sistemlerde Zypper paket yönetimiyle karşılaşabiliriz. SUSE ekosistemini kullanan kuruluşlarda ve belirli kurumsal uygulamalarda değerlendirilebilir.

### 4.7. FreeBSD

FreeBSD, Linux dağıtımı olmayan Unix benzeri bir işletim sistemidir. Kendi çekirdeğine ve temel sistem bileşenlerine sahiptir.

Öne çıkan özellikleri:

- Bütünleşik temel sistem geliştirme yaklaşımı
- Jails teknolojisi
- ZFS desteği
- Ağ ve depolama özellikleri

FreeBSD belirli altyapı görevlerinde güçlü bir seçenek olabilir. Ancak Linux için hazırlanmış uygulama dağıtım araçları, sürücüler veya paketler doğrudan uyumlu olmayabilir.

### 4.8. Windows Server

Windows Server, özellikle Microsoft teknolojilerine dayanan kurumsal sistemlerde değerlendirilir. Active Directory, Group Policy, IIS ve Windows tabanlı uygulamalarla bütünleşme gereksinimleri seçimde etkili olabilir.

Django geliştirmek için Windows Server kullanmak zorunlu değildir. Python ve Django farklı işletim sistemlerinde çalışabilse de dağıtım, süreç yönetimi ve sunucu araçları işletim sistemine göre farklılaşır.

---

## 5. İşletim sistemi seçerken hangi ölçütlere bakmalıyız?

### 5.1. Uygulama uyumluluğu

**Çalıştıracağımız yazılımlar bu işletim sistemini destekliyor mu?**

Django uygulamasında Python, PostgreSQL, Nginx, Gunicorn, Redis ve Celery gibi bileşenler kullanılabilir.

Bunların işletim sistemiyle uyumluluğu ve gerekli sürümlerinin nasıl sağlanacağı araştırılmalıdır. Bir yazılımın kurulabiliyor olması, üretim ortamında resmî olarak desteklendiği anlamına gelmez.

### 5.2. Güvenlik güncellemeleri

Şu sorulara yanıt aranmalıdır:

1. Sürümün destek bitiş tarihi nedir?
2. Güvenlik güncellemeleri hangi paketleri kapsıyor?
3. Ek destek hizmeti gerekiyor mu?
4. Güvenlik duyuruları nereden takip ediliyor?
5. Ana sürüm yükseltmeleri nasıl gerçekleştiriliyor?

**Önemli:** Bir işletim sisteminin çalışmaya devam etmesi, güvenlik desteğinin devam ettiği anlamına gelmez.

### 5.3. Yönetim deneyimi

Ekip Debian veya Ubuntu konusunda deneyimliyse farklı bir dağıtıma geçmek öğrenme ve bakım maliyetini artırabilir. Ancak yalnızca alışkanlık nedeniyle seçim yapmak da doğru değildir.

İşletim sistemi, uygulamanın gereksinimleriyle birlikte değerlendirilmelidir.

### 5.4. Dokümantasyon ve topluluk

Özellikle şu kaynakların bulunması değerlidir:

- Resmî kurulum belgeleri
- Güvenlik duyuruları
- Paket yönetimi belgeleri
- Sürüm yükseltme rehberleri
- Bilinen sorunlar
- Topluluk destek kanalları

İnternette çok sayıda rehber bulunması, hepsinin doğru veya güncel olduğu anlamına gelmez.

### 5.5. Otomasyon ve yönetim araçları

Birden fazla sunucu yönetilecekse otomasyon desteği önem kazanır. Ansible gibi araçlarla farklı Linux dağıtımları yönetilebilir.

Ancak paket adları, servis yapılandırmaları ve dosya yolları dağıtımlar arasında farklı olabilir. Otomasyon kodları hedef işletim sistemine uygun hazırlanmalıdır.

### 5.6. Lisans ve toplam maliyet

İşletim sisteminin ücretsiz indirilebilmesi, toplam işletme maliyetinin sıfır olduğu anlamına gelmez.

Maliyet kalemleri arasında ticari destek, lisans veya abonelik, yönetim araçları, eğitim, bakım süresi, sürüm yükseltmeleri ve uyumluluk gereksinimleri bulunabilir.

---

## 6. İşletim sistemlerini karşılaştırma

| İşletim sistemi | Temel yaklaşım | Paket yönetimi | Öne çıkan kullanım |
|---|---|---|---|
| Debian Stable | Kontrollü değişiklik ve kararlılık | APT | Genel amaçlı Linux sunucuları |
| Ubuntu Server LTS | Uzun süreli bakım ve geniş ekosistem | APT | Bulut ve uygulama sunucuları |
| RHEL | Kurumsal destek ve sertifikasyon | DNF | Kurumsal altyapılar |
| Rocky Linux | RHEL ekosistemiyle uyumluluk | DNF | Kurumsal Linux iş yükleri |
| AlmaLinux | RHEL ekosistemiyle uyumluluk | DNF | Kurumsal Linux iş yükleri |
| Fedora Server | Güncel teknolojiler | DNF | Güncel Linux teknolojilerini kullanan sunucular |
| SLES | Kurumsal destek | Zypper | SUSE ekosistemi |
| FreeBSD | Bütünleşik Unix benzeri sistem | pkg | Ağ, depolama ve özel altyapılar |
| Windows Server | Microsoft kurumsal ekosistemi | Windows araçları | Windows tabanlı kurumsal sistemler |

Bu tablo bir performans sıralaması değildir. Aynı donanım üzerinde hangi işletim sisteminin daha hızlı çalışacağı, kullanılan uygulamalara ve yapılandırmaya bağlıdır.

---

## 7. Django projeleri için işletim sistemi seçimi

Django, Python tabanlı bir web çatısıdır. Bu nedenle Python ekosistemiyle uyumluluk önemli bir ölçüttür.

Ancak üretim ortamında uygulama sunucusu, ters vekil sunucu, veritabanı, arka plan görevleri, güvenlik duvarı, TLS sertifikaları, sistem servisleri, günlükleme ve izleme bileşenleri de yönetilebilir olmalıdır.

### 7.1. Debian mı Ubuntu Server mı?

Debian Stable ve Ubuntu Server LTS, Django projeleri için değerlendirilebilecek iki yaygın seçenektir. Her ikisi de APT kullanır ve geniş yazılım depolarına sahiptir.

Ancak sürüm politikaları, paket sürümleri, destek kapsamları ve bazı varsayılan yapılandırmaları farklı olabilir.

**Debian Stable**, kontrollü değişiklikler ve topluluk temelli bir dağıtım isteyenler için uygun olabilir.

**Ubuntu Server LTS**, Ubuntu ekosistemi, Canonical destek seçenekleri veya belirli bulut bütünleşmeleri isteyenler için uygun olabilir.

Doğru karar yalnızca dağıtımın popülerliğine göre verilmemelidir.

### 7.2. RHEL ailesi ne zaman mantıklıdır?

Bir kuruluş hâlihazırda RHEL tabanlı altyapı kullanıyorsa Django uygulamasını aynı ekosistemde çalıştırmak yönetim açısından avantaj sağlayabilir.

Mevcut Ansible yapılandırmaları, güvenlik politikaları, izleme sistemleri ve kurumsal destek sözleşmeleri RHEL ekosistemiyle bütünleşmiş olabilir. Bu durumda yalnızca Django için Debian'a geçmek gereksiz operasyonel farklılık oluşturabilir.

### 7.3. Windows Server ne zaman seçilebilir?

Django uygulaması Windows Server üzerinde de çalıştırılabilir. Ancak Windows'a özgü gereksinim bulunmuyorsa Linux dağıtımları çoğu Django sunucu senaryosunda daha doğal bir işletim ortamı sunabilir.

Windows Server seçimi mevcut Windows altyapısı, kurumsal yönetim politikaları veya Windows'a bağımlı bileşenlerle gerekçelendirilebilir.

### 7.4. En güncel işletim sistemi her zaman en iyi seçim midir?

Hayır. Üretim sunucusunda önemli olan yalnızca en yeni yazılımlara sahip olmak değildir.

Güvenlik desteği, yazılım uyumluluğu, sürüm kararlılığı, bakım yükü, yükseltme kolaylığı ve ekip deneyimi birlikte değerlendirilmelidir.

**Önemli:** Yeni sürüm daha fazla özellik sunabilir; ancak uygulamanın ihtiyaç duymadığı değişiklikleri de beraberinde getirebilir.

---

## 8. Örnek karar senaryoları

### Senaryo A: Küçük bir Django projesi

Bir geliştirici kendi Django uygulamasını VPS üzerinde yayımlamak istiyor.

Gereksinimleri:

- Python ve PostgreSQL
- Nginx
- SSH üzerinden yönetim
- Düşük işletme maliyeti
- Güvenlik güncellemeleri
- Kolay dokümantasyon erişimi

Debian Stable veya Ubuntu Server LTS değerlendirilebilir. Seçim geliştiricinin deneyimine ve gerekli paket sürümlerine göre yapılabilir.

### Senaryo B: Kurumsal Django uygulaması

Bir kuruluşun mevcut sunucuları RHEL ailesini kullanıyor. Standart güvenlik politikaları, yönetim otomasyonları, kurumsal destek anlaşmaları ve RHEL deneyimli ekipleri bulunuyor.

Bu durumda Django uygulamasını RHEL ailesinde çalıştırmak daha sürdürülebilir olabilir.

### Senaryo C: Windows altyapısına bağımlı uygulama

Bir kuruluşun uygulaması Windows'a özgü servislerle sıkı biçimde bütünleşiyor. Windows Server değerlendirilebilir. Ancak uygulamanın gerçekten Windows'a bağımlı olup olmadığı araştırılmalıdır.

### Senaryo D: Güncel teknolojilerin test edildiği ortam

Bir ekip yeni Linux teknolojilerini ve yazılım sürümlerini denemek istiyor. Fedora Server gibi daha güncel sürüm yaklaşımı sunan sistemler değerlendirilebilir. Ancak bu tercih, üretim sunucusunun bakım gereksinimleriyle karıştırılmamalıdır.

---

## 9. İşletim sistemi seçimi için adım adım karar yöntemi

### Adım 1: Uygulama gereksinimlerini yazın

Önce çalıştırılacak yazılımları belirleyin: Python, Django, PostgreSQL, Nginx, Gunicorn vb. Ardından gerekli sürümleri ve işletim sistemi desteklerini araştırın.

### Adım 2: Destek süresini inceleyin

Seçilecek işletim sistemi sürümünün ne kadar süre destekleneceğini ve güvenlik güncellemelerinin kapsamını öğrenin.

### Adım 3: Yönetim kapasitesini değerlendirin

Sunucuyu kim yönetecek? Ekip hangi işletim sistemlerinde deneyimli? Güncelleme ve sorun giderme süreçleri nasıl yürütülecek?

### Adım 4: Sağlayıcı desteğini kontrol edin

Sunucu sağlayıcısı seçilen işletim sistemini resmî imaj olarak sunuyor mu? Kurtarma konsolu ve yeniden kurulum seçenekleri mevcut mu?

### Adım 5: Deneme kurulumu yapın

Mümkünse geçici bir sunucuda şu konuları test edin:

1. SSH erişimi
2. Paket depoları
3. Güvenlik güncellemeleri
4. Python kurulumu
5. Uygulama bağımlılıkları
6. Servis yönetimi
7. Günlükleme
8. Kurtarma olanakları

### Adım 6: Kararı belgelendirin

Son seçim yalnızca “bu dağıtımı seviyoruz” gerekçesine dayanmamalıdır.

Örneğin:

> Debian Stable seçildi çünkü uygulamanın gerektirdiği yazılımları destekliyor, ekip APT yönetiminde deneyimli ve uzun süreli bakım için kontrollü sürüm yaklaşımı tercih ediliyor.

Bu açıklama, gelecekte işletim sistemi değişikliği gerektiğinde kararın neden verildiğini anlamayı kolaylaştırır.

---

## 10. İşletim sistemi seçimi kontrol listesi

| Kontrol | Araştırılması gereken bilgi |
|---|---|
| Uyumluluk | Uygulama ve bağımlılıkları destekleniyor mu? |
| Güvenlik | Güvenlik güncellemeleri sağlanıyor mu? |
| Yaşam döngüsü | Sürümün destek bitiş tarihi nedir? |
| Paket yönetimi | Paket depoları ve yönetim araçları uygun mu? |
| Yönetim | Ekip bu sistemde deneyimli mi? |
| Dokümantasyon | Resmî belgeler yeterli mi? |
| Otomasyon | Mevcut otomasyon araçlarıyla uyumlu mu? |
| Sağlayıcı | Sunucu sağlayıcısı resmî imaj sunuyor mu? |
| Kurtarma | Sistem kurtarma araçları mevcut mu? |
| Maliyet | Lisans, destek ve bakım maliyetleri uygun mu? |
| Yükseltme | Ana sürüm yükseltme yolu açık mı? |
| Taşınabilirlik | Uygulama başka işletim sistemine taşınabilir mi? |

---

## 11. Bu kılavuzda neden Debian 13 kullanıyoruz?

Bu bölümün amacı Debian'ı diğer işletim sistemlerinden üstün göstermek değildir. Kılavuzun sonraki aşamalarında somut ve tutarlı bir uygulama ortamına ihtiyaç duyuyoruz.

Bu nedenle örnek sunucu işletim sistemi olarak **Debian 13 (Trixie)** kullanıyoruz.

Bu tercih şu gerekçelere dayanıyor:

1. Debian'ın Stable sürüm yaklaşımı, kontrollü sunucu yönetimi için uygun bir temel sunar.
2. APT paket yönetimi üzerinden sistem güncelleme ve yazılım kurulum süreçlerini ayrıntılı biçimde öğrenebiliriz.
3. Python, Django, PostgreSQL ve Nginx gibi bileşenler Debian üzerinde kullanılabilir.
4. Resmî Debian belgeleri ve güvenlik duyuruları üzerinden işlemleri doğrulayabiliriz.
5. Tek bir dağıtımı temel almak, kılavuzdaki komutların ve yapılandırmaların tutarlı olmasını sağlar.

**Debian 13, bu kılavuzun uygulama ortamıdır; bütün sunucu projeleri için zorunlu işletim sistemi değildir.**

Ubuntu Server, RHEL veya başka bir işletim sistemi seçen okuyucu da karar verme ilkelerinden yararlanabilir. Ancak sonraki uygulama adımlarındaki komutları ve yapılandırmaları kendi işletim sistemine uyarlaması gerekebilir.

---

## 12. Bölüm özeti

1. **Linux dağıtımları aynı çekirdek ailesini kullansalar bile farklı yönetim ve sürüm politikalarına sahip olabilir.**
2. **Debian, Ubuntu, RHEL, Fedora ve diğer dağıtımlar farklı ihtiyaçlara göre değerlendirilebilir.**
3. **FreeBSD ve Windows Server, Linux dağıtımlarından farklı işletim sistemi aileleridir.**
4. **Paket yönetimi, güvenlik desteği ve sürüm yaşam döngüsü önemli seçim ölçütleridir.**
5. **En güncel yazılım sürümlerine sahip olmak, her zaman en uygun üretim ortamına sahip olmak anlamına gelmez.**
6. **İşletim sistemi seçimi uygulama gereksinimlerine ve yönetim kapasitesine dayanmalıdır.**
7. **Seçimin gerekçesi belgelenmelidir.**

### Sonuç

Doğru işletim sistemi, yalnızca uygulamanın bugün çalışmasını sağlayan sistem değildir.

**Doğru seçim; uygulamanın gereksinimlerini karşılayan, güvenlik güncellemeleri sürdürülebilen, yönetimi anlaşılabilir ve uzun vadede bakım yapılabilir bir işletim ortamı oluşturan seçimdir.**

Bu nedenle işletim sistemi seçerken belirli bir dağıtımın popülerliğinden çok, projenin ihtiyaçlarına ve sistemin yaşam döngüsüne odaklanmalıyız.

Kılavuzun sonraki uygulama aşamalarında Debian 13 kullanacağız. Ancak artık bu tercihin hangi gerekçelerle yapıldığını ve hangi koşullarda farklı bir işletim sisteminin daha uygun olabileceğini biliyoruz.
