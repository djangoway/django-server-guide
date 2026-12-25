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
- [2. Sistemi Güncelleme](#2-sistemi-güncelleme)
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

Sunucuya ilk kez SSH ile bağlanırken uçbirim buna benzer bir uyarı gösterir:

```text
The authenticity of host 'SUNUCU_IP_ADRESI' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

* **Ne yapmalı?** Sağlayıcı panelinde veya kurulum e-postasında sunucunun **SHA256** anahtar parmak izi veriliyorsa ekrandaki değerle birebir eşleştiğini kontrol edin. Değer verilmiyorsa ve IP adresinin doğruluğundan eminseniz `yes` yazıp **Enter** tuşuna basın.
* Ardından verilen geçersözü girin. Yazarken ekranda karakter görünmemesi normaldir.
* **Doğrulama:** Bağlantı kurulduğunda `root@srv:~#` benzeri bir komut satırına düşersiniz.

> **Uyarı:** İleride aynı sunucuya bağlanırken `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` uyarısı alırsanız devam etmeyin. Sunucuyu siz yeniden kurmadıysanız bu durum bir IP çakışmasına veya araya girme (MiTM) saldırısına işaret edebilir; önce sağlayıcı panelinden sunucunun yeniden kurulup kurulmadığını ve güncel parmak izini doğrulayın.

## 2. Debian İşletim Sistemi Güncelleme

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
