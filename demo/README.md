# STIS Learning Hub - Full Stack Application

**Nama:** Harry Pentaleon Rumahorbo  
**NIM:** 222313112 
**Kelas:** 3SI2  
**Mata Kuliah:** Pemrograman Platform Khusus  
**Dosen:** Ibnu Santoso, S.S.T., M.T.

---

## 📋 Deskripsi Project

STIS Learning Hub adalah platform lengkap (Backend API + Mobile App) untuk sistem bimbingan belajar mata kuliah di Polstat-STIS. Sistem menyediakan fitur manajemen pengguna, pendaftaran kelas, pembayaran, dan sistem review untuk setiap pertemuan dengan arsitektur full-stack modern.

---

## 🏗️ Arsitektur Project

### 1. Backend API (Spring Boot)
- RESTful API dengan JWT Authentication
- Database MySQL dengan JPA/Hibernate
- Role-based access control (MAHASISWA, TUTOR, ADMIN)

### 2. Mobile App (Android - Kotlin)
- Native Android app dengan Material Design 3
- Retrofit untuk API communication
- MVVM Architecture Pattern
- ViewBinding & LiveData

---

## 🛠️ Tech Stack

### Backend
- **Language:** Java 17
- **Framework:** Spring Boot 3.2.0
- **Database:** MySQL 8.0
- **Security:** Spring Security + JWT (jjwt 0.12.3)
- **ORM:** Hibernate (JPA)
- **Build Tool:** Maven
- **Validation:** Spring Validation

### Mobile App
- **Language:** Kotlin
- **SDK:** Android API 24-34 (Android 7.0+)
- **Architecture:** MVVM
- **Networking:** Retrofit 2.9.0 + OkHttp
- **UI:** Material Design 3, ViewBinding
- **Async:** Coroutines + LiveData
- **Storage:** SharedPreferences (Token Manager)

---

## ✅ Fitur Lengkap

### Backend API Endpoints

#### 1. Authentication (`/api/auth`)
- `POST /register` - Registrasi user baru
- `POST /login` - Login dan generate JWT token

#### 2. Admin Management (`/api/admin`)
- `POST /courses` - Create course baru
- `PUT /courses/{id}` - Update course
- `DELETE /courses/{id}` - Hapus course
- `GET /courses/{courseId}/sessions` - List sessions
- `POST /courses/{courseId}/sessions` - Create session
- `PUT /sessions/{id}` - Update session
- `DELETE /sessions/{id}` - Delete session
- `GET /enrollments` - List all enrollments
- `PUT /enrollments/{id}/verify` - Verify payment
- `GET /users/pending-tutors` - List pending tutors
- `PUT /users/{id}/approve-tutor` - Approve tutor
- `PUT /users/{id}/reject-tutor` - Reject tutor

#### 3. Courses (`/api/courses`)
- `GET /` - Browse semua courses
- `GET /{id}` - Detail course
- `GET /{courseId}/reviews` - Reviews untuk course

#### 4. Enrollments (`/api/enrollments`)
- `POST /` - Daftar ke course
- `GET /my-enrollments` - List enrollments user
- `PUT /{id}/payment` - Upload bukti bayar
- `DELETE /{id}` - Cancel enrollment

#### 5. Reviews (`/api/reviews`)
- `POST /` - Create review untuk session
- `GET /my-reviews` - List reviews user
- `PUT /{id}` - Update review
- `DELETE /{id}` - Delete review

### Mobile App Features

#### 1. Authentication & Profile ✅
- Login Activity dengan validasi
- Register Activity (pilih role MAHASISWA/TUTOR)
- Profile Fragment (view user info)
- Edit Profile Activity
- Change Password Activity
- Logout dengan token cleanup

#### 2. Course Management ✅
- Home Fragment dengan RecyclerView courses
- Search & filter courses
- Course Detail Activity (info lengkap + sessions)
- Rating display & review count

#### 3. Enrollment & Payment ✅
- Enrollment Activity (daftar kelas)
- Payment proof URL upload
- My Enrollments Fragment dengan status:
  - PENDING (baru daftar)
  - UPLOADED (sudah upload bukti)
  - VERIFIED (sudah diverifikasi admin)
  - REJECTED (ditolak)
- EnrollmentAdapter dengan color-coded status

#### 4. Review System ✅
- Create Review Activity
- Rating bar (1-5 stars)
- Comment input
- Session selection

#### 5. Navigation ✅
- Bottom Navigation (Home, My Courses, Profile)
- Smooth transitions antar fragment
- Back button handling

---

## 🚀 Cara Menjalankan Project

### A. Setup Backend

#### Prerequisites
- Java 17 atau lebih baru
- MySQL Server 8.0+
- Maven (atau gunakan bundled `mvnw`)
- IDE: IntelliJ IDEA / Eclipse / VS Code

#### Langkah-langkah:

1. **Setup Database**
   ```sql
   CREATE DATABASE stis_learning_hub;
   ```

2. **Konfigurasi Database**
   
   Edit `src/main/resources/application.properties`:
   ```properties
   spring.datasource.username=root
   spring.datasource.password=[password_mysql_anda]
   ```

3. **Build & Run**
   
   Via Command Line:
   ```bash
   cd "d:\STIS\Tingkat 3\Semester 5\PPK\UTS_PPK\demo"
   mvn clean install
   mvn spring-boot:run
   ```
   
   Atau via IntelliJ:
   - Open project
   - Run `LearningHubApplication.java`

4. **Verify Backend**
   
   Backend akan running di: `http://localhost:8080`
   
   Test dengan cURL:
   ```bash
   curl http://localhost:8080/api/courses
   ```

5. **Insert Data Awal (Optional)**
   
   Gunakan Postman/Swagger untuk:
   - Register admin user
   - Create courses & sessions
   - Create test users

---

### B. Setup Mobile App

#### Prerequisites
- Android Studio Hedgehog atau lebih baru
- Android SDK API 24-34
- Emulator atau Physical Device
- Backend harus sudah running

#### Langkah-langkah:

1. **Buka Project**
   ```
   Android Studio → File → Open
   Pilih folder: d:\STIS\...\demo\mobile-app
   ```

2. **Sync Gradle**
   - Tunggu Android Studio sync dependencies
   - Jika ada error, klik "Sync Now" atau "Try Again"

3. **Konfigurasi Backend URL**
   
   Edit `app/src/main/java/com/stis/learninghub/data/api/RetrofitClient.kt`:
   ```kotlin
   // Untuk Android Emulator:
   private const val BASE_URL = "http://10.0.2.2:8080/api/"
   
   // Untuk Physical Device (ganti dengan IP komputer):
   private const val BASE_URL = "http://192.168.x.x:8080/api/"
   ```
   
   Cara cek IP komputer:
   - Windows: `ipconfig` → lihat IPv4 Address
   - Mac/Linux: `ifconfig` atau `ip addr`

4. **Run Aplikasi**
   - Klik Run (▶) atau tekan Shift+F10
   - Pilih emulator atau physical device
   - Tunggu build selesai

5. **Testing**
   - Register user baru
   - Login → browse courses
   - Enroll → upload payment
   - Lihat status di "My Courses"

---

## 📱 User Flow Testing

### Flow Lengkap Mahasiswa:
```
1. Register (role: MAHASISWA) → Login
2. Home Tab: Browse courses → Click course → Lihat detail
3. Klik "DAFTAR KELAS" → Input payment URL → Submit
4. My Courses Tab: Lihat enrollment (status: UPLOADED)
5. [Admin verify via backend/Postman]
6. Refresh → Status berubah VERIFIED
7. Klik "Tulis Review" → Rating + Comment → Submit
8. Profile Tab: View info → Edit → Change Password → Logout
```

### Flow Admin (via Backend/Postman):
```
1. Login sebagai admin → Get token
2. GET /api/admin/enrollments → Lihat pending enrollments
3. PUT /api/admin/enrollments/{id}/verify → Verify payment
4. GET /api/admin/users/pending-tutors → Approve tutors
```

---

## 📂 Struktur Project

```
demo/
├── src/main/java/ac/id/stis/learninghub/          # Backend
│   ├── config/              # Security, CORS config
│   ├── controller/          # REST Controllers (6 controllers)
│   ├── dto/                 # Data Transfer Objects
│   ├── entity/              # JPA Entities (User, Course, dll)
│   ├── repository/          # Spring Data JPA Repositories
│   ├── security/            # JWT, AuthEntryPoint, Filter
│   ├── service/             # Business Logic
│   └── LearningHubApplication.java
├── src/main/resources/
│   └── application.properties
├── pom.xml                  # Maven dependencies
│
└── mobile-app/              # Android App
    └── app/src/main/
        ├── java/com/stis/learninghub/
        │   ├── data/
        │   │   ├── api/     # ApiService, RetrofitClient
        │   │   ├── model/   # 40+ data classes
        │   │   └── repository/  # 4 repositories
        │   ├── ui/
        │   │   ├── MainActivity.kt
        │   │   ├── auth/    # Login, Register
        │   │   ├── courses/ # Home, CourseDetail
        │   │   ├── enrollments/ # MyEnrollments, Enrollment
        │   │   ├── profile/ # Profile, EditProfile
        │   │   └── reviews/ # CreateReview
        │   └── utils/       # TokenManager, FormatUtils
        └── res/
            ├── layout/      # 15+ XML layouts
            ├── drawable/    # Icons & graphics
            ├── values/      # Strings, colors, themes
            └── navigation/  # Bottom nav menu
```

---

## 🔐 Security Implementation

### Backend
- JWT-based authentication
- Password hashing dengan BCrypt
- Role-based access control (@PreAuthorize)
- CORS configuration untuk mobile app
- Security filter chain

### Mobile
- Token storage di SharedPreferences (encrypted)
- Automatic token injection via Interceptor
- 401/403 handling dengan auto-logout
- Input validation

---

## 🧪 Testing

### Backend Testing
Gunakan Postman atau cURL:

1. **Register:**
   ```bash
   POST http://localhost:8080/api/auth/register
   Body: {
     "username": "test_user",
     "email": "test@stis.ac.id",
     "password": "test123",
     "fullName": "Test User",
     "role": "MAHASISWA"
   }
   ```

2. **Login:**
   ```bash
   POST http://localhost:8080/api/auth/login
   Body: {
     "username": "test_user",
     "password": "test123"
   }
   ```

3. **Get Courses (Protected):**
   ```bash
   GET http://localhost:8080/api/courses
   Header: Authorization: Bearer [your_token]
   ```

### Mobile Testing
- Test di emulator (API 24+)
- Test di physical device
- Test offline handling
- Test form validation

---

## 📊 Database Schema

### Tables:
- **users** - User accounts (username, email, password, role)
- **courses** - Mata kuliah (name, description, price, tutor)
- **sessions** - Pertemuan per course
- **enrollments** - Pendaftaran mahasiswa ke course
- **reviews** - Review per session
- **payments** - (jika implementasi terpisah)

### Relationships:
- User (1) → (N) Enrollments
- Course (1) → (N) Sessions
- Course (1) → (N) Enrollments
- Session (1) → (N) Reviews
- User (1) → (N) Reviews

---

## 🐛 Troubleshooting

### Backend Issues

**Error: Could not connect to MySQL**
- Pastikan MySQL service running
- Check username/password di application.properties
- Verify database sudah dibuat

**Error: Port 8080 already in use**
```bash
# Windows
netstat -ano | findstr :8080
taskkill /PID [PID] /F

# Change port di application.properties
server.port=8081
```

### Mobile Issues

**Error: Unable to connect to backend**
- Pastikan backend running
- Check BASE_URL di RetrofitClient
- Untuk emulator gunakan 10.0.2.2, bukan localhost
- Untuk device, pastikan satu network dengan PC

**Error: Gradle sync failed**
- Click "Sync Now" lagi
- File → Invalidate Caches → Restart
- Check internet connection

**App crash on launch**
- Check Logcat untuk error details
- Verify minimum SDK (API 24)
- Clear app data dan reinstall

---

## 📝 Catatan Pengembangan

### Yang Sudah Diimplementasikan:
✅ Full RESTful API (CRUD lengkap)  
✅ JWT Authentication & Authorization  
✅ Role-based access (MAHASISWA, TUTOR, ADMIN)  
✅ Native Android app dengan MVVM  
✅ Material Design 3 UI  
✅ Payment upload & verification  
✅ Review system dengan rating  
✅ Profile management  
✅ Error handling & validation  

### Possible Future Enhancements:
- Push notifications untuk payment verification
- Real-time chat tutor-mahasiswa
- Video streaming untuk sessions
- Payment gateway integration
- Admin dashboard web
- Export reports (PDF/Excel)

---

## 📄 License

Project ini dibuat untuk keperluan akademis Polstat STIS.

---

## 👨‍💻 Developer

Dikembangkan oleh [Harry Pentaleon Rumahorbo] - [222313112]  
Politeknik Statistika STIS  
Tahun 2026



**Status Project:** ✅ COMPLETE - Production Ready
