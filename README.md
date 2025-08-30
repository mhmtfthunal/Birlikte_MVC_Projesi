# Birlikte MVC Projesi

Modern ASP.NET Core MVC ile hazırlanmış örnek bir web uygulaması projesi. Bu repo, MVC mimarisinin temel parçalarını (Controller, Model, View, Razor, wwwroot) somut bir proje üstünde gösterir.

> Not: Aşağıdaki başlıklar **kolay klonla-çalıştır** için düzenlendi. EF Core / veritabanı vb. kullanılıyorsa ilgili komutlar da şablon olarak eklendi.

---

## 🚀 Özellikler

* ASP.NET Core **MVC** yapılandırması (Controllers + Views)
* **Razor** tabanlı görünüm motoru
* **wwwroot** altından statik dosya servisleme (CSS/JS/IMG)
* Varsayılan **routing**: `/{controller=Home}/{action=Index}/{id?}`
* (İsteğe bağlı) **Entity Framework Core** entegrasyonu için hazır komut şablonları

---

## 🧰 Teknolojiler

* **.NET SDK**: .NET 7/8 (makinenizde yüklü .NET sürümünüze göre)
* **ASP.NET Core MVC**
* **Razor**
* (Opsiyonel) **EF Core**

---

## 📦 Kurulum

### 1) Depoyu Klonla

```bash
# HTTPS
git clone https://github.com/mhmtfthunal/Birlikte_MVC_Projesi.git
cd Birlikte_MVC_Projesi

# Çözüm dosyası varsa (Birlikte_MVC_Projesi.sln)
# Visual Studio ile açabilir ya da CLI ile devam edebilirsiniz.
```

### 2) Gerekli Paketleri Yükle

```bash
dotnet restore
```

### 3) Çalıştır

```bash
dotnet run --project Birlikte_MVC_Projesi
# veya Visual Studio > F5
```

Tarayıcıda:

* `https://localhost:5001` (HTTPS)
* `http://localhost:5000` (HTTP)

> Konsolda farklı bir port gösterilirse onu kullanın.

---

## 🗂️ Proje Yapısı (Örnek)

```
Birlikte_MVC_Projesi/
 ├─ Controllers/
 │   └─ HomeController.cs          # Index/Privacy vb. action'lar
 ├─ Models/
 │   └─ ViewModelÖrnekleri.cs      # Sayfalara taşınan veri sınıfları
 ├─ Views/
 │   ├─ Home/
 │   │  ├─ Index.cshtml
 │   │  └─ Privacy.cshtml
 │   └─ Shared/
 │      ├─ _Layout.cshtml          # Ortak layout
 │      └─ _ValidationScriptsPartial.cshtml
 ├─ wwwroot/
 │   ├─ css/
 │   │  └─ site.css
 │   ├─ js/
 │   │  └─ site.js
 │   └─ img/
 ├─ appsettings.json
 └─ Program.cs
```

> Gerçek dosya/dizinler projedeki hâliyle farklıysa bu README’yi güncelleyiniz.

---

## ⚙️ Program.cs (Özet)

* `builder.Services.AddControllersWithViews();` → MVC servisleri
* `app.UseStaticFiles();` → wwwroot statik dosyalar
* `app.UseRouting();` → yönlendirme
* `app.MapControllerRoute("default", "{controller=Home}/{action=Index}/{id?}");` → varsayılan rota
* `app.Run();` → uygulamayı başlatır

---

## 🔗 Varsayılan Rotalar

* `/` → `HomeController.Index`
* `/Home/Privacy` → örnek ikinci sayfa (varsa)

> Ek controller/action eklediğinizde `Views/<Controller>/<Action>.cshtml` dosyalarını oluşturmayı unutmayın.

---

## 🧪 Test (İsteğe Bağlı)

CLI ile bir test projesi eklemek için:

```bash
# Çözüm kökünde:
dotnet new xunit -n Birlikte_MVC_Projesi.Tests
# Test projesini çözüme ekle
# dotnet sln add Birlikte_MVC_Projesi.Tests/Birlikte_MVC_Projesi.Tests.csproj
# Web projesine referans ver
# dotnet add Birlikte_MVC_Projesi.Tests reference Birlikte_MVC_Projesi/Birlikte_MVC_Projesi.csproj
# Testleri çalıştır
# dotnet test
```

---

## 🗄️ Veritabanı (EF Core) – Opsiyonel

Eğer EF Core kullanılıyorsa:

```bash
# EF Tools (gerekirse)
dotnet tool install --global dotnet-ef

# Migration oluşturma
dotnet ef migrations add InitialCreate --project Birlikte_MVC_Projesi

# Veritabanını güncelleme
dotnet ef database update --project Birlikte_MVC_Projesi
```

> `appsettings.json` içindeki `ConnectionStrings` bölümünü kendi veritabanınıza göre düzenleyin.

---

## 🔧 Geliştirme İpuçları

* **Hot Reload**: `dotnet watch run` ⟶ değişiklikleri anında yansıtır.
* **Layout/Partial**: `Views/Shared/_Layout.cshtml` ve kısmi görünümlerle tekrarı azaltın.
* **ViewModel**: Sayfalara özgü veri taşımak için `ViewModel` sınıfları kullanın.
* **Tag Helpers**: `asp-controller`, `asp-action` ile link ve formları güçlü tipli kurun.

---

## 🐞 Sorun Giderme

* **CS0246** (type or namespace not found): Doğru `namespace` ve `using` ekli mi? Dosya adları/klasörleri doğru mu?
* `wwwroot` dosyaları görünmüyor: `app.UseStaticFiles()` var mı? Yol `~/css/site.css` gibi mi?
* Sayfa bulunamadı: `Views/<Controller>/<Action>.cshtml` dosyası var mı? Route doğru mu?

---

## 📦 Yayınlama (Publish)

```bash
# Release build
 dotnet publish Birlikte_MVC_Projesi -c Release -o ./publish
```

Çıktıdaki dosyaları sunucunuza kopyalayıp IIS, Nginx veya Kestrel ile barındırabilirsiniz.

---


### Ek Notlar / Yol Haritası

* [ ] Projedeki gerçek Controller/Action listesi README’ye aktarılacak
* [ ] Varsa DbContext/Entity modelleri ve migration komutları eklenecek
* [ ] CI (GitHub Actions) örneği konulacak (build & test)
