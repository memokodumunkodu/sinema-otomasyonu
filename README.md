# Sinema Otomasyonu (`sınema_otomosyonu`)

C# Windows Forms ve SQL Server tabanlı masaüstü sinema otomasyon ve bilet satış/yönetim uygulaması.

## Özellikler

* **Film ve Seans Yönetimi:** Salon, film bilgisi, tarih/saat ve seans tanımlama işlemleri.
* **Bilet Satış ve İptal:** Uygun koltuk seçimi, bilet oluşturma ve satış kayıtlarını veritabanına işleme.
* **Veritabanı Entegrasyonu:** Tüm kayıtların SQL Server üzerinde kalıcı olarak tutulması.
* **Kullanıcı Dostu Arayüz:** Windows Forms üzerinden hızlı işlem yapılabilen ekranlar.

## Nasıl Kurulur?

1. **Projeyi Klonla veya İndir**
   ```bash
   git clone [https://github.com/KULLANICI_ADI/sinema-otomasyonu.git](https://github.com/KULLANICI_ADI/sinema-otomasyonu.git)
   ```
2. **Visual Studio ile Aç**
   * `sınema_otomosyonu.slnx` çözüm dosyasını Visual Studio ile aç.
   * Gerekli NuGet paketlerinin (örneğin `System.Data.SqlClient` veya `Microsoft.Data.SqlClient` / Entity Framework kullanıyorsan ilgili paketlerin) yüklü olduğundan emin ol.
3. **Veritabanını Hazırla**
   * SQL Server Management Studio (SSMS) üzerinden proje veritabanını oluştur ve tabloları (filmler, salonlar, seanslar, biletler vb.) scriptlerinle ayağa kaldır.
4. **Bağlantı Dizesini (Connection String) Güncelle**
   * `App.config` veya veritabanı bağlantı sınıfındaki `Server` / `Data Source` ve `Database` bilgilerini kendi SQL Server örneğine göre düzenle:
     ```xml
     <connectionStrings>
       <add name="SinemaDB"
            connectionString="Server=LOCALHOST\SQLEXPRESS;Database=SinemaOtomasyonu;Trusted_Connection=True;"
            providerName="System.Data.SqlClient" />
     </connectionStrings>
     ```
5. **Derle ve Çalıştır**
   * Visual Studio'da `Ctrl + Shift + B` ile projeyi derle, ardından `F5` ile başlat.

## Nasıl Çalışır?

* **Başlangıç ve Bağlantı:** Uygulama açıldığında ana form yüklenir ve SQL Server bağlantısı üzerinden mevcut kayıtlar arayüze çekilir.
* **Veri Akışı:** Kullanıcı film, salon veya seans eklediğinde ya da bilet sattığında formdaki veriler doğrulanır, SQL sorguları veya veri katmanı aracılığıyla veritabanına yazılır ve ilgili listeler/koltuk durumları güncellenir.
* **Koltuk ve Bilet Mantığı:** Seçilen seansa göre daha önce satılmış koltuklar kontrol edilir; müsait koltuklar seçilerek işlem tamamlandığında bilet kaydı oluşturulur.

## Kullanılan Teknolojiler

* **Dil & Arayüz:** C#, Windows Forms (.NET)
* **Veritabanı:** Microsoft SQL Server
* **IDE:** Visual Studio

## Katkıda Bulunma

1. Bu repoyu fork'la.
2. Yeni bir dal (`git checkout -b ozellik/yeni-ozellik`) oluştur.
3. Değişikliklerini commit'le (`git commit -m "Yeni özellik eklendi"`).
4. Dalını gönder (`git push origin ozellik/yeni-ozellik`) ve Pull Request aç.
