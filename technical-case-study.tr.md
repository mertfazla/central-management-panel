# Merkezi Yönetim Paneli teknik incelemesi

**Türkçe** · [English](technical-case-study.md)

[Proje özeti](README.tr.md) · [Ekran galerisi](screenshots.tr.md)

## Kullanım bağlamı

Bir destek operatörü ERP şirketine yönetici açar, bir E-POS işletmesinin paketini ve raporlarını düzenler veya E-Guard müşterisinin cihaz limitini günceller. Şirket seçimi ilgili kayıtları yükler. Ürün ekranları aynı React konsolunda açılır, veri işlemleri ürünün kendi kurallarına göre yürütülür.

## Mimari ve veri akışı

```mermaid
flowchart LR
    operator["Destek operatörü"] --> ui["React yönetim paneli"]
    ui --> api["ASP.NET Core API"]
    api --> erp["ERP bağlamı<br/>Şirketler, departmanlar ve izinler"]
    api --> epos["E-POS bağlamı<br/>Şirketler, yöneticiler, paketler ve raporlar"]
    api --> guard["E-Guard bağlamı<br/>Hesaplar, lisanslar ve gruplar"]
    api --> catalog["SQL Server kataloğu ve rapor sorguları"]
    catalog --> epos
```

React 19, TypeScript, Vite ve Ant Design istemciyi oluşturur. ASP.NET Core 8, EF Core üzerinden ürün kayıtlarını yönetir. SqlClient, SQL Server kataloğunu ve rapor verilerini okur.

## Ürünlere göre iş akışları

| Alan | Kayıtlar ve kurallar |
| --- | --- |
| ERP şirket kurulumu | Şirket kodu ve üye numarası şirket kaydını tanımlar. İlk yönetici için yönetim departmanı hazırlanır ve standart menü izinleri atanır. Sonraki yöneticiler aynı departmana bağlanır. |
| E-POS şirket ve kullanıcılar | Şirket GUID ile tanımlanır. Yönetici hesapları şirket kapsamında eklenir, güncellenir ve kaldırılır. Etkin hesaplar için e-posta tekrarı kontrol edilir. Şirketin modül izinleri düzenlenebilir. |
| E-POS paket ve fiyat ayarları | Şirketin paket kaydı üye numarasıyla ilişkilidir. Paket, dönem, masa kapasitesi ve modül seçimi içerir. Fiyatlandırma ekranı genel paket fiyatlarını, kapasite dilimlerini, ek modül fiyatlarını ve kampanyaları yönetir. |
| E-POS operasyon takibi | Operasyon görünümü aktif kullanıcıları, kullanıcı oturum geçmişini ve log dosyası içeriğini incelemek için ayrı bileşenler sunar. |
| E-Guard lisans yaşam döngüsü | Hesap eklenebilir ve güncellenebilir. Listede silinmemiş lisanslar arasından bitiş tarihi en ileri olan gösterilir. Lisans ve kullanıcı etkinliği ayrı alanlardır. İlk lisansla varsayılan grup oluşturulabilir. Üyelik kodu değişirse ilgili etkin gruplara yansır. |

## Rapor tanımından çıktıya

1. **Kaynağı seç.** Yönetici şirketi seçer ve raporu mevcut bir SQL görünümüne, tablo değerli fonksiyona veya FastReport şablonuna bağlar. Editör, sayfa adıyla rapor tanımlamayı da destekler.
2. **Alanları ve parametreleri tanımla.** SQL Server kataloğu sütun ve veri tipi bilgisini sağlar. Görünen başlıklar ve sütun görünürlüğü ayarlanır. Uygun kaynaklarda fonksiyon parametreleri ve seçim listeleri tanımlanabilir.
3. **Raporu aç.** SQL tabanlı rapor veri satırları döndürür. FastReport yolu şablondan PDF üretir. [Rapor editörü örneği](screenshots.tr.md#rapor-kaynağı-ve-sütunları)

## Mimari kararlar

- **Ürüne göre veri bağlamı** · ERP, E-POS ve E-Guard ayrı EF Core bağlamları kullanır. Ortak panel ürünlere ait kayıtları kendi bağlamları üzerinden işler.
- **Veriden ayrı rapor tanımı** · Başlıklar, sütun görünürlüğü ve parametre seçimi rapor tanımında tutulur. Aynı SQL kaynağı farklı sunumlarla kullanılabilir.
- **Şirket paketi ve genel fiyat ayarları** · Şirketin kapasitesi ve seçili modülleri paket kaydında tutulur. Teklif ve kampanya ayarları ayrı bir fiyatlandırma yapılandırmasıdır.
