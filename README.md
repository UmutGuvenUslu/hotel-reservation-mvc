# 🏨 OtelZone

Otel arama, oda rezervasyonu ve yönetim paneli içeren, katmanlı yapıda bir ASP.NET Core MVC uygulaması.

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-9.0-512BD4)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927)

## Özellikler

**Müşteri**

- Üyelik ve giriş
- Otelleri ada, şehre ve ilçeye göre filtreleme
- Seçilen tarihlerde onaylanmış rezervasyonu olan odaları eleme
- Rezervasyon oluşturma, listeleme ve iptal etme
- Otellere puan ve yorum bırakma

**Yönetici**

- Otel ve oda ekleme, düzenleme, silme
- Rezervasyonları onaylama, reddetme veya beklemeye alma
- Kullanıcıları listeleme, düzenleme ve silme

Rezervasyonlar "Admin Onayı Bekleniyor" durumunda oluşturulur. Parolalar ASP.NET Core Identity'nin `PasswordHasher` sınıfıyla hash'lenir; otel, oda, kullanıcı ve onay işlemleri yönetici rolü ister. Ödeme için veri modeli vardır, ödeme akışı yoktur.

## Katmanlar

| Proje | Görev |
| :--- | :--- |
| `OtelZone.Entity` | Varlıklar ve FluentValidation kuralları |
| `OtelZone.DataAccess` | `OtelZoneContext` ve migration'lar |
| `OtelZone.Business` | Otel ve kullanıcı servisleri |
| `OtelZone.WebUI` | Controller'lar, Razor görünümleri ve statik dosyalar |

## Kurulum

.NET 8 SDK, SQL Server ve EF Core araçları (`dotnet tool install --global dotnet-ef`) gerekir.

```bash
git clone https://github.com/UmutGuvenUslu/Asp.Net-MVC-hotel-reservation-system-.git
cd Asp.Net-MVC-hotel-reservation-system-
```

`OtelZone.WebUI/appsettings.json` içindeki `SqlConnection` değerini kendi sunucunuza göre düzenleyin, sonra:

```bash
dotnet ef database update --project OtelZone.DataAccess --startup-project OtelZone.WebUI
dotnet run --project OtelZone.WebUI --launch-profile https
```

Uygulama `https://localhost:7137` adresinde açılır.

> Veritabanı boş gelir. Şehir ve ilçe kayıtlarını elle eklemeniz, yönetici paneli için de bir kullanıcının `UserRole` değerini `Admin` yapmanız gerekir.
