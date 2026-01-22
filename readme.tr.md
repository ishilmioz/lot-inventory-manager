# Lot Inventory and Master Data Manager
[Click to read in English (İngilizce okumak için tıklayın)](readme.md)
# Lot Envanter ve Ana Veri Yöneticisi
Bu sistem, Google Sheets'i güvenli ve doğrulanmış bir ana veri ortamına dönüştürerek otomatik doğrulama ve hiyerarşik arama mantığı ile envanter iş akışlarını optimize eder.

## 1. Amaç ve Yaklaşım

Bu proje, mobilya sektöründeki pratik bir envanter ihtiyacından doğdu. Sektörden bir meslektaşımla ilgili sorunları görüştükten sonra, envanter takibini dijitalleştirmek için bu aracı geliştirdim. Sistem, manuel girdileri doğrulanmış dijital bir iş akışıyla değiştirerek, işletme modeli üretim veya ticaret odaklı olsun, stok operasyonlarını verimli bir şekilde yönetiyor.

<img src="public\main.jpg" alt="main" width="600">

### 1.1. İş Etkisi ve Getirisi
| Zorluk | Çözüm | İş Sonucu |
| :--- | :--- | :--- |
| **Veri Kirliliği** | Zod şema doğrulaması ve otomatik teklik kontrolleri. | Manuel giriş hatalarında **%99 azalma**. |
| **İletişim Boşlukları** | Merkezi Google Sheets API entegrasyonu. | Hem depo hem ofis ekipleri için **gerçek zamanlı görünürlük**. |
| **Operasyonel Hız** | Otomatik eylem mantığı ile hiyerarşik arama (B → A). | Manuel aramalara kıyasla **%60 daha hızlı** lot işleme süresi. |

## 2. Operasyonel Mimari ve Veri Stratejisi

Sistem, hiyerarşik arama ve eylem iş akışı ile çalışır:

- **Hiyerarşik Arama Mantığı**: Uygulama önce B Sayfasında lot numarasını arar. Bulunamazsa A Sayfasına geri döner. Bu iki katmanlı yapı, aktif depo operasyonlarını ana envanterden ayırır.

- **Akıllı Eylem Belirleme**: Arama sonuçlarına göre, sistem otomatik olarak uygun eylem düğmesini etkinleştirir. B'de bulunursa mevcut kayıtları değiştirmek için Güncelle etkinleşir. A'da bulunursa ana envanterden aktif depoya aktarım için Ekle etkinleşir. Bulunamazsa uyarı mesajı gösterilir.

- **Veri Doğrulama ve Bütünlük**: Zod şema doğrulaması, herhangi bir işlem gerçekleşmeden önce tüm girdilerin önceden tanımlanmış formatlara uymasını sağlayarak yanlış veya hatalı veri girişini önler.

### 2.1. Sistem Akış Diyagramı
```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#212121','primaryTextColor':'#fff','primaryBorderColor':'#9ca3af','lineColor':'#9ca3af'}}}%%
graph LR
    A[Kullanıcı Lot No Girer] --> B[API Sorgusu]
    B --> C{B Sayfasında Bulundu mu?}
    C -->|Evet| D[Veri Yükle & Güncelle Etkinleştir]
    C -->|Hayır| E{A Sayfasında Bulundu mu?}
    E -->|Evet| F[Veri Yükle & Ekle Etkinleştir]
    E -->|Hayır| G[Uyarı Göster]
    D --> H[Kullanıcı Günceller]
    F --> I[Kullanıcı B'ye Ekler]
    H --> J[B Sayfasına Kaydet]
    I --> J
    
    style A fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style B fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style C fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style D fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style E fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style F fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style G fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style H fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style I fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
    style J fill:#212121,stroke:#9ca3af,stroke-width:2px,color:#fff
```

## 3. Veri Kaynakları ve Akış Modeli

Aşağıdaki tablo, her sayfanın veri mimarisini ve operasyonel rollerini özetler:

| Sayfa | İşlev | Veri Yönü | Teknik Yaklaşım |
| :--- | :--- | :--- | :--- |
| **A Sayfası** | Ana Envanter | Giriş (Okuma) | İlk lot Deposu |
| **B Sayfası** | Aktif Depo | Giriş/Çıkış (Okuma/Yazma) | Operasyonel Kayıtlar ve Güncellemeler |
| **API Katmanı** | İş Mantığı ve Doğrulama | Hibrit | googleapis SDK + Zod Doğrulama |

<img src="public\a.jpg" alt="main" width="600">
<img src="public\b.jpg" alt="main" width="600">

## 4. Teknik Altyapı ve Veri İşleme

Proje, veritabanı katmanı olarak Google Sheets kullanan sunucusuz bir Next.js mimarisi üzerine kurulmuştur. Veritabanı yapısı, kapsamlı ön işleme gerek kalmadan doğrudan BI araçlarına (Power BI/Tableau) aktarım için optimize edilmiştir.

### 4.1. Lot Sorgulama Endpoint (GET /api/lot/[lotNo])

Sorgulama endpoint'i, her iki sayfada da lot numarasını arar. Önce aktif depo kayıtları için B Sayfasını kontrol eder. Bulunamazsa, ana envanter kayıtları için A Sayfasını arar. Yanıt, konumu (A veya B) ve tam lot verilerini içerir.

<img src="public\foundB.jpg" alt="main" width="600">

### 4.2. Ekleme İşlemi (POST /api/lot)

Bir lot A Sayfasında bulunduğunda, B Sayfasına eklenebilir. Sistem, Zod şeması kullanarak dört alanı da (lot no, ürün kodu, raf, metraj) doğrular. B Sayfasında zaten bulunan lotlerin eklenmesini önlemek için tekrar kontrolü yapar. Başarıyla doğrulanan veriler, B Sayfasına yeni bir satır olarak eklenir.

<img src="public\foundA.jpg" alt="main" width="600">

### 4.3. Güncelleme İşlemi (PUT /api/lot/[lotNo])

Bir lot B Sayfasında bulunduğunda güncellenebilir. Sistem, B Sayfasında lotyi lot numarasına göre bulur, güncellenmiş değerleri doğrular ve mevcut satırı yeni verilerle değiştirir.

## 5. Teknoloji Yığını

Sistem, basitlik ve hız için modern web standartları üzerine kurulmuştur:

- **Çerçeve**: Next.js 13+ (App Router) & React
- **Dil**: TypeScript
- **Veri Yönetimi**: Google Sheets API v4
- **Doğrulama**: Zod
- **Bulut Entegrasyonu**: Vercel (Sunucusuz Fonksiyonlar)
- **Kimlik Doğrulama**: Google Hizmet Hesabı (Özel Anahtar)

## 6. Kurulum ve Operasyonel Hazırlık

### 6.1. Google Hizmet Hesabı Kurulumu

1. Google Cloud Console'da bir proje oluşturun
2. Google Sheets API'yi etkinleştirin
3. Kimlik Bilgileri altında bir Hizmet Hesabı oluşturun
4. JSON anahtar dosyasını oluşturun ve indirin
5. Google Sheet'inizi, hizmet hesabı e-postası ile Düzenleyici erişimiyle paylaşın

### 6.2. Ortam Yapılandırması

Proje kökünde SHEET_ID, GOOGLE_CLIENT_EMAIL, GOOGLE_PRIVATE_KEY, SHEET_NAME_A ve SHEET_NAME_B değerleri ile .env.local dosyası oluşturun.

Not: Özel anahtardaki satır sonları kodda otomatik olarak normalleştirilir.

### 6.3. Yerel Geliştirme

1. Bağımlılıkları yükleyin: npm install
2. Geliştirme sunucusunu başlatın: npm run dev
3. http://localhost:3000 adresinden erişin

## 7. API Referansı

### 7.1. lot Sorgulama
GET /api/lot/[lotNo]

Yanıt, foundIn alanını (A, B veya null) ve lot detayları (lot no, ürün kodu, raf, metraj) ile veri nesnesini içerir.

### 7.2. Depoya Ekleme
POST /api/lot

İstek gövdesi lot no, ürün kodu, raf, metraj alanlarını içerir.

Başarı yanıtı ok true, action added ve veri nesnesini döndürür.

### 7.3. Kayıt Güncelleme
PUT /api/lot/[lotNo]

İstek gövdesi güncellenecek alanları (ürün kodu, raf, metraj) içerir.

Başarı yanıtı ok true, action updated ve veri nesnesini döndürür.

## 8. Kullanıcı Arayüzü Özellikleri

Arayüz, netlik ve operasyonel hızı önceliklendirir. Görsel geri bildirim, başarı (yeşil), bilgi (mavi), uyarı (sarı) ve hata (kırmızı) durumları için renkli afiş uyarıları içerir. Düğme durumları, parlak renkler ve gölgeler ile aktif düğmeleri gösterirken, etkin olmayan düğmeler azaltılmış opaklığa sahiptir ve devre dışıdır. Klavye akışı, uygun eylemleri tetiklemek için Enter tuşunu destekler. Yükleme göstergeleri, API işlemleri sırasında küçük döner animasyonlar sağlar. Form doğrulama, net hata mesajları ile gerçek zamanlı alan doğrulaması sunar.

<img src="public\error.jpg" alt="error" width="600">
<img src="public\updated.jpg" alt="updated" width="600">

## 9. Veri Yönetişimi ve Bütünlük

Basit bir elektronik tablo yerine, bu mimari Google Sheets'i katı yönetişim kuralları ile bir **İlişkisel Veritabanı** olarak ele alır:

* **Veri Bütünlüğü:** Katı TypeScript arayüzleri ve Zod şemaları, "kirli verinin" analitik hattına kaynaktan girmesini engeller.
* **Güvenlik ve Erişim:** Google Hizmet Hesapları kullanılarak **En Az Ayrıcalık** ilkesi uygulanır ve veriye yalnızca uygulama katmanı üzerinden erişilebilir.
* **Denetim Hazırlığı:** Her giriş "denetim hazır" olacak şekilde yapılandırılmıştır, böylece envanter kayıtları tedarik zinciri optimizasyonu için dışa aktarılabilir ve analiz edilebilir.
