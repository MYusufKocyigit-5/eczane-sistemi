# Eczane Stok ve Reçete Sistemi

Bir eczanenin ilaç stoğunu, son kullanma tarihlerini ve reçetelerini kayda alan web uygulaması. Dört kişilik ekip projesi; işin büyük kısmını (veri modelleri, sunucu tarafı, yetkiler, arayüz) ben yazdım.

![Panel ekranı](assets/screenshots/dashboard.png)

*Panel ekranları örnek veriyle çalışıyor; giriş ekranı gerçek API'ye bağlı.*

## Ne yapar

- İlaç ve kategori kaydı, stok giriş / çıkış hareketleri.
- Reçete kaydı ve reçeteye ilaç ekleme.
- Raporlar: kritik stok, miadı yaklaşan, miadı geçmiş, stok özeti.
- İki rol: eczacı her şeyi yapar, kalfanın yetkisi sınırlıdır.
- Her stok hareketi kimin yaptığıyla birlikte kaydedilir.

## Teknoloji

- Sunucu: Python, Django, Django REST Framework, SQLite
- Arayüz: React, Vite
- API belgesi: drf-spectacular (Swagger)

## Çalıştırma

Python 3.12 ve Node.js 18 veya üstü gerekir.

Sunucu:

```
python -m venv venv
venv\Scripts\activate          # macOS / Linux: source venv/bin/activate
pip install -r requirements.txt
copy .env.example .env         # macOS / Linux: cp
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

- API: http://localhost:8000/api/v1/
- API belgesi: http://localhost:8000/api/docs/
- Yönetim paneli: http://localhost:8000/admin/

Roller kullanıcı gruplarıyla çalışır: yönetim panelinde `Eczaci` ve `Kalfa` adlı iki grup açıp kullanıcıları bunlara ekleyin.

Arayüz (ayrı bir terminalde):

```
cd frontend
npm install
npm run dev
```

Arayüz http://localhost:5173 adresinde açılır.

## Bilinen eksikler

- Panel ekranları henüz API'den veri çekmiyor.
- Otomatik test yok.
