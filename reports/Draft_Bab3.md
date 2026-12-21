# BAB 3
# SECURE SDLC, ATTACK SURFACE, DAN THREAT MODELING

## 3.1 Cakupan Sistem
Analisis arsitektur pada pertemuan ini difokuskan pada alur **login** dan **checkout** aplikasi OWASP Juice Shop yang berjalan secara lokal (`http://localhost:3000`). Alur ini melibatkan aktor **Pelanggan** (`authenticated user`) yang berinteraksi melalui browser untuk melakukan autentikasi, mengelola keranjang belanja, dan menyelesaikan transaksi pesanan. Data yang diproses mencakup kredensial pengguna (email dan password), token sesi (JWT), daftar item keranjang, alamat pengiriman, serta rincian pembayaran. Berdasarkan daftar aset pada Bab 2, cakupan ini berkaitan langsung dengan aset **A-01** (Data akun pengguna), **A-02** (Data pesanan & alamat pengiriman), **A-03** (Token sesi autentikasi), **A-05** (Layanan storefront web), dan **A-06** (Halaman dan fungsi backend).

---

## 3.2 Attack Surface Map (Lampiran A)

| ID | Entry point (URL / form) | Metode | Data masuk | Perlu login | Catatan / bukti |
| :--- | :--- | :--- | :--- | :--- | :--- |
| AS-01 | `/rest/user/login` | `POST` | `email`, `password` | Tidak | Form login utama; mengembalikan JWT token |
| AS-02 | `/api/Users` | `POST` | `email`, `password`, `passwordRepeat`, `securityQuestion` | Tidak | Form registrasi akun pelanggan baru |
| AS-03 | `/rest/user/whoami` | `GET` | Header `Authorization: Bearer <JWT>` | Ya | Memeriksa identitas pengguna yang sedang login |
| AS-04 | `/rest/products/search?q=` | `GET` | Parameter query `q` | Tidak | Kolom pencarian produk pada katalog |
| AS-05 | `/api/BasketItems` | `POST` | `ProductId`, `BasketId`, `quantity` | Ya | Menambahkan produk ke keranjang belanja |
| AS-06 | `/rest/basket/<id>` | `GET` | Parameter path `id` (BasketId) | Ya | Mengambil isi keranjang belanja berdasarkan ID |
| AS-07 | `/api/BasketItems/<id>` | `PUT` | `quantity` | Ya | Mengubah jumlah barang di keranjang |
| AS-08 | `/api/Addresss` | `POST` | `fullName`, `mobileNum`, `zipCode`, `streetAddress`, `city` | Ya | Menambahkan alamat pengiriman saat checkout |
| AS-09 | `/api/Cards` | `POST` | `fullName`, `cardNum`, `expMonth`, `expYear` | Ya | Menambahkan metode pembayaran kartu |
| AS-10 | `/rest/basket/<id>/checkout` | `POST` | `couponData`, `orderDetails` | Ya | Memproses checkout dan membuat pesanan |
| AS-11 | `/rest/user/change-password` | `GET`/`POST` | `current`, `new`, `repeat` | Ya | Mengubah kata sandi akun pengguna |

---

## 3.3 Data Flow Diagram (DFD) Level 1

> *(Catatan: Diagram di bawah dapat dirender menggunakan Mermaid Live Editor atau digambar ulang di draw.io, lalu tempelkan gambarnya di laporan.)*

```mermaid
flowchart LR
    E1[E1 Pelanggan / Browser]
    subgraph SERVER["Trust Boundary: Zona Server (Container Juice Shop)"]
        P1((P1 Login & Manajemen Sesi))
        P2((P2 Keranjang & Checkout))
        D1[(D1 Data Akun Pengguna)]
        D2[(D2 Data Keranjang & Pesanan)]
    end

    E1 -- "F1: Kredensial (email, password)" --> P1
    P1 -- "F2: JWT Token" --> E1
    P1 -- "F3: Verifikasi & query akun" --> D1
    E1 -- "F4: Request keranjang & checkout + JWT" --> P2
    P2 -- "F5: Baca/tulis item & pesanan" --> D2
```

### Tabel Elemen DFD (Lampiran B)

| ID | Tipe | Nama elemen | Trust zone |
| :--- | :--- | :--- | :--- |
| E1 | External entity | Pelanggan (browser) | Tidak tepercaya |
| P1 | Process | Login & Manajemen Sesi | Server |
| P2 | Process | Keranjang & Checkout | Server |
| D1 | Data store | Data Akun Pengguna | Server |
| D2 | Data store | Data Keranjang & Pesanan | Server |
| F1 | Data flow | Kredensial login (`email`, `password`) | Lintas boundary |
| F2 | Data flow | Respons token sesi (JWT) | Lintas boundary |
| F3 | Data flow | Query verifikasi akun ke database | Internal server |
| F4 | Data flow | Request keranjang/checkout beserta JWT | Lintas boundary |
| F5 | Data flow | Baca/tulis data keranjang dan pesanan | Internal server |

---

## 3.4 Threat Model — STRIDE (Lampiran C)

Skala Risiko: **Rendah (1–4)**, **Sedang (5–9)**, **Tinggi (10–14)**, **Kritis (15–25)**.

| ID | Elemen | STRIDE | Threat | Aset / R-xx | L | I | Skor | Respons dan mitigasi |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TM-01 | P1 (F1) | S | Penyerang mencoba banyak kombinasi password pada endpoint login (`credential stuffing` / `brute force`) | A-01 / R-01 | 4 | 4 | 16 (Kritis) | **Mitigate:** Terapkan rate limiting, account lockout sementara, dan CAPTCHA |
| TM-02 | P1 (F2) | I | Token sesi (JWT) disimpan di `Local Storage` sehingga dapat dicuri oleh skrip jahat (XSS) | A-03 / R-02 | 4 | 4 | 16 (Kritis) | **Mitigate:** Simpan token pada cookie dengan flag `HttpOnly`, `Secure`, dan `SameSite` |
| TM-03 | P2 (F4) | E | Pelanggan mengakses atau memodifikasi keranjang milik pengguna lain dengan mengganti `BasketId` pada URL/API (IDOR) | A-02 / R-03 | 4 | 3 | 12 (Tinggi) | **Mitigate:** Validasi kepemilikan objek (`authorization check`) di sisi server pada setiap request |
| TM-04 | P1 (F3) | T | Penyerang menyisipkan payload SQL Injection pada form login untuk membypass autentikasi | A-01 / - | 4 | 4 | 16 (Kritis) | **Mitigate:** Gunakan parameterized query / ORM binding (Sequelize) |
| TM-05 | P2 (F4) | T | Penyerang memanipulasi nilai `quantity` (misal angka negatif) atau harga pada request keranjang/checkout | A-02 / - | 3 | 4 | 12 (Tinggi) | **Mitigate:** Validasi tipe data, rentang nilai positif, dan hitung ulang total harga di sisi server |
| TM-06 | P1 (F1) | D | Bot membanjiri endpoint `/rest/user/login` dengan ribuan request per detik hingga layanan melambat/mati | A-05 / - | 3 | 3 | 9 (Sedang) | **Mitigate:** Terapkan rate limiting berbasis IP dan WAF |
| TM-07 | P2 (F5) | R | Pelanggan menyangkal telah melakukan transaksi checkout karena tidak ada pencatatan audit log yang memadai | A-02 / R-08 | 2 | 3 | 6 (Sedang) | **Mitigate:** Catat seluruh transaksi penting beserta timestamp, IP, dan user ID pada audit log |
| TM-08 | P1 (F2) | I | Pesan error pada proses login/checkout membocorkan detail teknis (`stack trace`, versi, path server) | A-06 / R-07 | 3 | 2 | 6 (Sedang) | **Mitigate:** Gunakan pesan error generik untuk pengguna dan simpan detail teknis di log server |
| TM-09 | D1 | I | Kebocoran data kredensial akibat penyimpanan atau pembacaan hash password yang lemah | A-01 / R-05 | 2 | 4 | 8 (Sedang) | **Mitigate:** Gunakan algoritma hash kuat (bcrypt/Argon2) dan kebijakan password minimal |
| TM-10 | D2 | T | Perubahan data pesanan secara tidak sah oleh pihak internal yang memiliki akses database | A-02 / R-08 | 2 | 3 | 6 (Sedang) | **Mitigate:** Terapkan prinsip *least privilege* pada akun database dan aktifkan log perubahan |
| TM-11 | E1 | S | Penyerang menggunakan identitas/token pengguna lain untuk melakukan transaksi atas nama korban | A-03 / R-02 | 3 | 4 | 12 (Tinggi) | **Mitigate:** Terapkan masa berlaku token singkat dan rotasi token setelah login |
| TM-12 | P2 (F4) | D | Penyerang mengirim payload checkout berulang kali (*race condition* / spam) sehingga membebani server | A-05 / - | 3 | 3 | 9 (Sedang) | **Mitigate:** Gunakan *idempotency key* pada endpoint checkout dan batasi frekuensi request |

---

## 3.5 Refleksi
Melakukan *threat modeling* pada fase desain memungkinkan tim pengembang menemukan cacat arsitektur, alur logika bisnis yang lemah, serta titik masuk (*attack surface*) yang tidak terlindungi sebelum satu baris kode pun ditulis. Masalah seperti ketiadaan validasi kepemilikan objek (IDOR) atau penyimpanan token yang salah jauh lebih murah dan mudah diperbaiki di atas kertas dibandingkan setelah aplikasi selesai dibangun. Sebaliknya, jika celah desain baru ditemukan setelah kode selesai atau sudah masuk tahap produksi, perbaikannya sering kali menuntut perombakan besar pada struktur API dan basis data.
