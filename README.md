# 🌿 Gestra — Aplikasi Sosial Pelaporan Sampah

> **UAS PBO – Gestra – Kelompok [Nama Kelompok]**  
> Universitas Sumatera Utara · Fasilkom-TI · Program Studi Ilmu Komputer  
> Semester Genap T.A. 2025/2026

---

## 📋 Deskripsi Aplikasi

**Gestra** (Green Waste Report Application) adalah aplikasi sosial berbasis desktop untuk
melaporkan pembuangan sampah sembarangan. Warga dapat melaporkan kejadian, berdiskusi
di forum komunitas, dan memantau progress penanganan laporan — semuanya dalam satu
platform yang modern dan mudah digunakan.

---

## 🏗️ Arsitektur Sistem

```
┌─────────────────────────────┐        HTTP/JSON        ┌──────────────────────────────┐
│   JavaFX Frontend (gestra)  │ ◄──────────────────────► │ Spring Boot Backend           │
│                             │    REST API :8080         │  (gestra-backend)            │
│  • Login / Register         │                           │                              │
│  • Beranda (Statistik)      │                           │  Controller Layer            │
│  • Komunitas (Forum)        │                           │  Service Layer               │
│  • Pelaporan Sampah         │                           │  Repository Layer            │
│  • Dashboard Admin          │                           │  JPA/Hibernate ORM           │
└─────────────────────────────┘                           │  H2 Database                 │
                                                          │  Spring Security + JWT       │
                                                          └──────────────────────────────┘
```

---

## ✅ Kriteria Teknis Terpenuhi

| #   | Kriteria                              | Status | Detail                                                |
| --- | ------------------------------------- | ------ | ----------------------------------------------------- |
| 1   | JavaFX GUI                            | ✅     | JavaFX 21, CSS eksternal, MVC pattern                 |
| 2   | Spring Boot REST API                  | ✅     | Spring Boot 3.3, port 8080                            |
| 3   | Arsitektur MVC + Service + Repository | ✅     | Controller → Service → Repository terpisah            |
| 4   | H2 Database                           | ✅     | File-based H2 (`./data/gestradb`), console aktif      |
| 5   | ORM JPA/Hibernate                     | ✅     | `@Entity`, `@MappedSuperclass`, Spring Data JPA       |
| 6   | Validasi Data                         | ✅     | Bean Validation (`@NotBlank`, `@Email`, `@Size`)      |
| 7   | Security (Auth & Authz)               | ✅     | Spring Security + JWT, role USER/ADMIN                |
| 8   | Empat Pilar PBO                       | ✅     | Encapsulation, Inheritance, Polymorphism, Abstraction |

---

## 🎯 Empat Pilar PBO

### 1. Encapsulation

Semua field entity (`User`, `Laporan`, `Post`) bersifat `private` dengan akses via getter/setter.
Service layer menyembunyikan logika bisnis dari controller.

### 2. Inheritance

```
BaseEntity (abstract)
    ├── User
    ├── Laporan
    └── Post
```

`BaseEntity` menyediakan `id`, `createdAt`, `updatedAt` yang diwarisi semua entity.

### 3. Polymorphism

- `User` mengimplementasikan interface `UserDetails` (Spring Security) — method `getAuthorities()` berperilaku berbeda per role.
- `UserDetailsServiceImpl` mengimplementasikan `UserDetailsService` — Spring Security memanggil implementasi custom tanpa mengetahui detailnya.
- Enum `Status` dan `Kategori` memiliki method `getLabel()` yang mengembalikan nilai berbeda per konstanta.

### 4. Abstraction

- `BaseEntity` sebagai abstract class menyembunyikan detail auditing.
- Interface `UserDetailsService` menyembunyikan mekanisme load user dari Security.
- Service layer mengabstraksikan operasi database dari controller.

---

## 🚀 Fitur Utama

### 👤 Autentikasi

- Register akun baru dengan validasi email & password
- Login dengan JWT token (24 jam expiry)
- Role-based access: USER vs ADMIN

### 🏠 Beranda

- Kartu statistik: Laporan Selesai, Pending, Diproses, Total Pengguna
- Feed aktivitas terbaru dari komunitas

### 💬 Komunitas

- Forum diskusi dengan 4 kategori: Pembahasan, Manfaat, Tempat, Curhatan
- Filter post berdasarkan kategori
- Kirim postingan baru

### 📋 Pelaporan

- Form laporan: lokasi, deskripsi, upload foto
- Validasi input (lokasi min 5 karakter, deskripsi min 10 karakter)
- Status tracking: Pending → Diproses → Selesai

### ⚙️ Dashboard Admin

- TableView semua laporan masuk
- Update status laporan via ComboBox
- Hapus laporan

---

## 🛠️ Cara Menjalankan Aplikasi

### Prerequisites

- Java 17+
- Maven 3.8+

### Langkah 1: Jalankan Backend

```bash
cd gestra-backend
mvn spring-boot:run
```

Backend berjalan di: `http://localhost:8080`  
H2 Console: `http://localhost:8080/h2-console`

- JDBC URL: `jdbc:h2:file:./data/gestradb`
- Username: `sa`
- Password: `gestra2026`

### Langkah 2: Jalankan Frontend

```bash
cd gestra
mvn javafx:run
```

### Akun Default (Seed Data)

| Email           | Password | Role  |
| --------------- | -------- | ----- |
| admin@gestra.id | admin123 | ADMIN |
| user@gestra.id  | user123  | USER  |

---

## 📁 Struktur Project

```
yesyes/
├── gestra/                          # Frontend JavaFX
│   ├── src/main/java/com/gestra/
│   │   ├── App.java                 # Entry point
│   │   ├── controller/              # JavaFX controllers
│   │   │   ├── AuthController.java
│   │   │   ├── MainController.java
│   │   │   ├── HomeController.java
│   │   │   ├── KomunitasController.java
│   │   │   ├── PelaporanController.java
│   │   │   └── AdminController.java
│   │   ├── model/                   # Client-side models
│   │   │   ├── User.java
│   │   │   ├── Laporan.java
│   │   │   └── Post.java
│   │   ├── service/
│   │   │   └── ApiClient.java       # HTTP client (Java 11 HttpClient)
│   │   └── view/                    # JavaFX views (programmatic)
│   │       ├── LoginView.java
│   │       ├── RegisterView.java
│   │       ├── MainLayoutView.java
│   │       ├── HomeView.java
│   │       ├── KomunitasView.java
│   │       ├── PelaporanView.java
│   │       └── AdminDashboardView.java
│   └── src/main/resources/
│       └── css/style.css            # Tema pastel hijau
│
└── gestra-backend/                  # Backend Spring Boot
    └── src/main/java/com/gestra/
        ├── GestraBackendApplication.java
        ├── config/
        │   └── JpaAuditingConfig.java
        ├── model/                   # JPA Entities
        │   ├── BaseEntity.java      # Abstract base (Inheritance)
        │   ├── User.java            # implements UserDetails (Polymorphism)
        │   ├── Laporan.java
        │   └── Post.java
        ├── repository/              # Spring Data JPA Repositories
        │   ├── UserRepository.java
        │   ├── LaporanRepository.java
        │   └── PostRepository.java
        ├── service/                 # Business Logic Layer
        │   ├── AuthService.java
        │   ├── LaporanService.java
        │   ├── PostService.java
        │   └── UserDetailsServiceImpl.java
        ├── controller/              # REST Controllers
        │   ├── AuthController.java
        │   ├── LaporanController.java
        │   ├── KomunitasController.java
        │   └── HomeController.java
        ├── dto/                     # Data Transfer Objects
        │   ├── ApiResponse.java
        │   ├── auth/
        │   ├── laporan/
        │   └── post/
        ├── security/                # JWT Security
        │   ├── JwtUtils.java
        │   ├── JwtAuthFilter.java
        │   └── SecurityConfig.java
        └── exception/               # Global Error Handling
            ├── GlobalExceptionHandler.java
            ├── ResourceNotFoundException.java
            └── EmailAlreadyExistsException.java
```

---

## 🔌 REST API Endpoints

| Method | Endpoint                    | Auth       | Deskripsi             |
| ------ | --------------------------- | ---------- | --------------------- |
| POST   | `/api/auth/register`        | Public     | Daftar akun baru      |
| POST   | `/api/auth/login`           | Public     | Login, dapatkan JWT   |
| GET    | `/api/home/stats`           | USER/ADMIN | Statistik beranda     |
| GET    | `/api/laporan`              | USER/ADMIN | Daftar laporan        |
| POST   | `/api/laporan`              | USER/ADMIN | Kirim laporan baru    |
| PUT    | `/api/laporan/{id}/status`  | ADMIN      | Update status laporan |
| DELETE | `/api/laporan/{id}`         | ADMIN      | Hapus laporan         |
| GET    | `/api/komunitas/posts`      | USER/ADMIN | Daftar post komunitas |
| POST   | `/api/komunitas/posts`      | USER/ADMIN | Kirim post baru       |
| DELETE | `/api/komunitas/posts/{id}` | ADMIN      | Hapus post            |

---

## 🎥 Video Presentasi

> 📺 [Link YouTube — akan diupdate]

---

## 👥 Anggota Kelompok

| Nama     | NIM   | Kontribusi            |
| -------- | ----- | --------------------- |
| [Nama 1] | [NIM] | Frontend JavaFX       |
| [Nama 2] | [NIM] | Backend Spring Boot   |
| [Nama 3] | [NIM] | Database & Security   |
| [Nama 4] | [NIM] | Testing & Dokumentasi |

---

_Dibuat dengan ❤️ untuk UAS PBO Semester Genap 2025/2026_
