# Dashboard Admin

## 🛠 Program Ketahanan Pangan

**Dashboard Admin** merupakan area khusus administrator untuk mengelola, memeriksa, dan memantau data peserta Program Ketahanan Pangan.

Dashboard ini tidak ditujukan untuk akses publik dan hanya dapat digunakan oleh administrator yang memiliki hak akses yang sesuai.

---

## 🎯 Tujuan Dashboard

Dashboard Admin digunakan untuk:

- Melihat daftar peserta
- Melihat detail pendaftaran
- Melakukan pencarian data
- Melakukan filter data
- Memeriksa status pendaftaran
- Memeriksa status pemeriksaan data
- Mendukung proses verifikasi
- Memeriksa referensi dokumen
- Memantau perkembangan registrasi
- Mendukung analisis administratif
- Mengelola informasi peserta secara terkontrol

---

## 🧭 Alur Akses Admin

Alur umum:

**Admin Login → Authentication → Authorization → Dashboard Admin → Kelola Data → Logout**

Dashboard hanya dapat diakses setelah sistem memastikan administrator memiliki akses yang sah.

---

## 📊 Ringkasan Dashboard

Halaman utama dapat menampilkan informasi penting seperti:

- Jumlah pendaftaran
- Data terbaru
- Status registrasi
- Status pemeriksaan
- Peserta yang perlu ditinjau
- Peserta terverifikasi
- Ringkasan wilayah
- Informasi komoditas
- Informasi kebutuhan program

Ringkasan membantu administrator memahami kondisi data tanpa membuka setiap peserta satu per satu.

---

## 👥 Daftar Peserta

Dashboard Admin menyediakan daftar pendaftaran peserta.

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

Data sensitif harus ditampilkan hanya jika benar-benar diperlukan untuk proses administrasi.

---

## 🔎 Pencarian & Filter

Administrator dapat menggunakan pencarian dan filter untuk menemukan data yang diperlukan.

Filter dapat mencakup:

- Nama peserta
- Registration ID
- Kabupaten
- Provinsi
- Status pemohon
- Komoditas
- Jenis pupuk
- Status registrasi
- Tahap
- Tanggal pendaftaran

Tujuannya adalah mempercepat proses pemeriksaan dan analisis data.

---

## 👤 Detail Peserta

Administrator dapat membuka detail peserta untuk melihat informasi pendaftaran secara lebih lengkap.

Informasi dapat mencakup:

### Identitas

- Nama
- NIK
- Nomor KK
- Nomor WhatsApp
- Email
- Alamat

### Wilayah

- Desa
- Kecamatan
- Kabupaten
- Provinsi

### Informasi Pertanian

- Status pemohon
- Kelompok tani
- Luas lahan
- Status lahan
- Komoditas
- Tahap
- Jenis pupuk
- Kebutuhan
- Keterangan

### Sistem

- Status registrasi
- Tanggal pendaftaran
- Referensi dokumen

Akses terhadap data pribadi harus dibatasi sesuai kebutuhan administrator.

---

## 📋 Status Pendaftaran

Dashboard dapat menampilkan status proses masing-masing peserta.

Contoh status dapat digunakan untuk membantu administrator memahami posisi data dalam workflow.

Status harus dikelola secara konsisten agar informasi yang dilihat administrator dan peserta tetap selaras.

---

## 🔍 Status Pemeriksaan Data

Bagian ini digunakan untuk membantu proses pemeriksaan administrasi.

Administrator dapat melihat:

- Status pemeriksaan
- Data yang perlu ditinjau
- Kelengkapan informasi
- Tahap verifikasi
- Informasi tindak lanjut
- Waktu pembaruan

Status pemeriksaan harus dibuat jelas agar tidak membingungkan administrator maupun peserta.

---

## ✅ Verifikasi Peserta

Proses verifikasi digunakan untuk menentukan apakah peserta telah memenuhi tahapan pemeriksaan yang diperlukan.

Alur umum:

**Registrasi → Pemeriksaan Data → Pemeriksaan Dokumen → Verifikasi → Status Peserta**

Hasil verifikasi kemudian dapat digunakan oleh sistem untuk menentukan layanan berikutnya yang tersedia bagi peserta.

---

## 📄 Pemeriksaan Dokumen

Dashboard Admin dapat menyediakan akses terkontrol untuk memeriksa dokumen peserta.

Dokumen dapat meliputi:

- KTP
- Kartu Keluarga

Akses dokumen hanya digunakan untuk kepentingan pemeriksaan administratif.

Dokumen tidak boleh dipublikasikan atau ditampilkan pada dokumentasi Wiki.

---

## 🔗 Admin API

Dashboard Admin berkomunikasi dengan backend melalui API yang terlindungi.

Contoh fungsi:

- Mengambil daftar pendaftaran
- Mengambil detail peserta
- Mengambil referensi dokumen
- Memproses data administratif
- Mengambil informasi status

Contoh struktur endpoint yang digunakan:

- `GET /registrations`
- `GET /registrations/{id}`
- `GET /documents/{registrationId}/{documentType}`

Credential dan token autentikasi tidak boleh ditampilkan pada dokumentasi publik.

---

## 🔐 Authentication

Administrator harus melalui proses autentikasi sebelum mendapatkan akses.

Sistem dapat memeriksa:

- Credential / access token
- Validitas autentikasi
- Hak administrator
- Request yang diizinkan
- Session / authorization state

Jika autentikasi tidak valid, sistem harus menolak akses.

---

## 🛡 Authorization & Access Control

Authentication memastikan siapa yang mengakses sistem.

Authorization memastikan apa yang boleh dilakukan oleh administrator tersebut.

Akses Dashboard Admin harus dipisahkan dari akses peserta.

**Participant Access ≠ Administrator Access**

---

## 🚫 Informasi Sensitif

Dokumentasi publik tidak boleh menampilkan:

- ADMIN_API_TOKEN
- Password administrator
- API secret
- Private key
- Database credential
- Session token
- Authorization token
- NIK peserta asli
- Nomor KK peserta asli
- Dokumen KTP / KK asli
- Credential internal

Untuk dokumentasi dan testing digunakan data simulasi.

---

## 🛡 Security

Dashboard Admin memerlukan perlindungan lebih ketat karena memiliki akses terhadap data administratif.

Mekanisme yang dapat diterapkan:

- HTTPS
- Authentication
- Authorization
- Access control
- Input validation
- Request validation
- Rate limiting
- Security headers
- CORS policy
- Error handling
- Secret management
- Restricted document access
- No-store response untuk data sensitif

---

## 🔗 Integrasi Sistem

Dashboard Admin dapat terhubung dengan:

**Admin Dashboard → Admin Authentication → Admin API → Registration Data → Verification Data → Document Service → Administrative Services**

Setiap request harus melalui mekanisme akses yang sesuai.

---

## 📱 Responsive Design

Dashboard Admin dikembangkan agar dapat digunakan melalui:

- Desktop
- Laptop
- Tablet
- Smartphone

Tampilan desktop dan laptop dapat menjadi area kerja utama karena tabel dan data administratif membutuhkan ruang yang lebih besar.

Fokus tampilan:

- Tabel mudah dibaca
- Detail data terstruktur
- Filter mudah digunakan
- Status mudah dikenali
- Navigasi jelas
- Tidak ada blok kosong berlebihan
- Tetap usable pada perangkat mobile

---

## 💡 Admin Experience

Administrator sebaiknya dapat memahami dengan cepat:

1. Berapa data yang masuk
2. Data mana yang perlu diperiksa
3. Status masing-masing peserta
4. Dokumen mana yang perlu ditinjau
5. Apa tindakan berikutnya
6. Apakah terdapat masalah pada data

Dashboard harus membantu pekerjaan administratif, bukan menambah kerumitan.

---

## 🚪 Logout Admin

Logout digunakan untuk mengakhiri akses administrator secara aman.

Alur:

**Dashboard Admin → Logout → Authorization / Session Diakhiri → Kembali ke Login Admin**

Logout harus tersedia dengan jelas terutama jika dashboard digunakan pada perangkat bersama.

---

## 🛠 Development

Dashboard Admin dikembangkan sebagai bagian dari Program Ketahanan Pangan.

**Srilex Buditra**  
Full Stack Developer — DIGITAL SOLUTION

🌐 https://srilexbuditra.work/

---

## 🔙 Navigasi Dokumentasi

[← Dashboard Peserta](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Dashboard%E2%80%90Peserta)

[← Login / Aktivasi Akun](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Login%E2%80%90Aktivasi%E2%80%90Akun)

[← Cek Status Pendaftaran](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Cek%E2%80%90Status%E2%80%90Pendaftaran)

[← Pendaftaran Peserta](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Pendaftaran%E2%80%90Peserta)

[← Portal Peserta](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Portal%E2%80%90Peserta)

[→ API Documentation](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90API%E2%80%90Documentation)

[← Program Ketahanan Pangan](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Program-Ketahanan-Pangan)

[← Projects](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Projects)

---

*Full Stack. Full Solution. Full Impact.*