(The file `c:\sms 3 apk\New folder\makanan\README.md` exists, but contains only whitespace)
# Aplikasi Kasir Makanan

Panduan singkat menjalankan project Node.js/Express ini.

**Prerequisites:**
- MySQL server (akses untuk membuat database dan user)

**Langkah 1 — Clone / dapatkan kode**
Pastikan Anda berada di folder project.

**Langkah 2 — Install dependencies**
Jalankan:

```bash
npm install
```

**Langkah 3 — Buat file environment**
Buat file `.env` di root project dengan isi minimal seperti berikut (sesuaikan nilai):

```
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=password_anda
DB_NAME=nama_database
```

**Langkah 4 — Siapkan database**
Buat database dan tabel yang dibutuhkan. Contoh SQL:

```sql
CREATE DATABASE IF NOT EXISTS nama_database;
USE nama_database;

CREATE TABLE users (
	id INT AUTO_INCREMENT PRIMARY KEY,
	nama VARCHAR(255) NOT NULL,
	email VARCHAR(255) NOT NULL,
	password VARCHAR(255) NOT NULL
);

CREATE TABLE categories (
	id INT AUTO_INCREMENT PRIMARY KEY,
	name VARCHAR(255) NOT NULL
);

CREATE TABLE products (
	id INT AUTO_INCREMENT PRIMARY KEY,
	category_id INT,
	name VARCHAR(255) NOT NULL,
	price DECIMAL(10,2) NOT NULL,
	FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE SET NULL
);
```

Catatan: controller mengharapkan tabel `users`, `categories`, dan `products` dengan kolom seperti di atas.

**Langkah 5 — Jalankan server (pengembangan)**
Script yang tersedia di `package.json`:

```bash
npm run dev
```

Server akan berjalan di `http://localhost:PORT` sesuai nilai `PORT` di `.env`.

**Endpoint API**
- Users: `GET /users`, `POST /users`, `GET /users/:id`, `PUT /users/:id`, `DELETE /users/:id`
- Categories: `GET /categories`, `POST /categories`, `GET /categories/:id`, `PUT /categories/:id`, `DELETE /categories/:id`
- Products: `GET /products`, `POST /products`, `GET /products/:id`, `PUT /products/:id`, `DELETE /products/:id`

# Cara testing menggunakan postman

1.Sebelum anda membuka postman pastikan anda sudah menjalankan command 'npm run dev' pada terminal yang ada pada visual code

2.Jika sudah berhasil buka postman lalu pilih pada add request atau ikon '+' 

3.Setel method sesuaikan seperti yang ada di tugas dari GET,POST,PUT dan DELETE satu persatu.

4.Masukkan format : http://localhost:3000/[endpoint] (sesuaikan endpointnya sesuaikan dengan tugas yang diberikan)

5.Untuk method POS dan PUT sebelum memasukkan format pilih tab body dan pilih opsi raw ganti formatnya dari text menjadi JSON, lalu masukkan JSON pada area editor, contoh :

```bash
{
    "category_id":4,
    "name":"Komik Naruto",
    "price": 8000
}
```

6.lalu klik tombol send

7.periksa respond pada bagian bawah jika berhasil selamat