# BAB 2
# ASSET, THREAT, VULNERABILITY, DAN RISK

## 2.1 Deskripsi Sistem
OWASP Juice Shop merupakan aplikasi e-commerce berbasis web yang berfungsi sebagai platform toko online untuk penjualan berbagai produk olahan jus dan merchandise. Aplikasi ini melibatkan tiga aktor utama dengan peran berbeda, yaitu Pengunjung (*unauthenticated user* yang hanya dapat melihat katalog), Pelanggan (*authenticated user* yang dapat mengelola profil dan belanja), serta Administrator (*privileged user* yang mengelola sistem dan inventaris). Fitur utama yang disediakan meliputi penjelajahan katalog produk, pencarian barang, keranjang belanja (*basket*), mekanisme *checkout* dan pembayaran, serta pemberian ulasan produk. Dalam menjalankan operasinya, sistem memproses berbagai jenis data sensitif dan operasional, seperti kredensial akun pelanggan (email dan *hash password*), informasi profil pribadi, alamat pengiriman, riwayat pesanan, serta data transaksi dan ulasan.

---

## 2.2 Tabel Aset (Lampiran A)
Nilai aset ditentukan berdasarkan nilai tertinggi dari komponen *Confidentiality* (C), *Integrity* (I), dan *Availability* (A) dengan skala 1 (Rendah), 2 (Sedang), dan 3 (Tinggi).

| ID | Aset | Kategori | C | I | A | Nilai aset |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| A-01 | Data akun pengguna (email, hash password) | Data | 3 | 3 | 2 | 3 (Tinggi) |
| A-02 | Data pesanan & alamat pengiriman pelanggan | Data | 3 | 2 | 2 | 3 (Tinggi) |
| A-03 | Token sesi autentikasi (JWT / Cookie) | Data | 3 | 3 | 2 | 3 (Tinggi) |
| A-04 | Katalog produk dan daftar harga | Data | 1 | 3 | 2 | 3 (Tinggi) |
| A-05 | Layanan storefront web (frontend UI) | Software | 1 | 2 | 3 | 3 (Tinggi) |
| A-06 | Halaman dan fungsi backend/admin | Software | 3 | 3 | 2 | 3 (Tinggi) |
| A-07 | Kode sumber aplikasi dan file konfigurasi | Software | 3 | 3 | 1 | 3 (Tinggi) |
| A-08 | Container Docker & server hosting aplikasi | Infrastruktur | 3 | 3 | 3 | 3 (Tinggi) |
| A-09 | Kredensial & akses akun Administrator | Manusia | 3 | 3 | 3 | 3 (Tinggi) |
| A-10 | Kepercayaan pelanggan & reputasi aplikasi | Reputasi & Proses | 3 | 3 | 3 | 3 (Tinggi) |

---

## 2.3 Tabel Threat (Lampiran A)

| ID | Threat | Aktor | Aset terkait |
| :--- | :--- | :--- | :--- |
| T-01 | Pengambilalihan akun pelanggan melalui serangan *brute-force* / *credential stuffing* | Bot Otomatis / Penyerang Eksternal | A-01, A-03 |
| T-02 | Pencurian token sesi untuk melakukan impersonasi pengguna | Penyerang Eksternal | A-03 |
| T-03 | Pembacaan atau manipulasi data keranjang/pesanan milik pengguna lain | Penyerang Eksternal | A-02 |
| T-04 | Pemetaan struktur aplikasi dan pemicuan error untuk mengumpulkan informasi sensitif | Penyerang Eksternal | A-06, A-07 |
| T-05 | Penyusupan script jahat di sisi klien karena ketiadaan proteksi header pengaman | Penyerang Eksternal | A-05, A-10 |
| T-06 | Akses tak terotorisasi ke rute internal/admin melalui penelusuran kode JavaScript | Penyerang Eksternal | A-06, A-07 |
| T-07 | Pendaftaran massal menggunakan password lemah untuk eksploitasi lanjutan | Bot Otomatis | A-01, A-05 |
| T-08 | Penyalahgunaan hak akses khusus oleh pengelola sistem untuk mengubah data pesanan | Insider Berniat Jahat | A-02, A-09 |

---

## 2.4 Asset & Risk Register (Lampiran B)
Rumus: `Skor = Likelihood (L) × Impact (I)` | Skala: Rendah (1–4), Sedang (5–9), Tinggi (10–14), Kritis (15–25).

| ID | Aset | Threat | Vulnerability | CWE | L | I | Skor | CVSS |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| R-01 | A-01 | T-01 | Login tanpa pembatasan percobaan | CWE-307 | 4 | 4 | 16 (Kritis) | 7.5 (Tinggi) |
| R-02 | A-03 | T-02 | Penyimpanan token sesi di Local Storage / Cookie tanpa flag HttpOnly | CWE-1004 | 4 | 4 | 16 (Kritis) | 8.1 (Tinggi) |
| R-03 | A-02 | T-03 | Penggunaan identifier berurutan pada URL/API (hipotesis IDOR) | CWE-639 | 4 | 3 | 12 (Tinggi) | 6.5 (Sedang) |
| R-04 | A-07 | T-04 | Pengungkapan rute internal/sensitif pada file JavaScript klien | CWE-200 | 4 | 3 | 12 (Tinggi) | - |
| R-05 | A-01 | T-05 | Kebijakan pembuatan password sangat lemah (menerima password `"12345"`) | CWE-521 | 3 | 3 | 9 (Sedang) | - |
| R-06 | A-05 | T-06 | Header pengaman (`Content-Security-Policy`, `X-Content-Type-Options`) tidak lengkap | CWE-693 | 3 | 3 | 9 (Sedang) | - |
| R-07 | A-06 | T-07 | Pesan error menampilkan detail teknis (*stack trace*, path, versi) | CWE-209 | 3 | 2 | 6 (Sedang) | - |
| R-08 | A-09 | T-08 | Kurangnya audit log pada aktivitas manipulasi data oleh pengguna internal | CWE-778 | 2 | 3 | 6 (Sedang) | - |
| R-09 | A-04 | T-04 | Pengungkapan informasi versi pustaka/komponen pihak ketiga | CWE-200 | 3 | 2 | 6 (Sedang) | - |
| R-10 | A-08 | T-04 | Pengungkapan header `Server` / `X-Powered-By` pada response HTTP | CWE-200 | 3 | 2 | 6 (Sedang) | - |

---

## 2.5 Penilaian CVSS Sederhana (3 Temuan Teratas)
- **R-01 (CWE-307):** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` → **7.5 (Tinggi)**
- **R-02 (CWE-1004):** `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` → **8.1 (Tinggi)**
- **R-03 (CWE-639):** `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` → **6.5 (Sedang)**

---

## 2.6 Refleksi
Temuan dengan skor CVSS tertinggi tidak selalu menjadi *risk* (risiko) tertinggi dalam konteks organisasi atau aplikasi. CVSS hanya mengukur tingkat keparahan teknis suatu kerentanan secara terisolasi tanpa memperhitungkan konteks bisnis. Sebaliknya, *risk* memperhitungkan nilai aset yang terdampak, tingkat kemungkinan (*likelihood*) terjadinya serangan, serta estimasi kerugian nyata (*impact*) pada operasional bisnis. Sebagai contoh, kerentanan ber-CVSS tinggi pada server testing terisolasi yang tidak memuat data penting memiliki risiko bisnis lebih rendah dibandingkan kerentanan ber-CVSS sedang pada database utama yang memuat kredensial seluruh pelanggan.
