# SSS

**SavePrism ücretsiz mi, kayıt dosyamı bir yere yüklüyor mu?**
Ücretsiz ve MIT lisanslı, hesap istemiyor. Kayıtlar bilgisayarında düzenlenir ve hiçbir yere gönderilmez; tek ağ isteği GitHub sürüm kontrolüdür.

**Windows ya da macOS ilk açılışı engelliyor. Ne yapmalıyım?**
Kurulum dosyaları imzalı değil. Windows'ta "More info → Run anyway" seçeneğini kullan; macOS'ta "System Settings → Privacy & Security" bölümünden "Open Anyway" düğmesine bas.

**Hangi sistemlerde çalışıyor?**
Windows 10 ve 11, macOS (Intel ve Apple silicon) ve Linux (AppImage ya da `.deb`). Windows 11'de elle test ediliyor; Windows 10'da çalışması beklenir ama denenmedi. macOS ve Linux sürümleri henüz gerçek makinelerde denenmedi.

**Kayıt dosyam neden salt okunur açıldı?**
SavePrism önce kaydı geri yazıp her baytı karşılaştırır. Sonuç farklı çıkarsa dosyayı bir uyarıyla gösterir ve düzenlemeye izin vermez.

**Kaydettikten sonra değişikliği geri alabilir miyim?**
Evet. Dosyanın üzerine yazılmadan önce yedek alınır; alttaki çubukta "Backups" eski kopyayı geri getirir.

**Yedekler ve ayarlar nerede?**
Windows'ta yedekler `%LOCALAPPDATA%\SavePrism\backups\` klasöründe; programı kaldırmak onları silmez. Diğer yollar [README](README.md#where-saveprism-keeps-things) dosyasında.

**Oyunum ya da dosyam tanınmıyor. Ne yapabilirim?**
"Copy file report" düğmesine bas ve çıktıyı bir [oyun isteğine](https://github.com/huseyincancalti/saveprism/issues/new?template=game_support.yml) yapıştır. Raporda dosyanın kendisi ve yolu yer almaz.

**Çevrim içi oyunlarda kullanabilir miyim?**
Hayır. Sahip olduğun oyunların tek oyunculu kayıtları için yapıldı; çevrim içi oyunlar, hile koruması ve DRM kapsam dışı.
