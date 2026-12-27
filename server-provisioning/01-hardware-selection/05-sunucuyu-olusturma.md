# 05. Sunucuyu oluşturma

Sunucu türünü, donanım kaynaklarını, hizmet sağlayıcısını ve işletim sistemini seçtik. Artık bu kararları gerçek bir sunucuya dönüştürebiliriz.

Bu aşamada sunucu sağlayıcısının yönetim panelini kullanarak yeni bir sunucu oluşturacağız.

Ancak sunucu oluşturmak yalnızca bir işletim sistemi seçip **Create Server** düğmesine basmaktan ibaret değildir.

Oluşturma sırasında verilen bazı kararlar, sunucunun sonraki yönetim süreçlerini doğrudan etkiler:

- Sunucunun hangi veri merkezinde oluşturulacağı
- Hangi işletim sistemi imajının kullanılacağı
- Disklerin nasıl yapılandırılacağı
- Hangi ağlara bağlanacağı
- Genel IP adresinin nasıl atanacağı
- SSH anahtarının nasıl tanımlanacağı
- Yedekleme seçeneklerinin nasıl belirleneceği
- Sunucunun hangi hesap veya proje altında yönetileceği

Bu kararların bir bölümü sonradan kolayca değiştirilebilirken bazıları yeniden kurulum veya veri taşıma gerektirebilir.

Bu nedenle sunucu oluşturma işlemini, **geri dönüşü ve doğrulaması düşünülmüş kontrollü bir altyapı işlemi** olarak ele almalıyız.

---

## 1. Sunucu oluşturmadan önce neyi tamamlamış olmalıyız?

Yeni sunucuyu oluşturmadan önce önceki bölümlerde verdiğimiz kararların netleşmiş olması gerekir.

### 1.1. Ön koşullar

| Gereksinim | Açıklama |
|---|---|
| Sunucu türü | VPS, bulut sunucu veya fiziksel sunucu seçilmiş olmalı. |
| Sağlayıcı | Hizmet sağlayıcısı belirlenmiş olmalı. |
| Donanım | CPU, RAM ve disk ihtiyaçları değerlendirilmiş olmalı. |
| İşletim sistemi | Kullanılacak işletim sistemi ve sürümü belirlenmiş olmalı. |
| Konum | Veri merkezi bölgesi seçilmiş olmalı. |
| Bütçe | Sunucu ve ek hizmetlerin maliyeti değerlendirilmiş olmalı. |
| Yönetim hesabı | Sağlayıcı hesabına güvenli erişim sağlanmış olmalı. |
| Kurtarma | Konsol ve kurtarma seçenekleri araştırılmış olmalı. |

Bu kontroller tamamlanmadan sunucu oluşturmak teknik olarak mümkün olabilir. Ancak eksik kararlar daha sonra sunucuyu yeniden oluşturmayı gerektirebilir.

### 1.2. Bu kılavuzda kullanacağımız örnek

Sonraki uygulama aşamalarında tutarlılığı korumak için şu örnek ortamı temel alacağız:

| Özellik | Örnek tercih |
|---|---|
| Sunucu türü | VPS / bulut sunucu |
| İşletim sistemi | Debian 13 (Trixie) |
| CPU | 2 vCPU |
| RAM | 4 GB |
| Disk | 40 GB SSD |
| Ağ | Genel IPv4, mümkünse IPv6 |
| Yönetim | SSH |
| Kullanım amacı | Django uygulaması için sunucu hazırlığı |

**Önemli:** Bu değerler eğitim amacıyla seçilmiş örnek özelliklerdir. Her Django uygulaması için yeterli oldukları varsayılmamalıdır.

---

## 2. Sağlayıcı hesabını hazırlama

Sunucu oluşturmadan önce sağlayıcının yönetim paneline erişmemiz gerekir. Bu panel genellikle sunucuların oluşturulduğu, silindiği, yeniden kurulduğu ve yönetildiği merkezi arayüzdür.

### 2.1. Hesap güvenliğini kontrol edin

Sağlayıcı hesabı, sunucunun işletim sistemi dışında ayrı bir yönetim yetkisi sağlar. Bu hesap üzerinden sunucu silinebilir, yeniden kurulabilir veya kurtarma konsoluna erişilebilir.

Sunucu oluşturmadan önce:

1. Hesap için güçlü ve benzersiz parola kullanılmalıdır.
2. Çok faktörlü kimlik doğrulama etkinleştirilmelidir.
3. Kurtarma kodları güvenli biçimde saklanmalıdır.
4. Hesap iletişim bilgileri doğrulanmalıdır.
5. Varsa hesap etkinliği ve oturum kayıtları incelenmelidir.

**Kritik ayrıntı:** Sunucuda SSH anahtarı kullanmak, sağlayıcı hesabının güvenliğini sağlamaz. Bunlar birbirinden bağımsız güvenlik alanlarıdır.

### 2.2. Proje veya kaynak grubu oluşturma

Bazı sağlayıcılar sunucuları proje, organizasyon veya kaynak grubu altında düzenlemeye izin verir.

Örneğin:

- `django-production`
- `django-staging`
- `infrastructure-lab`

Bu yapı, farklı amaçlarla kullanılan sunucuların birbirinden ayrılmasını kolaylaştırabilir. Ancak proje adlarının erişim yetkilerini otomatik olarak sınırlandırdığı varsayılmamalıdır. Sağlayıcının yetkilendirme modeli ayrıca incelenmelidir.

---

## 3. Sunucu oluşturma ekranını açma

Sağlayıcı panelinde yeni sunucu oluşturma işlemi genellikle şu adlarla sunulur:

- Create Server
- Create Instance
- Create VPS
- Deploy Server
- Launch Instance

Bu ifadeler sağlayıcıya göre değişebilir.

Örneğin Hetzner Cloud üzerinde sunucu oluşturma işlemi, DigitalOcean veya AWS EC2 üzerindeki işlemle aynı kavramları içerse de farklı arayüzlerden gerçekleştirilir.

Bu kılavuzda belirli bir sağlayıcının ekranlarına bağımlı kalmayacağız. Bunun yerine her sağlayıcıda karşılaşılabilecek temel kararları inceleyeceğiz.

### 3.1. Oluşturma işlemini otomatik başlatmayın

Bazı panellerde varsayılan seçimler önceden işaretlenmiş olabilir:

- Daha pahalı bir sunucu paketi
- Belirli bir veri merkezi
- Otomatik yedekleme
- Ek depolama
- Genel IPv4 adresi
- Varsayılan güvenlik duvarı

Bu seçeneklerin bazıları ücretlendirmeyi veya sunucunun erişilebilirliğini etkileyebilir. Son onay ekranına ulaşmadan önce bütün seçimleri kontrol etmeliyiz.

---

## 4. Veri merkezi ve bölge seçimi

Sunucunun oluşturulacağı fiziksel konum, ilk belirlenmesi gereken seçeneklerden biridir.

Sağlayıcılar bu seçimi farklı kavramlarla sunabilir:

- Region
- Location
- Datacenter
- Availability Zone

Bu kavramlar her sağlayıcıda aynı anlama gelmez.

### 4.1. Region ve Availability Zone farkı

**Region**, genellikle belirli bir coğrafi bölgedeki altyapı kaynaklarını ifade eder.

**Availability Zone**, bir bölge içindeki ayrı hata alanlarını temsil edebilir.

Ancak her sağlayıcı bu kavramları aynı mimariyle kullanmaz. Bir sağlayıcının iki farklı bölgesi bulunması, bunların bütün altyapı bağımlılıklarının tamamen bağımsız olduğu anlamına gelmez.

### 4.2. Konumu nasıl seçmeliyiz?

Konum seçiminde şu ölçütleri değerlendirebiliriz:

1. Kullanıcıların bulunduğu bölgeler
2. Ağ gecikmesi
3. Veri yerleşimi gereksinimleri
4. Sağlayıcının bölgesel hizmet özellikleri
5. Yedekleme ve kurtarma olanakları
6. Fiyat farklılıkları

Türkiye'deki kullanıcılara hizmet verecek bir Django uygulaması için İstanbul veya Avrupa'daki uygun veri merkezleri değerlendirilebilir. Ancak yalnızca coğrafi mesafeye bakarak karar verilmemelidir.

### 4.3. Konum sonradan değiştirilebilir mi?

Bazı sağlayıcılarda sunucunun bölgesini değiştirmek doğrudan desteklenmeyebilir.

Böyle durumlarda:

1. Yeni bölgede başka bir sunucu oluşturmak
2. Verileri taşımak
3. Ağ ve DNS yapılandırmasını güncellemek
4. Eski sunucuyu devreden çıkarmak

gerekebilir.

**Önemli:** Veri merkezi seçimi, bazı sağlayıcılarda sonradan değiştirilmesi en maliyetli kararlardan biridir.

---

## 5. Sunucu paketini seçme

Bu aşamada önceki bölümlerde belirlediğimiz CPU, RAM ve disk ihtiyaçlarını sağlayıcının sunduğu paketlerle eşleştiririz.

### 5.1. Paket adlarına değil, kaynak özelliklerine bakın

Sağlayıcılar paketleri farklı adlarla sunabilir:

- Basic
- Standard
- Premium
- Dedicated CPU
- General Purpose
- Compute Optimized
- Memory Optimized

Bu isimler evrensel teknik standartlar değildir. Bir sağlayıcının Premium paketi ile başka bir sağlayıcının Premium paketi aynı kaynak garantilerini sunmayabilir.

| Kaynak | Kontrol |
|---|---|
| CPU | vCPU sayısı ve paylaşım modeli |
| RAM | Bellek kapasitesi |
| Disk | Kapasite, tür ve performans sınırları |
| Ağ | Port hızı ve trafik kotası |
| Ölçekleme | Sonradan kaynak artırma olanakları |
| Maliyet | Aylık ve saatlik ücretlendirme |

### 5.2. En küçük paketle başlamak doğru mudur?

Her zaman değil. Küçük bir paket maliyet avantajı sağlayabilir. Ancak işletim sistemi, uygulama sunucusu, veritabanı ve diğer servislerin toplam kaynak ihtiyacı değerlendirilmelidir.

Örneğin 1 GB RAM bulunan bir sunucuda Django, PostgreSQL ve ek servislerin birlikte çalıştırılması bazı iş yüklerinde bellek baskısına neden olabilir.

Buna karşılık yalnızca düşük trafikli bir uygulama için gereğinden büyük sunucu seçmek de kaynak israfına yol açabilir.

**Doğru yaklaşım:** Başlangıç kapasitesini gerçekçi seçmek ve gerektiğinde büyütme olanağını önceden doğrulamaktır.

---

## 6. İşletim sistemi imajını seçme

Sunucu oluşturma ekranında genellikle işletim sistemi imajı seçmemiz istenir.

**İmaj (image)**, sunucunun kurulumu için kullanılan hazır işletim sistemi kalıbıdır.

Örneğin:

- Debian 13
- Ubuntu Server 24.04 LTS
- Rocky Linux 9
- AlmaLinux 9
- Windows Server

### 6.1. Resmî imaj kullanmak neden önemlidir?

Sağlayıcılar farklı türlerde imajlar sunabilir:

- Resmî işletim sistemi imajları
- Sağlayıcı tarafından hazırlanmış imajlar
- Topluluk imajları
- Önceden uygulama yüklenmiş imajlar
- Kullanıcı tarafından oluşturulmuş özel imajlar

Yeni başlayan biri için resmî ve iyi belgelenmiş işletim sistemi imajı kullanmak genellikle daha anlaşılır bir başlangıç sağlar. Ancak sağlayıcının “resmî” olarak sunduğu imajın hangi bileşenleri içerdiğini de incelemeliyiz.

### 6.2. Minimal imaj nedir?

Bazı sağlayıcılar minimal işletim sistemi imajları sunar. Minimal imaj, temel sistem bileşenlerini içerir ve gereksiz yazılımları azaltmayı hedefler.

Bu yaklaşım daha küçük kurulum alanı, daha az önceden yüklenmiş paket ve daha kontrollü başlangıç ortamı sağlayabilir.

Ancak minimal imajın otomatik olarak daha güvenli olduğu varsayılmamalıdır. Güvenlik, sistemin doğru yapılandırılması ve güncel tutulmasıyla ilgilidir.

### 6.3. Önceden Django yüklü imaj kullanmalı mıyız?

Bazı sağlayıcılar Django, Docker veya web sunucusu bileşenleri içeren hazır imajlar sunabilir. Bu imajlar hızlı başlangıç sağlayabilir.

Ancak bu kılavuzun amacı sunucuyu adım adım öğrenerek hazırlamak olduğundan **temiz Debian 13 imajı** kullanacağız.

Böylece hangi yazılımın neden kurulduğunu ve nasıl yapılandırıldığını anlayabileceğiz.

---

## 7. Disk ve depolama seçeneklerini belirleme

Sunucu oluşturulurken depolama seçenekleri de sunulabilir. Bazı sağlayıcılar işletim sistemi diskini sunucu paketine dahil eder. Bazıları ise ayrı blok depolama hizmetleri sunar.

### 7.1. Sistem diski ve ek disk

**Sistem diski**, işletim sisteminin kurulu olduğu depolama alanıdır.

**Ek disk**, uygulama verileri veya başka amaçlarla bağlanabilen ilave depolama alanıdır.

Örneğin sistem diskinde Debian ve uygulama dosyaları; ek diskte büyük veri dosyaları tutulabilir. Ancak küçük bir Django projesinde ayrı disk kullanmak zorunlu değildir.

### 7.2. Disk kapasitesini seçme

Disk kapasitesi belirlenirken yalnızca işletim sisteminin kurulum boyutu düşünülmemelidir.

Şu alanlar da hesaba katılmalıdır:

- Sistem paketleri
- Uygulama kodları
- Python sanal ortamları
- Veritabanı dosyaları
- Günlük dosyaları
- Kullanıcı yüklemeleri
- Geçici dosyalar
- Güncelleme işlemleri için gerekli boş alan

40 GB disk başlangıçta yeterli görünebilir. Ancak kullanıcıların büyük dosyalar yüklediği bir uygulamada kısa sürede yetersiz kalabilir.

### 7.3. Disk büyütme ve küçültme

Bazı sağlayıcılarda disk büyütüldükten sonra küçültülemez. Bu nedenle disk kapasitesi seçerken hem büyüme ihtiyacı hem de sağlayıcının sınırlamaları araştırılmalıdır.

**Dikkat:** Disk boyutunu artırmak, işletim sistemindeki bölüm ve dosya sisteminin otomatik olarak büyüdüğü anlamına gelmeyebilir. Bu işlemler sağlayıcının altyapısına ve işletim sistemi yapılandırmasına bağlıdır.

---

## 8. Ağ yapılandırmasını belirleme

Sunucu oluşturulurken genel ve özel ağ seçenekleriyle karşılaşabiliriz.

### 8.1. Genel IP adresi

Genel IP adresi, sunucunun internet üzerinden erişilebilir olmasını sağlayabilir.

Sağlayıcı şu seçenekleri sunabilir:

- Genel IPv4
- IPv6
- Her ikisi
- Özel ağ adresi
- NAT üzerinden erişim

Her biri farklı ağ yapılandırmaları gerektirebilir.

### 8.2. IPv4 ve IPv6 seçimi

IPv4 adresleri bazı sağlayıcılarda ek ücretli olabilir. IPv6 ise farklı adresleme ve güvenlik duvarı kuralları gerektirir.

Özellikle yalnızca IPv6 bulunan bir sunucuda, IPv4 kullanan istemcilerin doğrudan erişimi için ek çözümler gerekebilir. Sunucunun hangi kullanıcılar ve servislerle iletişim kuracağını önceden düşünmeliyiz.

### 8.3. Özel ağ kullanımı

Bazı sağlayıcılar sunucular arasında özel ağ oluşturma imkânı sunar. Uygulama sunucusu ile veritabanı sunucusu özel ağ üzerinden iletişim kurabilir.

Bu yaklaşım belirli güvenlik ve ağ yönetimi avantajları sağlayabilir. Ancak özel ağ kullanmak, kimlik doğrulama ve erişim kontrolü ihtiyacını ortadan kaldırmaz.

### 8.4. Ağ güvenlik duvarı

Bazı sağlayıcılar sunucu oluşturma sırasında bulut güvenlik duvarı tanımlamaya izin verir.

Bu güvenlik duvarı, işletim sisteminin içindeki güvenlik duvarından ayrı çalışabilir. Sağlayıcı güvenlik duvarı ile Debian üzerindeki nftables veya başka mekanizmalar farklı katmanlarda trafik kontrolü sağlayabilir.

**Önemli:** Bu aşamada rastgele güvenlik duvarı kuralları oluşturmamalıyız. Önce erişim yöntemlerini doğrulayacak, ardından güvenlik duvarını kontrollü biçimde yapılandıracağız.

---

## 9. SSH erişim yöntemini belirleme

Sunucu oluşturma ekranında genellikle SSH erişimi için seçenekler bulunur:

- Parola ile erişim
- SSH anahtarıyla erişim
- Sağlayıcı tarafından oluşturulan başlangıç parolası
- Konsol üzerinden ilk erişim

### 9.1. SSH anahtarı nedir?

SSH anahtarı, açık anahtar kriptografisi kullanılarak kimlik doğrulama yapılmasını sağlayan yöntemlerden biridir.

Genellikle iki bileşenden oluşur:

**Özel anahtar (private key):** Kullanıcının cihazında gizli tutulur.

**Açık anahtar (public key):** Sunucuya tanımlanabilir.

Sunucu, uygun kimlik doğrulama süreciyle kullanıcının ilgili özel anahtara sahip olduğunu doğrulayabilir.

### 9.2. Sağlayıcıya hangi anahtar verilir?

Sunucu oluşturma ekranına yalnızca **açık anahtar** eklenmelidir. Özel anahtar sağlayıcının paneline yüklenmemeli veya paylaşılmamalıdır.

### 9.3. SSH anahtarını ne zaman oluşturmalıyız?

İdeal olarak sunucu oluşturulmadan önce güvenli bir SSH anahtar çifti hazırlanmış olmalıdır. Ancak anahtar oluşturma, saklama ve kullanma işlemlerini ayrı bir konuda ayrıntılı olarak ele almak daha doğrudur.

Bu bölümde yalnızca sunucu oluşturma ekranında hangi anahtarın kullanıldığını öğreniyoruz.

### 9.4. Root erişimi

Bazı sağlayıcılar ilk erişim için `root` hesabını kullanır. Bazıları ise önceden oluşturulmuş farklı bir kullanıcı hesabı sunabilir. Bu davranış işletim sistemi imajına ve sağlayıcıya göre değişir.

**Önemli:** İlk erişimde root hesabının kullanılması, uzun vadede bütün yönetim işlemlerinin root hesabıyla yapılması gerektiği anlamına gelmez.

Kullanıcı hesapları ve yetkilendirme sonraki güvenlik aşamalarında ele alınacaktır.

---

## 10. Yedekleme ve snapshot seçenekleri

Sunucu oluşturma ekranında otomatik yedekleme hizmeti sunulabilir. Bu seçenek bazen varsayılan olarak etkin olabilir veya ek ücret gerektirebilir.

### 10.1. Otomatik yedekleme

Sağlayıcının otomatik yedekleme hizmeti, belirli aralıklarla sunucunun verilerini korumayı hedefleyebilir.

Şu bilgiler araştırılmalıdır:

1. Yedekleme sıklığı nedir?
2. Yedekler kaç gün saklanır?
3. Yedekler hangi bölgede tutulur?
4. Geri yükleme işlemi nasıl yapılır?
5. Hizmetin ek maliyeti nedir?

### 10.2. Snapshot

Snapshot, sunucunun veya diskin belirli bir andaki durumunu temsil eder. Ancak snapshot ile bağımsız yedekleme aynı şey değildir.

Özellikle aynı altyapıda tutulan snapshot, sağlayıcının bütün depolama altyapısının kaybedildiği bir senaryoda yeterli koruma sağlamayabilir.

### 10.3. Yedeklemeyi şimdi etkinleştirmeli miyiz?

Bu karar sağlayıcının hizmet modeline ve maliyetine bağlıdır. Özellikle daha sonra önemli veriler barındıracak bir sunucuda yedekleme stratejisi baştan planlanmalıdır.

Ancak otomatik yedekleme seçeneğini etkinleştirmek, bağımsız yedekleme ihtiyacını ortadan kaldırmaz.

---

## 11. Sunucu adı ve etiketleme

Sunucu oluşturma ekranında genellikle isim belirlememiz istenir:

- `django-prod-01`
- `django-stage-01`
- `django-dev-01`

Bu isimler sunucunun amacını anlamayı kolaylaştırabilir.

### 11.1. Anlamlı isimlendirme

Sunucu adı uygulama veya proje, ortam, görev ve sıra numarası bilgilerini içerebilir.

Örneğin `django-prod-web-01`, Django projesinin üretim ortamındaki bir web sunucusunu ifade edebilir. İsimlendirme standardı ekip ihtiyaçlarına göre belirlenmelidir.

### 11.2. Etiketler

Bazı sağlayıcılar kaynaklara etiket eklemeyi destekler:

- `environment=production`
- `role=web`
- `project=django`
- `owner=team-a`

Etiketler kaynak yönetimini kolaylaştırabilir. Ancak etiketlerin erişim yetkilerini otomatik olarak sınırlandırdığı varsayılmamalıdır.

---

## 12. Oluşturma işlemi öncesi son kontrol

| Kontrol | Doğrulama |
|---|---|
| Sağlayıcı hesabı | Doğru hesap ve proje seçildi mi? |
| Bölge | Veri merkezi konumu doğru mu? |
| Paket | CPU, RAM ve disk uygun mu? |
| İşletim sistemi | Debian 13 imajı seçildi mi? |
| Ağ | IP adresi ve ağ seçenekleri uygun mu? |
| SSH | Doğru açık anahtar tanımlandı mı? |
| Yedekleme | Seçenekler ve ücretler incelendi mi? |
| İsim | Sunucu adı anlamlı mı? |
| Maliyet | Toplam ücret doğrulandı mı? |
| Kurtarma | Konsol ve rescue seçenekleri mevcut mu? |

Bu kontrol tamamlandıktan sonra sağlayıcının oluşturma düğmesi kullanılabilir.

### 12.1. Oluşturma işlemi ne kadar sürer?

Süre sağlayıcıya, sunucu türüne ve seçilen yapılandırmaya göre değişir. Bulut sunucuları genellikle otomatik olarak oluşturulurken fiziksel sunucuların hazırlanması farklı süreçler gerektirebilir.

Bu nedenle belirli bir süreyi bütün sağlayıcılar için geçerli kabul etmemeliyiz.

---

## 13. Sunucu oluşturulduktan sonra neyi kontrol etmeliyiz?

Sunucunun panelde “Running” veya benzeri durumda görünmesi, bütün yapılandırmanın doğru olduğu anlamına gelmez.

### 13.1. Sunucu kimliği

Sağlayıcının sunucuya atadığı kimlik veya kaynak numarası kaydedilebilir. Bu bilgi destek taleplerinde ve otomasyon işlemlerinde yararlı olabilir.

### 13.2. IP adresleri

Sunucuya atanan IPv4 ve IPv6 adresleri kontrol edilmelidir. Ancak IP adresinin atanmış olması, sunucuya her ağdan erişilebildiğini garanti etmez.

### 13.3. İşletim sistemi

Panelde seçilen işletim sistemi imajının doğru olduğu doğrulanmalıdır. İlk bağlantıdan sonra işletim sisteminin gerçek sürümü ayrıca kontrol edilecektir.

### 13.4. Kurtarma erişimi

Sağlayıcının web konsolu veya rescue mode seçeneklerinin nerede bulunduğu öğrenilmelidir. Bu aşamada kurtarma işlemi gerçekleştirmek zorunda değiliz. Ancak ihtiyaç duyulduğunda hangi araçlara erişebileceğimizi bilmeliyiz.

### 13.5. Faturalandırma

Sunucunun oluşturulmasıyla ücretlendirme başlamış olabilir. Sunucunun ücretlendirme durumu, ek hizmetlerin maliyeti, trafik politikası ve silme/durdurma koşulları kontrol edilmelidir.

---

## 14. Sık yapılan hatalar

### 14.1. Yanlış işletim sistemi sürümünü seçmek

Debian 13 yerine farklı bir sürüm seçmek, sonraki komutların ve paketlerin davranışını etkileyebilir. Yalnızca dağıtım adı değil, sürüm de doğrulanmalıdır.

### 14.2. Yanlış veri merkezini seçmek

Yanlış bölge seçimi, gecikme veya veri yerleşimi açısından sorun oluşturabilir. Bazı sağlayıcılarda bölge değiştirmek yeni sunucu oluşturmayı gerektirebilir.

### 14.3. SSH özel anahtarını paylaşmak

Sağlayıcıya yalnızca açık anahtar verilmelidir. Özel anahtar gizli tutulmalıdır.

### 14.4. Yedekleme seçeneğini yanlış anlamak

Otomatik yedekleme veya snapshot hizmeti, bütün veri kaybı senaryolarına karşı garanti sağlamaz.

### 14.5. Ek maliyetleri gözden kaçırmak

IPv4, yedekleme, ek disk ve trafik ücretleri toplam maliyeti artırabilir.

### 14.6. Sunucuyu oluşturur oluşturmaz güvenlik ayarlarını değiştirmek

Henüz erişim yöntemleri doğrulanmadan SSH veya güvenlik duvarı ayarlarını değiştirmek, sunucuya erişimi kaybetmemize neden olabilir. Güvenlik yapılandırması kontrollü bir sırayla yapılmalıdır.

---

## 15. Bölüm özeti

1. **Sunucu oluşturulmadan önce teknik ve ticari kararlar netleşmiş olmalıdır.**
2. **Sağlayıcı hesabı ayrı bir güvenlik alanıdır.**
3. **Veri merkezi seçimi sonradan değiştirilmesi zor bir karar olabilir.**
4. **Sunucu paketlerinin pazarlama isimleri teknik garanti anlamına gelmez.**
5. **İşletim sistemi imajı ve sürümü dikkatle seçilmelidir.**
6. **Disk, ağ ve IP seçenekleri sonraki yapılandırmaları etkiler.**
7. **SSH erişiminde açık ve özel anahtar ayrımı doğru anlaşılmalıdır.**
8. **Yedekleme seçenekleri kapsamlarıyla birlikte değerlendirilmelidir.**
9. **Sunucu oluşturulduktan sonra temel bilgiler doğrulanmalıdır.**
10. **Güvenlik yapılandırmasına geçmeden önce erişim ve kurtarma seçenekleri bilinmelidir.**

### Sonuç

Sunucuyu oluşturmak, altyapı hazırlığının ilk somut uygulama adımıdır. Ancak doğru oluşturulmuş bir sunucu, henüz güvenli ve üretime hazır bir sunucu değildir.

**Bu aşamanın amacı; seçtiğimiz kaynakları doğru işletim sistemiyle oluşturmak, erişim ve kurtarma seçeneklerini belirlemek ve sonraki yapılandırma işlemleri için doğrulanabilir bir başlangıç noktası elde etmektir.**

Bir sonraki aşamada sunucuya ilk bağlantıyı gerçekleştirecek, işletim sistemi bilgilerini doğrulayacak ve güvenlik yapılandırmasına başlamadan önce mevcut durumu inceleyeceğiz.
