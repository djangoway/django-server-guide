# 02. CPU, RAM, disk ve ağ kaynakları

Sunucu seçerken karşımıza çıkan ilk bilgiler genellikle işlemci sayısı, bellek kapasitesi, disk alanı ve ağ hızıdır.

Örneğin bir sağlayıcı şu özelliklerde bir VPS sunabilir:

- 4 vCPU
- 8 GB RAM
- 100 GB NVMe SSD
- 1 Gbit/s ağ bağlantısı

İlk bakışta bu bilgiler sunucunun ne kadar güçlü olduğunu anlatıyor gibi görünür. Ancak gerçekte yalnızca kaynakların bir bölümünü tanımlar.

İki farklı sağlayıcının aynı özelliklerle sunduğu sunucular arasında önemli performans farkları bulunabilir.

Bunun nedeni, **bir kaynağın miktarı ile o kaynağın sağlayabildiği gerçek performansın aynı şey olmamasıdır.**

Bu bölümde CPU, RAM, disk ve ağ kaynaklarını ayrı ayrı inceleyecek, ardından birlikte nasıl değerlendirilmesi gerektiğini öğreneceğiz.

## 1. Sunucu kaynakları neden önemlidir?

Bir sunucunun performansı, tek bir donanım bileşeninin gücüyle belirlenmez.

Sunucu üzerinde çalışan uygulamalar farklı kaynaklara ihtiyaç duyar:

| Kaynak | Temel görevi | Yetersiz kaldığında |
|---|---|---|
| CPU | Hesaplama ve komutları yürütme | İşlemler yavaşlayabilir, istekler birikebilir. |
| RAM | Aktif verileri ve süreçleri bellekte tutma | Bellek baskısı, takas kullanımı veya süreç sonlandırılması yaşanabilir. |
| Disk | Verileri kalıcı olarak saklama | Dosya ve veritabanı işlemleri yavaşlayabilir. |
| Ağ | Sunucu ile diğer sistemler arasında veri taşıma | Bağlantılar yavaşlayabilir veya gecikebilir. |

Bu kaynaklar birbirinden bağımsız değildir.

Örneğin bir Django uygulamasında kullanıcı veritabanından bilgi istediğinde:

1. İstek ağ üzerinden sunucuya ulaşır.
2. Uygulama işlemi CPU üzerinde yürütülür.
3. Uygulamanın kullandığı veriler RAM'de tutulur.
4. Gerekirse veritabanı diskten veri okur.
5. Hazırlanan yanıt ağ üzerinden kullanıcıya gönderilir.

Bu zincirdeki herhangi bir kaynak, işlemin tamamlanma süresini etkileyebilir.

**Önemli ayrıntı:** Bir uygulamanın yavaş olması, mutlaka CPU'nun yetersiz olduğu anlamına gelmez. İşlemci, diskten veya ağdan veri gelmesini bekliyor olabilir.

Bu nedenle sunucu kaynaklarını değerlendirirken yalnızca kapasitelerine değil, uygulamanın hangi kaynağı ne şekilde kullandığına da bakmalıyız.

## 2. CPU: İşlem gücü ve işlemci paylaşımı

CPU (Central Processing Unit), işletim sistemi ve uygulamalar tarafından verilen komutları yürüten işlem birimidir.

Sunucularda CPU kapasitesi genellikle çekirdek veya vCPU sayısıyla ifade edilir. Ancak bu kavramlar aynı anlama gelmez.

### 2.1. Fiziksel çekirdek, mantıksal işlemci ve vCPU

**Fiziksel çekirdek**, işlemcinin komut yürütebilen donanımsal işlem birimidir.

**Mantıksal işlemci**, işletim sisteminin ayrı bir yürütme birimi olarak gördüğü işlemci kaynağıdır.

Örneğin SMT (Simultaneous Multithreading) destekleyen bir işlemcide bir fiziksel çekirdek, birden fazla mantıksal işlemci olarak görünebilir.

**vCPU (Virtual CPU)** ise sanal makineye sunulan sanal işlemci birimidir.

Bir VPS üzerinde 4 vCPU bulunması, mutlaka dört fiziksel çekirdeğin yalnızca o VPS'e ayrıldığı anlamına gelmez.

Sanallaştırma altyapısına bağlı olarak:

- vCPU'lar fiziksel işlemci kaynaklarını başka sanal makinelerle paylaşabilir.
- Sağlayıcı belirli işlemci kullanım sınırları uygulayabilir.
- Fiziksel işlemcinin yoğunluğu performansı etkileyebilir.
- Bazı hizmetlerde ayrılmış işlemci kaynakları sunulabilir.

Dolayısıyla 4 vCPU bilgisi tek başına işlemci performansını belirlemek için yeterli değildir.

### 2.2. İşlemci frekansı ve mimarisi

İşlemci frekansı genellikle GHz ile ifade edilir. Ancak yüksek frekans her zaman daha yüksek performans anlamına gelmez.

Performansı etkileyen başka unsurlar da vardır:

- İşlemcinin mimarisi
- İşlemci nesli
- Önbellek kapasitesi
- Bellek erişim performansı
- Komut başına yapılan iş miktarı (IPC)
- Isıl ve güç sınırlamaları

Örneğin daha yeni bir işlemci, daha düşük frekansta çalışmasına rağmen eski bir işlemciden daha yüksek performans sağlayabilir.

Bu nedenle sunucu paketlerini karşılaştırırken mümkünse kullanılan işlemcinin modelini de öğrenmeliyiz.

### 2.3. Paylaşımlı ve ayrılmış CPU

**Paylaşımlı CPU:** Fiziksel işlemci kaynakları birden fazla sanal makine arasında paylaşılır. Avantajı genellikle daha düşük maliyettir. Ancak aynı fiziksel sunucudaki diğer iş yükleri, kaynak paylaşımına ve sağlayıcının planlama politikalarına bağlı olarak performansı etkileyebilir.

**Ayrılmış CPU:** Belirli işlemci kaynaklarının bir müşteriye ayrıldığı hizmet modelidir. Bu yaklaşım daha öngörülebilir performans sağlayabilir.

**Ayrılmış vCPU, her sağlayıcıda aynı teknik garantiyi ifade etmez.** Bir sağlayıcı fiziksel çekirdek ayırabilirken başka bir sağlayıcı belirli CPU kullanım hakkını garanti ediyor olabilir.

Hizmet açıklamalarında şu soruların yanıtlarını aramalıyız:

1. vCPU kaynakları başka müşterilerle paylaşılıyor mu?
2. Sürekli yüksek CPU kullanımına izin veriliyor mu?
3. CPU kullanım kotası veya sınırlaması bulunuyor mu?
4. İşlemci modeli açıklanıyor mu?
5. Performans garantisi hangi koşullarda geçerli?

### 2.4. CPU steal time nedir?

Sanallaştırılmış Linux sistemlerinde karşılaşabileceğimiz önemli ölçümlerden biri **CPU steal time** değeridir.

Bu değer, sanal makinenin çalışmaya hazır olduğu ancak hipervizörün fiziksel CPU zamanını başka işler için kullandığı süreyi ifade eder.

Debian üzerinde CPU istatistiklerini incelemek için:

```bash
top
```

Çıktıda CPU kullanımının gösterildiği satırda `st` alanı bulunabilir. Bu alan steal time oranını gösterir.

Sürekli yüksek steal time değerleri görülmesi, sanal makinenin fiziksel işlemci zamanına erişmekte zorlandığını düşündürebilir. Ancak tek bir ölçümle karar verilmemelidir.

> **Dikkat:** Steal time değerinin düşük olması, işlemci performansının mutlaka iyi olduğunu kanıtlamaz. CPU kotası, işlemci mimarisi ve uygulamanın çalışma biçimi gibi başka etkenler de bulunabilir.

### 2.5. Django uygulamalarında CPU kullanımı

Django uygulamalarında CPU tüketimini etkileyebilecek işlemler arasında şunlar bulunur:

- Python kodunun yürütülmesi
- Veri işleme ve dönüştürme
- JSON serileştirme
- Şifreleme ve parola doğrulama
- Görsel işleme
- Yoğun hesaplama gerektiren görevler

Ancak her Django isteği CPU ağırlıklı değildir. Örneğin veritabanından veri bekleyen bir uygulama, isteğin önemli bir bölümünde CPU kullanmıyor olabilir.

Bu nedenle Django için CPU seçimi yapılırken yalnızca eşzamanlı kullanıcı sayısı değil, isteklerin ne tür işlemler gerçekleştirdiği de değerlendirilmelidir.

## 3. RAM: Bellek kapasitesi ve bellek baskısı

RAM (Random Access Memory), çalışan süreçlerin ve aktif verilerin tutulduğu hızlı bellektir.

Sunucu seçerken RAM kapasitesi önemli bir ölçüttür. Ancak Linux'un belleği nasıl kullandığını anlamadan RAM tüketimini doğru yorumlamak zordur.

### 3.1. Kullanılan, boş ve kullanılabilir bellek

Linux üzerinde bellek durumunu incelemek için:

```bash
free -h
```

Örnek çıktı:

```text
               total    used    free  shared  buff/cache  available
Mem:           7.7Gi   2.1Gi   1.0Gi   120Mi       4.6Gi      5.2Gi
Swap:          2.0Gi      0B   2.0Gi
```

Bu değerler örnektir.

- `used`: Kullanılan bellek miktarı.
- `free`: Tamamen boş olan bellek miktarı.
- `available`: Yeni uygulamalar için, önemli ölçüde takas kullanımı gerektirmeden sağlanabileceği tahmin edilen bellek.

Linux, kullanılmayan RAM'in bir bölümünü dosya sistemi önbelleği için değerlendirir. Bu nedenle boş belleğin az görünmesi tek başına sorun değildir.

Örneğimizde yalnızca 1 GiB boş bellek bulunmasına rağmen yaklaşık 5,2 GiB kullanılabilir bellek görünmektedir.

**Önemli:** `available` değeri bir tahmindir. Her koşulda aynı miktarda belleğin anında ve sorunsuz kullanılabileceğini garanti etmez.

### 3.2. Linux sayfa önbelleği

Linux, diskten okunan dosyaların bazı bölümlerini RAM'de saklayabilir. Buna *page cache* veya sayfa önbelleği denir.

Amaç, aynı verilere tekrar ihtiyaç duyulduğunda disk erişimini azaltmaktır.

1. Uygulama diskten bir dosya okur.
2. Linux dosyanın ilgili sayfalarını bellekte tutabilir.
3. Dosyaya yeniden erişildiğinde bazı okumalar RAM üzerinden karşılanabilir.

Bu mekanizma performansı artırabilir. Ancak kullanılabilir RAM azaldığında işletim sistemi, geri kazanılabilir önbellek sayfalarının bir bölümünü serbest bırakabilir.

Bu nedenle sunucunun RAM kullanımını değerlendirirken önbelleği doğrudan gereksiz tüketim olarak görmemeliyiz.

### 3.3. Swap nedir?

Swap, işletim sisteminin bazı bellek sayfalarını RAM dışındaki bir alanda tutmasına olanak sağlayan mekanizmadır. Genellikle disk üzerinde swap bölümü veya swap dosyası kullanılır.

Swap, belirli koşullarda bellek baskısının yönetilmesine yardımcı olabilir. Ancak **swap, RAM'in performans açısından eşdeğeri değildir.**

Disk erişimi RAM erişiminden çok daha yavaş olabilir. Yoğun swap kullanımı, uygulama yanıt sürelerini ciddi biçimde etkileyebilir.

```bash
swapon --show
```

Bu komut etkin swap alanlarını gösterir. Swap kullanımının bulunması tek başına sorun olduğu anlamına gelmez. Önemli olan sistemin sürekli yoğun takas işlemi yapıp yapmadığıdır.

### 3.4. zram nedir?

zram, RAM içinde sıkıştırılmış blok aygıtları oluşturabilen Linux mekanizmasıdır. Bu aygıtlar swap amacıyla kullanılabilir.

Sıkıştırma sayesinde belirli iş yüklerinde bellek kullanımının daha verimli yönetilmesi mümkün olabilir. Ancak sıkıştırma ve açma işlemleri CPU kaynağı tüketir.

Bu nedenle zram her sunucu için otomatik olarak en iyi seçenek değildir.

### 3.5. OOM Killer ve bellek yetersizliği

Linux, bellek ihtiyacını karşılayamadığı durumlarda bazı süreçleri sonlandırabilir. Bu mekanizmayla ilişkili bileşenlerden biri OOM (Out of Memory) Killer'dır.

Bir Django sunucusunda bellek yetersizliği yaşandığında:

- Uygulama süreçleri sonlandırılabilir.
- İstekler başarısız olabilir.
- Servis yeniden başlatılabilir.
- Kullanıcılar geçici erişim sorunları yaşayabilir.

OOM olaylarını araştırmak için:

```bash
journalctl -k -b | grep -i 'out of memory'
```

Bu komut, mevcut açılışa ait çekirdek günlüklerinde ilgili ifadeyi arar. Ancak her OOM olayının aynı ifadeyle kaydedilmesi garanti değildir.

### 3.6. Django için RAM nasıl değerlendirilir?

Bir Django sunucusunda RAM yalnızca Django tarafından kullanılmaz.

Bellek tüketen bileşenler arasında şunlar bulunabilir:

- İşletim sistemi
- Django uygulama süreçleri
- Gunicorn veya başka uygulama sunucuları
- Nginx
- PostgreSQL
- Redis
- Arka plan görevleri
- Dosya sistemi önbelleği

Örneğin Gunicorn üzerinde birden fazla worker çalıştırıldığında her worker'ın bellek kullanımı toplam tüketimi etkiler.

Ancak worker sayısını doğrudan tek bir sabit RAM değeriyle çarpmak da her zaman doğru sonuç vermez. Süreçler bazı bellek sayfalarını paylaşabilir.

Bu nedenle bellek kapasitesini belirlemenin en güvenilir yolu, gerçek uygulama üzerinde ölçüm yapmaktır.

## 4. Disk: Kapasiteden daha fazlası

Disk, sunucunun kalıcı verilerini saklamak için kullanılır. İşletim sistemi dosyaları, uygulama kodları, günlükler, yüklenen dosyalar ve veritabanları disk üzerinde bulunabilir.

Ancak disk seçiminde yalnızca kapasiteyi değerlendirmek yeterli değildir.

### 4.1. HDD, SATA SSD ve NVMe SSD

**HDD**, hareketli mekanik parçalar kullanan geleneksel depolama teknolojisidir.

**SSD**, verileri yarı iletken bellek üzerinde saklar.

**NVMe**, SSD'lerin PCIe üzerinden yüksek performanslı iletişim kurmasını sağlayan bir protokoldür.

**SATA ve NVMe aynı türden kavramlar değildir.** SATA bir bağlantı arayüzüdür. NVMe ise genellikle PCIe üzerinden kullanılan bir depolama protokolüdür.

NVMe SSD'ler özellikle paralel ve yoğun G/Ç işlemlerinde önemli avantajlar sağlayabilir. Ancak NVMe etiketinin bulunması, sanal sunucunun her koşulda yüksek disk performansı elde edeceği anlamına gelmez.

### 4.2. IOPS, throughput ve latency

**IOPS (Input/Output Operations Per Second):** Bir saniyede gerçekleştirilebilen giriş/çıkış işlemi sayısıdır.

**Throughput:** Birim zamanda aktarılabilen veri miktarıdır. Genellikle MB/s veya GB/s ile ifade edilir.

**Latency:** Bir G/Ç işleminin tamamlanması için geçen süredir. Genellikle milisaniye veya mikrosaniye cinsinden ölçülür.

Bu ölçümler birbirleriyle ilişkilidir ancak aynı şeyi anlatmaz.

Örneğin büyük dosyaları sıralı biçimde okuyan bir sistem yüksek aktarım hızından yararlanabilir. Çok sayıda küçük ve rastgele veritabanı işlemi gerçekleştiren sistemde ise gecikme ve IOPS daha belirleyici olabilir.

### 4.3. Sıralı ve rastgele erişim

**Sıralı erişim**, verilerin depolama üzerinde ardışık konumlardan okunması veya yazılmasıdır.

**Rastgele erişim**, farklı konumlardaki verilere erişilmesidir.

Örneğin büyük bir yedekleme dosyasının okunması sıralı aktarım ağırlıklı olabilir. Veritabanının farklı sayfalara erişmesi ise rastgele G/Ç işlemleri oluşturabilir.

Bu nedenle sağlayıcının yalnızca yüksek MB/s değeri paylaşması, veritabanı performansını değerlendirmek için yeterli değildir.

### 4.4. Paylaşımlı depolama

Bazı sanal sunucularda depolama altyapısı birden fazla müşteri tarafından paylaşılır.

Performans şu etkenlerden etkilenebilir:

- Aynı depolama sistemindeki diğer iş yükleri
- Sağlayıcının IOPS sınırları
- Depolama ağının kapasitesi
- Önbellekleme politikaları
- Anlık yoğunluk

100 GB NVMe depolama sunan iki VPS arasında belirgin performans farkları bulunabilir. Çünkü kapasite bilgisi, depolama hizmetinin performans garantisini açıklamaz.

### 4.5. Disk alanı ve inode

Linux üzerinde disk kullanımını incelemek için:

```bash
df -h
```

Bu komut bağlı dosya sistemlerinin alan kullanımını gösterir.

Ancak dosya sistemlerinde yalnızca boş alan önemli değildir.

**Inode**, Unix benzeri dosya sistemlerinde dosyalara ilişkin meta verileri temsil eden yapıdır.

Bir dosya sistemi, boş alanı bulunmasına rağmen inode sınırına ulaşabilir.

```bash
df -i
```

Bu komut inode kullanımını gösterir. Özellikle çok sayıda küçük dosya oluşturan uygulamalarda bu ayrım önemlidir.

### 4.6. Snapshot ve yedekleme aynı şey midir?

Hayır.

Snapshot, belirli bir andaki depolama durumunu temsil eden mekanizmadır. Ancak snapshot'ın nasıl oluşturulduğu ve hangi arızalara karşı koruma sağladığı altyapıya bağlıdır.

Örneğin aynı depolama sistemi üzerinde tutulan snapshot, depolama sisteminin tamamen kaybedilmesi durumunda yeterli koruma sağlamayabilir.

Bu nedenle snapshot kullanmak, bağımsız yedekleme stratejisinin yerini otomatik olarak almaz.

**Önemli:** Bir yedeğin gerçekten kullanılabilir olduğunu anlamanın yolu, kontrollü geri yükleme testi yapmaktır.

## 5. Ağ: Bağlantı hızından daha fazlası

Ağ kaynakları, sunucunun kullanıcılarla ve diğer sistemlerle iletişim kurmasını sağlar.

Sunucu sağlayıcıları genellikle ağ bağlantısını Mbit/s veya Gbit/s cinsinden tanımlar. Ancak bağlantı hızı, kullanıcıların her zaman bu hızdan yararlanacağı anlamına gelmez.

### 5.1. Bant genişliği ve gerçek aktarım hızı

Bant genişliği, bir bağlantının veri taşıma kapasitesini ifade eder. Gerçek aktarım hızı ise belirli koşullarda elde edilen veri miktarıdır.

Örneğin 1 Gbit/s bağlantı, teorik olarak saniyede 125 MB veri aktarımına karşılık gelir.

Gerçek aktarım hızını şu etkenler etkileyebilir:

- Protokol yükleri
- Ağ yoğunluğu
- Paket kaybı
- Sunucu kaynakları
- Karşı tarafın bağlantısı
- Sağlayıcı sınırlandırmaları

Dolayısıyla 1 Gbit/s port sunulması, her kullanıcıya sürekli 1 Gbit/s hız sağlanacağı anlamına gelmez.

### 5.2. Gecikme, jitter ve paket kaybı

**Latency**, verinin ağ üzerinden iletilmesiyle ilişkili gecikmedir.

**Jitter**, gecikmenin zaman içindeki değişkenliğidir.

**Packet loss**, iletilen paketlerin bir bölümünün hedefe ulaşmamasıdır.

Yüksek bant genişliğine sahip bir bağlantıda bile yüksek gecikme nedeniyle kullanıcı deneyimi kötü olabilir. Özellikle çok sayıda küçük isteğin gerçekleştirildiği uygulamalarda gecikme önemli hâle gelir.

### 5.3. Trafik kotası

Sunucu sağlayıcıları ağ hizmetini farklı biçimlerde sınırlandırabilir:

- Aylık toplam trafik kotası
- Belirli hız sınırı
- Adil kullanım politikası
- Gelen ve giden trafik için farklı kurallar

Bu nedenle paketleri karşılaştırırken yalnızca bağlantı hızına değil, trafik politikasına da bakmalıyız. Özellikle dosya indirme veya medya sunma gibi iş yüklerinde trafik maliyeti önemli olabilir.

### 5.4. IPv4 ve IPv6

IPv4 ve IPv6, ağ üzerindeki cihazların adreslenmesini sağlayan internet protokolleridir.

Bir sunucu sağlayıcısı genel IPv4 adresi sunabilir, IPv6 adresi sağlayabilir, IPv4 için ek ücret isteyebilir veya bazı bağlantılarda NAT kullanabilir.

Bu ayrıntılar sunucunun erişilebilirliğini ve ağ yapılandırmasını etkileyebilir. Özellikle genel IPv4 adresi bulunmayan hizmetlerde dışarıdan erişim için ek yapılandırmalar gerekebilir.

### 5.5. Sunucunun coğrafi konumu

Sunucunun kullanıcılarına fiziksel olarak yakın olması, ağ gecikmesini azaltmaya yardımcı olabilir. Ancak mesafe tek belirleyici değildir.

İnternet servis sağlayıcılarının yönlendirme politikaları ve ağlar arası bağlantıları da önemlidir.

Türkiye'deki kullanıcılar için Avrupa'daki iki farklı veri merkezi arasında gecikme farkı bulunabilir. Bu nedenle mümkünse gerçek bağlantı ölçümlerine bakılmalıdır.

## 6. Kaynaklar birlikte nasıl değerlendirilir?

Sunucu performansını anlamanın önemli yollarından biri **darboğaz (bottleneck)** kavramını öğrenmektir.

Darboğaz, sistemin performansını belirli bir anda sınırlayan kaynaktır. Ancak darboğaz sabit değildir; uygulamanın çalışma biçimine ve anlık yüke göre değişebilir.

### 6.1. CPU yeterliyken RAM neden sorun olabilir?

Bir Django uygulamasının CPU kullanımı düşük olabilir. Ancak uygulama süreçleri toplamda kullanılabilir belleği aşıyorsa sistem bellek baskısı yaşayabilir. CPU kullanımının düşük olması sunucunun sağlıklı olduğunu göstermez.

### 6.2. RAM yeterliyken disk neden sorun olabilir?

Bellek kapasitesi yeterli olsa bile uygulama çok sayıda disk işlemi gerçekleştiriyor olabilir. Veritabanı sorguları depolama sisteminden yanıt bekliyorsa uygulamanın yanıt süresi uzayabilir. RAM artırmak sorunu çözmeyebilir.

### 6.3. Ağ hızlıyken kullanıcı neden bekler?

Sunucunun 1 Gbit/s bağlantısı olabilir. Ancak Django uygulaması bir isteği hazırlamak için uzun süre harcıyorsa ağ kapasitesi sorunun kaynağı değildir.

Uzak bir veritabanına yapılan çok sayıda sorgu da ağ gecikmesini önemli hâle getirebilir.

### 6.4. Darboğaz nasıl araştırılır?

| Araç | İncelenen alan |
|---|---|
| `top` | Süreçler, CPU ve genel bellek durumu |
| `free -h` | Bellek ve swap durumu |
| `df -h` | Dosya sistemi kapasitesi |
| `df -i` | Inode kullanımı |
| `vmstat` | CPU, bellek, takas ve sistem etkinliği |
| `ss` | Ağ soketleri ve bağlantılar |
| `journalctl` | Sistem ve servis günlükleri |

Bu araçlar sorunu araştırmak için başlangıç sağlar. Ancak tek bir komutun çıktısından kesin teşhis koymak doğru değildir.

Ölçümler mümkünse sorun yaşanan zaman aralığında, birden fazla örnek alınarak değerlendirilmelidir.

## 7. Gerçekçi sunucu karşılaştırmaları

Aşağıdaki iki sunucuyu düşünelim:

| Özellik | Sunucu A | Sunucu B |
|---|---|---|
| CPU | 4 paylaşımlı vCPU | 4 ayrılmış vCPU |
| RAM | 8 GB | 8 GB |
| Disk | 100 GB NVMe | 100 GB NVMe |
| Ağ | 1 Gbit/s | 1 Gbit/s |
| CPU politikası | Paylaşımlı | Ayrılmış kaynak |

*Bu örnek varsayımsaldır.*

İlk bakışta iki sunucunun özellikleri oldukça benzerdir. Ancak işlemci kaynaklarının tahsis biçimi farklıdır.

Sunucu B, CPU yoğun iş yüklerinde daha öngörülebilir performans sunabilir. Buna karşılık düşük ve düzensiz CPU kullanımı bulunan bir uygulamada Sunucu A ekonomik açıdan daha uygun olabilir.

Yine de yalnızca bu bilgilerle kesin karar veremeyiz. İşlemci modellerini, depolama performansını, ağ koşullarını ve sağlayıcı politikalarını da öğrenmeliyiz.

**Önemli sonuç:** En iyi sunucu, teknik özellikleri en yüksek olan değil; uygulamanın ihtiyaçlarını güvenilir ve sürdürülebilir biçimde karşılayan sunucudur.

## 8. Sunucu seçimi için kontrol listesi

| Kontrol | Araştırılması gereken bilgi |
|---|---|
| CPU | İşlemci modeli ve nesli açıklanıyor mu? |
| CPU | vCPU kaynakları paylaşımlı mı, ayrılmış mı? |
| CPU | Sürekli kullanım sınırları var mı? |
| RAM | Bellek kapasitesi ve olası sınırlar açık mı? |
| Disk | Depolama türü ve performans sınırları belirtiliyor mu? |
| Disk | Snapshot ve yedekleme hizmetleri nasıl çalışıyor? |
| Ağ | Bağlantı hızı ve trafik kotası nedir? |
| Ağ | IPv4 ve IPv6 desteği nasıl sunuluyor? |
| Konum | Veri merkezi hedef kullanıcılara uygun mu? |
| Ölçekleme | CPU, RAM ve disk sonradan artırılabiliyor mu? |
| Güvenilirlik | Hizmet kesintisi ve kurtarma koşulları neler? |

Bu soruların hepsinin yanıtı satış sayfasında bulunmayabilir. Gerekirse sağlayıcının teknik belgelerini, hizmet koşullarını ve destek kanallarını incelemeliyiz.

## 9. Bölüm özeti

1. **CPU sayısı, işlemci performansının tamamını açıklamaz.**
2. **RAM kullanımını değerlendirirken Linux'un önbellek yönetimini anlamak gerekir.**
3. **Disk kapasitesi ile disk performansı farklı kavramlardır.**
4. **Ağ bağlantısının hızı, kullanıcıların yaşayacağı gecikmeyi tek başına belirlemez.**
5. **Sunucu kaynakları birbirleriyle ilişkili çalışır.**
6. **Kaynak seçimi, uygulamanın gerçek iş yüküne dayanmalıdır.**

Bir sonraki değerlendirmemizde bu bilgileri kullanarak farklı sunucu paketlerinin nasıl karşılaştırılacağını daha sistematik biçimde ele alabiliriz.
