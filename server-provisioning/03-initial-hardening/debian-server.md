# DJANGOWAY: Django Server Guide
# Debian Sunucu

Bu kılavuz, yeni açılmış ve içine Debian kurulmuş bir sunucuya ilk erişim aşamalarını ve ilk yapılması gerekenleri adım adım ele alıp anlatır. Temelde şunlar yapılır:
> _Başlamadan önce elinizde sunucunun IP adresi, ilk giriş bilgisi ve mümkünse sağlayıcı panelindeki sanal konsol erişimi hazır olmalıdır._
- İlk bağlantıyı kurmak
- Düzeni tutarlı biçimde güncellemek
- Yetkili bir kullanıcı açmak ve geçersöz yerine Ed25519 SSH anahtarı ile "kök (root) ve geçersöz girişini kapatarak" sertleştirilmiş erişime geçmek

- [1. Debian Sunucuya İlk Erişim](#1-debian-sunucuya-i̇lk-erişim)
  - [1.1. Sanal Konsol (Web Konsol / VNC) ile Erişim](#11-sanal-konsol-web-konsol--vnc-ile-erişim)
  - [1.2. Doğrudan SSH ile Erişim](#12-doğrudan-ssh-ile-erişim)
  - [1.3. İlk Bağlantıda Parmak İzi (Host Key) Doğrulama](#13-i̇lk-bağlantıda-parmak-i̇zi-host-key-doğrulama)
    - [1.3.1. SSH bağlantısını bekletin](#131-ssh-bağlantısını-bekletin)
    - [1.3.2. Sunucunun gerçek parmak izini öğrenin](#132-sunucunun-gerçek-parmak-izini-öğrenin)
      - [Yöntem A: Hizmet sağlayıcı panelinden doğrulama](#yöntem-a-hizmet-sağlayıcı-panelinden-doğrulama)
      - [Yöntem B: Sanal konsol üzerinden doğrulama](#yöntem-b-sanal-konsol-üzerinden-doğrulama)
    - [1.3.3. Parmak izlerini karşılaştırın](#133-parmak-izlerini-karşılaştırın)
    - [1.3.4. Bağlantının başarılı olduğunu doğrulayın](#134-bağlantının-başarılı-olduğunu-doğrulayın)
    - [1.3.5. Sonraki bağlantılarda parmak izi değişirse](#135-sonraki-bağlantılarda-parmak-izi-değişirse)
- [2. Debian İşletim Düzenini Güncelleme](#2-debian-i̇şletim-duzenini-güncelleme)
  - [2.1. `apt upgrade` ve `apt full-upgrade` Farkı](#21-apt-upgrade-ve-apt-full-upgrade-farkı)
  - [2.2. Paket Listesi, Simülasyon ve Yükseltme](#22-paket-listesi-simülasyon-ve-yükseltme)
  - [2.3. Kalan Güncellemeler ve Temizlik](#23-kalan-güncellemeler-ve-temizlik)
  - [2.4. Yeniden Başlatma ve Son Kontrol](#24-yeniden-başlatma-ve-son-kontrol)

## 1. Debian Sunucuya İlk Erişim

Yeni açılmış bir Debian sunucuya ilk bağlantı, hizmet sağlayıcının sunduğu erişim kanalına göre iki yolla kurulur: 
1. **sanal konsol (Web Konsol / VNC / Seri Konsol)** üzerinden erişim
2. **doğrudan SSH** üzerinden erişim

### 1.1. Sanal Konsol (Web Konsol / VNC) ile Erişim

Hizmet sağlayıcı panelinde ağ ve SSH ayarlarından bağımsız çalışan bir sanal konsol varsa ilk giriş için bu yolu kullanabilirsiniz.

1. Hizmet sağlayıcı panelinden sunucunun sanal konsolunu açın.
2. Kullanıcı adı istendiğinde `root` yazın. Sağlayıcı `root` yerine başka bir ilk kullanıcı tanımladıysa (`debian`, `admin` vb.) o adı kullanın.
3. İstenen alana sağlayıcının verdiği ilk **geçersözü** girin. Ekranda yıldız yıldız görünmesi veya hiçbir yazı damgası görünmemesi beklenen bir durumdur; siz yazmayı sürdürüp **Enter** tuşuna basın.

* **Doğrulama:** Ekrana basılmış kısa bir düzen bilgisi ardından komut satırının `root@srv:~#` (veya farklı bir kullanıcıyla girdiyseniz `kullanici@srv:~$`) biçimine sizi beklediğini görün.

> **Not:** Sanal konsol özellikle kurtarma işlemleri için kritiktir; ancak kopyala-yapıştır desteği sınırlı olduğundan, ilk kontrolün ardından günlük işlere ve sertleştirme adımlarına doğrudan SSH üzerinden devam etmek daha verimlidir.

### 1.2. Doğrudan SSH ile Erişim

Kendi bilgisayarınızda bir uçbirim açın (Linux/macOS için **Terminal**, Windows için **PowerShell** veya **Windows Terminal**) ve aşağıdaki komutu çalıştırın:

```bash
ssh root@SUNUCU_IP_ADRESI -p 22
```

* `root` dışında bir kullanıcı verildiyse komutun başını o kullanıcı adıyla değiştirin.
* Standart `22` portu dışında özel bir port tanımlandıysa `-p PORT_NUMARASI` parametresini ekleyin: `ssh root@SUNUCU_IP_ADRESI -p PORT_NUMARASI`.

### 1.3. İlk Bağlantıda Parmak İzi (Host Key) Doğrulama

Sunucuya SSH üzerinden ilk kez bağlanırken SSH istemcisi, bağlanılan sunucunun kimliğini henüz tanımadığı için aşağıdakine benzer bir uyarı gösterir:

```text
The authenticity of host 'SUNUCU_IP_ADRESI' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```
Bu uyarı normaldir. SSH istemcisinin sunucunun açık anahtarını henüz güvenilir olarak kaydetmediğini belirtir. Ancak bağlantıyı kabul etmeden önce gösterilen parmak izinin gerçekten sunucunuza ait olduğunu doğrulamanız gerekir.

### 1.3.1. SSH bağlantısını bekletin

Kendi bilgisayarınızda aşağıdaki komutu çalıştırdığınızı varsayalım:

```bash
ssh root@SUNUCU_IP_ADRESI -p 22
```
SSH istemcisi parmak izi doğrulama ekranını gösterdiğinde henüz `yes` yazmayın.

Bu terminal penceresini açık bırakın.

### 1.3.2. Sunucunun gerçek parmak izini öğrenin

Parmak izini öğrenmek için SSH bağlantısından bağımsız, güvenilir bir erişim kanalı kullanmanız gerekir.

#### Yöntem A: Hizmet sağlayıcı panelinden doğrulama

- Hizmet sağlayıcınızın yönetim paneline giriş yapın.
- İlgili sunucuyu seçin.
- Sunucu ayrıntıları, güvenlik veya SSH anahtarlarıyla ilgili bölümleri inceleyin.
- Sunucunun SSH host key fingerprint bilgisinin bulunup bulunmadığını kontrol edin.
- ED25519 anahtarına ait SHA256 parmak izi sunuluyorsa bu değeri not edin.

**Dikkat:** Panelde gördüğünüz SSH anahtarı, sunucuya giriş yapmak için hesabınıza eklediğiniz kullanıcı anahtarı olabilir. Bu anahtar, sunucunun kimliğini doğrulamak için kullanılan SSH host key ile aynı değildir.

Sağlayıcı sunucunun host key parmak izini göstermiyorsa aşağıdaki yöntemi kullanın.

#### Yöntem B: Sanal konsol üzerinden doğrulama

- Hizmet sağlayıcınızın yönetim paneline giriş yapın.
- İlgili Debian sunucusunu seçin.
- Console, Web Console, VNC veya Serial Console adıyla sunulan konsolu açın.
- Sağlayıcının verdiği kullanıcı bilgileriyle oturum açın.
- Komut satırına aşağıdaki komutu yazın:
```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```
Komut aşağıdakine benzer bir çıktı üretir:
```bash
256 SHA256:ORNEK_PARMAK_IZI root@srv (ED25519)
```
Buradaki:

- **256:** Anahtarın bit uzunluğudur.
- **SHA256:...:** Karşılaştırmanız gereken parmak izidir.
- **(ED25519):** Anahtarın türünü belirtir.

Komut dosyayı bulamıyorsa sunucuda ED25519 host key bulunmayabilir. Bu durumda SSH istemcisinin sunduğu anahtar türünü ve sunucunun SSH yapılandırmasını ayrıca incelemek gerekir. Doğrulanmamış bir parmak izini kabul etmeyin.

### 1.3.3. Parmak izlerini karşılaştırın

Şimdi iki ayrı yerde parmak izi bulunuyor:

1. Kendi bilgisayarınızda SSH bağlantısı sırasında gösterilen parmak izi.
2. Hizmet sağlayıcının güvenilir panelinden veya sunucunun sanal konsolundan öğrendiğiniz parmak izi.

Her iki değerin de aynı anahtar türüne, yani bu örnekte ED25519'e ait olduğundan emin olun.

**SHA256:** ile başlayan değerleri karşılaştırın.

**Değerler eşleşiyorsa:**

Kendi bilgisayarınızdaki SSH terminaline dönün ve:
```bash
yes
```
Yazarak **Enter** tuşuna basın.

SSH istemcisi sunucunun açık anahtarını yerel known_hosts kayıtlarına ekler.

Ardından sunucunun istediği kimlik doğrulama işlemini tamamlayın.

**Değerler eşleşmiyorsa:**

1. yes yazmayın.
2. SSH bağlantısını sonlandırın.
3. Bağlanmaya çalıştığınız IP adresini ve port numarasını kontrol edin.
4. Sanal konsolda doğru sunucunun açık olduğundan emin olun.
5. Parmak izini yeniden alın ve karşılaştırın.

Farklılığın nedenini belirlemeden bağlantıyı kabul etmeyin.

### 1.3.4. Bağlantının başarılı olduğunu doğrulayın

Parmak izi doğrulandıktan ve giriş işlemi tamamlandıktan sonra aşağıdakine benzer bir komut satırı görmelisiniz:
```bash
root@srv:~#
```
Root dışında bir kullanıcıyla bağlandıysanız:
```bash
kullanici@srv:~$
```
Gibi bir komut satırı görebilirsiniz.

Bağlandığınız sistemin adını kontrol etmek için uzak Debian sunucusunda:
```bash
hostname
```
Komutunu çalıştırın.

Ardından mevcut kullanıcıyı görüntüleyin:
```bash
whoami
```
Bu kontroller, hangi sistemde ve hangi kullanıcı hesabıyla işlem yaptığınızı anlamanıza yardımcı olur. Sunucunun kriptografik kimlik doğrulamasının yerine geçmez.

### 1.3.5. Sonraki bağlantılarda parmak izi değişirse

Daha önce bağlandığınız sunucuya yeniden erişmeye çalışırken aşağıdaki uyarıyla karşılaşabilirsiniz:
```bash
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
```
Bu uyarı, SSH istemcisinin daha önce kaydettiği sunucu anahtarıyla yeni bağlantıda sunulan anahtarın uyuşmadığını gösterir.

Sunucunun yeniden kurulması veya SSH host key anahtarlarının değiştirilmesi buna neden olabilir. Ancak güvenlik riski ihtimali de değerlendirilmelidir.

**Ne yapmalı?**

1. Bağlantıyı kabul etmeyin.
2. Sunucunun yeniden kurulup kurulmadığını kontrol edin.
3. Hizmet sağlayıcının güvenilir sanal konsolundan güncel parmak izini yeniden alın.
4. Yeni parmak izinin gerçekten sunucunuza ait olduğunu doğrulayın.

Anahtar değişikliğinin meşru olduğu doğrulandıysa kendi bilgisayarınızda eski kaydı kaldırabilirsiniz:
```bash
ssh-keygen -R SUNUCU_IP_ADRESI
```
SSH bağlantısında standart dışı bir port kullanıyorsanız:
```bash
ssh-keygen -R "[SUNUCU_IP_ADRESI]:PORT_NUMARASI"
```
Ardından yeniden bağlanın:
```bash
ssh root@SUNUCU_IP_ADRESI -p 22
```
Yeni parmak izini tekrar karşılaştırın ve yalnızca eşleşiyorsa bağlantıyı kabul edin.

**Önemli:** ssh-keygen -R komutu güvenlik uyarısını çözmek için rastgele kullanılmamalıdır. Önce anahtar değişikliğinin nedeni doğrulanmalıdır.
**Önemli:** Sunucunun IP adresini doğru bilmek, bağlandığınız işletim düzeninin kimliğinin doğrulandığı anlamına gelmez. Parmak izi doğrulanamıyorsa bağlantının güvenilirliği henüz teyit edilmemiştir.

Bağlantı kabul edildiğinde sunucunun açık anahtarı istemcinin known_hosts dosyasına kaydedilir.

**Doğrulama:** Başarılı kimlik doğrulamasının ardından `root@srv:~#` veya kullanılan hesaba uygun bir komut satırı görünmelidir.

**Uyarı:** Sonraki bağlantılarda WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED! uyarısıyla karşılaşırsanız bağlantıya devam etmeyin. Bu durum sunucunun yeniden kurulmasından veya SSH anahtarlarının değişmesinden kaynaklanabileceği gibi araya girme (MiTM) saldırısı olan güvenlik sorununa da işaret edebilir. Güncel parmak izini güvenilir bir kanaldan doğrulamadan eski kaydı silmeyin.


## 2. Debian İşletim Düzenini Güncelleme

İlk girişten sonra yapılan en temel iş, paket listelerini tazelemek ve düzeni tutarlı biçimde güncel tutmaktır. Aşağıdaki akışta `sudo` öneki `root` olmayan kullanıcılar içindir; doğrudan `root` oturumundaysanız `sudo` olmadan çalıştırabilirsiniz.

### 2.1. `apt upgrade` ve `apt full-upgrade` Farkı

* **`apt upgrade`:** Yalnızca kurulu paketlerin yeni sürümlerini yükler. Bağımlılık değişimi, yeni paket kurulumu veya çakışan eski bir paketin kaldırılması gerekiyorsa bu paketleri tutar (`kept back`). Varsayılan olarak yeni bağımlılık paketlerinin kurulmasına izin verir ancak hiçbir paketi kaldırmaz (--without-new-pkgs bayrağı eklendiğinde yeni paket kurulumu da engellenir).
* **`apt full-upgrade`:** Bağımlılık değişikliklerini çözerek gerekli yeni paketleri kurar ve artık çakışan veya gereksiz kalan paketleri kaldırır. Temiz kurulumlarda ve dağıtım içi tutarlılıkta tercih edilir. Bağımlılık çakışmalarını çözmek için gerekli olduğunda mevcut paketleri kaldırabilir.

Komutları `&&` ile tek satıra yığmak yerine ayrı çalıştırmak, depo güncellemesi mi yoksa yükseltme mi takılıyor net görmenizi sağlar.

#### Önerilen İki Aşamalı Yaklaşım (Çakışma ve Disk Alanı İçin)

Doğrudan tam yükseltme (`full-upgrade`) çalıştırmak bazı durumlarda saklamak isteyeceğin çok sayıda paketi kaldırabilir. Paket çakışmalarını azaltmak veya sistemde disk alanı daraldığında kademeli ilerlemek için önce minimal yükseltme yap, ardından tam yükseltmeye geç:

```bash
apt upgrade --without-new-pkgs
```

- Bu komut, yeni paket kurmadan veya mevcut paketleri kaldırmadan yalnızca doğrudan yükseltilebilen paketleri günceller.
- Sistemde `apt-listchanges` kuruluysa ve varsayılan ayarlarıyla çalışıyorsa, paketler indirildikten sonra yükseltilen paketlere dair önemli notlar sayfalayıcı ekranda gösterilir. Okuduktan sonra q tuşuna basarak sayfalayıcıdan çık ve yükseltmenin devam etmesini sağla.

### 2.2. Paket Listesi, Simülasyon ve Yükseltme

1. Depo listelerini güncelleyin:
```bash
apt update
```

* **Doğrulama:** `Err:` satırı olmadan `Reading package lists... Done` çıktısını görün.


2. Simülasyon (`-s`) ile neyin kurulup neyin kaldırılacağını görün:
```bash
apt full-upgrade -s
```


* **Doğrulama:** `Remv` satırlarını inceleyin; tanımadığınız veya kritik bir servis paketi görünmüyorsa sonraki adıma geçin.


3. Yükseltmeyi uygulayın:
```bash
apt full-upgrade
```


* **Doğrulama:** İşlem bittikten sonra `systemctl --failed` çıktısında başarısız birim olmamalıdır.



> **Not:** `-y` bayrağı, paket yöneticisinin kaldırma kararlarını sormadan onaylar. Yeni açılmış bir VPS'te hızlıca ilerlerken kullanılabilir; ancak çalışan servislerin olduğu makinelerde önce `-s` veya onaylı çalıştırma tercih edilmelidir.

### 2.3. Kalan Güncellemeler ve Temizlik

Güncellenebilir paket kalıp kalmadığını denetleyin:

```bash
apt list --upgradable
```

* **Doğrulama:** Çıktının boş (veya yalnızca başlık satırı) olması sistemin güncel olduğunu gösterir.

Artık gerekmeyen paketleri ve eski önbelleği temizleyin:

```bash
apt autoremove --purge
apt autoclean
```

* **Doğrulama:** `autoremove` listesinde bilerek tuttuğunuz bir paket olmadığını kontrol edin; `autoclean` yalnızca artık depoda bulunmayan eski `.deb` dosyalarını siler.

> **Uyarı:** `--purge` parametresi kaldırılan paketlerin `/etc` altındaki yapılandırma dosyalarını da siler; ileride aynı paketi geri kurarsanız eski ayarlarınız gelmez.

### 2.4. Yeniden Başlatma ve Son Kontrol

Çekirdek veya kritik sistem kütüphaneleri güncellendiyse yeniden başlatma gerekip gerekmediğini kontrol edin:

```bash
ls -la /var/run/reboot-required 2>/dev/null || echo "Yeniden başlatma zorunlu görünmüyor"
```

Gerekliyse veya temiz bir başlangıç istiyorsanız (paneldeki sanal konsolun hazır olduğundan emin olarak):

```bash
reboot
```

* **Doğrulama:** Sunucu açıldıktan sonra yeniden bağlanıp `uptime` ile açılış süresini, `systemctl --failed` ile servis durumunu kontrol edin.
