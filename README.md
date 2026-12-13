# Mailora | Identity E-Posta Yönetim Sistemi

ASP.NET Core MVC, Identity, Entity Framework Core ve SQL Server ile geliştirilmiş,
kullanıcıya özel çalışan, veritabanı destekli e-posta yönetim sistemi.
M&Y Yazılım Eğitim Akademi 12. Dönem Bootcamp proje çalışmasıdır.

![Dashboard](uploads/screenshots/04-dashboard.png)

## Özellikler

**Üyelik ve güvenlik**
- Kayıt, giriş, çıkış (ASP.NET Core Identity)
- 6 haneli e-posta doğrulama kodu: 10 dk geçerli, 5 hatalı denemede iptal, 60 sn bekleme ile tekrar gönderme
- Şifremi unuttum: tek kullanımlık, 30 dk geçerli bağlantı
- Giriş yapmış kullanıcı için şifre değiştirme
- Başkasının mesajına URL ya da istek parametresiyle erişim engellenir (sahiplik kontrolü sorgu seviyesinde)
- Anti-forgery token, HTML temizleme (XSS), güvenli dosya yükleme (uzantı, boyut, içerik imzası)
- Özel 401 / 403 / 404 sayfaları

**Mesajlaşma**
- Gelen kutusu, gönderilenler, yıldızlılar, taslaklar, çöp kutusu
- Arama, kategori filtresi, tarihe göre sıralama, okunmamış sayacı
- Okundu/okunmadı, yıldızlama, toplu işlemler
- Taslak kaydetme, düzenleme ve gönderme
- Yanıtla / ilet
- Çöp kutusu: taşı, geri al, kalıcı sil (iki taraf bağımsız)
- Kayıtlı kullanıcıya uygulama içi, kayıtsız adrese SMTP ile gerçek e-posta

**Arayüz**
- Dashboard: istatistik kartları, mesaj trafiği grafiği, kategori dağılımı
- Profil: ad, soyad, fotoğraf, hakkımda, şifre kartı
- Açık / koyu / sistem teması
- Gerçek verilerle çalışan bildirimler

## Ekran Görüntüleri

| | |
|---|---|
| ![Giriş](uploads/screenshots/02-login.png) | ![Kayıt](uploads/screenshots/01-register.png) |
| ![Gelen Kutusu](uploads/screenshots/05-inbox.png) | ![Mesaj](uploads/screenshots/06-detail.png) |
| ![Yeni Mesaj](uploads/screenshots/07-compose.png) | ![Profil](uploads/screenshots/08-profile.png) |

## Teknolojiler
ASP.NET Core MVC · Identity · Entity Framework Core · SQL Server · MailKit · HtmlSanitizer · Chart.js · Bootstrap 5

## Kurulum

1. Projeyi klonlayın ve Visual Studio'da açın.
2. `Context/EmailContext.cs` içindeki bağlantı cümlesinde sunucu adını kendi SQL Server'ınıza göre düzenleyin.
3. Package Manager Console'da veritabanını oluşturun:
