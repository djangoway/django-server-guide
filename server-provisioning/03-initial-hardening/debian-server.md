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
