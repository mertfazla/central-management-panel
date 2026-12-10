# Merkezi Yönetim Paneli | ERP, E-POS ve E-Guard

**Türkçe** · [English](README.md)

Destek ve operasyon ekipleri, üç farklı ürünün şirketlerini, yönetici hesaplarını, paketlerini ve lisanslarını tek konsoldan yönetir. Panel, her ürünün kendi kayıt kurallarını koruyarak şirket kurulumundan rapor yapılandırmasına kadar günlük yönetim işlerini bir araya getirir.

[Ekran galerisi](screenshots.tr.md) · [Mimari ve teknik inceleme](technical-case-study.tr.md)

## Ürün özellikleri

- **ERP şirket ve yönetici yönetimi** · Şirket kimliği, iletişim bilgileri ve lisans tarihleri tek kartta görünür. İlk yöneticiyle birlikte gereken yönetim departmanı ve standart menü izinleri hazırlanır. Sonraki yöneticiler aynı departmana bağlanır.
- **E-POS şirket, hesap ve paket yönetimi** · Şirkete bağlı yönetici hesapları ile paket dönemi, masa kapasitesi ve seçili modüller yönetilir.
- **E-POS rapor yapılandırması** · SQL Server kataloğundan kaynak ve sütun bilgileri alınır. Bir şirket için SQL görünümü, tablo değerli fonksiyon veya FastReport şablonu seçilebilir. Sütun başlıkları, görünürlük ve uygun kaynaklarda parametreler ayarlanabilir.
- **E-POS operasyon ve fiyatlandırma** · Oturum geçmişi ve log dosyaları incelenebilir. Fiyat ekranı paket taban fiyatlarını, masa kapasitesi dilimlerini, ek modülleri ve kampanyaları bir arada düzenler.
- **E-Guard hesap ve lisans yönetimi** · Kullanıcı durumu ve lisans durumu ayrı izlenir. Lisans ekranında üyelik kodu, tarih aralığı ve cihaz sınırı yönetilir. İlk lisans kaydı varsayılan cihaz grubunu oluşturabilir.

## Örnek akış · Üç ürün, tek konsol

### 1. ERP şirketini ve yöneticilerini aç

- **Şirket kartı** · Atlas Atölye örneğinde üye numarası, şirket kodu ve lisans dönemi aynı ekranda yer alıyor.
- **Yönetici hesapları** · Şirketin iki yöneticisi aynı karttan görüntüleniyor ve yönetiliyor.

![ERP şirket kartında lisans bilgileri ve iki yönetici hesabı](assets/erp-company.png)

### 2. E-POS paketini ve raporunu yapılandır

- **Paket** · 24 masa kapasiteli örnek pakete stok takibi ve raporlama modülleri dahil.
- **Şirket raporu** · Şirket kataloğu raporu bir SQL görünümüne bağlı. [Rapor editöründe](screenshots.tr.md#rapor-kaynağı-ve-sütunları) kaynak sütunları ve görünürlük ayarları gösteriliyor.

![E-POS şirketinin masa kapasitesi, modülleri ve kayıtlı katalog raporu](assets/epos-company.png)

### 3. E-Guard cihaz limitini incele

- **Hesap listesi** · Kurgusal destek hesabının lisans bitiş tarihi ve 30 cihazlık sınırı aynı satırda okunuyor.
- **Lisans ayarları** · Üyelik, süre ve kapasite [lisans formundan](screenshots.tr.md#e-guard-lisans-ayarları) düzenlenebiliyor.

![E-Guard tablosunda kullanıcı durumu, lisans durumu ve cihaz limitleri](assets/eguard-users.png)

## Mimari ve diğer ekranlar

- React konsolu, ASP.NET Core API ve ürünlere göre ayrı EF Core bağlamları. [Teknik inceleme](technical-case-study.tr.md)
- Rapor kaynak seçimi, sütun ayarları ve cihaz lisansı formu. [Ekran galerisi](screenshots.tr.md)
