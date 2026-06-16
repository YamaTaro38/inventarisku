# Laporan InventarisKu

**Nama:** Muhammad Rafiful Hana  
**NIM:** 2311102227  
**Kelas:** Teknik Informatika - Telkom University  

---

## Ringkasan

Aplikasi **InventarisKu** ini adalah project Laravel 11 untuk manage data produk. Ada fitur login/register, CRUD produk, dan database MySQL. Setiap user cuma bisa lihat & manage produknya sendiri.

Yang diimplementasiin:
- Auth (register, login, logout) pakai Laravel Breeze
- CRUD produk (tambah, lihat, edit, hapus)
- Database MySQL dengan relasi user ke produk
- Tampilan neurobrutalist (hitam-putih dengan aksen merah)

---

## 1. Database

### Konfigurasi

Setting database di file `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=inventarisku
DB_USERNAME=root
DB_PASSWORD=
```

### Struktur Tabel

Ada 2 tabel utama yang dibuat pake migration Laravel:

**Tabel Users** — nyimpen data user:

| Kolom | Type | Kegunaan |
|-------|------|----------|
| id | bigint | Primary key |
| name | varchar | Nama user |
| email | varchar | Email (unique, buat login) |
| password | varchar | Password (di-hash) |
| created_at | timestamp | Waktu daftar |
| updated_at | timestamp | Waktu update |

**Tabel Products** — nyimpen data produk:

| Kolom | Type | Kegunaan |
|-------|------|----------|
| id | bigint | Primary key |
| nama_produk | varchar | Nama produk |
| deskripsi | text | Deskripsi (boleh kosong) |
| harga | integer | Harga produk |
| stok | integer | Jumlah stok (default 0) |
| user_id | bigint | Foreign key ke users.id |
| created_at | timestamp | Waktu input |
| updated_at | timestamp | Waktu update |

> Relasi: `products.user_id` nyambung ke `users.id`. Kalau user dihapus, produknya ikut kehapus (cascade).

### Tampilan di PhpMyAdmin

| Tabel | Screenshot |
|-------|-----------|
| Users | ![users](output/users-table.png) |
| Products | ![products](output/product-table.png) |
| Sessions | ![sessions](output/sessions-table.png) |
| Migrations | ![migrations](output/migration-table.png) |

---

## 2. Autentikasi (Login/Register)

Pake **Laravel Breeze** — tinggal install langsung jadi.

### Halaman Register & Login

| Halaman | Screenshot | Penjelasan |
|---------|-----------|-----------|
| **Register** | ![register](output/1.register.png) | Form daftar: isi nama, email, password, konfirmasi password |
| **Login** | ![login](output/2.login.png) | Form masuk: isi email & password |

### Route yang diamankan

Semua route produk pake middleware `auth`:

```php
Route::middleware('auth')->group(function () {
    Route::resource('products', ProductController::class);
});
```

Artinya: kalau belum login, gabisa akses halaman produk. Bakal diarahin ke halaman login.

---

## 3. CRUD Produk

### Model Produk

```php
class Product extends Model
{
    protected $fillable = ['nama_produk', 'deskripsi', 'harga', 'stok', 'user_id'];

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}
```

### Biar data terisolasi per user

- Waktu lihat daftar: cuma tampilin produk `where('user_id', Auth::id())`
- Waktu edit/update/hapus: dicek dulu, kalo bukan punyanya bakal forbidden (403)

### Tampilan Fitur CRUD

| Fitur | Screenshot | Penjelasan |
|-------|-----------|-----------|
| **Dashboard** | ![dashboard](output/3.dashboard-product.png) | Daftar produk dalam tabel. Ada tombol Tambah Produk |
| **Tambah Produk** | ![tambah](output/4.add-product.png) | Form isi nama, deskripsi, harga, stok |
| **Hasil Tambah** | ![hasil tambah](output/5.add-product-result.png) | Muncul alert hijau "berhasil", data baru langsung ada di tabel |
| **Edit Produk** | ![edit](output/6.edit-product.png) | Form yang sudah terisi data lama, tinggal diubah |
| **Hasil Edit** | ![hasil edit](output/7.edit-product-result.png) | Data berubah di tabel, ada alert sukses |
| **Hapus** | ![hapus](output/8.delete.png) | Tinggal klik tombol hapus, pake method DELETE |
| **Hasil Hapus** | ![hasil hapus](output/8.delete-result.png) | Produk ilang dari tabel, ada alert sukses |

---

## 4. Routes (Endpoint)

| Method | Endpoint | Middleware | Fungsinya |
|--------|----------|-----------|-----------|
| GET/POST | `/register` | guest | Daftar akun baru |
| GET/POST | `/login` | guest | Login |
| POST | `/logout` | auth | Logout |
| GET | `/products` | auth | Lihat daftar produk |
| GET | `/products/create` | auth | Form tambah produk |
| POST | `/products` | auth | Simpan produk baru |
| GET | `/products/{id}/edit` | auth | Form edit produk |
| PUT | `/products/{id}` | auth | Update produk |
| DELETE | `/products/{id}` | auth | Hapus produk |
| GET/PATCH | `/profile` | auth | Edit profil user |

---

## 5. Teknologi yang Dipake

- **Backend:** Laravel 11, PHP 8.2+, MySQL
- **Frontend:** Blade Template, CSS Neurobrutalist, Font Awesome 6
- **Auth:** Laravel Breeze
- **ORM:** Eloquent (relasi BelongsTo)

---

## 6. Kesimpulan

Intinya project ini udah punya:

- [x] Auth lengkap (register, login, logout) — pake Laravel Breeze
- [x] Database MySQL (users, products, sessions) — foreign key user_id
- [x] CRUD produk — masing-masing user cuma bisa liat produknya sendiri
- [x] Middleware auth — proteksi semua halaman produk
- [x] Tampilan neurobrutalist — konsisten di semua halaman
- [x] Validasi input — server & client