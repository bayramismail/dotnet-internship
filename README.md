# 🎓 .NET 10 Stajyer Eğitim Programı

> **Katmanlı Web API (Clean Architecture) + Web & Mobil Entegrasyon**

Bu repo, .NET 10 ile Clean Architecture kullanarak Web API geliştirmeyi, ardından React (Web) ve React Native (Mobil) ile bu API'ye bağlanmayı öğretmek amacıyla hazırlanmış **30 günlük (hafta içi) stajyer programıdır**.

---

## 📅 Program Özeti

| Hafta | Konu | Günler |
|-------|------|--------|
| 1. Hafta | Temel Kavramlar & Proje Kurulumu | Gün 1–5 |
| 2. Hafta | Domain & Application Katmanı | Gün 6–10 |
| 3. Hafta | Infrastructure & API Katmanı | Gün 11–15 |
| 4. Hafta | Auth, Validation, Test & Dokümantasyon | Gün 16–20 |
| 5. Hafta | React Web Frontend + API Entegrasyonu | Gün 21–25 |
| 6. Hafta | React Native Mobil + Deploy & Sunum | Gün 26–30 |

---

## 🛠️ Teknoloji Stack

### Backend
- **.NET 10** Web API
- **Clean Architecture** (Domain / Application / Infrastructure / API)
- **Entity Framework Core 9** — ORM
- **PostgreSQL** — Veritabanı
- **MediatR** — CQRS pattern
- **FluentValidation** — Doğrulama
- **Mapster** — Object mapping
- **JWT + Refresh Token** — Kimlik doğrulama
- **Scalar** — API dokümantasyonu (.NET 10 default)
- **xUnit + Moq** — Unit test

### Frontend (Web)
- **React 19** + TypeScript
- **Axios** — HTTP istemcisi
- **React Router v7**
- **Zustand** — State management
- **TailwindCSS** — Stil

### Mobil
- **React Native** (Expo) + TypeScript
- **Axios** — HTTP istemcisi
- **React Navigation**
- **AsyncStorage** — Token saklama

---

## 📁 Klasör Yapısı

```
dotnet-internship/
├── README.md
├── PROGRAM.md
├── resources.md
├── week1/   # Gün 1–5
├── week2/   # Gün 6–10
├── week3/   # Gün 11–15
├── week4/   # Gün 16–20
├── week5/   # Gün 21–25
├── week6/   # Gün 26–30
└── sample-project/
    ├── backend/
    └── frontend/
```

---

## 🚀 Nasıl Kullanılır?

1. Her gün ilgili `weekX/dayXX.md` dosyasını aç
2. **Teorik açıklamayı** oku
3. **Örnek kodu** elle yaz (kopyala-yapıştır yok!)
4. **Görevleri** tamamla
5. Ertesi gün devam et

---

## 📌 Kurallar

- ❌ Stack Overflow'dan kopyala-yapıştır yok
- ✅ Her gün en az 1 commit
- ✅ Görevler tamamlanmadan sonraki güne geçilmez
- ✅ Sorular için mentor'a danış

---

*Hazırlayan: Mentor | Teknoloji: .NET 10 + Clean Architecture*
