# Login / Aktivasi Akun

## 🔐 Program Ketahanan Pangan

**Login / Aktivasi Akun** merupakan layanan yang digunakan peserta untuk mengaktifkan akun, melakukan autentikasi, dan memperoleh akses ke layanan peserta setelah proses pendaftaran dan pemeriksaan status.

🔗 **Akses Login / Aktivasi Akun:**  
https://s.id/akun_tani

---

## 🎯 Tujuan Layanan

Layanan Login / Aktivasi Akun digunakan untuk:

- Menghubungkan data pendaftaran dengan akun peserta
- Memfasilitasi proses aktivasi akun
- Melakukan autentikasi peserta
- Memvalidasi hak akses
- Membentuk sesi pengguna
- Mengarahkan peserta ke Dashboard Peserta
- Melindungi area yang hanya boleh diakses oleh peserta yang sah

---

## 🧭 Alur Utama

Alur peserta:

**Cek Status Pendaftaran → Login / Aktivasi Akun → Validasi Data → Aktivasi / Autentikasi → Session → Dashboard Peserta**

Peserta diarahkan mengikuti proses sesuai status akun dan informasi yang diberikan sistem.

---

## 🟢 Aktivasi Akun

Aktivasi akun digunakan ketika peserta perlu mengaktifkan akses sebelum dapat masuk ke Dashboard Peserta.

Proses secara umum dapat mencakup:

**Identifikasi Peserta → Validasi Data → Pemeriksaan Kelayakan Akses → Pembuatan / Aktivasi Akun → Konfirmasi → Login**

Aktivasi harus dilakukan melalui data dan mekanisme yang ditentukan oleh sistem.

---

## 🔑 Login Peserta

Peserta yang sudah memiliki akun aktif dapat menggunakan proses login untuk mengakses layanan pribadi.

Proses login secara umum:

**Input Login → Validasi → Authentication → Session → Redirect → Dashboard Peserta**

Jika autentikasi gagal, sistem memberikan informasi yang jelas tanpa mengekspos detail internal keamanan.

---

## 👤 Validasi Peserta

Sistem melakukan pemeriksaan untuk memastikan akun yang digunakan sesuai dengan data peserta.

Validasi dapat mencakup:

- Keberadaan data peserta
- Status pendaftaran
- Status pemeriksaan
- Status akun
- Informasi autentikasi
- Hak akses peserta

Informasi sensitif tidak ditampilkan secara terbuka selama proses validasi.

---

## ✅ Status Akun Aktif

Jika akun sudah aktif dan autentikasi berhasil, peserta dapat diarahkan ke:

**Login Berhasil → Session Aktif → Dashboard Peserta**

Dashboard hanya menampilkan informasi yang relevan dengan peserta tersebut.

---

## 🟡 Akun Belum Aktif

Jika akun belum aktif, sistem dapat memberikan informasi mengenai tindakan yang harus dilakukan.

Peserta dapat diarahkan untuk:

- Memastikan proses pendaftaran telah selesai
- Memeriksa status pendaftaran
- Melengkapi proses aktivasi
- Mengikuti instruksi yang diberikan sistem

🔗 **Cek Status Pendaftaran:**  
https://s.id/validasi_tani

---

## ⚠️ Login Gagal

Jika proses login gagal, sistem harus memberikan respons yang mudah dipahami.

Kemungkinan respons dapat mencakup:

- Data login tidak sesuai
- Akun belum aktif
- Informasi belum lengkap
- Session tidak valid
- Permintaan tidak dapat diproses

Pesan kesalahan tidak boleh mengungkap credential, token, ataupun detail internal sistem.

---

## 🎫 Session Management

Setelah autentikasi berhasil, sistem dapat membentuk session untuk mempertahankan status login peserta.

Session digunakan untuk:

- Menentukan apakah peserta sudah login
- Menjaga akses selama sesi aktif
- Membatasi halaman yang membutuhkan autentikasi
- Menghubungkan peserta dengan data akun
- Mendukung proses logout

Session harus dikelola dengan aman dan memiliki batas akses yang sesuai.

---

## 🚪 Logout

Logout digunakan untuk mengakhiri sesi peserta.

Alur umum:

**Dashboard Peserta → Logout → Session Dihapus / Diakhiri → Kembali ke Halaman Login atau Portal**

Peserta disarankan melakukan logout setelah selesai menggunakan layanan, terutama pada perangkat bersama.

---

## 🛡️ Authentication & Authorization

Dua mekanisme utama:

### Authentication

Memastikan **siapa pengguna yang sedang mengakses sistem**.

### Authorization

Memastikan **fitur dan data apa yang boleh diakses oleh pengguna tersebut**.

Peserta dan administrator memiliki ruang akses yang berbeda.

---

## 🔐 Security & Privacy

Halaman login merupakan bagian sensitif sehingga keamanan harus menjadi perhatian utama.

Mekanisme yang dapat diterapkan meliputi:

- HTTPS
- Input validation
- Secure authentication
- Controlled session
- Access control
- Rate limiting
- Security headers
- Error handling
- CORS policy
- Secret management
- Logout mechanism

---

## 🚫 Informasi Sensitif

Dokumentasi publik tidak boleh menampilkan:

- Password peserta
- Password administrator
- Token autentikasi
- Session token
- API secret
- ADMIN_API_TOKEN
- Private key
- Database credential
- Credential internal
- Data autentikasi peserta asli

Untuk dokumentasi digunakan informasi umum atau data simulasi.

---

## 🔗 Integrasi Sistem

Layanan Login / Aktivasi Akun dapat terhubung dengan:

**Account Frontend**
→ **Authentication API**
→ **Participant Data**
→ **Account Status**
→ **Session**
→ **Participant Dashboard**

Integrasi dilakukan dengan tetap menjaga batas akses antar bagian sistem.

---

## 📱 Responsive Design

Halaman Login / Aktivasi Akun dikembangkan agar dapat digunakan melalui:

- Smartphone
- Tablet
- Laptop
- Desktop

Fokus tampilan:

- Form sederhana
- Input mudah digunakan
- Tombol tindakan jelas
- Pesan status mudah dipahami
- Navigasi tidak membingungkan
- Layout responsive

---

## 💡 User Experience

Setelah membuka halaman ini, peserta harus dapat memahami:

1. Apakah akun perlu diaktifkan
2. Bagaimana cara melakukan login
3. Apa yang harus dilakukan jika akses belum tersedia
4. Ke mana peserta diarahkan setelah login berhasil

Tujuannya adalah mengurangi kebingungan dan membuat alur penggunaan sistem tetap jelas.

---

## 👤 Menuju Dashboard Peserta

Setelah login berhasil:

**Authentication Berhasil → Session Aktif → Dashboard Peserta**

Dashboard Peserta menjadi area pribadi untuk melihat informasi dan layanan yang tersedia bagi peserta.

Dokumentasi Dashboard Peserta akan dibuat pada halaman Wiki tersendiri.

---

## 🛠 Development

Layanan Login / Aktivasi Akun dikembangkan sebagai bagian dari Program Ketahanan Pangan.

**Srilex Buditra**  
Full Stack Developer — DIGITAL SOLUTION

🌐 https://srilexbuditra.work/

---

## 🔙 Navigasi Dokumentasi

[← Cek Status Pendaftaran](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Cek%E2%80%90Status%E2%80%90Pendaftaran)

[← Pendaftaran Peserta](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Pendaftaran%E2%80%90Peserta)

[← Portal Peserta](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Portal%E2%80%90Peserta)

[→ Dashboard Peserta](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Ketahanan%E2%80%90Pangan%E2%80%90Dashboard%E2%80%90Peserta)

[← Program Ketahanan Pangan](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Program-Ketahanan-Pangan)

[← Projects](https://github.com/srilexbuditra/srilexbuditra.github.io/wiki/Projects)

---

*Full Stack. Full Solution. Full Impact.*