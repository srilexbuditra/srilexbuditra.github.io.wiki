# API Documentation

## 🔗 Program Ketahanan Pangan

Dokumentasi ini menjelaskan struktur komunikasi API yang digunakan dalam sistem **Program Ketahanan Pangan**.

API digunakan untuk menghubungkan frontend, data registrasi, layanan peserta, dashboard administrator, dokumen, serta proses verifikasi.

> Dokumentasi publik hanya menampilkan struktur umum dan endpoint yang aman untuk diketahui. Token, secret, credential, dan data pribadi peserta tidak ditampilkan.

---

## 🎯 Tujuan API

API digunakan untuk:

- Mengirim data registrasi peserta
- Mengambil data peserta sesuai hak akses
- Memeriksa status pendaftaran
- Mendukung aktivasi dan akses akun
- Mengambil daftar peserta untuk administrator
- Mengambil detail peserta
- Mengakses referensi dokumen secara terkontrol
- Mendukung proses verifikasi
- Menghubungkan frontend dengan backend
- Menjaga pemisahan akses peserta dan administrator

---

## 🧭 Arsitektur Umum

Alur komunikasi sistem:

**Frontend → API → Validation → Authorization → Data / Service → Response**

Untuk area administrator:

**Admin Dashboard → Admin Authentication → Admin API → Registration Data / Document Service → Response**

---

## 🌐 API Health Check

Endpoint health check digunakan untuk memastikan layanan API tersedia.

- Method: `GET`
- Path: `/`

Respons digunakan untuk memastikan service dalam kondisi siap menerima request.

---

## 📝 Registration API

Registration API digunakan oleh formulir pendaftaran peserta.

Fungsi utama:

- Menerima data pendaftaran
- Memvalidasi input
- Mengelola referensi dokumen
- Menyimpan data registrasi
- Mengembalikan informasi hasil registrasi

Alur:

**Registration Frontend → Validation → Registration API → Data Storage → Response**

Data yang dikirim dapat mencakup informasi peserta, wilayah, pertanian, kebutuhan program, dan referensi dokumen.

---

## 🔎 Status / Verification API

Layanan status digunakan untuk membantu peserta mengetahui perkembangan proses pendaftaran.

Fungsi dapat mencakup:

- Mencari data registrasi
- Memeriksa status proses
- Mengambil status pemeriksaan
- Mengembalikan informasi yang relevan kepada peserta
- Menentukan tahapan berikutnya

Respons publik harus dibatasi agar tidak mengekspos data pribadi yang tidak diperlukan.

---

## 🔐 Account / Authentication API

API akun digunakan untuk mendukung proses aktivasi dan login peserta.

Fungsi dapat mencakup:

- Validasi peserta
- Pemeriksaan status akun
- Aktivasi akun
- Authentication
- Session / authorization state
- Akses menuju Dashboard Peserta

Credential dan token autentikasi tidak boleh ditampilkan dalam dokumentasi publik.

---

## 🛠 Admin API

Admin API digunakan oleh Dashboard Admin dan memerlukan akses yang terkontrol.

Endpoint yang digunakan antara lain:

- `GET /registrations`
- `GET /registrations/{id}`
- `GET /documents/{registrationId}/{documentType}`

### GET /registrations

Digunakan untuk mengambil daftar pendaftaran peserta.

Informasi ringkas dapat mencakup:

- ID
- Registration ID
- Nama
- Kabupaten
- Provinsi
- Status pemohon
- Komoditas
- Jenis pupuk
- Kebutuhan
- Status
- Tanggal pendaftaran

### GET /registrations/{id}

Digunakan untuk mengambil detail satu pendaftaran.

Detail dapat mencakup:

- Profil peserta
- Wilayah
- Informasi pertanian
- Status registrasi
- Status pemeriksaan
- Referensi dokumen
- Waktu pendaftaran

### GET /documents/{registrationId}/{documentType}

Digunakan untuk mengambil dokumen peserta secara terkontrol.

`documentType` digunakan untuk menentukan jenis dokumen yang diminta, misalnya KTP atau KK.

Akses dokumen hanya boleh diberikan kepada pihak yang memiliki hak akses.

---

## 🔑 Authorization

Endpoint administrator menggunakan mekanisme authorization.

Format umum request:

- Header: `Authorization`
- Scheme: `Bearer`
- Value: token administrator yang valid

Token asli **tidak boleh** ditulis di GitHub Wiki, repository publik, screenshot, atau dokumentasi.

Gunakan placeholder ketika memberi contoh, misalnya:

`Authorization: Bearer <ADMIN_TOKEN>`

---

## ✅ Request Validation

Setiap request harus divalidasi sebelum diproses.

Validasi dapat mencakup:

- HTTP method
- Content type
- Field wajib
- Format data
- Panjang data
- Identifier
- Authorization
- Jenis dokumen
- Input sanitization

Request yang tidak valid harus menghasilkan respons yang aman dan konsisten.

---

## 📤 Response Structure

Respons API menggunakan format data terstruktur.

Respons dapat memuat:

- Status request
- Data
- Message
- Error code
- Pagination metadata
- Timestamp jika diperlukan

Respons tidak boleh membocorkan stack trace, secret, credential, atau detail internal yang tidak diperlukan.

---

## ⚠️ Error Handling

API harus menangani error secara konsisten.

Contoh kategori respons:

- `200` — Request berhasil
- `400` — Request tidak valid
- `401` — Authentication tidak valid
- `403` — Akses ditolak
- `404` — Data / endpoint tidak ditemukan
- `405` — Method tidak diizinkan
- `429` — Terlalu banyak request
- `500` — Kesalahan internal

Pesan error publik harus tetap aman dan mudah dipahami.

---

## 🌍 CORS

API membatasi origin yang diizinkan untuk mengurangi akses dari sumber yang tidak sah.

Konfigurasi CORS dapat mencakup:

- Allowed origins
- Allowed methods
- Allowed headers
- Credentials policy
- Preflight handling

Origin produksi harus dibatasi hanya ke domain yang memang membutuhkan akses.

---

## 🛡 Rate Limiting

Rate limiting digunakan untuk membantu melindungi endpoint dari penyalahgunaan.

Dapat diterapkan pada:

- Registrasi
- Cek status
- Login / aktivasi
- Admin API
- Endpoint dokumen

Respons rate limit harus konsisten dan tidak membocorkan detail internal sistem.

---

## 🔒 Security Headers & Cache Policy

API dapat menerapkan mekanisme seperti:

- HTTPS
- Security headers
- `Cache-Control: no-store` untuk data sensitif
- Content Security Policy pada frontend
- Controlled CORS
- Input validation
- Authorization
- Rate limiting
- Secret management

---

## 📄 Document Access

Akses dokumen merupakan fungsi sensitif.

Prinsip utama:

- Hanya administrator yang sah dapat mengakses dokumen
- Identifier request harus divalidasi
- Jenis dokumen harus dibatasi
- Respons dokumen tidak boleh dicache secara publik
- URL atau object key internal tidak dipublikasikan tanpa kebutuhan

---

## 🚫 Informasi Sensitif

Dokumentasi publik tidak boleh menampilkan:

- ADMIN_API_TOKEN
- API secret
- Password
- Session token
- Authorization token asli
- Private key
- Database credential
- Object storage credential
- NIK peserta asli
- Nomor KK peserta asli
- Dokumen KTP / KK
- Nomor WhatsApp pribadi
- Email pribadi

Untuk contoh dokumentasi gunakan placeholder atau data simulasi.

---

## 📊 Access Separation

Akses peserta dan administrator harus dipisahkan.

### Participant

Dapat mengakses layanan yang berkaitan dengan akun dan data miliknya sendiri.

### Administrator

Dapat mengakses fungsi pengelolaan sesuai hak administrator.

**Participant Access ≠ Administrator Access**

---

## 🔄 API Development Flow

Alur pengembangan API:

**Requirement → Endpoint Design → Validation → Business Logic → Security → Testing → Deployment → Monitoring → Improvement**

Perubahan endpoint sebaiknya didokumentasikan agar frontend dan backend tetap sinkron.

---

## 📚 Dokumentasi Berikutnya

Dokumentasi teknis berikutnya dapat mencakup:

- Data Structure
- Document Management
- Security
- Deployment
- Development Notes
- Changelog

---

## 🛠 Development

API Program Ketahanan Pangan dikembangkan sebagai bagian dari sistem end-to-end.

**Srilex Buditra**  
Full Stack Developer — DIGITAL SOLUTION

🌐 https://srilexbuditra.work/

---

## 🔙 Navigasi Dokumentasi

[← Dashboard Admin](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Dashboard%E2%80%90Admin)

[→ Data Structure](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Data%E2%80%90Structure)

[→ Document Management](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Document%E2%80%90Management)

[→ Security](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Security)

[→ Deployment](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Deployment)

[← Program Ketahanan Pangan](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Program-Ketahanan-Pangan)

[← Projects](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Projects)

---

*Full Stack. Full Solution. Full Impact.*