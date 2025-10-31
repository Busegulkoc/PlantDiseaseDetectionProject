# 🍎 Meyve Hastalığı Tespit Projesi

Modern yapay zeka ve yazılım teknolojileri kullanılarak geliştirilmiş, meyve ve sebzelerde hastalık tespiti yapabilen full-stack web uygulaması.

## 📋 Proje Hakkında

Bu proje, **.NET Core** ve **Python FastAPI** teknolojileri kullanılarak geliştirilmiş bir meyve hastalığı tespit sistemidir. Proje, YOLO (You Only Look Once) derin öğrenme modeli kullanarak meyve ve sebzelerdeki hastalıkları gerçek zamanlı olarak tespit edebilme yeteneğine sahiptir.

### 🌾 Tarım Sektörüne Katkısı

Bu proje, modern tarım teknolojileri (AgriTech) alanında çiftçilere ve tarım uzmanlarına değer katmayı hedeflemektedir:

- **Erken Hastalık Tespiti**: Bitkilerdeki hastalıkları erken aşamada tespit ederek hızlı müdahale imkanı sağlar
- **Maliyet Tasarrufu**: Doğru zamanda yapılan tedavi ile tarımsal ürün kayıplarını azaltır
- **İlaçlama Optimizasyonu**: Sadece gerektiğinde ve doğru hastalığa yönelik ilaçlama yapılmasına yardımcı olur
- **Veri Tabanlı Karar Alma**: AI destekli analiz ile daha bilinçli tarım kararları alınmasını destekler
- **Erişilebilirlik**: Mobil cihazlar üzerinden fotoğraf çekerek kolayca hastalık analizi yapma imkanı sunar
- **Sürdürülebilir Tarım**: Daha verimli ve çevre dostu tarım uygulamalarına katkı sağlar

### 📸 Demo Görüntüleri

**Ana Sayfa**
![Ana Sayfa](screenshots/main-screen.png)

**Fotoğraf Yükleme**
![Fotoğraf Yükleme](screenshots/foto-upload.png)

**Tahmin Sonuçları**
![Tahmin Sonuçları](screenshots/result.png)

## 🎯 Teknolojiler ve Gereklilikler

### Backend (.NET Core API)
- **.NET 9.0** - Modern, yüksek performanslı web framework
- **C#** - Nesne yönelimli programlama dili
- **Entity Framework Core** - ORM (Object-Relational Mapping) framework
- **SQLite** - Hafif ve taşınabilir veritabanı
- **Scalar API Documentation** - Modern API dokümantasyon aracı
- **RESTful API** - Temiz ve sürdürülebilir API tasarımı
- **Dependency Injection** - Loose coupling ve test edilebilirlik
- **CORS** - Cross-Origin Resource Sharing desteği

### Machine Learning API (Python)
- **FastAPI** - Modern, hızlı Python web framework
- **Ultralytics YOLO** - State-of-the-art object detection modeli
- **PyTorch** - Derin öğrenme framework'ü
- **Pillow** - Görüntü işleme kütüphanesi
- **OpenCV** - Bilgisayarlı görü işlemleri

### DevOps ve Deployment
- **Docker** - Containerization teknolojisi
- **Docker Compose** - Multi-container uygulama yönetimi
- **Git** - Versiyon kontrol sistemi

## 🏗️ Proje Yapısı

```
PlantDiseaseDetectionProject/
├── FruitDiseaseDetection/          # ASP.NET Core Backend
│   ├── Controllers/                # API Controller'ları
│   │   ├── FruitController.cs      # Meyve CRUD işlemleri
│   │   ├── UploadController.cs     # Dosya yükleme ve tahmin
│   │   └── UserController.cs       # Kullanıcı yönetimi
│   ├── Models/                     # Veri modelleri
│   │   ├── Fruit.cs
│   │   ├── Disease.cs
│   │   └── ImageResult.cs
│   ├── Data/                       # Veritabanı context
│   │   └── FruitDbContext.cs
│   ├── Services/                   # İş mantığı servisleri
│   │   └── PredictionService.cs   # ML API iletişimi
│   ├── Migrations/                 # Veritabanı migration'ları
│   └── Program.cs                  # Uygulama başlangıç dosyası
├── ModelAPI/                       # Python FastAPI ML Service
│   ├── app.py                      # Ana FastAPI uygulaması
│   ├── best.pt                     # Eğitilmiş YOLO modeli
│   └── requirements.txt            # Python bağımlılıkları
└── docker-compose.yml              # Docker konfigürasyonu
```

## ✨ Özellikler

### Backend Özellikleri
- ✅ RESTful API tasarımı ile meyve verilerinin yönetimi (CRUD)
- ✅ Entity Framework Core ile veritabanı işlemleri
- ✅ Mikroservis mimarisi - Backend ve ML servisleri ayrı container'lar
- ✅ HTTP Client kullanarak Python ML API ile entegrasyon
- ✅ CORS desteği ile cross-origin isteklere izin
- ✅ Otomatik veritabanı migration'ları
- ✅ Modern API dokümantasyonu (Scalar)
- ✅ Dependency Injection ile loose coupling
- ✅ Async/await pattern ile performans optimizasyonu

### ML API Özellikleri
- ✅ YOLO modeli ile gerçek zamanlı hastalık tespiti
- ✅ Resim sınıflandırma ve nesne tespiti
- ✅ Top-5 tahmin sonuçları
- ✅ Güven skorları ile birlikte sonuçlar
- ✅ Health check endpoint'i
- ✅ Kapsamlı logging ve hata yönetimi
- ✅ Multi-threaded prediction desteği

### DevOps Özellikleri
- ✅ Docker containerization
- ✅ Docker Compose ile kolay deployment
- ✅ Network isolation ve güvenlik
- ✅ Volume management ile model verilerinin kalıcılığı
- ✅ Restart policies ile yüksek kullanılabilirlik

## 🚀 Kurulum ve Çalıştırma

### Gereksinimler
- Docker Desktop (veya Docker Engine + Docker Compose)
- Git

### Docker ile Çalıştırma (Önerilen)

```bash
# Projeyi klonlayın
git clone <repository-url>

# Proje dizinine gidin
cd PlantDiseaseDetectionProject

# Docker Compose ile tüm servisleri başlatın
docker-compose up --build

# Arka planda çalıştırmak için
docker-compose up -d
```

Servisler şu portlarda çalışacaktır:
- **Backend API**: http://localhost:80
- **ML API**: http://localhost:8000
- **API Documentation**: http://localhost:80/scalar/v1

### Manuel Çalıştırma

#### Backend (.NET Core)

```bash
cd FruitDiseaseDetection

# Bağımlılıkları yükleyin
dotnet restore

# Veritabanı migration'larını uygulayın
dotnet ef database update

# Uygulamayı çalıştırın
dotnet run
```

#### ML API (Python)

```bash
cd ModelAPI

# Sanal ortam oluşturun (opsiyonel)
python -m venv venv
venv\Scripts\activate  # Windows
source venv/bin/activate  # Linux/Mac

# Bağımlılıkları yükleyin
pip install -r requirements.txt

# Uygulamayı çalıştırın
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

## 📚 API Endpoints

### Backend Endpoints

#### Meyve İşlemleri
- `GET /api/Fruit` - Tüm meyveleri listele
- `GET /api/Fruit/{id}` - ID ile meyve getir
- `POST /api/Fruit` - Yeni meyve ekle
- `PUT /api/Fruit/{id}` - Meyve güncelle
- `DELETE /api/Fruit/{id}` - Meyve sil

#### Tahmin İşlemleri
- `POST /api/Upload` - Görüntü yükle ve hastalık tespiti yap

#### Dokümantasyon
- `GET /scalar/v1` - API dokümantasyonu
- `GET /openapi/v1.json` - OpenAPI spesifikasyonu

### ML API Endpoints

- `POST /predict` - Görüntü tahmini yap
- `GET /ping` - Servis durumu kontrolü

## 🛠️ Geliştirme Standartları

### Kod Kalitesi
- **Temiz Kod**: Anlaşılır, sürdürülebilir ve okunabilir kod yazma
- **OOP Prensipleri**: Encapsulation, inheritance, polymorphism uygulamaları
- **SOLID Prensipleri**: Tek sorumluluk, açık/kapalı, Liskov, interface segregation, dependency inversion
- **Naming Conventions**: C# standart kodlama kurallarına uyum
- **Error Handling**: Kapsamlı hata yönetimi ve logging

### Git Workflow
- Anlamlı commit mesajları
- Feature branch stratejisi
- Code review süreçleri

## 💼 İş İlanı Gereklilikleri ile Eşleşme

Bu proje, **Tatilcikuş Seyahat Acentesi**'nin Backend Developer pozisyonu için gerekli tüm teknik gereksinimleri karşılamaktadır:

### ✅ Temel Gereksinimler
- [x] **.NET Core / C#** ile geliştirme deneyimi
- [x] **Nesne yönelimli programlama (OOP)** prensipleri
- [x] **SQL ve veritabanı mantığı** (Entity Framework Core ile ilişkisel veritabanı işlemleri)
- [x] **Temiz, anlaşılır kod** yazma pratiği
- [x] **Ekip çalışması** için yapılandırılmış proje mimarisi

### ✅ Tercih Edilen Özellikler
- [x] **Entity Framework Core** ORM framework'ü kullanımı
- [x] **Git** versiyon kontrolü
- [x] **API geliştirme** deneyimi (RESTful API, FastAPI)
- [x] **Docker** kullanımı

### 🎯 Proje Demonstre Ettiği Yetenekler

1. **Modern .NET Core Geliştirme**
   - .NET 9.0 kullanımı
   - Dependency Injection pattern
   - Entity Framework Core migrations
   - Async/await programlama

2. **Mikroservis Mimarisi**
   - İki ayrı servis: Backend ve ML API
   - Inter-service communication
   - Docker containerization

3. **Veritabanı Yönetimi**
   - Entity Framework Core ile ORM
   - Migration yönetimi
   - İlişkisel veri modelleme
   - LINQ sorguları

4. **API Geliştirme**
   - RESTful API tasarımı
   - HTTP Client kullanımı
   - CORS konfigürasyonu
   - Modern API dokümantasyonu

5. **DevOps Pratikleri**
   - Docker ve Docker Compose
   - Multi-container deployment
   - Environment configuration
   - Network management

6. **Problem Çözme**
   - Makine öğrenmesi entegrasyonu
   - Görüntü işleme
   - Hata yönetimi ve logging
   - Performance optimization

## 📊 Proje Metrikleri

- **Toplam API Endpoint**: 10+
- **Modeller**: 3+ Entity model
- **Docker Containers**: 2 servis
- **Database Migrations**: 2 migration
- **Teknoloji Stack**: 15+ framework/kütüphane

## 🔄 Geliştirme Süreçleri

### Migration Oluşturma
```bash
dotnet ef migrations add MigrationName
dotnet ef database update
```

### Test
```bash
dotnet test
```

### Build
```bash
dotnet build
```

## 📝 Lisans

Bu proje eğitim ve portfolyo amaçlı geliştirilmiştir.

## 📧 İletişim

Proje hakkında sorularınız için lütfen iletişime geçin.

---

