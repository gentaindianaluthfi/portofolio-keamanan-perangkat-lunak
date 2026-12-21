# BAB 1
# PENGANTAR KONSEP DAN PENYIAPAN LABORATORIUM

## 1.1 Identitas
- **Nama / NIM 1:** Genta Indiana Luthfi / 6304240080
- **Nama / NIM 2:** -
- **Kelas:** D4 Rekayasa Perangkat Lunak (RPL 5 C)
- **Dosen Pengampu:** Muhammad Asep Subandri, M.Kom
- **Alamat Repositori:** https://github.com/gentaindianaluthfi/portofolio-keamanan-perangkat-lunak

---

## 1.2 Tugas A — Mengelompokkan Cerita

| No | Cerita | Label | Alasan |
| :--- | :--- | :--- | :--- |
| A1 | Seseorang mencoba membuka alamat laman pesanan milik akun lain. | Ancaman | Merupakan tindakan aktif atau upaya dari suatu pihak (pelaku) yang berpotensi melanggar keamanan data pesanan. |
| A2 | Layanan tidak memeriksa apakah peminta adalah pemilik data. | Kelemahan | Merupakan cacat desain/kontrol akses (*Broken Object Level Authorization*) pada sistem yang memungkinkan pihak tidak berwenang masuk. |
| A3 | Daftar surel pelanggan toko latihan tersebar di grup percakapan. | Risiko | Merupakan dampak nyata dari terjadinya insiden kebocoran data privasi pelanggan yang merugikan kerahasiaan (*confidentiality*). |
| A4 | Rahasia aplikasi ikut terunggah ke repositori yang terbuka untuk umum. | Kelemahan | Merupakan celah kelalaian konfigurasi (*security misconfiguration*) akibat penyimpanan kredensial pada tempat yang tidak aman. |
| A5 | Toko daring tidak dapat dibuka pada jam diskon. | Risiko | Merupakan dampak negatif hilangnya ketersediaan (*availability*) layanan yang berakibat pada kegagalan operasional dan potensi kerugian finansial. |
| A6 | Mode jejak kesalahan tetap aktif di server produksi dan menampilkan rincian teknis. | Kelemahan | Merupakan celah informasi teknis sensitif (*verbose error handling*) yang dapat dimanfaatkan penyerang untuk memetakan arsitektur sistem. |

---

## 1.3 Tugas B — Memetakan Tiga Tujuan Keamanan (CIA)

| Aset | Kerahasiaan | Keutuhan | Ketersediaan |
| :--- | :--- | :--- | :--- |
| **Akun pelanggan** | Kata sandi disimpan dengan fungsi *hash* kuat (misal: bcrypt) dan data profil hanya bisa dilihat pemilik akun atau admin sah. | Perubahan email atau kata sandi wajib melalui verifikasi ulang (token/autentikasi bertahap) agar tidak diubah sepihak. | Sistem autentikasi dilengkapi mekanisme *rate limiting* untuk mencegah penguncian akun akibat serangan *brute force*/DoS. |
| **Data pesanan** | Rincian keranjang dan riwayat pembayaran hanya dapat diakses melalui verifikasi sesi (*session token*) milik pemesan. | Total tagihan dan kuantitas barang divalidasi ketat di sisi server sebelum transaksi disimpan ke basis data. | Basis data pesanan menerapkan *database clustering/backup* berkala agar riwayat transaksi tetap dapat diakses saat lonjakan transaksi. |
| **Katalog produk** | Informasi produk tersembunyi (draf/produk internal/stok sensitif) tidak terekspos ke publik melalui endpoint API. | Deskripsi dan harga produk hanya dapat dimodifikasi oleh admin yang terotentikasi untuk mencegah manipulasi harga dari sisi klien. | Laman dan aset gambar katalog memanfaatkan mekanisme *caching* (CDN) agar katalog tetap dapat dimuat dengan cepat saat *traffic* tinggi. |

---

## 1.4 Tugas C — Lingkungan Siap
- **Docker:** Terpasang dan berjalan (`docker version` menampilkan Client dan Server, `docker ps` berstatus `Up` pada port `0.0.0.0:3000->3000/tcp`).
- **Sasaran Uji:** OWASP Juice Shop berjalan di `http://localhost:3000`.
- **Pengamatan Tab Network (Laman Depan):**
  - **Metode:** `GET`
  - **Kode Status:** `200 OK` (atau `304 Not Modified`)
  - **Jenis Isi (`Content-Type`):** `text/html; charset=UTF-8`
  - **Nama Kuki:** `language`, `welcomebanner_status`, `cookieconsent_status`

---

## 1.5 Tugas D — Repositori Portofolio
Repositori GitHub bersifat pribadi telah dibuat dengan struktur folder `README.md`, `docs/`, `evidence/p1/`, dan `reports/`, serta mengundang akun dosen sebagai kolaborator.

---

## 1.6 Refleksi
Menggunakan aplikasi latihan seperti OWASP Juice Shop memberikan lingkungan yang aman dan dirancang khusus untuk membedah kerentanan tanpa melanggar hukum serta etika keamanan siber. Sebaliknya, melakukan pengujian pada sistem akademik kampus dapat mengganggu ketersediaan layanan vital (*denial of service*) yang dipakai ribuan sivitas akademika. Selain itu, sistem produksi kampus menyimpan data pribadi sensitif mahasiswa dan dosen yang berisiko rusak atau bocor jika terjadi kesalahan uji coba. Pengujian tanpa izin tertulis (*written consent*) terhadap infrastruktur kampus juga melanggar ketentuan hukum UU ITE di Indonesia. Oleh karena itu, aplikasi simulasi lokal adalah media paling tepat untuk mempelajari celah keamanan secara mendalam tanpa menimbulkan kerugian pada pihak mana pun.
