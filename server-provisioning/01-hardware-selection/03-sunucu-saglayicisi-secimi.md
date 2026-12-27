# 03. Sunucu sağlayıcısı seçimi

Bir sunucu sağlayıcısı seçmek, yalnızca uygun fiyatlı bir VPS veya güçlü donanıma sahip bir fiziksel sunucu bulmak değildir. Aynı zamanda uygulamanın çalışacağı altyapıyı, hizmetin sürekliliğini, güvenlik sorumluluklarını, teknik destek olanaklarını ve gelecekte karşılaşılabilecek sorunların nasıl çözüleceğini belirlemektir.

Önceki bölümlerde sunucu türlerini ve CPU, RAM, disk, ağ gibi temel kaynakları inceledik. Artık bu bilgileri kullanarak sağlayıcıları teknik ve operasyonel açıdan değerlendirebiliriz.

Örneğin iki sağlayıcı aynı özelliklerde bir sunucu sunabilir:

- 4 vCPU
- 8 GB RAM
- 100 GB NVMe SSD
- 1 Gbit/s ağ bağlantısı

Buna rağmen hizmetlerin güvenilirliği, performansı, fiyatlandırması ve kurtarma olanakları birbirinden önemli ölçüde farklı olabilir.

Bir sağlayıcı otomatik yedekleme sunarken diğeri yalnızca manuel snapshot oluşturmanıza izin verebilir. Birinde sunucuya erişiminizi kaybettiğinizde web konsolundan müdahale edebilirken diğerinde teknik desteğe başvurmanız gerekebilir.

Dolayısıyla **sunucu seçimi teknik kaynaklarla, sağlayıcı seçimi ise bu kaynakların hangi koşullarda sunulduğuyla ilgilidir.**

Bu bölümün amacı belirli bir şirketi önermek değil, farklı sağlayıcıları bilinçli biçimde değerlendirebilmek için gerekli bilgileri kazandırmaktır.

## 1. Sunucu sağlayıcısı seçimi neden önemlidir?

Bir Django uygulaması geliştirdiğimizi düşünelim. Uygulamamız başlangıçta az sayıda kullanıcıya hizmet veriyor olabilir. Ancak zaman içinde kullanıcı sayısı artabilir, veritabanı büyüyebilir ve uygulamanın erişilebilirliği daha önemli hâle gelebilir.

Bu süreçte sağlayıcının sunduğu hizmetler doğrudan etkili olur.

1. Uygulamanın daha fazla RAM'e ihtiyacı olduğunda sunucuyu büyütebilmemiz gerekir.
2. İşletim sistemi açılmadığında kurtarma araçlarına erişebilmeliyiz.
3. Donanım arızası yaşandığında sağlayıcının nasıl müdahale edeceğini bilmeliyiz.
4. Sunucuyu başka bir sağlayıcıya taşımak istediğimizde verilerimizi alabilmeliyiz.
5. Beklenmedik ücretlerle karşılaşmamak için fiyatlandırma koşullarını önceden anlamalıyız.

Bunların hiçbiri yalnızca CPU veya RAM miktarından anlaşılamaz.

### 1.1. Sağlayıcı seçiminin üç boyutu

| Boyut | Değerlendirilen konu | Temel soru |
|---|---|---|
| Teknik yeterlilik | Donanım, ağ, depolama, sanallaştırma | İhtiyacımız olan kaynakları sağlayabiliyor mu? |
| Operasyonel güvenilirlik | Kesintiler, bakım, kurtarma, destek | Sorun çıktığında hizmet nasıl sürdürülecek? |
| Ticari sürdürülebilirlik | Fiyat, sözleşme, veri taşınabilirliği | Bu hizmeti uzun vadede kullanabilir miyiz? |

Bir sağlayıcının yalnızca bir alanda güçlü olması yeterli değildir. Çok ekonomik bir sunucu, yetersiz kurtarma olanakları nedeniyle kritik bir uygulama için uygun olmayabilir. Benzer şekilde oldukça güvenilir bir bulut platformu, küçük bir proje için gereğinden fazla karmaşık ve maliyetli olabilir.

**Temel ilke:** En iyi sağlayıcı, herkes için aynı şirket değildir. Projenin teknik ihtiyaçlarını, risklerini ve bütçesini en uygun koşullarda karşılayan sağlayıcıdır.

---

## 2. Sunucu sağlayıcısı türleri

Sunucu sağlayıcıları yalnızca VPS veya fiziksel sunucu satan şirketlerden oluşmaz. Farklı hizmet modelleri, farklı yönetim sorumlulukları ve maliyet yapıları sunar.

### 2.1. Geleneksel hosting sağlayıcıları

Geleneksel hosting şirketleri genellikle şu hizmetleri sunar:

- Paylaşımlı web hosting
- VPS veya VDS
- Fiziksel sunucu kiralama
- Alan adı ve DNS hizmetleri
- E-posta barındırma
- Yönetilen sunucu hizmetleri

Bu şirketlerin bazıları yalnızca kendi veri merkezlerini kullanırken bazıları başka altyapı sağlayıcılarından hizmet alabilir. Bir şirketin VPS satması, fiziksel sunucuların mutlaka kendisine ait olduğu anlamına gelmez.

Bu ayrım önemlidir çünkü altyapının sahibi ile hizmeti satan şirket farklı olabilir.

**Araştırılması gerekenler:**

- Hizmeti doğrudan sağlayan şirket kim?
- Fiziksel altyapı kimin kontrolünde?
- Donanım arızasında hangi şirket müdahale ediyor?
- Teknik destek hangi konulardan sorumlu?
- Hizmet başka bir sağlayıcıdan yeniden mi satılıyor?

Yeniden satış modeli tek başına olumsuz değildir. Ancak sorumlulukların açık olması gerekir.

### 2.2. Bulut altyapısı sağlayıcıları

Bulut sağlayıcıları genellikle API üzerinden yönetilebilen, otomasyon ve ölçekleme olanakları sunan altyapı hizmetleri sağlar.

Örnekler:

- Amazon Web Services (AWS)
- Microsoft Azure
- Google Cloud
- DigitalOcean
- Akamai Connected Cloud (Linode)
- Hetzner Cloud
- OVHcloud

Bu şirketlerin ürün kapsamları birbirinden farklıdır. Bazıları geniş yönetilen hizmet portföyleri sunarken bazıları sanal sunucu, depolama ve ağ hizmetlerine odaklanır.

Bulut altyapısının önemli özelliklerinden biri, kaynakların yazılım aracılığıyla yönetilebilmesidir. Bir sunucu oluşturma, silme veya yapılandırma işlemi API üzerinden gerçekleştirilebilir. Bu yaklaşım otomasyon açısından yararlıdır.

Ancak otomasyon imkânının bulunması, hizmetin kendiliğinden güvenli veya yüksek erişilebilir olduğu anlamına gelmez.

### 2.3. Fiziksel sunucu sağlayıcıları

Bazı sağlayıcılar müşterilerine doğrudan fiziksel sunucu kiralar. Bu hizmet genellikle *dedicated server* olarak adlandırılır.

Fiziksel sunucularda donanım kaynakları çoğunlukla tek müşteriye tahsis edilir. Bu yaklaşım kaynak paylaşımını azaltabilir, donanım üzerinde daha fazla kontrol sağlayabilir ve belirli iş yüklerinde öngörülebilir performans sunabilir.

Ancak fiziksel sunucunun arızalanması durumunda donanım değişimi gerekebilir. Bu nedenle yalnızca işlemci ve bellek özelliklerine değil, donanım arızası müdahale süreçlerine de bakılmalıdır.

### 2.4. Yönetilen ve yönetilmeyen hizmetler

**Yönetilmeyen hizmette (unmanaged)** sağlayıcı genellikle altyapıyı sunar; işletim sisteminin yapılandırılması ve yönetimi müşterinin sorumluluğundadır.

**Yönetilen hizmette (managed)** sağlayıcı belirli yönetim görevlerini üstlenir.

Ancak *managed* ifadesi standart bir hizmet kapsamı belirtmez. Bir sağlayıcı yalnızca işletim sistemi güncellemelerini yönetirken başka biri uygulama sunucusu, izleme ve yedekleme işlemlerini de üstlenebilir.

**Sağlayıcı tam olarak hangi işlemleri bizim adımıza gerçekleştiriyor?**

Debian 13 üzerinde Django çalıştıracağımız yönetilmeyen bir sunucuda tipik sorumluluklar:

| İşlem | Yönetilmeyen VPS'te tipik sorumluluk |
|---|---|
| Fiziksel donanımın çalışması | Sağlayıcı |
| Sanallaştırma altyapısı | Sağlayıcı |
| Debian güvenlik güncellemeleri | Müşteri |
| SSH güvenliği | Müşteri |
| Güvenlik duvarı yapılandırması | Müşteri |
| Django uygulamasının güvenliği | Müşteri |
| Veritabanı yapılandırması | Müşteri |
| Uygulama yedekleri | Sözleşmeye bağlı; ayrıca müşteri sorumluluğu olarak planlanmalı |

Bu tablo tipik bir örnektir. Gerçek sorumluluklar sağlayıcının sözleşmesine göre değişebilir.

---

## 3. Altyapı ve veri merkezi

Bir sunucu sağlayıcısının hizmet kalitesi, sunucuların bulunduğu fiziksel altyapıyla yakından ilişkilidir.

Veri merkezi; sunucuların, ağ cihazlarının, depolama sistemlerinin ve bunları destekleyen enerji ve soğutma altyapısının bulunduğu tesistir. Ancak modern görünmesi tek başına kesintisiz hizmet garantisi değildir.

### 3.1. Veri merkezi konumu

Sunucunun bulunduğu ülke ve şehir şu açılardan önemlidir:

- Kullanıcılarla arasındaki ağ gecikmesi
- Veri yerleşimi gereksinimleri
- Hukuki ve sözleşmesel yükümlülükler
- Bölgesel altyapı riskleri
- Sağlayıcının hizmet kapsamı

Kullanıcılarının çoğu Türkiye'de bulunan bir Django uygulaması için Frankfurt veya İstanbul'daki veri merkezleri değerlendirilebilir. Ancak hangisinin daha iyi olduğunu yalnızca coğrafi mesafeye bakarak belirleyemeyiz. İnternet yönlendirmesi ve ağlar arası bağlantılar da gecikmeyi etkiler.

### 3.2. Ağ bağlantıları ve operatör çeşitliliği

Veri merkezleri internete farklı ağ operatörleri üzerinden bağlanabilir. Birden fazla operatörle bağlantı kurulması, belirli ağ arızalarına karşı dayanıklılığı artırabilir.

Ancak yalnızca operatör sayısı değil, şu konular da değerlendirilmelidir:

- Ağ yollarının gerçekten bağımsız olup olmadığı
- Trafiğin nasıl yönlendirildiği
- Kapasite sınırları
- Bakım sırasında bağlantı sürekliliği
- DDoS korumasının kapsamı

İki ayrı bağlantı aynı fiziksel güzergâhtan geçiyorsa tek bir kablo arızası her ikisini de etkileyebilir. Bu, **ortak hata noktası** örneğidir.

### 3.3. Enerji ve soğutma yedekliliği

Veri merkezlerinde enerji sürekliliği için UPS, jeneratör, yedek güç dağıtım hatları ve yedekli soğutma sistemleri kullanılabilir.

Ancak bunların bulunması, tüm sistemin her koşulda kesintisiz çalışacağını garanti etmez. Yedek güç sisteminin düzenli test edilmemesi veya iki hattın aynı kritik bileşene bağımlı olması risk oluşturabilir.

### 3.4. Veri merkezi sınıflandırmaları

Veri merkezleri hakkında araştırma yaparken *Tier III* veya *Tier IV* gibi ifadelerle karşılaşabiliriz.

Sağlayıcının kullandığı ifadenin gerçek bir sertifikaya mı yoksa kendi tanımlamasına mı dayandığı kontrol edilmelidir. Veri merkezinin belirli bir standarda uygun olması, üzerindeki her sanal sunucunun aynı düzeyde erişilebilirlik garantisine sahip olduğu anlamına gelmez.

**Önemli ayrıntı:** Fiziksel tesisin dayanıklılığı ile uygulamanın erişilebilirliği farklı konulardır.

---

## 4. Performans ve kaynak garantileri

Önceki bölümde CPU, RAM, disk ve ağ kaynaklarını inceledik. Şimdi bu bilgileri sağlayıcı seçimine uygulayalım.

### 4.1. CPU kaynaklarının paylaşımı

Bir sağlayıcı 4 vCPU sunabilir. Ancak fiziksel işlemci modeli, paylaşımlı veya ayrılmış CPU politikası, sürekli kullanım sınırları, CPU kota mekanizmaları ve işlemci nesli açıklanmıyorsa gerçek performansı değerlendirmek zordur.

Örneğin bir Django uygulaması arka planda sürekli görsel işleme gerçekleştiriyorsa, kısa süreli yüksek CPU kullanımına izin veren ancak uzun süreli kullanımı sınırlandıran bir paket uygun olmayabilir.

### 4.2. Disk performansı garantileri

“NVMe SSD” ifadesi tek başına yeterli değildir. Şunları araştırmalıyız:

- IOPS sınırı
- Okuma ve yazma gecikmesi
- Sıralı aktarım kapasitesi
- Paylaşımlı depolama politikası
- Performansın yoğun saatlerde değişip değişmediği

Özellikle veritabanı ağırlıklı Django uygulamalarında disk gecikmesi önemli olabilir.

### 4.3. Ağ kapasitesi

1 Gbit/s bağlantı, her zaman bu hızın tamamını kullanabileceğimiz anlamına gelmez. Port hızı 1 Gbit/s olabilir; sağlayıcı trafik sınırlaması uygulayabilir; bağlantı başka müşterilerle paylaşılabilir; belirli trafik türleri farklı politikalara tabi olabilir.

Port hızı ile garanti edilen aktarım kapasitesini birbirinden ayırmalıyız.

### 4.4. Kaynak artırma ve azaltma

Başlangıçta 2 vCPU ve 4 GB RAM yeterli olabilir. Ancak uygulama büyüdüğünde şu sorular önem kazanır:

1. CPU ve RAM artırımı için sunucunun kapatılması gerekiyor mu?
2. Disk büyütüldükten sonra küçültülebiliyor mu?
3. Daha büyük pakete geçiş aynı sunucu üzerinde mi gerçekleşiyor?
4. IP adresi değişiyor mu?
5. İşlem sırasında veri kaybı riski bulunuyor mu?

**Önemli:** Bazı sağlayıcılarda disk kapasitesini artırmak kolayken azaltmak desteklenmeyebilir. Yalnızca büyümeyi değil, küçülmeyi de düşünmeliyiz.

---

## 5. Güvenilirlik ve erişilebilirlik

Güçlü donanım, kesintisiz çalışmayı garanti etmez. Erişilebilirlik, kullanıcıların hizmete ihtiyaç duyduklarında ulaşabilmesiyle ilgilidir.

### 5.1. Uptime nedir?

*Uptime*, bir sistemin çalışır durumda bulunduğu süreyi ifade eder. Sağlayıcılar erişilebilirlik hedeflerini genellikle yüzde olarak belirtir.

30 günlük bir ayda toplam süre 30 × 24 × 60 = 43.200 dakikadır. %99,9 erişilebilirlikte teorik kesinti payı 43.200 × 0,001 = **43,2 dakika** olur.

| Erişilebilirlik | 30 günlük ayda yaklaşık kesinti payı |
|---|---:|
| %99 | 7 saat 12 dakika |
| %99,9 | 43 dakika 12 saniye |
| %99,95 | 21 dakika 36 saniye |
| %99,99 | 4 dakika 19 saniye |

Bu değerler matematiksel karşılıklardır. Gerçek SLA sözleşmeleri farklı ölçüm yöntemleri ve istisnalar içerebilir.

### 5.2. SLA nedir?

SLA (Service Level Agreement), hizmet sağlayıcısı ile müşteri arasında belirli hizmet düzeylerini tanımlayan sözleşmedir.

Bir SLA erişilebilirlik hedefi, ölçüm yöntemi, planlı bakım istisnaları, hizmet kredisi koşulları, başvuru süreleri ve kapsam dışı olayları içerebilir.

**%99,9 SLA, sağlayıcının hiçbir zaman daha uzun kesinti yaşamayacağı anlamına gelmez.** Hedef karşılanmazsa çoğu zaman belirli hizmet kredileri uygulanır. Bu kredi, uygulamanın kesinti nedeniyle uğradığı ticari zararı karşılamayabilir.

### 5.3. SLA ile gerçek erişilebilirlik arasındaki fark

Bir sağlayıcı altyapı düzeyinde yüksek erişilebilirlik sunabilir. Ancak Django uygulaması yanlış yapılandırma nedeniyle çalışmıyorsa sağlayıcının SLA'sı bu sorunu kapsamayabilir.

Örneğin Nginx yanlış yapılandırılmış, PostgreSQL durmuş, disk dolmuş, Django hata veriyor veya güvenlik duvarı gerekli bağlantıları engelliyor olabilir.

Altyapı erişilebilirliği ile uygulama erişilebilirliği farklı ölçülmelidir.

### 5.4. Tek hata noktası

*Single Point of Failure (SPOF)*, arızalanması durumunda bütün hizmeti etkileyebilecek tek bileşendir.

Yalnızca bir VPS üzerinde çalışan Django uygulamasında bu VPS önemli bir tek hata noktasıdır. Veri merkezinde yedekli enerji sistemleri bulunması, tek VPS'in her türlü arızaya karşı dayanıklı olduğu anlamına gelmez.

Uygulamanın ihtiyaç duyduğu erişilebilirlik düzeyine göre mimari tasarlanmalıdır.

---

## 6. Güvenlik ve sorumluluklar

Sağlayıcının güvenlik önlemleri önemlidir. Ancak müşterinin güvenlik sorumluluklarını ortadan kaldırmaz.

### 6.1. Paylaşılan sorumluluk modeli

*Shared Responsibility Model*, altyapı sağlayıcısı ile müşterinin güvenlik sorumluluklarının paylaşılmasını ifade eder.

Yönetilmeyen bir VPS'te sağlayıcı genellikle fiziksel altyapıdan ve sanallaştırma platformundan sorumludur. Müşteri ise çoğunlukla işletim sistemi güncellemeleri, kullanıcı hesapları, SSH, güvenlik duvarı, uygulama güvenliği, veritabanı erişimleri ve gizli anahtarların korunmasından sorumludur.

Kesin sınırlar hizmet sözleşmesinde belirtilir.

### 6.2. Sağlayıcı hesabının güvenliği

Sunucu güvenliği yalnızca Debian üzerinde alınan önlemlerden oluşmaz. Sağlayıcının yönetim paneli de kritik bir güvenlik alanıdır.

Bu panel üzerinden sunucu silinebilir, yeniden kurulabilir, snapshot oluşturulabilir, kurtarma konsoluna erişilebilir, ağ yapılandırması değiştirilebilir ve API anahtarları oluşturulabilir.

Sağlayıcı seçerken şunları araştırmalıyız:

- Çok faktörlü kimlik doğrulama (MFA)
- Donanımsal güvenlik anahtarı desteği
- Ayrı kullanıcı hesapları
- Rol tabanlı erişim kontrolü
- API anahtarı yetki sınırları
- İşlem ve oturum kayıtları

**Önemli:** Bir ekipte herkesin aynı yönetici hesabını kullanması, işlemlerin kimin tarafından gerçekleştirildiğinin anlaşılmasını zorlaştırır.

### 6.3. DDoS koruması

DDoS (Distributed Denial of Service), bir hizmetin yoğun veya kötü niyetli trafik nedeniyle erişilemez hâle gelmesine yol açabilen saldırı türüdür.

Bazı sağlayıcılar altyapı düzeyinde koruma sunar. Ancak ağ katmanındaki saldırılar kapsanırken HTTP uygulama katmanındaki saldırılar kapsam dışında kalabilir; belirli eşikler uygulanabilir veya koruma sırasında bağlantılar sınırlandırılabilir.

Yalnızca “DDoS korumalı” ifadesine güvenmeyin. Korumanın hangi katmanlarda ve hangi koşullarda sunulduğunu araştırın.

### 6.4. Veri yerleşimi ve mevzuat

Sunucunun bulunduğu ülke, kişisel verilerin işlenmesi açısından önemli olabilir.

Türkiye'deki projelerde 6698 sayılı Kişisel Verilerin Korunması Kanunu (KVKK) kapsamında yükümlülükler doğabilir. Avrupa Birliği'ndeki kişisel veriler açısından GDPR da gündeme gelebilir.

Yalnızca veri merkezinin ülkesini bilmek yeterli değildir:

- Yedekler hangi ülkede saklanıyor?
- Teknik destek personeli verilere hangi ülkelerden erişebiliyor?
- Alt işleyenler kimler?
- Veri işleme sözleşmesi sunuluyor mu?
- Veri aktarımı hangi hukuki mekanizmaya dayanıyor?

**Dikkat:** Veri merkezi konumu tek başına mevzuata uygunluk sağlamaz. Hukuki gereksinimler projenin veri işleme faaliyetlerine göre ayrıca değerlendirilmelidir.

---

## 7. Teknik destek ve kurtarma olanakları

Bir sağlayıcının gerçek hizmet kalitesi çoğu zaman sorun yaşandığında anlaşılır. Yanlış SSH yapılandırması nedeniyle erişim kaybedildiğinde kurtarma araçları kritik önem kazanır.

### 7.1. Web konsolu

Bazı sağlayıcılar sanal makinenin konsoluna tarayıcı üzerinden erişim sunar. Bu konsol normal SSH bağlantısından farklı bir erişim yöntemi sağlayabilir.

Güvenlik duvarı SSH bağlantısını engellediğinde konsol üzerinden yapılandırmayı düzeltmek mümkün olabilir. Ancak kullanılabilirliği sağlayıcıya ve sanallaştırma altyapısına bağlıdır.

### 7.2. Rescue mode

*Rescue mode*, sunucunun normal işletim sisteminden bağımsız bir kurtarma ortamında başlatılmasını sağlayabilen özelliktir.

Bu ortamda disk bölümleri incelenebilir, dosya sistemi sorunları araştırılabilir, yapılandırma dosyaları düzeltilebilir ve veriler kurtarılabilir.

**Dikkat:** Yanlış disk veya dosya sistemi işlemleri veri kaybına neden olabilir.

### 7.3. Snapshot ve otomatik yedekleme

**Snapshot:** Belirli bir andaki disk durumunu temsil eder.

**Otomatik yedekleme:** Belirli aralıklarla sağlayıcı tarafından oluşturulan yedeklerdir.

**Bağımsız yedekleme:** Verilerin farklı bir güvenlik alanında saklandığı, sağlayıcıdan bağımsız olarak geri yüklenebilen yedekleme yaklaşımıdır.

Şunları sorun:

1. Yedekler ne sıklıkla oluşturuluyor?
2. Kaç gün saklanıyor?
3. Aynı veri merkezinde mi tutuluyor?
4. Silinen sunucunun yedekleri korunuyor mu?
5. Yedekler başka sağlayıcıya taşınabiliyor mu?
6. Geri yükleme işlemi test edilebiliyor mu?

**Önemli:** Yedekleme hizmetinin bulunması, geri yüklemenin başarılı olacağını tek başına garanti etmez.

### 7.4. Destek yanıt süresi ve çözüm süresi

**İlk yanıt süresi ile sorunun çözülme süresi aynı şey değildir.** Destek talebine 15 dakika içinde yanıt verilmesi, sorunun 15 dakika içinde çözüleceği anlamına gelmez.

İlk yanıt süresi, müdahale kapsamı, destek saatleri, kritik olay öncelikleri ve çözüm sorumluluğu ayrı ayrı incelenmelidir.

---

## 8. Fiyatlandırma ve sözleşmeler

Yalnızca aylık paket ücretine bakmak yanıltıcı olabilir. Gerçek maliyet ek hizmetlere ve fiyatlandırma politikalarına bağlıdır.

### 8.1. Toplam sahip olma maliyeti

*Total Cost of Ownership (TCO)*, hizmetin toplam kullanım maliyetidir.

Bir VPS için sunucu ücreti, ek disk, yedekleme, IPv4, trafik aşımı, yönetilen destek, lisans, izleme ve veri çıkış ücretleri hesaba katılabilir.

Örneğin aylık 10 avro olan bir sunucuya 3 avro yedekleme ve 2 avro ek hizmet eklendiğinde toplam maliyet 15 avroya ulaşır. **Bu örnek varsayımsaldır.**

### 8.2. Saatlik ve aylık ücretlendirme

Bazı sağlayıcılar kaynakları saatlik ücretlendirir.

**Sunucunun kapatılması, her sağlayıcıda ücretlendirmenin tamamen durduğu anlamına gelmez.** Disk, IP adresi veya ayrılmış kaynaklar ücretlendirilmeye devam edebilir.

Durdurma, kapatma, silme ve kaynak serbest bırakma işlemlerinin faturalandırma açısından ne anlama geldiği öğrenilmelidir.

### 8.3. Trafik ücretleri

Özellikle büyük bulut platformlarında veri aktarım ücretleri toplam maliyetin önemli bölümünü oluşturabilir.

Gelen trafik ücretsiz olabilir, giden trafik ücretlendirilebilir, bölgeler arası aktarım ayrı ücretlendirilebilir veya yedeklerin indirilmesi ek maliyet oluşturabilir.

Bu nedenle yalnızca sunucu ücretini karşılaştırmak yeterli değildir.

### 8.4. Yenileme ve iptal koşulları

Başlangıç fiyatı ile yenileme fiyatı farklı olabilir. Ön ödeme, iade, iptal, veri silme, fatura para birimi ve vergiler de değerlendirilmelidir.

**Önemli:** Sunucu silinmeden önce verilerin dışarı aktarılması ve yedeklerin doğrulanması gerekir. Silme işlemi bazı sağlayıcılarda geri alınamaz.

---

## 9. Sağlayıcıları karşılaştırma

Amaç bir şirketi diğerinden üstün ilan etmek değil, hizmet modellerinin hangi ihtiyaçlara uygun olabileceğini anlamaktır.

### 9.1. Hetzner

Hetzner, bulut sunucuları ve fiziksel sunucu hizmetleriyle değerlendirilebilecek sağlayıcılardan biridir. Kendi Debian sunucusunu yönetmek isteyen kullanıcılar için bulut sunucu seçenekleri incelenebilir.

CPU paylaşım modeli, veri merkezi konumu, depolama özellikleri, yedekleme seçenekleri ve destek kapsamı ayrıca değerlendirilmelidir.

### 9.2. OVHcloud

OVHcloud; VPS, fiziksel sunucu ve çeşitli bulut altyapısı hizmetleri sunan sağlayıcılardan biridir. Farklı sunucu türlerini değerlendirmek isteyen kullanıcılar için incelenebilir.

Hizmet kategorilerinin destek, yedekleme ve kurtarma özellikleri aynı olmayabilir.

### 9.3. DigitalOcean

DigitalOcean, geliştirici odaklı bulut altyapısı hizmetleriyle bilinir. Sanal sunucu, depolama ve çeşitli yönetilen hizmet seçenekleri değerlendirilebilir.

API ve otomasyon olanakları uygulama dağıtım süreçleri açısından yararlı olabilir. Ancak ek hizmetlerin toplam maliyeti ayrıca hesaplanmalıdır.

### 9.4. Akamai Connected Cloud (Linode)

Linode adıyla tanınan bulut altyapısı hizmetleri, Akamai Connected Cloud kapsamında sunulmaktadır. Sanal sunucu, ağ ve depolama hizmetleri değerlendirilebilir.

Güncel ürün adları, bölgeler ve hizmet koşulları resmî belgelerinden kontrol edilmelidir.

### 9.5. Amazon Web Services

AWS geniş kapsamlı bulut altyapısı ve yönetilen hizmetler sunar. EC2 gibi hizmetlerle sanal sunucular oluşturulabilir.

İşlem kapasitesi, depolama, ağ trafiği, IP adresleri, yedekleme ve izleme gibi kalemler ayrı ücretlendirilebilir. Küçük bir Django projesi için bile toplam maliyetin önceden hesaplanması önemlidir.

### 9.6. Sağlayıcı karşılaştırmasında dikkat edilmesi gerekenler

Ürünler ve fiyatlar zamanla değişebilir. Eski karşılaştırma tablolarına dayanarak karar verilmemelidir.

Her sağlayıcının güncel teknik belgeleri, hizmet koşulları, SLA açıklamaları, fiyatlandırma sayfaları ve durum/kesinti kayıtları incelenmelidir.

---

## 10. Sağlayıcı seçimi için uygulamalı karar yöntemi

### 10.1. Önce ihtiyaçları belirleyin

Başlangıç aşamasındaki bir Django projesi için örnek gereksinimler:

- Debian 13 desteği
- SSH üzerinden yönetim
- Genel IP erişimi
- En az 2 vCPU
- En az 4 GB RAM
- SSD depolama
- Kurtarma konsolu
- Yedekleme olanağı

**Bu değerler örnektir.** Her Django uygulaması için yeterli veya gerekli oldukları varsayılmamalıdır.

### 10.2. Zorunlu koşulları ayırın

Belirli veri merkezi bölgesi, SSH erişimi, kurtarma konsolu, işletim sistemi desteği veya bütçe sınırı zorunlu olabilir.

Zorunlu koşulları karşılamayan sağlayıcılar, diğer özellikleri güçlü olsa bile elenebilir.

### 10.3. Ağırlıklı değerlendirme tablosu oluşturun

| Ölçüt | Ağırlık |
|---|---:|
| Teknik yeterlilik | %25 |
| Güvenilirlik | %25 |
| Güvenlik | %15 |
| Kurtarma ve destek | %15 |
| Maliyet | %15 |
| Veri taşınabilirliği | %5 |
| **Toplam** | **%100** |

Her sağlayıcıyı 1 ile 5 arasında puanlayabiliriz.

**Toplam puan = Σ (ölçüt puanı × ölçüt ağırlığı)**

Örneğin teknik yeterlilikten 4 puan alan sağlayıcının katkısı: 4 × 0,25 = 1,00 olur.

Bu yöntem doğru kararı garanti etmez; değerlendirmeyi daha tutarlı ve açıklanabilir hâle getirir.

### 10.4. Deneme sunucusu oluşturun

Mümkünse kısa süreli deneme sunucusu oluşturun:

1. İşletim sistemi kurulumunu kontrol edin.
2. SSH erişimini test edin.
3. Konsol ve kurtarma seçeneklerini inceleyin.
4. CPU ve bellek davranışını gözlemleyin.
5. Disk performansını değerlendirin.
6. Hedef kullanıcı ağlarından gecikme ölçün.
7. Yedekleme ve geri yükleme olanaklarını araştırın.

Performans testleri hizmet koşullarına uygun yapılmalıdır. Bazı sağlayıcılar yoğun kaynak kullanımını sınırlandırabilir.

### 10.5. Çıkış stratejisini hazırlayın

- Veritabanı dışarı aktarılabiliyor mu?
- Dosyalar bağımsız biçimde yedeklenebiliyor mu?
- DNS kayıtları başka sağlayıcıya taşınabiliyor mu?
- Uygulama sağlayıcının özel hizmetlerine bağımlı mı?
- Yedekler başka ortamda geri yüklenebiliyor mu?

Bu sorular *vendor lock-in* olarak bilinen sağlayıcı bağımlılığı riskini değerlendirmemize yardımcı olur.

**Önemli:** Sağlayıcı değiştirebilmek yalnızca verileri indirebilmek değildir. Uygulamayı başka altyapıda yeniden çalıştırabilmek de gerekir.

---

## 11. Sunucu sağlayıcısı seçimi kontrol listesi

| Alan | Kontrol |
|---|---|
| Hizmet modeli | Yönetilen ve yönetilmeyen hizmet kapsamı açık mı? |
| Altyapı | Veri merkezi konumu ve altyapı bilgileri belirtiliyor mu? |
| CPU | Kaynak paylaşımı ve kullanım sınırları açıklanıyor mu? |
| RAM | Bellek kapasitesi ve yükseltme seçenekleri uygun mu? |
| Disk | Performans ve kapasite sınırları belirtiliyor mu? |
| Ağ | Trafik kotası ve bağlantı koşulları açık mı? |
| Güvenlik | MFA ve hesap yetkilendirme seçenekleri bulunuyor mu? |
| Kurtarma | Web konsolu veya rescue mode mevcut mu? |
| Yedekleme | Yedeklerin saklama ve geri yükleme koşulları açık mı? |
| SLA | Erişilebilirlik hedefi ve istisnalar belirtiliyor mu? |
| Destek | İlk yanıt ve müdahale kapsamı açıklanıyor mu? |
| Maliyet | Ek hizmetler ve trafik ücretleri hesaplandı mı? |
| Ölçekleme | Kaynak artırma ve azaltma koşulları uygun mu? |
| Taşınabilirlik | Veriler başka sağlayıcıya taşınabiliyor mu? |
| Sözleşme | İptal, veri silme ve iade koşulları incelendi mi? |

Bu kontrollerin amacı bütün sağlayıcılardan aynı özellikleri beklemek değildir. Amaç, seçilen hizmetin avantajlarını, sınırlamalarını ve risklerini önceden bilmektir.

---

## 12. Bölüm özeti

1. **Sunucu özellikleri ile sağlayıcının hizmet kalitesi farklı kavramlardır.**
2. **Yönetilen ve yönetilmeyen hizmetlerde sorumluluklar değişir.**
3. **Veri merkezi dayanıklılığı, tek bir sunucunun kesintisiz çalışacağını garanti etmez.**
4. **SLA hedefleri ile gerçek uygulama erişilebilirliği birbirinden ayrılmalıdır.**
5. **Sağlayıcının yönetim paneli ayrı bir güvenlik alanıdır.**
6. **Kurtarma konsolu ve yedekleme seçenekleri satın almadan önce değerlendirilmelidir.**
7. **Toplam maliyet, yalnızca aylık sunucu ücretinden oluşmaz.**
8. **Sağlayıcı değiştirme olasılığı başlangıçtan itibaren düşünülmelidir.**
9. **Sağlayıcı seçimi ölçülebilir, karşılaştırılabilir ve gerekçelendirilebilir olmalıdır.**

### Sonuç

Doğru sunucu sağlayıcısını seçmek, bir şirketin en güçlü veya en ucuz paketini satın almak değildir.

**Doğru seçim; uygulamanın ihtiyaçlarını karşılayan, riskleri anlaşılmış, maliyeti öngörülebilir ve gerektiğinde terk edilebilir bir altyapı hizmeti belirlemektir.**

Bu yaklaşım sayesinde yalnızca bugün çalışan bir sunucu değil, gelecekte güvenle yönetilebilecek bir altyapı için de daha sağlam bir başlangıç yapmış oluruz.
