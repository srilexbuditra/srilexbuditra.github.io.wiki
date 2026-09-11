# Cek Status Pendaftaran

## 🌾 Program Ketahanan Pangan

**Cek Status Pendaftaran** merupakan layanan yang digunakan peserta untuk mengetahui perkembangan proses pendaftaran setelah data berhasil dikirim.

🔗 **Akses Cek Status:**  
https://s.id/validasi_tani

---

## 🎯 Tujuan Layanan

Layanan Cek Status Pendaftaran digunakan untuk:

- Memeriksa keberadaan data pendaftaran
- Menampilkan status proses peserta
- Memberikan informasi tahap pemeriksaan
- Membantu peserta memahami langkah berikutnya
- Mengurangi kebutuhan pemeriksaan secara manual
- Menghubungkan proses pendaftaran dengan aktivasi akun

---

## 🧭 Alur Pemeriksaan Status

Alur peserta:

**Pendaftaran Berhasil → Buka Cek Status → Masukkan Data Identifikasi → Sistem Mencari Data → Status Ditampilkan → Ikuti Langkah Berikutnya**

Status yang ditampilkan harus mudah dipahami oleh peserta.

---

## 🔎 Pencarian Data

Peserta menggunakan informasi yang sesuai untuk mencari data pendaftaran.

Sistem kemudian melakukan proses:

**Input Peserta → Validasi → Status API → Pencarian Data → Response → Tampilan Status**

Informasi pencarian harus dibatasi agar tidak mengekspos data pribadi peserta secara berlebihan.

---

## 📋 Informasi Status

Halaman dapat menampilkan informasi yang relevan seperti:

- Status pendaftaran
- Status pemeriksaan data
- Tahap proses
- Informasi verifikasi
- Informasi tindakan berikutnya
- Informasi aktivasi akun jika tersedia

Peserta tidak perlu melihat data internal administrator yang tidak relevan.

---

## 🟡 Status Dalam Proses

Jika data masih diperiksa, sistem dapat memberikan informasi bahwa pendaftaran sedang diproses.

Peserta diarahkan untuk:

- Menunggu proses pemeriksaan
- Memeriksa kembali status secara berkala
- Memastikan informasi pendaftaran telah benar
- Mengikuti petunjuk yang ditampilkan sistem

---

## ✅ Status Terverifikasi

Jika data telah memenuhi proses pemeriksaan, peserta dapat memperoleh informasi bahwa tahapan berikutnya sudah tersedia.

Tahapan dapat berlanjut ke:

**Status Terverifikasi → Aktivasi / Login Akun → Dashboard Peserta**

🔗 https://s.id/akun_tani

---

## ⚠️ Data Belum Ditemukan

Jika data tidak ditemukan, sistem harus menampilkan informasi yang jelas dan tidak membingungkan.

Kemungkinan yang dapat diperiksa:

- Data pencarian belum sesuai
- Pendaftaran belum tersimpan
- Terdapat kesalahan penulisan
- Proses sistem masih berlangsung

Peserta dapat diarahkan kembali ke halaman pendaftaran apabila diperlukan.

🔗 https://s.id/daftar_tani

---

## 🔄 Status Pemeriksaan Data

Status pemeriksaan membantu peserta memahami posisi pendaftarannya dalam proses administrasi.

Alur umum:

**Registrasi → Pemeriksaan Data → Verifikasi → Status Peserta → Aktivasi Akun**

Status harus disampaikan dengan bahasa yang sederhana dan mudah dipahami.

---

## 🔐 Security & Privacy

Halaman cek status merupakan layanan publik sehingga perlindungan data harus diperhatikan.

Informasi yang tidak boleh ditampilkan secara terbuka:

- NIK lengkap
- Nomor KK lengkap
- Dokumen KTP / KK
- Password
- Token
- Credential administrator
- Data internal sistem
- Informasi pribadi yang tidak diperlukan

Data yang ditampilkan kepada peserta harus dibatasi sesuai kebutuhan layanan.

---

## 🛡️ Validasi & Access Control

Sistem dapat menerapkan mekanisme seperti:

- Input validation
- Request validation
- Rate limiting
- Controlled response
- Error handling
- Security headers
- API access control

Tujuannya adalah mengurangi penyalahgunaan layanan dan menjaga keamanan data peserta.

---

## 🔗 Integrasi Sistem

Layanan Cek Status dapat terhubung dengan:

**Status Frontend**
→ **Status API**
→ **Registration Data**
→ **Verification Data**
→ **Participant Account System**

Hasil pemeriksaan kemudian diterjemahkan menjadi informasi yang mudah dipahami peserta.

---

## 📱 Responsive Design

Halaman dirancang agar dapat digunakan melalui:

- Smartphone
- Tablet
- Laptop
- Desktop

Fokus utama:

- Form pencarian sederhana
- Tombol tindakan mudah ditemukan
- Status mudah dibaca
- Informasi tahap berikutnya jelas
- Tampilan tetap rapi pada perangkat mobile

---

## 💡 User Experience

Peserta sebaiknya langsung memahami tiga hal setelah melakukan pencarian:

1. **Apakah data ditemukan**
2. **Apa status pendaftarannya**
3. **Apa yang harus dilakukan berikutnya**

Informasi teknis internal tidak perlu ditampilkan kepada peserta.

---

## 🛠 Development

Layanan Cek Status dikembangkan sebagai bagian dari Program Ketahanan Pangan.

**Srilex Buditra**  
Full Stack Developer — DIGITAL SOLUTION

🌐 https://srilexbuditra.work/

---

## 🔙 Navigasi Dokumentasi

[← Pendaftaran Peserta](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Pendaftaran%E2%80%90Peserta)

[← Portal Peserta](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Portal%E2%80%90Peserta)

[→ Login / Aktivasi Akun](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Login%E2%80%90Aktivasi%E2%80%90Akun)

[→ Dashboard Peserta](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Dashboard%E2%80%90Peserta)

[← Program Ketahanan Pangan](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Program-Ketahanan-Pangan)

[← Projects](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Projects)

---

*Full Stack. Full Solution. Full Impact.*