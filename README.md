# BSAT Dönem Ödevi — Kulüp Sunucusu

- **Ad Soyad:** Melis Kanbur
- **Port:** 8007
- **Ortam:** Mac üzerinde Multipass (Ubuntu 24.04), sanal makinenin IP adresi 192.168.252.2

## Adımlar

**Adım 1 — Makineyi tanıma:** `free -h`, `df -h /`, `nproc` ve `ip -br a` komutlarıyla bellek, kök disk, çekirdek sayısı ve IP adreslerine baktım. Makinede yaklaşık 1,9 GB bellek ve 2 çekirdek var. Diskin %27'si dolu, IP adresi 192.168.252.2.

**Adım 2 — Kulüp klasörü:** `kulup` grubunu oluşturup kullanıcımı bu gruba ekledim. `/srv/kulup` klasörünü açtım, sahibini kendim, grubunu `kulup` yaptım ve izinleri 775 (`drwxrwxr-x`) olarak ayarladım.

**Adım 3 — Web sunucusu:** Nginx'i kurdum, ayar dosyasında portu 8007, sayfa klasörünü `/srv/kulup` yaptım. Ayarı `nginx -t` ile denetledim, servisi yeniden başlattım ve açılışta kendiliğinden başlaması için `enable` ettim.

**Adım 4 — Duyuru betiği:** `duyuru.sh` betiğinde duyuru sayısını `cat | wc -l` ile, zamanı `date` ile buldum. Betiğe çalıştırma izni verip bir kez elle çalıştırdım ve cron'a tam yoluyla her 5 dakikada bir çalışacak şekilde ekledim. Sonra yeni bir duyuru ekledim ve 5 dakika içinde sayfada göründüğünü kontrol ettim.

**Adım 5 — Ağdan kontrol:** `ss -tln | grep 8007` ile Nginx'in 8007 portunu dinlediğini gördüm. `curl -I` ile sanal makinenin IP adresine istek attım ve yanıtın ilk satırında `200 OK` geldi.

**Adım 6 — Günlükler:** `journalctl -u nginx` ile servis günlüğünün, `tail` ile `/var/log/nginx/access.log` dosyasının son satırlarına baktım. Erişim günlüğünde isteğin hangi IP'den, ne zaman, hangi sayfaya geldiği ve yanıt kodu (200) görünüyor.

**Adım 7 — Yedek:** Ev dizinimde `yedek` klasörünü oluşturdum ve `/srv/kulup` klasörünü `tar -czf` ile tarihli bir arşive (`kulup-YYYY-AA-GG.tar.gz`) yedekledim. Arşivin içini açmadan `tar -tzf` ile listeledim.

**Adım 8 — README ve GitHub:** Her adımın sonunda ayrı bir commit yapıp depoyu GitHub'a gönderdim. Bu README dosyasını son adımda ekledim.

## Yapay zekâ kullanımı

Komutlar Claude Code ile çalıştırıldı. Çıktıların açıklamasını Claude ile çalıştım.
