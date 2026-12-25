Bu kılavuzu yalnızca komutların sıralandığı bir kurulum tarifi olmaktan çıkarıp Debian sunucusunu anlayarak yönetmeyi öğreten, resmi kaynaklarla doğrulanabilir bir teknik başvuruya dönüştürelim.

Önemli bir teknik ayrımı başlangıçta netleştireceğim: Debian'ın resmi belgelerinde `apt upgrade` ile `apt-get upgrade` aynı davranışa sahip değildir. İlki gerektiğinde yeni bağımlılıklar kurabilirken ikincisi kurmaz. Bu ayrım, kılavuzun doğruluğu açısından temel önemdedir.

Aşağıdaki sürümde önceki sınırımızı koruyorum: İlk erişim, SSH sunucu kimliğinin doğrulanması, mevcut Debian sürümünün güncellenmesi ve son kontroller. Yeni kullanıcı oluşturma, SSH erişimini sertleştirme ve sonraki sunucu yapılandırmalarına geçmiyorum.

Öğretim yaklaşımını da dört ilkeye dayandırıyorum:

* **Önce neden, sonra nasıl:** Okuyucu komutun amacını öğrenir.
* **Küçük ve doğrulanabilir adımlar:** Her önemli işlemden sonra sonuç kontrol edilir.
* **Hata üzerinden öğrenme:** Normal ve beklenmeyen durumlar ayrılır.
* **Bilgiyi geri çağırma:** Okuyucu, sonraki adımı görmeden önce ne yapılacağını düşünür.

Bu son yaklaşım, adım adım çözümlü örneklerle birlikte kullanılan hatırlama alıştırmalarının öğrenmeye katkısını inceleyen araştırmalarla da destekleniyor.

---

# DJANGOWAY: Django Server Guide
## Debian Sunucu: İlk Erişim ve Güvenli Sistem Güncellemesi

* **Hedef ortam:** Yeni kurulmuş Debian 13 (Trixie) sunucusu
* **Hedef okuyucu:** İlk sunucusunu yöneten geliştiriciler ve deneyimli sistem yöneticileri
* **Kapsam:** İlk bağlantı, sunucu kimliği, paket yönetimi, güncelleme, temizlik ve yeniden başlatma
* **Temel kaynak:** Debian'ın resmi APT belgeleri

### Bu bölümün sonunda ne öğreneceksiniz?

Bu kılavuzu tamamladığınızda:

* Debian sunucusuna güvenli biçimde bağlanabileceksiniz.
* SSH sunucusunun kimliğini doğrulayabileceksiniz.
* Kurulu Debian sürümünü ve paket kaynaklarını inceleyebileceksiniz.
* `apt`, `apt-get` ve `dpkg` arasındaki temel ilişkiyi anlayabileceksiniz.
* Bir yükseltmenin neleri değiştireceğini önceden değerlendirebileceksiniz.
* Gereksiz paketleri kontrollü biçimde temizleyebileceksiniz.
* Yeniden başlatma gereksinimini değerlendirebilecek ve temel sistem kontrollerini yapabileceksiniz.

Bu bölümün amacı yalnızca güncelleme komutlarını çalıştırmanız değildir. Bir komutu neden seçtiğinizi ve hangi durumda çalıştırmamanız gerektiğini de bilmenizdir.

### Başlamadan önce

Aşağıdaki bilgilere sahip olmalısınız:

* Sunucunun IP adresi.
* Hizmet sağlayıcının verdiği ilk kullanıcı adı.
* İlk giriş yöntemi: parola veya SSH anahtarı.
* Sağlayıcı paneline erişim.
* Mümkünse sanal konsol ve kurtarma erişimi.
* Önemli veriler varsa doğrulanmış yedek veya geri yükleme olanağı.

> Bu kılavuzdaki işlemler mevcut Debian sürümünün güncellenmesine yöneliktir. Debian 12'den Debian 13'e geçiş gibi bir dağıtım sürümü yükseltmesi ayrı hazırlıklar gerektirir. Debian, bu tür yükseltmeler için sürüme özel yayın notları yayımlar.

### Komutları nerede çalıştıracağız?

İki ortam kullanacağız.

* **Yerel bilgisayar:** Kendi bilgisayarınızdır. SSH bağlantısını buradan başlatırsınız.
* **Uzak sunucu:** Debian kurulu makinedir. Paket yönetimi ve sistem kontrolleri burada yapılır.

Komut örneklerinde:

* `$` normal kullanıcıyı,
* `#` root kullanıcısını

temsil edebilir. Bunlar komutun bir parçası değildir.

Rehberde komutların başına bu işaretleri eklemeyeceğiz.

Root oturumunda olduğunuz varsayılan komutların, yetkili normal kullanıcı tarafından çalıştırılması gerektiğinde başına `sudo` eklenebilir.

---

## 1. Debian Sunucuya İlk Erişim

Yeni kurulan bir Debian sunucuya genellikle iki yöntemle erişilebilir:

* Hizmet sağlayıcının sanal konsolu.
* SSH bağlantısı.

İki yöntemin amacı aynı olsa da güvenlik ve kurtarma açısından farklı özellikleri vardır.

### 1.1. Sanal Konsol ile Erişim

Hizmet sağlayıcınızın paneline giriş yapın.

İlgili sunucuyu seçin ve varsa aşağıdaki seçeneklerden birini açın:

* Web Console
* VNC Console
* Serial Console
* KVM Console

Sağlayıcının sunduğu konsol türüne göre ağ ve SSH hizmetinden bağımsız erişim mümkün olabilir. Ancak her web konsolunun böyle çalıştığı varsayılmamalıdır.

Kullanıcı adı istendiğinde sağlayıcının bildirdiği hesabı kullanın.

Örneğin:

```text
login: root
Password:
```

Parola yazılırken karakterlerin görünmemesi normaldir.

Giriş başarılı olduğunda aşağıdakine benzer bir komut satırı görebilirsiniz:

```text
root@srv:~#
```

#### Doğrulama

Önce mevcut kullanıcıyı öğrenin:

```bash
whoami
```

Örnek çıktı:

```text
root
```

Ardından sistemin adını öğrenin:

```bash
hostname
```

Örnek:

```text
srv
```

Bu iki komut, hangi kullanıcı hesabıyla ve hangi sistem adı altında çalıştığınızı gösterir.

> **Önemli ayrıntı:** Komut satırındaki kullanıcı ve sunucu adları değiştirilebilir. Bu nedenle yalnızca komut satırının görünümünden hareketle sunucunun kimliği hakkında kesin hüküm verilmemelidir.

### 1.2. Doğrudan SSH ile Erişim

Kendi bilgisayarınızda terminal açın.

Linux ve macOS üzerinde Terminal, Windows üzerinde PowerShell veya Windows Terminal kullanılabilir.

Aşağıdaki komutu çalıştırın:

```bash
ssh root@SUNUCU_IP_ADRESI -p 22
```

Komutun parçaları:

| Parça | Anlamı |
| :--- | :--- |
| `ssh` | SSH istemcisini çalıştırır. |
| `root` | Bağlanılacak kullanıcı hesabıdır. |
| `@` | Kullanıcı adı ile sunucu adresini ayırır. |
| `SUNUCU_IP_ADRESI` | Sunucunun IP adresidir. |
| `-p 22` | Bağlantı kurulacak SSH portudur. |

Sağlayıcı farklı bir kullanıcı veya port verdiyse bunları kullanın.

Örneğin:

```bash
ssh debian@SUNUCU_IP_ADRESI -p 2222
```

Bu komut yalnızca örnektir. Sunucunun gerçekten 2222 numaralı portu kullandığını varsaymayın.

### 1.3. SSH Sunucu Kimliğini Doğrulama

İlk SSH bağlantısında aşağıdakine benzer bir uyarı görülebilir:

```text
The authenticity of host 'SUNUCU_IP_ADRESI' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Bu uyarının nedeni, SSH istemcisinin sunucunun açık anahtarını henüz güvenilir kayıtlarında bulamamasıdır.

Burada önemli bir güvenlik sorusu ortaya çıkar:

**Bağlanmaya çalıştığınız IP adresindeki sistemin gerçekten sizin sunucunuz olduğunu nasıl anlayacaksınız?**

Yanıt, sunucunun SSH host key parmak izini güvenilir bir kanaldan doğrulamaktır.

#### 1.3.1. İlk SSH bağlantısını bekletin

Parmak izi uyarısı görüntülendiğinde hemen `yes` yazmayın.

Terminali açık bırakın.

#### 1.3.2. Sunucunun parmak izini öğrenin

Sağlayıcı panelinde sunucunun ED25519 SSH host key parmak izi bulunuyorsa bu bilgiyi kullanabilirsiniz.

Ancak panelde gösterilen kullanıcı SSH anahtarı ile sunucunun SSH host key anahtarını karıştırmayın.

Sağlayıcı parmak izi sunmuyorsa güvenilir sanal konsoldan Debian sunucusuna bağlanın.

Şu komutu çalıştırın:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Örnek çıktı:

```text
256 SHA256:ORNEK_PARMAK_IZI root@srv (ED25519)
```

Burada:

* `256`, anahtarın bit uzunluğunu;
* `SHA256:...`, anahtarın parmak izini;
* `ED25519`, anahtar türünü

belirtir.

Dosya bulunamazsa veya SSH istemcisi farklı bir anahtar türü gösteriyorsa bu örneği doğrudan uygulamayın. Önce sunucunun kullandığı host key türünü belirleyin.

#### 1.3.3. Parmak izlerini karşılaştırın

Kendi bilgisayarınızda SSH istemcisinin gösterdiği parmak iziyle sanal konsoldan öğrendiğiniz parmak izini karşılaştırın.

Anahtar türleri ve SHA256 değerleri eşleşmelidir.

Eşleşiyorsa SSH terminaline dönün ve:

```text
yes
```

yazın.

Eşleşmiyorsa bağlantıyı kabul etmeyin.

IP adresini, portu ve sanal konsolda seçtiğiniz sunucuyu yeniden kontrol edin.

#### 1.3.4. Bağlantıyı doğrulayın

Giriş tamamlandıktan sonra:

```bash
whoami
hostname
```

komutlarını çalıştırın.

Bu kontroller hangi kullanıcı ve sistem adıyla çalıştığınızı gösterir. SSH host key doğrulamasının yerine geçmez.

#### 1.3.5. Sunucu anahtarı sonradan değişirse

Aşağıdaki uyarıyla karşılaşabilirsiniz:

```text
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
```

Bu durumda:

* Bağlantıyı kabul etmeyin.
* Sunucunun yeniden kurulup kurulmadığını araştırın.
* Güncel host key parmak izini güvenilir konsoldan doğrulayın.
* Değişikliğin meşru olduğu doğrulanırsa eski kaydı kaldırın.

Standart port için yerel bilgisayarınızda:

```bash
ssh-keygen -R SUNUCU_IP_ADRESI
```

Özel port için:

```bash
ssh-keygen -R "[SUNUCU_IP_ADRESI]:PORT_NUMARASI"
```

Ardından yeniden bağlanın ve yeni parmak izini doğrulayın.

> **Güvenlik ilkesi:** Eski anahtar kaydını kaldırmak, yeni anahtarın güvenilir olduğunu kanıtlamaz.

---

## 2. Debian İşletim Sistemini Güncelleme

Sunucuya erişim sağlandıktan sonra paket yönetimi ve sistem güncellemelerine geçilir.

Buradaki temel amaç, kurulu Debian sürümünün yapılandırılmış paket depolarında sunulan uygun güncellemelerini kontrollü biçimde uygulamaktır.

### 2.1. Önce Sistemi Tanıyalım

Güncellemeden önce hangi Debian sürümünü kullandığınızı öğrenin.

```bash
cat /etc/os-release
```

Debian 13 için örnek çıktı:

```text
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
NAME="Debian GNU/Linux"
VERSION_ID="13"
VERSION_CODENAME=trixie
ID=debian
```

Çıktınız farklıysa sunucunuz başka bir Debian sürümü kullanıyor olabilir.

Paket yöneticisinin sürümünü öğrenin:

```bash
apt --version
```

Ardından:

```bash
apt-get --version
```

Bu iki komut, kurulu APT araçlarının sürümünü gösterir.

#### `apt`, `apt-get` ve `dpkg` nedir?

Debian'da paket yönetimi farklı katmanlardan oluşur.

* **`dpkg`:** Debian paketlerinin kurulması, kaldırılması ve paket veritabanının yönetilmesiyle ilgilenir.
* **`apt`:** Günlük etkileşimli paket yönetimi için tasarlanmış üst düzey komut satırı arayüzüdür.
* **`apt-get`:** Paket yönetimi için ayrıntılı seçenekler sunan, betiklerde de kullanılabilen komut satırı aracıdır.

Debian'ın resmi belgeleri, `apt` aracının etkileşimli kullanıma yönelik olduğunu ve betiklerde davranış kararlılığı açısından `apt-get` gibi özel araçların tercih edilmesini önerir.

Bu kılavuzda, seçeneklerin davranışını açıkça gösterebilmek için paket yükseltme işlemlerinde ağırlıklı olarak `apt-get` kullanacağız.

### 2.2. Paket Kaynaklarını Anlama

APT, hangi paketlerin kullanılabileceğini yapılandırılmış paket kaynaklarından öğrenir.

Bu kaynaklar geleneksel olarak `/etc/apt/sources.list` dosyasında veya `/etc/apt/sources.list.d/` altındaki dosyalarda tanımlanır.

Paket kaynakları, APT'nin hangi depolardan paket bilgisi alacağını belirler.

Önce kaynakları inceleyin:

```bash
ls -la /etc/apt/
```

Ardından:

```bash
ls -la /etc/apt/sources.list.d/
```

Kaynak tanımlarını görüntülemek için:

```bash
grep -R -E '^(deb |URIs:|Suites:|Components:)' \
  /etc/apt/sources.list \
  /etc/apt/sources.list.d/ 2>/dev/null
```

Bu komut, kaynak dosyalarındaki ilgili satırları gösterir. Ancak yorum satırlarını, etkin olmayan kayıtları ve tüm yapılandırma ayrıntılarını eksiksiz doğrulayan bir araç değildir.

Ne aramalısınız?

* Beklediğiniz Debian sürümü.
* Güvenilir paket depoları.
* Beklenmeyen üçüncü taraf kaynaklar.
* Birbiriyle karıştırılmış Debian sürümleri.

Bu aşamada paket kaynaklarını otomatik olarak değiştirmeyin.

> **Uzman notu:** Paketleri yükseltmeden önce hangi kaynaklardan yükselteceğinizi bilmek önemlidir. `apt-get upgrade`, paketleri kendi başına internette aramaz; yapılandırılmış kaynaklar ve paket politikası üzerinden belirlenen sürümleri esas alır.

### 2.3. `apt upgrade` ile `apt-get upgrade` Arasındaki Kritik Fark

Bu ayrım, Debian paket yönetiminde sıkça karıştırılır.

| Komut | Yeni bağımlılık paketi kurabilir mi? | Kurulu paket kaldırabilir mi? |
| :--- | :--- | :--- |
| `apt upgrade` | Evet | Hayır |
| `apt-get upgrade` | Hayır | Hayır |
| `apt-get upgrade --with-new-pkgs` | Evet | Hayır |
| `apt full-upgrade` | Evet | Gerektiğinde |
| `apt-get dist-upgrade` | Evet | Gerektiğinde |

İlk iki komutun davranış farkı, Debian'ın resmi `apt(8)` ve `apt-get(8)` belgelerinde açıkça belirtilir.

#### `apt-get upgrade`

Kurulu paketlerin uygun yeni sürümlerini yükler.

Ancak:

* Yeni paket kurmaz.
* Kurulu paket kaldırmaz.
* Bu işlemleri gerektiren yükseltmeleri gerçekleştirmez.

#### `apt upgrade`

Kurulu paketleri yükseltir.

Gerektiğinde yeni bağımlılık paketleri kurabilir fakat mevcut paketleri kaldırmaz.

#### `apt-get dist-upgrade`

Değişen bağımlılıkları çözmeye çalışır ve gerektiğinde kurulu paketleri kaldırabilir.

`apt full-upgrade` de bu daha kapsamlı yükseltme davranışını sunar.

> **Önemli:** `dist-upgrade` adı, komutun mutlaka Debian 12'den Debian 13'e geçiş yapacağı anlamına gelmez. Kullanılacak paket sürümleri yapılandırılmış kaynaklara ve paket seçimi politikasına bağlıdır.

### 2.4. Paket Listelerini Güncelleme

İlk gerçek paket yönetimi işlemimiz, paket indekslerini yenilemektir.

```bash
apt-get update
```

Bu komut kurulu paketleri yükseltmez.

Yapılandırılmış kaynaklardan paket bilgilerini alarak yerel paket indekslerini günceller. Debian belgeleri, yükseltmeden önce bu işlemin yapılmasını belirtir.

#### Doğrulama

Komutun hata vermeden tamamlandığını kontrol edin.

`Err:` ve `W:` satırlarını inceleyin. Özellikle bir deponun indekslerinin alınamaması durumunda işlemin nedenini araştırın.

Yalnızca `Reading package lists... Done` satırını görmek, bütün kaynakların sorunsuz güncellendiğini kanıtlamaz.

Paket bağımlılıklarını ayrıca kontrol etmek için:

```bash
apt-get check
```

Bu komut, paket önbelleğini kontrol eder ve bozuk bağımlılıkları tespit etmeye çalışır.

> **Karar noktası:** Kaynak hatası veya bozuk bağımlılık varsa yükseltmeye geçmeyin. Önce sorunun nedenini belirleyin.

### 2.5. Güncellemeleri Önceden İnceleme

Yükseltme komutunu doğrudan çalıştırmak yerine önce ne yapacağını öğrenelim.

```bash
apt-get -s dist-upgrade
```

Buradaki `-s` seçeneği simülasyon anlamına gelir.

Komut, planlanan paket işlemlerini gerçek yükseltmeyi uygulamadan gösterir.

Özellikle şu satırları inceleyin:

* `Inst:` Kurulması veya yükseltilmesi planlanan paketler.
* `Remv:` Kaldırılması planlanan paketler.
* `Conf:` Yapılandırılması planlanan paketler.

Simülasyon, gerçek işlemin bütün sonuçlarını garanti etmez. Paketlerin kurulum betikleri ve çalışma zamanı etkileri gerçek işlemde ortaya çıkabilir.

#### Paket kaldırmayı ayrıca engellemek

Daha güçlü bir koruma için şu komutu kullanmayı öneriyorum:

```bash
apt-get --no-remove -s dist-upgrade
```

Burada iki ayrı güvenlik kontrolü birleştirilir:

* `-s`: İşlemi simüle eder.
* `--no-remove`: Paket kaldırılması gereken bir işlem planlanırsa bunu hata olarak ele alır.

Bu komutun amacı bütün güncellemeleri zorla tamamlamak değildir. Beklenmeyen kaldırma gereksinimlerini erkenden fark etmektir.

Paket kaldırılması gerektiği ortaya çıkarsa bunun nedenini inceleyin. `--no-remove` seçeneğini yalnızca işlemi tamamlamak amacıyla kaldırmayın.

#### Disk alanı kontrolü

Paketlerin indirilmesi ve kurulması için disk alanı gerekir.

Önce:

```bash
df -h /
```

Ardından:

```bash
df -h /var
```

komutlarını çalıştırın.

İkinci komut, `/var` dizininin bulunduğu dosya sistemini gösterir.

Paket önbelleği ve paket yöneticisi verileri bu alanı kullanabileceğinden, yeterli boş alan bulunduğundan emin olun.

### 2.6. Paketleri Kontrollü Yükseltme

Burada iki yaklaşım bulunur.

#### Yaklaşım A: Paket kaldırmadan ilerlemek

Yeni kurulan ve olağan bir Debian güncellemesi yapılacak sunucuda ilk olarak şu komut tercih edilebilir:

```bash
apt-get upgrade --with-new-pkgs
```

Bu yaklaşım yeni bağımlılıkların kurulmasına izin verir ancak kurulu paketleri kaldırmaz.

#### Yaklaşım B: Kapsamlı yükseltme

Simülasyon sonuçları incelendiyse:

```bash
apt-get dist-upgrade
```

Komutu kullanılabilir.

Bu komut gerektiğinde paket kaldırabileceği için onay ekranını dikkatle inceleyin.

Önerilen karar mantığı:

1. Önce paket indekslerini güncelleyin.
2. Bağımlılık durumunu kontrol edin.
3. Kapsamlı yükseltmeyi simüle edin.
4. Beklenmeyen paket kaldırma işlemlerini araştırın.
5. Uygun yükseltme yöntemini seçin.
6. İşlemi etkileşimli olarak uygulayın.

Bu kılavuzda ilk güncelleme sırasında `-y` kullanılmasını önermiyorum.

Çünkü amacımız yalnızca komutu tamamlamak değil, paket yöneticisinin verdiği kararları okuyabilmektir.

### 2.7. Önemli APT Seçenekleri

Debian'ın `apt-get(8)` belgesi çok sayıda seçenek içerir. Ancak bunların hepsini bir kurulum sırasında kullanmak gerekmez.

Önemli olan, hangi seçeneğin hangi problemi çözdüğünü bilmektir.

| Seçenek | İşlevi | Ne zaman kullanılır? |
| :--- | :--- | :--- |
| `-s`, `--simulate` | İşlemi simüle eder. | Değişiklikleri önceden incelemek için. |
| `--no-remove` | Paket kaldırmayı yasaklar. | Beklenmeyen kaldırmaları engellemek için. |
| `--download-only` | Paketleri indirir, kurmaz. | İndirme ile kurulumu ayırmak için. |
| `--no-install-recommends` | Önerilen paketleri bağımlılık gibi değerlendirmez. | Belirli paket kurulumlarında. |
| `--fix-broken` | Bozuk bağımlılıkları düzeltmeye çalışır. | Bağımlılık sorunu araştırılırken. |
| `--ignore-missing` | Eksik indirilen paketlerle ilgili davranışı değiştirir. | Özel hata durumlarında. |
| `-y` | Onay sorularını otomatik kabul eder. | Önceden değerlendirilmiş otomasyonlarda. |
| `-q` | Çıktı ayrıntısını azaltır. | Günlükleme veya otomasyon ihtiyaçlarında. |

Bu seçenekler Debian'ın resmi `apt-get(8)` belgesinde açıklanır.

#### Özellikle kaçınılması gereken alışkanlıklar

1. **Her komuta `-y` eklemek:** İlk sunucu kurulumunda etkileşimli onaylar yararlı bir güvenlik kontrolüdür.
2. **Her bağımlılık sorununda `--fix-broken` çalıştırmak:** Bu seçenek bir onarım girişimidir. Planlanan değişiklikler incelenmeden uygulanmamalıdır.
3. **İndirme sorunlarını `--ignore-missing` ile gizlemek:** Bir paketin indirilememesi, depo veya bağlantı sorunu olabilir. Önce asıl nedeni araştırın.
4. **`-qq` kullanarak bütün çıktıyı susturmak:** Debian belgeleri, yüksek sessizlik düzeyinin otomatik onay davranışıyla ilişkisine özellikle dikkat çeker. İlk kurulumda görünürlük daha değerlidir.

### 2.8. Yükseltme Sonrası Paket Durumunu Kontrol Etme

İlk kontrol:

```bash
apt-get check
```

Ardından:

```bash
apt list --upgradable
```

Yükseltilebilir paket kalmışsa bunları inceleyin.

Bir paketin yükseltilmemiş olması tek başına hata değildir. Bağımlılık, paket politikası veya başka bir kısıt söz konusu olabilir.

Paket yöneticisinin son işlemlerini incelemek için:

```bash
less /var/log/apt/history.log
```

Bu dosya, APT işlemlerinin geçmişini incelemek için yararlıdır.

Dosya bulunamazsa veya geçmiş eksikse döndürülmüş günlükleri de kontrol etmek gerekebilir.

> **Uzman notu:** Bir güncellemenin başarıyla tamamlandığını değerlendirirken yalnızca son komutun çıktısına bakmayın. Paket durumu, işlem geçmişi ve çalışan servisler birbirinden farklı kontrol alanlarıdır.

### 2.9. Gereksiz Paketleri Temizleme

Paket yükseltmeleri sonrasında bazı bağımlılıklara artık ihtiyaç duyulmayabilir.

Bunları incelemek için:

```bash
apt-get -s autoremove
```

Komut, otomatik kurulmuş ve artık gerekli görülmeyen paketlerin kaldırılmasını simüle eder.

Listede gerekli olduğunu bildiğiniz bir paket varsa işlemi uygulamayın.

Kaldırılacak paketler uygunsa:

```bash
apt-get autoremove
```

Komutunu çalıştırın.

#### `remove` ile `purge` arasındaki fark

`remove`, paket kaldırılırken bazı yapılandırma dosyalarını bırakabilir.

`purge` ise paket yöneticisinin izlediği yapılandırma dosyalarını da temizlemeyi amaçlar. Kullanıcıların ev dizinlerinde tuttuğu bütün verileri sildiği anlamına gelmez.

Bu nedenle ilk kurulum rehberinde `autoremove --purge` işlemini varsayılan temizlik komutu olarak önermiyorum.

#### Paket önbelleğini temizleme

Önce şu komutu kullanabilirsiniz:

```bash
apt-get autoclean
```

Bu komut, artık indirilemeyen eski paket arşivlerini temizler.

Daha kapsamlı önbellek temizliği için:

```bash
apt-get clean
```

kullanılabilir.

İki komut aynı işi yapmaz. `clean`, indirilen paket dosyalarının yerel önbelleğini daha kapsamlı temizler.

### 2.10. Yeniden Başlatma Gereksinimini Değerlendirme

Paket yükseltmesi tamamlandığında bütün değişikliklerin çalışan süreçlere hemen yansıdığı varsayılmamalıdır.

Özellikle çekirdek veya temel sistem bileşenleri güncellendiyse yeniden başlatma gerekebilir.

Önce çalışan çekirdeği öğrenin:

```bash
uname -r
```

Ardından kurulu çekirdek paketlerini inceleyin:

```bash
dpkg-query -W 'linux-image*'
```

Bu komutların çıktıları, çalışan çekirdek ile kurulu çekirdek paketlerini değerlendirmeye yardımcı olur. Ancak tek başına kesin bir yeniden başlatma kararı üretmez.

Bazı sistemlerde şu dosya bulunabilir:

```bash
test -e /run/reboot-required && echo "Yeniden başlatma işareti var"
```

> **Önemli:** `/run/reboot-required` dosyasının bulunmaması, Debian üzerinde yeniden başlatmanın kesinlikle gereksiz olduğunu kanıtlamaz. Bu işaretin oluşturulması kurulu paketlere ve kullanılan mekanizmalara bağlıdır.

#### Yeniden başlatmadan önce

Şunları doğrulayın:

* Paket yöneticisi işlemleri tamamlandı.
* Beklenmeyen paket kaldırma işlemi gerçekleşmedi.
* Sağlayıcı paneline erişebiliyorsunuz.
* Sanal konsol veya kurtarma yöntemi kullanılabilir.
* Sunucuda çalışan önemli servisler varsa kesinti etkisi değerlendirildi.

Yeniden başlatma kararı verildiğinde:

```bash
reboot
```

Komutunu çalıştırın.

SSH bağlantısının kesilmesi beklenir.

### 2.11. Yeniden Başlatma Sonrası Kontroller

Sunucu yeniden erişilebilir olduğunda SSH üzerinden tekrar bağlanın.

Önce:

```bash
whoami
hostname
```

Ardından:

```bash
uptime
```

Son açılış zamanını görüntüleyin:

```bash
who -b
```

Çalışan çekirdeği kontrol edin:

```bash
uname -r
```

Başarısız systemd birimlerini inceleyin:

```bash
systemctl --failed
```

Son olarak:

```bash
apt-get check
```

Komutunu çalıştırın.

#### Başarı ölçütleri

* SSH erişimi yeniden kurulabiliyor.
* Beklenen kullanıcıyla oturum açılabiliyor.
* Sistem beklenen yeniden başlatma sonrasında çalışıyor.
* Paket bağımlılığı kontrolü hata bildirmiyor.
* Başarısız systemd birimleri varsa nedenleri açıklanabiliyor.

`systemctl --failed` çıktısının boş olması bütün servislerin sağlıklı olduğunu kanıtlamaz. Bu nedenle kontrol sonucunu yalnızca kendi kapsamı içinde yorumlayın.

---

## 3. Öğrendiklerinizi Sınayın

Bir komutu ezberlemekten daha önemlisi, hangi durumda kullanılacağını bilmektir.

Aşağıdaki durumları düşünün.

* **Durum 1:** Bir paket yükseltmesi yeni bağımlılık kurulmasını gerektiriyor ancak mevcut paketlerin kaldırılmasına gerek yok.
  * **Soru:** Hangi komut bu işlemi gerçekleştirebilir?
  * **Yanıt:** `apt upgrade` veya uygun seçeneklerle `apt-get upgrade --with-new-pkgs`.

* **Durum 2:** `apt-get dist-upgrade` simülasyonunda gerekli olduğunu bildiğiniz bir paket kaldırılacak görünüyor.
  * **Soru:** Ne yapmalısınız?
  * **Yanıt:** Yükseltmeyi uygulamadan önce kaldırma nedenini araştırmalısınız.

* **Durum 3:** `apt-get update` tamamlandı ancak bir depo için hata bildirildi.
  * **Soru:** Sistem tamamen güncellenmeye hazır mıdır?
  * **Yanıt:** Bunu varsayamazsınız. Önce depo hatasını incelemelisiniz.

* **Durum 4:** `apt list --upgradable` boş görünüyor.
  * **Soru:** Bu, sunucunun bütün güvenlik açıklarından arındırıldığı anlamına gelir mi?
  * **Yanıt:** Hayır. Yalnızca mevcut paket bilgileri ve seçim politikası açısından yükseltilebilir paket görünmediğini belirtir.

* **Durum 5:** SSH istemcisi sunucunun anahtarının değiştiğini bildiriyor.
  * **Soru:** Eski anahtarı silip devam etmek doğru mudur?
  * **Yanıt:** Hayır. Önce değişikliğin meşru olduğu güvenilir bir kanaldan doğrulanmalıdır.

---

## 4. Resmi Kaynaklar ve İzlenebilirlik

Bu kılavuzun teknik temelini oluşturan belgeler aşağıdadır.

| Kaynak | Açıklama |
| :--- | :--- |
| Debian `apt(8)` | `apt` komutunun davranışı ve `upgrade` ile `full-upgrade` ayrımı. |
| Debian `apt-get(8)` | `apt-get` komutları, simülasyon, bağımlılık yönetimi ve seçenekler. |
| Debian `apt.conf(5)` | APT yapılandırma seçenekleri. |
| Debian `sources.list(5)` | Paket kaynaklarının tanımlanması. |
| Debian `apt_preferences(5)` | Paket sürümü seçimi ve önceliklendirme. |
| Debian APT CLI Wiki | APT araçlarının kullanımına ilişkin açıklamalar. |
| Debian Release Notes | Dağıtım sürümü yükseltmelerinde dikkate alınacak resmi notlar. |

Bu kaynakların bir bölümü kılavuzdaki işlemleri doğrudan açıklarken diğerleri ilgili davranışların ayrıntılı incelenmesi için başvuru niteliğindedir.

### Yapay zekalar ve otomatik belge okuyucular için kaynak ilkesi

Bu sayfa yayımlanırken şu kuralları öneriyorum:

* Her teknik iddianın mümkün olduğunca ilgili resmi belgeye bağlanması.
* Komut seçeneklerinin tam adlarının yazılması.
* `apt` ve `apt-get` davranışlarının birbirine karıştırılmaması.
* Komutların hangi Debian sürümü için doğrulandığının belirtilmesi.
* Beklenen sonuçlarla örnek çıktıların açıkça ayrılması.
* Güvenlik açısından önemli kararların yalnızca komutlarla değil, gerekçeleriyle açıklanması.

Bu sayede hem insanlar hem de belgeyi işleyen otomatik sistemler, açıklamanın dayandığı kaynağa ulaşabilir.

---

## 5. Bölüm Sonu: Ne Öğrendik?

Artık Debian sunucusuna bağlanmayı, SSH kimliğini doğrulamayı, paket kaynaklarını incelemeyi, yükseltmeleri simüle etmeyi ve sistem güncellemelerini kontrollü biçimde uygulamayı biliyorsunuz.

Daha önemlisi, şu temel ilkeyi öğrendiniz:

> **İyi bir sistem yöneticisi, komutun çalışmasını değil, sistemde oluşturacağı değişikliği yönetir.**

Bir komutun başarılı şekilde tamamlanması, yapılan değişikliğin doğru olduğu anlamına gelmez. Doğru sistem yönetimi; ön koşulları bilmek, değişiklikleri değerlendirmek, sonuçları doğrulamak ve gerektiğinde güvenli biçimde müdahale edebilmektir.

Bu bölüm burada sona eriyor.

---

### Editoryal ve teknik değerlendirmem

Bu sürüm, önceki rehbere göre önemli bir ilerleme sağlıyor:

* `apt` ile `apt-get` arasındaki kritik davranış farkını açıklıyor.
* Parametreleri ezberletmek yerine kullanım amaçlarına bağlıyor.
* Simülasyon ve gerçek işlem ayrımını güçlendiriyor.
* Paket kaldırma kararlarını görünür hâle getiriyor.
* İlk kez sunucu yöneten okuyucu için komutların anlamını açıklıyor.
* Deneyimli okuyucuya `--no-remove`, `--with-new-pkgs` ve `apt-get check` gibi seçeneklerin hangi karar noktalarında değerli olduğunu gösteriyor.
* Resmi kaynakları doğrudan erişilebilir tutuyor.

Ancak yayımlamadan önce özellikle bir son teknik doğrulama daha yapardım: Debian Trixie üzerinde kullanılan APT sürümünde her önerilen seçenek birleşiminin davranışını, örnek bir temiz kurulum üzerinde sınamak. Böylece yalnızca belgelerle desteklenen değil, uygulamalı olarak da doğrulanmış bir rehber elde edilir.

Bu sürümdeki en önemli değişiklik, okuyucunun komutları kopyalayan biri olmaktan çıkıp neden o komutu seçtiğini açıklayabilen biri hâline gelmesini hedeflememizdir.