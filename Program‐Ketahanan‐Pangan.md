# Program Ketahanan Pangan

## 🌾 Project Overview

**Program Ketahanan Pangan** adalah sistem digital yang dikembangkan untuk mendukung proses pendaftaran, pemeriksaan status, aktivasi akun, pengelolaan peserta, verifikasi data, serta administrasi program secara terstruktur.

Project ini menjadi salah satu implementasi pengembangan sistem end-to-end oleh **Srilex Buditra**.

> **Digital system for registration, verification, participant access, and program management.**

---

## 🎯 Tujuan Sistem

Sistem dikembangkan untuk membantu:

- Pendaftaran peserta secara online
- Pengumpulan data peserta
- Pemeriksaan status pendaftaran
- Verifikasi data
- Aktivasi akun peserta
- Akses Portal Peserta
- Pengelolaan Dashboard Peserta
- Pengelolaan Dashboard Admin
- Pengelolaan dokumen
- Integrasi frontend, API, dan database
- Meningkatkan keteraturan proses administrasi

---

## 🧭 Alur Utama Peserta

Alur penggunaan sistem:

**Portal Peserta → Pendaftaran Peserta → Pengisian Formulir → Pengiriman Data & Dokumen → Pemeriksaan / Verifikasi → Cek Status Pendaftaran → Login / Aktivasi Akun → Dashboard Peserta**

---

## 🌐 Portal Peserta

Portal Peserta berfungsi sebagai titik awal untuk mengakses layanan Program Ketahanan Pangan.

🔗 https://s.id/portal_tani

Melalui portal, peserta dapat mengakses:

- Pendaftaran Peserta
- Cek Status Pendaftaran
- Login / Aktivasi Akun
- Informasi layanan peserta

---

## 📝 Pendaftaran Peserta

Halaman pendaftaran digunakan untuk mengumpulkan informasi peserta.

🔗 https://s.id/daftar_tani

Data pendaftaran dapat mencakup:

- Nama peserta
- NIK
- Nomor Kartu Keluarga
- Nomor WhatsApp
- Email
- Alamat
- Desa
- Kecamatan
- Kabupaten
- Provinsi
- Status pemohon
- Kelompok tani
- Luas lahan
- Status lahan
- Komoditas
- Tahap
- Jenis pupuk
- Kebutuhan pupuk
- Keterangan

---

## 📄 Document Upload

Sistem pendaftaran mendukung dokumen pendukung peserta.

Dokumen dapat meliputi:

- KTP
- Kartu Keluarga

Fitur pengelolaan upload mencakup:

- Pemilihan file
- Preview file
- Validasi format
- Validasi ukuran
- Indikator upload
- Penyimpanan referensi dokumen

Dokumen pribadi tidak ditampilkan dalam dokumentasi publik.

---

## 🔎 Cek Status Pendaftaran

Peserta dapat melakukan pemeriksaan status pendaftaran melalui:

🔗 https://s.id/validasi_tani

Fungsi utama:

- Mencari data pendaftaran
- Memeriksa status proses
- Menampilkan informasi yang relevan kepada peserta
- Membantu peserta mengetahui tahap selanjutnya

---

## 🔐 Login / Aktivasi Akun

Peserta dapat melakukan login atau aktivasi akun melalui:

🔗 https://s.id/akun_tani

Fungsi dapat mencakup:

- Aktivasi akun
- Login peserta
- Validasi akses
- Session management
- Akses menuju Dashboard Peserta

---

## 👤 Dashboard Peserta

Dashboard Peserta digunakan sebagai area pribadi peserta setelah berhasil mengakses akun.

Fitur dapat mencakup:

- Ringkasan profil
- Status pendaftaran
- Status pemeriksaan data
- Informasi program
- Informasi dokumen
- Riwayat proses
- Informasi akun
- Logout

---

## 🛠️ Dashboard Admin

Dashboard Admin digunakan untuk membantu proses pengelolaan dan pemeriksaan data peserta.

Fungsi dapat mencakup:

- Daftar peserta
- Detail peserta
- Pencarian
- Filtering
- Pemeriksaan data
- Status registrasi
- Status verifikasi
- Pemeriksaan dokumen
- Pengelolaan informasi peserta
- Analisis data

Akses administrator bersifat terbatas dan dilindungi autentikasi.

---

## 🔗 API Integration

Frontend berkomunikasi dengan backend melalui API.

Contoh fungsi API:

- Registrasi peserta
- Pengambilan daftar peserta
- Pengambilan detail peserta
- Pemeriksaan status
- Pengambilan dokumen
- Authentication
- Authorization
- Data validation

Dokumentasi publik tidak menyimpan token, secret, atau credential administrator.

---

## 🗄️ Data Management

Data peserta dikelola secara terstruktur untuk mendukung proses administrasi.

Area pengelolaan data mencakup:

- Participant Data
- Registration Data
- Agricultural Information
- Application Status
- Verification Status
- Document Reference
- Created / Updated Information

Prinsip utama:

**Validation · Integrity · Privacy · Controlled Access**

---

## 🔐 Security & Privacy

Keamanan dan privasi menjadi bagian penting dalam pengembangan sistem.

Beberapa mekanisme yang digunakan atau diperhatikan:

- HTTPS
- Authentication
- Authorization
- Input Validation
- CORS
- Content Security Policy
- Rate Limiting
- Access Control
- Security Headers
- Secret Management
- Restricted Admin Access

---

## 🚫 Sensitive Information

Dokumentasi publik tidak boleh menampilkan:

- NIK peserta asli
- Nomor KK peserta asli
- KTP
- Kartu Keluarga
- Nomor WhatsApp pribadi
- Email pribadi
- Password
- API Token
- ADMIN_API_TOKEN
- API Secret
- Private Key
- Database Credential
- Credential administrator

Untuk dokumentasi dan pengujian digunakan **data simulasi**.

---

## ☁️ Infrastructure

Sistem dikembangkan dengan pendekatan web dan cloud infrastructure.

Area teknologi dapat mencakup:

- GitHub
- GitHub Pages
- Cloudflare
- Cloudflare Workers
- REST API
- DNS
- CDN
- SSL/TLS
- Security Rules
- Object / Document Storage
- Responsive Frontend

---

## 📱 Responsive Design

Portal dan dashboard dikembangkan agar dapat digunakan melalui:

- Desktop
- Laptop
- Tablet
- Smartphone

Fokus pengembangan:

- Layout responsive
- Navigasi jelas
- Keterbacaan
- Kemudahan penggunaan
- Konsistensi tampilan
- Performance

---

## 🤝 Identitas & Dukungan

Project Program Ketahanan Pangan melibatkan identitas dan dukungan yang ditempatkan sesuai kebutuhan sistem.

### Super Tani Indonesia
Mitra / komunitas.

### AY Group Agro Indonesia
Identitas pendukung program.

### Dukungan Teknologi

**Srilex Buditra**  
Full Stack Developer — DIGITAL SOLUTION

---

## 🧩 System Modules

Struktur modul utama:

**Portal**
→ **Registration**
→ **Status Verification**
→ **Account Activation**
→ **Participant Dashboard**
→ **Admin Dashboard**
→ **API**
→ **Data Management**
→ **Document Management**
→ **Security**

Masing-masing modul dapat memiliki dokumentasi Wiki tersendiri.

---

## 📚 Dokumentasi Berikutnya

Dokumentasi project akan dikembangkan secara bertahap menjadi:

- Program Overview
- Portal Peserta
- Registration System
- Status Verification
- Account Activation
- Dashboard Peserta
- Dashboard Admin
- API Documentation
- Data Structure
- Document Management
- Security
- Deployment
- Development Notes
- Changelog

---

## 🚀 Development Principle

Sistem dikembangkan dengan prinsip:

**Useful · Responsive · Secure · Structured · Maintainable · Scalable**

> **Teknologi digunakan untuk membuat proses menjadi lebih terstruktur, mudah digunakan, dan dapat dikembangkan.**

---

## 🌐 Project Access

**Portal Peserta**  
https://s.id/portal_tani

**Pendaftaran Peserta**  
https://s.id/daftar_tani

**Cek Status Pendaftaran**  
https://s.id/validasi_tani

**Login / Aktivasi Akun**  
https://s.id/akun_tani

---

## 👨‍💻 Development

**Srilex Buditra**  
Full Stack Developer — DIGITAL SOLUTION

🌐 https://srilexbuditra.work/

---

[← Kembali ke Projects](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Projects)

*Full Stack. Full Solution. Full Impact.*