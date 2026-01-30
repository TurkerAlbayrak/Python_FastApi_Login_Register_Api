# 🚀 FastAPI Login & Register API

Bu proje, **FastAPI** kullanılarak geliştirilmiş, temel ama güvenli bir **Login / Register (Kayıt & Giriş)** REST API örneğidir.  
Amaç; kullanıcı kayıt, giriş ve şifre güvenliği süreçlerini **doğru mimariyle** ve **best practice**’lere uygun şekilde göstermektir.

---

## 📌 Projenin Özellikleri

- ✅ FastAPI tabanlı modern API
- ✅ Register (kayıt olma)
- ✅ Login (giriş yapma)
- ✅ bcrypt ile güvenli şifre hashleme
- ✅ passlib kullanımı
- ✅ SQLite veritabanı
- ✅ Temiz ve anlaşılır dosya yapısı

---

## ⚡ FastAPI Nedir?

**FastAPI**, Python ile yazılmış modern, hızlı ve tip güvenli bir web framework’tür.

### Avantajları
- 🚀 Yüksek performans (Starlette + Pydantic)
- 📄 Otomatik Swagger & ReDoc dokümantasyonu
- 🔐 Type-safe (tip güvenliği)
- 🧠 Kolay öğrenilir
- ⚙️ Async desteği

Bu projede FastAPI:
- API endpoint’lerini tanımlamak
- Request / Response yönetmek
- Validation yapmak  
için kullanılmıştır.

---

## 🗂️ Proje Yapısı

```text
login_register_fastapi/
│
├── main.py          # FastAPI uygulaması ve endpoint’ler
├── auth.py          # Şifre hashleme ve doğrulama işlemleri
├── database.py      # SQLite bağlantısı
├── models.py        # Veritabanı modelleri
├── templates
    home.html
    login.html
    register.html
└── README.md
users.db
```
🔧 Kurulum
1️⃣ Repoyu Klonla
```
git clone https://github.com/kullanici-adi/repo-adi.git
cd login_register_fastapi
```
2️⃣ Sanal Ortam Oluştur (Önerilir)
```
python -m venv venv
venv\Scripts\activate
```
3️⃣ Gerekli Paketleri Yükle
```
pip install -r requirements.txt
```
📦 Kullanılan Paketler
```
fastapi
uvicorn
passlib
bcrypt==3.2.2
sqlalchemy
pydantic
⚠️ bcrypt==3.2.2 özellikle seçilmiştir.
Daha yeni bcrypt sürümleri Python 3.13 ile uyumsuzluk çıkarabilmektedir.
```

▶️ Uygulamayı Çalıştırma
```
uvicorn main:app --reload
```
Tarayıcıdan erişim:

Swagger UI → http://127.0.0.1:8000/docs

ReDoc → http://127.0.0.1:8000/redoc

🔐 Şifre Güvenliği
Bu projede şifreler asla düz metin olarak tutulmaz.

Kullanılan Yöntem
bcrypt algoritması

passlib ile hashleme ve doğrulama

bcrypt 72 Byte Sınırı
bcrypt algoritması maksimum 72 byte uzunluğunda şifre kabul eder.

Bu nedenle şifre hashlenmeden önce güvenli şekilde kısaltılır:

password = password.encode("utf-8")[:72]
Bu işlem güvenliği zayıflatmaz.

🔑 Register Endpoint
```
POST /register
Request Body
{
  "username": "turker",
  "password": "123456"
}
```
İşleyiş
Kullanıcı adı kontrol edilir

Şifre hashlenir

Veritabanına kayıt edilir

🔓 Login Endpoint
```
POST /login
Request Body
{
  "username": "turker",
  "password": "123456"
}
```
İşleyiş
Kullanıcı bulunur

Şifre doğrulanır

Bilgiler doğruysa giriş başarılı olur

🗄️ Veritabanı
SQLite kullanılmıştır

Dosya tabanlıdır

Küçük ve orta ölçekli projeler için idealdir

VS Code ile Görüntüleme
Önerilen eklenti:

SQLite Viewer

SQLite Explorer

🧠 Mimari Yaklaşım
main.py → Endpoint tanımları

auth.py → Güvenlik işlemleri

models.py → ORM modelleri

schemas.py → Veri doğrulama

database.py → DB bağlantısı

Bu yapı:

Okunabilirliği artırır

Genişletmeyi kolaylaştırır

Profesyonel projelere uygundur

🚧 Geliştirilebilir Alanlar
🔐 JWT Authentication

👤 Kullanıcı rolleri

📧 Email doğrulama

🧪 Unit testler

🐳 Docker desteği
