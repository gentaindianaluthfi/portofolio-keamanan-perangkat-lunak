# BAB 5
# INJECTION (SQL INJECTION, COMMAND INJECTION, DAN SECURE CODE)

## 5.1 Tabel PoC SQL Injection (Lampiran A)

> *(Catatan: Pastikan Anda mengambil screenshot dari browser/DevTools saat mencoba payload di `http://localhost:3000` dan menyimpannya ke `evidence/p5/`.)*

| ID | Lokasi uji | Payload yang dikirim | Hasil / bukti | CWE |
| :--- | :--- | :--- | :--- | :--- |
| P-01 | Form Login (`/rest/user/login`) — field `email` | `'` | Server mengembalikan error teknis database (`SQLITE_ERROR: near "'": syntax error`), menandakan input digabung langsung ke query SQL (*string concatenation*). | CWE-89 |
| P-02 | Form Login (`/rest/user/login`) — field `email` | `' OR 1=1--` | Login berhasil (**HTTP 200 OK**) masuk sebagai akun pertama di database (Admin) tanpa mengetahui password yang valid (*authentication bypass*). | CWE-89 |
| P-03 | Search Bar (`/rest/products/search?q=`) | `'))--` atau `'` | Respons API mengembalikan error SQLite atau menampilkan seluruh daftar produk karena klausa `WHERE` dimanipulasi. | CWE-89 |

---

## 5.2 Catatan Command Injection — Teori (Lampiran C)
*Command injection* (dipetakan ke **CWE-78**) terjadi ketika input pengguna yang tidak tepercaya diteruskan langsung ke *shell* atau *OS command interpreter* tanpa pemisahan yang aman, sehingga penyerang dapat menyisipkan perintah sistem operasi tambahan (misalnya menggunakan pemisah `;`, `&&`, atau `|`). Pada praktikum ini, *command injection* tidak dapat dibuktikan secara langsung (PoC) karena OWASP Juice Shop tidak menyediakan fitur yang memanggil perintah *shell* atau sistem operasi dari input pengguna. Untuk mencegah kerentanan ini, pengembang harus menghindari pemanggilan *shell* (`exec`, `system`) dari input pengguna dan lebih memilih menggunakan API atau pustaka bawaan bahasa pemrograman. Jika eksekusi perintah tetap diperlukan, aplikasi wajib menerapkan validasi *whitelist* karakter/argumen yang ketat.

---

## 5.3 Secure Code — Before / After (Lampiran B)

Berikut perbaikan kode pada alur login (stack **Node.js / Express / Sequelize**):

### SEBELUM (rawan SQL Injection)
```javascript
const query =
  "SELECT * FROM Users " +
  "WHERE email = '" + email +
  "' AND password = '" + pwHash + "'";
await sequelize.query(query);
```

### SESUDAH (aman dengan Parameterized Query / ORM Binding)
```javascript
const user = await Users.findOne({
  where: {
    email: email,
    password: pwHash
  }
});
// Parameter terikat (bound), bukan disambung ke string query
```

### Penjelasan
Versi **SESUDAH** tidak lagi rentan terhadap payload SQL Injection seperti `' OR 1=1--` karena menggunakan mekanisme *ORM binding* (`Users.findOne`) yang secara otomatis menerapkan *parameterized query*. Dengan cara ini, *database driver* mengirimkan struktur query SQL dan nilai parameter (`email`, `pwHash`) secara terpisah. Akibatnya, karakter khusus seperti tanda kutip tunggal (`'`) atau komentar SQL (`--`) diperlakukan murni sebagai data teks biasa, bukan sebagai bagian dari instruksi SQL yang dapat mengubah logika query.

---

## 5.4 Refleksi
Penggunaan *parameterized query* atau *ORM binding* menutup celah SQL Injection secara menyeluruh karena memisahkan secara tegas antara **kode perintah (query)** dan **data (input pengguna)**. Tidak seperti penyaringan karakter manual (*blacklist*) yang sering kali masih bisa ditembus dengan variasi *encoding* atau payload tertentu, *parameterized query* menjamin input pengguna tidak akan pernah ditafsirkan sebagai sintaks SQL oleh mesin database. Dengan demikian, seluruh upaya manipulasi klausa `WHERE` maupun *authentication bypass* pada form login dapat dicegah langsung pada level arsitektur akses data.
