# BSAT Dönem Ödevi — Kulüp Sunucusu

- **Ad Soyad:** Melis Kanbur
- **Port:** 8007
- **Ortam:** Mac üzerinde Multipass (Ubuntu 24.04), sanal makinenin IP adresi 192.168.252.2

## Adımlar

**Adım 1 — Makineyi tanıma:** İlk olarak makinenin bellek, disk, çekirdek sayısı ve IP adresi bilgilerini kontrol ettim. Makinede yaklaşık 1,9 GB bellek ve 2 çekirdek olduğunu gördüm. Diskin %27'sinin dolu olduğunu ve IP adresinin 192.168.252.2 olduğunu öğrendim.

**Adım 2 — Kulüp klasörü:** kulup adında bir grup oluşturdum ve kullanıcı hesabımı bu gruba ekledim. Daha sonra `/srv/kulup` klasörünü oluşturdum. Klasörün sahibini kendim, grubunu kulup olarak ayarladım ve izinlerini 775 yaptım.

**Adım 3 — Web sunucusu:** Nginx kurulumunu yaptım. Portu 8007, web sayfalarının bulunduğu klasörü ise `/srv/kulup` olarak ayarladım. Ayarları kontrol ettikten sonra servisi yeniden başlattım ve bilgisayar açıldığında otomatik olarak başlamasını sağladım.

**Adım 4 — Duyuru betiği:** Duyuru sayısını, tarihini gösteren ve duyurulardan web sayfası üreten bir betik oluşturdum. Betiğe çalıştırma izni verdim ve kendim çalıştırarak kontrol ettim. Daha sonra her 5 dakikada bir otomatik çalışmasını sağladım. Yeni bir duyuru ekleyerek sayfada görünüp görünmediğini kontrol ettim.

**Adım 5 — Ağ kontrolü:** Web sunucusunun 8007 portunda çalışıp çalışmadığını kontrol ettim. Ardından sanal makinenin IP adresine istek gönderdim ve başarılı bir yanıt aldım.

**Adım 6 — Günlükler:** Nginx servisinin günlüklerini inceledim. Yapılan isteklerin hangi IP adresinden geldiğini, ne zaman yapıldığını, hangi sayfaya erişildiğini ve yanıt kodunu kontrol ettim.

**Adım 7 — Yedek:** Ev dizinimde bir yedek klasörü oluşturdum. Kulüp klasörünün yedeğini tarih içeren bir arşiv dosyası olarak aldım. Daha sonra arşivin içeriğini açmadan kontrol ettim.

**Adım 8 — README ve GitHub:** Yaptığım her adımın sonunda ayrı bir commit oluşturdum. Son olarak README dosyasını da ekleyerek projeyi GitHub'a gönderdim.

## Yapay zekâ kullanımı

Ödevdeki bütün komutları ve duyuru.sh'deki iki eksik satırı Claude Code yazıp çalıştırdı; ben ne yapılacağını söyledim ve sonuçları kontrol ettim. Çıktıların açıklamasını Claude ile çalıştım. README'deki adım açıklamalarını kendim yazdım; Claude yalnızca bilgi hatası olup olmadığını kontrol etti.
