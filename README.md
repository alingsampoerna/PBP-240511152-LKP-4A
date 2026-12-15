
# LKP 4A - RESTful API Sederhana dengan Express.js

## Identitas Mahasiswa

- **Nama:** Muhammad Athaya Lingga
- **NIM:** 240511152
- **Kelas:** TI24F
- **Mata Kuliah:** Pemrograman Berbasis Platform

## Deskripsi

Proyek ini merupakan hasil praktikum LKP 4A, yaitu pembuatan RESTful API sederhana menggunakan Node.js dan Express.js.

API ini digunakan untuk mengelola data barang dengan menerapkan operasi CRUD (Create, Read, Update, Delete). Data disimpan sementara menggunakan array in-memory dan pengujian dilakukan menggunakan Postman.

## Teknologi yang Digunakan

- Node.js
- Express.js
- JavaScript
- Nodemon
- Postman

## Fitur API

API memiliki beberapa endpoint berikut:

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/api/items` | Menampilkan semua barang |
| GET | `/api/items/:id` | Menampilkan barang berdasarkan ID |
| POST | `/api/items` | Menambahkan barang |
| PUT | `/api/items/:id` | Memperbarui data barang |
| DELETE | `/api/items/:id` | Menghapus barang |

## Data Awal

Data awal yang tersedia:

| ID | Nama | Harga |
|---|---|---:|
| 1 | Laptop | 8000000 |
| 2 | Mouse | 150000 |

## Struktur Folder

```text
lpk-4a/
├── node_modules/
├── package.json
├── package-lock.json
├── server.js
└── README.md
```

## Cara Instalasi

1. Pastikan Node.js sudah terinstal.
2. Clone repository:

```bash
git clone URL_REPOSITORY
```

3. Masuk ke folder proyek:

```bash
cd lpk-4a
```

4. Instal dependency:

```bash
npm install
```

5. Jalankan server:

```bash
npm run dev
```

Server berjalan pada alamat:

```text
http://localhost:3000
```

## Contoh Penggunaan API

### 1. GET Semua Barang

```http
GET http://localhost:3000/api/items
```

### 2. GET Barang Berdasarkan ID

```http
GET http://localhost:3000/api/items/1
```

### 3. POST Menambahkan Barang

```http
POST http://localhost:3000/api/items
Content-Type: application/json
```

Body:

```json
{
  "nama": "Keyboard",
  "harga": 300000
}
```

### 4. PUT Memperbarui Barang

```http
PUT http://localhost:3000/api/items/1
Content-Type: application/json
```

Body:

```json
{
  "harga": 7500000
}
```

### 5. DELETE Menghapus Barang

```http
DELETE http://localhost:3000/api/items/2
```

## Pengujian

Pengujian API dilakukan menggunakan Postman untuk memastikan seluruh endpoint CRUD berjalan sesuai fungsinya.

## Catatan

Data pada proyek ini disimpan menggunakan array in-memory, bukan database. Oleh karena itu, data akan kembali ke kondisi awal ketika server dihentikan dan dijalankan kembali.

## Kesimpulan

Melalui praktikum ini, mahasiswa mempelajari pembuatan RESTful API menggunakan Express.js, pengelolaan routing, penggunaan middleware, serta penerapan operasi CRUD dengan metode HTTP.
