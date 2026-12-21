# BAB 4
# OWASP TOP 10:2025 DAN PEMETAAN KE CWE

## 4.1 Catatan Lingkungan
- **Target:** OWASP Juice Shop (`http://localhost:3000`, Docker `bkimminich/juice-shop`)
- **Alat Pengamatan:** Browser DevTools (Network, Application, Sources) & OWASP ZAP (History pasif)
- **Tanggal Praktikum:** *(isi sesuai tanggal pengerjaan Anda)*
- **Ketersediaan Score Board:** Tersedia pada rute `/#/score-board` (hanya diamati deskripsi kategorinya secara pasif, tidak dikerjakan).

---

## 4.2 Vulnerability Checklist (Lampiran A)
Melanjutkan ID dari Bab 2 (terakhir `R-10`), berikut daftar pemeriksaan pasif mencakup seluruh kategori **A01** sampai **A10** OWASP Top 10:2025:

| ID | Aset | Kategori | Label Juice Shop | CWE | Status | Bukti |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| R-11 | A-02 | A01 Broken Access Control | Broken Access Control | CWE-639 | Hipotesis | Pola ID keranjang berurutan (`/rest/basket/1`, `/rest/basket/2`) terlihat pada tab Network DevTools |
| R-12 | A-05 | A02 Security Misconfiguration | Security Misconfiguration | CWE-693 | Teramati | Response header tidak memiliki `Content-Security-Policy` (diperiksa via DevTools Network) |
| R-13 | A-07 | A03 Software Supply Chain Failures | Vulnerable Components | CWE-1104 | Teramati | File JS klien memuat library pihak ketiga dengan versi yang dapat diidentifikasi di tab Sources |
| R-14 | A-03 | A04 Cryptographic Failures | Cryptographic Failures | CWE-327 | Hipotesis | Aplikasi berjalan melalui HTTP polos (`http://localhost:3000`) tanpa enkripsi TLS |
| R-15 | A-01 | A05 Injection | Injection | CWE-89 | Hipotesis | Terdapat form login (`/rest/user/login`) dan search bar (`/rest/products/search?q=`) sebagai titik input |
| R-16 | A-02 | A06 Insecure Design | Improper Input Validation | CWE-501 | Hipotesis | Alur kupon/keranjang pada checkout berpotensi tidak membatasi logika bisnis (merujuk Threat Model Bab 3) |
| R-17 | A-01 | A07 Authentication Failures | Broken Authentication | CWE-307 | Teramati | Percobaan login salah berulang kali pada akun sendiri tidak memicu lockout atau CAPTCHA (bukti Bab 2) |
| R-18 | A-05 | A08 Software or Data Integrity Failures | Insecure Deserialization | CWE-830 | Tidak ditemukan | Tidak ditemukan tag `<script>` eksternal tanpa `integrity` pada HTML awal (aplikasi memuat bundle lokal) |
| R-19 | A-09 | A09 Security Logging and Alerting Failures | Observability Failures | CWE-778 | Tidak ditemukan | Aktivitas pencatatan dan alerting tidak dapat diamati langsung dari sisi klien (didalami pada code review) |
| R-20 | A-06 | A10 Mishandling of Exceptional Conditions | Security Misconfiguration | CWE-209 | Teramati | Akses ke rute yang tidak valid atau input tak terduga menampilkan pesan error teknis dari Express/Sequelize |

---

## 4.3 Pemetaan Label Juice Shop ke OWASP Top 10:2025 (Lampiran B)

| No | Label Juice Shop | Kategori 2025 | CWE pendukung | Alasan (akar penyebab) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Broken Access Control | A01 Broken Access Control | CWE-639, CWE-200 | Aplikasi gagal memverifikasi otorisasi kepemilikan objek atau hak akses fungsi sebelum mengembalikan data. |
| 2 | Security Misconfiguration | A02 Security Misconfiguration | CWE-16, CWE-693 | Konfigurasi server/header pengaman (seperti CSP) tidak diterapkan dengan lengkap. |
| 3 | Vulnerable Components | A03 Software Supply Chain Failures | CWE-1104, CWE-1395 | Penggunaan pustaka/dependensi pihak ketiga yang sudah usang atau memiliki kerentanan yang diketahui. |
| 4 | Cryptographic Issues | A04 Cryptographic Failures | CWE-327, CWE-331 | Kegagalan melindungi data sensitif saat transit/simpan akibat tidak adanya enkripsi atau algoritma lemah. |
| 5 | Injection | A05 Injection | CWE-89, CWE-79 | Input pengguna tidak dipisahkan dari struktur perintah/query sehingga ditafsirkan sebagai kode oleh interpreter. |
| 6 | Improper Input Validation | A06 Insecure Design | CWE-501, CWE-522 | Rancangan logika bisnis atau validasi batas nilai tidak dibuat sejak fase desain. |
| 7 | Broken Authentication | A07 Authentication Failures | CWE-307, CWE-521 | Mekanisme autentikasi gagal membatasi percobaan login atau mengizinkan kata sandi yang terlalu lemah. |
| 8 | Insecure Deserialization | A08 Software or Data Integrity Failures | CWE-502, CWE-830 | Data atau objek yang diterima dari sumber luar diproses tanpa verifikasi integritas yang memadai. |

---

## 4.4 Pemeriksaan Cakupan (Lampiran C)
- Seluruh kategori **A01 sampai A10** telah tercakup (masing-masing 1 baris, total 10 baris: `R-11` s.d. `R-20`).
- Terdapat **4 kategori berstatus Teramati** dengan bukti langsung dan **4 kategori berstatus Hipotesis** (total > 6 kategori teramati/terindikasi).

---

## 4.5 Refleksi
Penambahan **A03 Software Supply Chain Failures** dan **A10 Mishandling of Exceptional Conditions** pada OWASP Top 10:2025 menunjukkan bahwa risiko keamanan modern tidak hanya berasal dari bug kode internal, tetapi juga dari ketergantungan pihak ketiga dan cara aplikasi menangani error. Bagi aplikasi Laravel yang saya bangun, hal ini berarti saya harus rutin memeriksa dependensi Composer menggunakan `composer audit` agar terhindar dari paket rentan (A03). Selain itu, saya wajib memastikan mode `APP_DEBUG=false` pada lingkungan produksi serta menangani setiap *exception* secara rapi agar tidak membocorkan *stack trace* atau informasi sensitif ke pengguna (A10).
