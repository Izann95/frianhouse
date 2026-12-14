# Menjalankan FrihanHouse dengan Docker

Dokumen ini menjelaskan setup container untuk menjalankan situs secara lokal.
Setup ini dibuat untuk development dan belajar, **bukan** konfigurasi production.

## Arsitektur

| Service | Image | Fungsi |
|---|---|---|
| `web` | dibangun dari `Dockerfile` (PHP 8.3 + Apache) | Menjalankan situs di `http://localhost:8080` |
| `db` | `mysql:8.0` | Database. Port 3306 tidak dibuka ke host |

## Prasyarat

Cukup Docker dan Docker Compose. PHP, Apache, dan MySQL tidak perlu dipasang manual.

## Cara menjalankan

1. Salin template environment lalu isi nilainya:

   ```bash
   cp .env.example .env
   ```

   Ganti semua nilai `ganti-...` dengan string acak, misalnya hasil `openssl rand -hex 16`.

2. Buat akun admin lokal (file ini sengaja tidak di-commit):

   ```bash
   read -rsp "Password admin lokal: " PW; echo
   HASH=$(docker run --rm -e PW="$PW" php:8.3-cli php -r 'echo password_hash(getenv("PW"), PASSWORD_BCRYPT);')
   echo "INSERT INTO users (id, username, password) VALUES (1, 'admin', '$HASH');" > db/99-dev-admin.sql
   unset PW HASH
   ```

3. Jalankan:

   ```bash
   docker compose up -d --build
   ```

4. Buka `http://localhost:8080`. Panel admin ada di `http://localhost:8080/admin`.

## Cara kerja database

File `.sql` di folder `db/` dijalankan otomatis oleh MySQL **sekali**, saat volume database
masih kosong, berurutan menurut nama file: `01-schema.sql` (tabel dan konten contoh), lalu
`99-dev-admin.sql` (akun admin lokal).

Untuk mengulang dari nol (menghapus data database lokal):

```bash
docker compose down -v && docker compose up -d --build
```

## Keputusan keamanan

- Kredensial dibaca dari `.env`, yang diabaikan git. Hanya `.env.example` yang masuk repo.
- Akun admin bawaan dari dump dibuang dari `db/01-schema.sql`, diganti akun lokal buatan sendiri yang tidak di-commit.
- Folder `db/` masuk `.dockerignore`, jadi tidak ikut terbungkus ke image web.
- Port MySQL tidak dibuka ke host. Hanya container `web` yang bisa menjangkaunya.

## Catatan lingkungan dan temuan

- `.htaccess` dan `mod_rewrite`: halaman admin dipanggil tanpa ekstensi (`/admin/post-create`), tetapi repo asli tidak menyertakan aturan rewrite-nya. `.htaccess` di repo ini dibuat untuk lingkungan Docker; jangan disalin ke hosting production tanpa memeriksa aturan yang sudah ada di sana.
- Upload gambar: folder `assets/uploads/` dimiliki `www-data` (lihat `Dockerfile`) dan disimpan di volume `uploads_data`, jadi file tetap ada setelah image dibangun ulang.
- Temuan: 22 halaman admin memanggil `includes/footer.php` (relatif ke `admin/`), tetapi `admin/includes/footer.php` tidak ada di repo. Akibatnya halaman admin menampilkan error PHP di bagian bawah. Belum diperbaiki karena itu kode milik pemilik situs; file aslinya perlu diminta dari hosting.
- URL blog bersih: aturan di `.htaccess` meneruskan `/blog/<slug>` ke `blog/read.php`, serta `/blog/kategori/x` dan `/blog/cari/x` (beserta `/halaman/N`) ke `blog/index.php`. Aturan ini disimpulkan dari komentar di kode, bukan dari `.htaccess` production, jadi bisa berbeda dari yang dipakai di hosting.
