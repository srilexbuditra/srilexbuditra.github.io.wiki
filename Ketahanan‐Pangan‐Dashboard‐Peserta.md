# Dashboard Peserta

## 👤 Program Ketahanan Pangan

**Dashboard Peserta** merupakan area pribadi peserta setelah berhasil melakukan login ke sistem Program Ketahanan Pangan.

Dashboard digunakan untuk membantu peserta melihat informasi akun, status pendaftaran, status pemeriksaan data, serta informasi layanan yang tersedia.

---

## 🎯 Tujuan Dashboard

Dashboard Peserta digunakan untuk:

- Menampilkan ringkasan informasi peserta
- Menampilkan status pendaftaran
- Menampilkan status pemeriksaan data
- Menampilkan informasi akun
- Menampilkan tahapan proses peserta
- Memberikan akses ke informasi program
- Membantu peserta memahami tindakan berikutnya
- Menyediakan mekanisme logout

---

## 🧭 Alur Akses

Alur akses peserta:

**Login Berhasil → Session Aktif → Validasi Peserta → Dashboard Peserta → Akses Informasi → Logout**

Dashboard hanya dapat diakses oleh peserta yang memiliki sesi autentikasi yang valid.

---

## 🏠 Ringkasan Dashboard

Halaman utama Dashboard Peserta dapat menampilkan ringkasan informasi penting seperti:

- Status akun
- Status pendaftaran
- Status pemeriksaan data
- Tahap proses
- Informasi program
- Informasi peserta
- Informasi layanan yang tersedia

Informasi utama ditempatkan agar peserta dapat memahami kondisi akunnya tanpa harus membuka banyak halaman.

---

## 👤 Profil Peserta

Dashboard dapat menampilkan informasi profil peserta yang relevan.

Informasi dapat mencakup:

- Nama peserta
- Wilayah
- Informasi kontak terbatas
- Informasi pertanian
- Status pemohon
- Informasi akun

Data sensitif harus ditampilkan secara terbatas dan sesuai kebutuhan peserta.

---

## 📋 Status Pendaftaran

Dashboard dapat menampilkan status proses pendaftaran peserta.

Contoh informasi:

- Registrasi diterima
- Sedang diperiksa
- Membutuhkan pemeriksaan lanjutan
- Terverifikasi
- Tahap berikutnya tersedia

Status harus menggunakan bahasa yang jelas dan mudah dipahami.

---

## 🔎 Status Pemeriksaan Data

Bagian **Status Pemeriksaan Data** digunakan untuk membantu peserta mengetahui perkembangan pemeriksaan administrasi.

Informasi dapat mencakup:

- Status pemeriksaan
- Tahap verifikasi
- Keterangan proses
- Informasi tindakan berikutnya
- Waktu pembaruan jika tersedia

Tujuannya agar peserta tidak bingung mengenai posisi proses pendaftarannya.

---

## 📄 Informasi Dokumen

Dashboard dapat menampilkan status dokumen yang berkaitan dengan pendaftaran.

Contoh informasi:

- Dokumen telah diterima
- Dokumen sedang diperiksa
- Dokumen memerlukan tindakan
- Pemeriksaan dokumen selesai

Dokumen asli seperti KTP dan KK tidak ditampilkan secara publik.

---

## 🌱 Informasi Program

Dashboard dapat digunakan untuk menampilkan informasi yang relevan mengenai Program Ketahanan Pangan.

Informasi dapat mencakup:

- Tahap program
- Jenis layanan
- Informasi komoditas
- Informasi kebutuhan
- Pengumuman
- Petunjuk peserta

Informasi ditampilkan sesuai kebutuhan dan status masing-masing peserta.

---

## 🕒 Riwayat Proses

Jika tersedia, peserta dapat melihat perkembangan proses secara terstruktur.

Contoh alur:

**Registrasi → Pemeriksaan Data → Verifikasi → Aktivasi Akun → Layanan Peserta**

Riwayat membantu peserta memahami proses yang telah dilewati.

---

## ✅ Status Terverifikasi

Jika peserta telah memenuhi proses pemeriksaan, Dashboard dapat menampilkan status terverifikasi.

Status ini dapat digunakan sebagai indikator bahwa peserta telah menyelesaikan tahapan tertentu dalam sistem.

Informasi yang ditampilkan tetap harus mengikuti aturan program dan akses peserta.

---

## 🔐 Authentication & Session

Dashboard merupakan area terlindungi.

Sistem harus memastikan:

- Peserta sudah login
- Session masih valid
- Peserta hanya mengakses data miliknya
- Akses tidak sah ditolak
- Session dapat diakhiri melalui logout

Jika session tidak valid, peserta diarahkan kembali ke halaman Login / Aktivasi Akun.

---

## 🛡️ Access Control

Peserta tidak boleh memiliki akses ke fungsi administrator.

Pemisahan akses dilakukan antara:

### Peserta

Dapat melihat informasi dan layanan yang berkaitan dengan akun peserta sendiri.

### Administrator

Memiliki akses ke fungsi pengelolaan dan pemeriksaan data melalui Dashboard Admin.

Role dan permission harus dipisahkan dengan jelas.

---

## 🔐 Security & Privacy

Dashboard Peserta menangani informasi pribadi sehingga perlindungan data menjadi bagian penting.

Mekanisme yang dapat diterapkan:

- HTTPS
- Authentication
- Authorization
- Session validation
- Access control
- Secure API communication
- Input validation
- Security headers
- CORS policy
- Error handling

---

## 🚫 Informasi Sensitif

Dokumentasi publik tidak menampilkan:

- NIK peserta asli
- Nomor KK peserta asli
- Dokumen KTP / KK
- Password
- Session token
- API token
- API secret
- ADMIN_API_TOKEN
- Credential administrator
- Database credential

Untuk dokumentasi digunakan informasi umum atau data simulasi.

---

## 🔗 Integrasi Sistem

Dashboard Peserta dapat terhubung dengan:

**Participant Dashboard**
→ **Authentication / Session**
→ **Participant API**
→ **Registration Data**
→ **Verification Status**
→ **Document Status**
→ **Participant Services**

Data yang dikembalikan harus dibatasi berdasarkan identitas dan hak akses peserta.

---

## 📱 Responsive Design

Dashboard Peserta dikembangkan agar nyaman digunakan melalui:

- Smartphone
- Tablet
- Laptop
- Desktop

Fokus tampilan:

- Informasi utama mudah ditemukan
- Card / blok informasi tersusun rapi
- Navigasi jelas
- Status mudah dibaca
- Tombol tindakan mudah digunakan
- Layout responsive
- Tidak ada ruang kosong berlebihan

---

## 💡 User Experience

Saat membuka Dashboard, peserta sebaiknya langsung dapat memahami:

1. **Status akun**
2. **Status pendaftaran**
3. **Status pemeriksaan data**
4. **Informasi apa yang tersedia**
5. **Apakah ada tindakan yang harus dilakukan**

Dashboard harus mengutamakan informasi peserta, bukan istilah teknis internal.

---

## 🚪 Logout

Logout digunakan untuk mengakhiri sesi peserta secara aman.

Alur:

**Dashboard Peserta → Logout → Session Diakhiri → Kembali ke Login / Portal**

Logout penting terutama ketika peserta menggunakan perangkat bersama.

---

## 🛠 Development

Dashboard Peserta dikembangkan sebagai bagian dari Program Ketahanan Pangan.

**Srilex Buditra**  
Full Stack Developer — DIGITAL SOLUTION

🌐 https://srilexbuditra.work/

---

## 🔙 Navigasi Dokumentasi

[← Login / Aktivasi Akun](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Login%E2%80%90Aktivasi%E2%80%90Akun)

[← Cek Status Pendaftaran](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Cek%E2%80%90Status%E2%80%90Pendaftaran)

[← Pendaftaran Peserta](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Pendaftaran%E2%80%90Peserta)

[← Portal Peserta](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Portal%E2%80%90Peserta)

[→ Dashboard Admin](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Dashboard%E2%80%90Admin)

[← Program Ketahanan Pangan](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Program-Ketahanan-Pangan)

[← Projects](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Projects)

---

*Full Stack. Full Solution. Full Impact.*