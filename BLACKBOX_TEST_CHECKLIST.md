# Black-Box Testing Checklist — JatiLuxe

Checklist ini disusun berdasarkan **analisis statis** terhadap aplikasi Flutter `D:\jatiluxe_app` (Perpustakaan: `http`, `shared_preferences`, `image_picker`, `permission_handler`). Pengujian dilakukan **tanpa melihat atau mengubah kode sumber**: tester hanya berinteraksi dengan UI dan mengamati keluaran yang terlihat — snackbar, dialog, empty/error state, badge, perubahan data setelah refresh, dan navigasi.

Dokumen ini menggantikan checklist lama yang hanya memuat kolom `ID | Skenario | Expected | Prioritas`.

---

## Cara pakai

| Kolom | Petunjuk pengisian |
|---|---|
| **ID Test Case** | Kode unik. Awalan menandakan modul (lihat daftar section). |
| **Modul/Fitur** | Area aplikasi yang diuji. |
| **Skenario uji** | Perilaku yang divalidasi dari sudut pandang pengguna. |
| **Teknik** | `EP` = Equivalence Partitioning, `BVA` = Boundary Value Analysis, `DT` = Decision Table, `ST` = State Transition, `EG` = Error Guessing. |
| **Prasyarat** | Akun/data/kondisi yang harus disiapkan (lihat tabel Data Uji). |
| **Langkah uji** | Urutan aksi pengguna. `<br>` dipakai untuk baris baru dalam sel. |
| **Data uji (opsional)** | Nilai konkret; `-` jika tidak diperlukan. |
| **Hasil yang diharapkan** | Output spesifik yang teramati di layar. |
| **Hasil aktual** | Diisi saat eksekusi. Untuk `Fail`, sertakan pesan/snackbar apa adanya + bukti. |
| **Status** | `Not Run` (default) → `Pass` / `Fail` / `Blocked`. |
| **Prioritas** | `P0` = wajib lulus sebelum rilis, `P1` = penting, `P2` = pendukung/edge case. |
| **Catatan** | ID bug, temuan inkonsistensi, screenshot/logcat, atau kondisi khusus. |

**Menjalankan aplikasi**

```bash
flutter pub get
# Backend hosted (default): https://jatiluxe-api.vercel.app
flutter run

# Backend lokal D:/jatiluxe-api/ :
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:3000        # Android emulator
flutter run --dart-define=API_BASE_URL=http://192.168.1.10:3000    # perangkat fisik
```

**Asumsi & konvensi hasil**: pesan error server apa adanya dianggap benar jika sesuai kontrak backend (`message` → `error[0].message` → `Terjadi kesalahan (...)`). Jika perilaku menyimpang dari praktik bisnis umum, tetap dicatat sebagai **Fail/Potensi bug** di kolom Catatan.

---

## Data uji & prasyarat bersama

| Kode | Isi |
|---|---|
| `AKUN-C` | Customer: `customer@x.com` / `rahasia123`, alamat `Jl. Mawar No. 5, Jepara`, role bukan `seller`. |
| `AKUN-S` | Seller: `toko.jati@gmail.com` / `rahasia123`, role `seller`, onboarding sudah selesai. |
| `AKUN-NEW` | Email belum terdaftar, mis. `baru.{timestamp}@mail.com`. |
| `P1` | Produk: `Meja Makan Jati Trembesi`, id `12`, kategori `Meja`, kayu `Trembesi`, harga `3500000`, stok `4`, seller `UKM Jati`. |
| `P2` | Produk: `Kursi Jati Emas`, id `13`, kategori `Kursi`, kayu `Jati Emas`, harga `1250000`, stok `1`. |
| `P3` | Produk: `Lemari Trembesi`, id `14`, kategori `Lemari`, kayu `Trembesi`, harga `5000000`, stok `0`. |
| `P4` | Produk seller: `Meja Makan Jati Solid Trembesi`, kategori `Meja` (id 2), kayu `Jati TPK Perhutani`, harga `12500000`, stok `4`, deskripsi `P 180 x L 90 x T 75 cm, natural oil`, foto `meja.jpg`. |
| `CART-2` | Keranjang berisi 2 item: `cart_detail_id 7` = P1 × 2, `cart_detail_id 8` = P2 × 1. Total `Rp 8.250.000`. |
| `ORD-88` | Order `waiting for payment`, total `7015000`, tracking `JNE-12345`, `delivery_status = Out for delivery`. |
| `DLV-17` | Pengiriman seller: `id_delivery 17`, `id_apply 42`, order `#305`, customer `Budi`, bukti `proof.jpg` (1080×1920). |
| `BACKEND` | Backend lokal atau hosted dapat dijangkau; siapkan juga kondisi `BACKEND-DOWN` dengan mematikan server. |
| `IZIN-OK` / `IZIN-DENY` / `IZIN-PERMA` | Izin kamera: diberikan / ditolak sekali / ditolak permanen (centang "Jangan tanya lagi"). |

**Ringkasan teknik**

| Teknik | Fokus | Contoh |
|---|---|---|
| `EP` | Partisi input yang setara | email valid vs invalid; status order |
| `BVA` | Nilai di batas | stok `0`/`1`; password `5`/`6`; qty `1`/maks |
| `DT` | Kombinasi kondisi → aksi | tombol aksi logistik; route checkout |
| `ST` | Perpindahan状态 | checkout step 0→3; status pengiriman |
| `EG` | Skenario error tak terduga | server error, koneksi putus, izin ditolak |

---

## 1. Startup, Sesi & Logout (SES)

| ID Test Case | Modul/Fitur | Skenario uji | Teknik | Prasyarat | Langkah uji | Data uji (opsional) | Hasil yang diharapkan | Hasil aktual | Status | Prioritas | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| SES-01 | Startup | Token belum ada → splash → login | EP | Hapus data aplikasi / belum pernah login | 1. Buka aplikasi<br>2. Amati 2 detik pertama<br>3. Amati layar setelahnya | - | Splash logo tampil ±2 detik dengan transisi fade 500 ms, lalu `LoginPage`; tidak crash | - | Not Run | P0 | - |
| SES-02 | Startup | Token customer valid → langsung masuk | EP | `AKUN-C`, token `auth` tersimpan | 1. Login<br>2. Tutup aplikasi<br>3. Buka lagi | - | Langsung `CustomerMainNav` tanpa splash; badge keranjang terisi dari `cart-list` | - | Not Run | P0 | - |
| SES-03 | Startup | Token seller valid → langsung masuk + onboarding | EP | `AKUN-S`, `seller_onboarding_completed = false` | 1. Login sebagai seller<br>2. Restart aplikasi | role `seller`, `"2"`, `"SELLER"` | `SellerMainNav`; onboarding 4 langkah muncul sekali; restart berikutnya tidak muncul | - | Not Run | P0 | - |
| SES-04 | Startup | Role selain seller → customer | EP | Token dengan role `"1"` / `admin` / null | 1. Set token tersebut<br>2. Buka aplikasi | - | Masuk `CustomerMainNav` (fallback) | - | Not Run | P1 | - |
| SES-07 | Logout | Logout lalu tekan back | ST | `AKUN-C` atau `AKUN-S` | 1. Buka profil / AppBar<br>2. Konfirmasi logout<br>3. Tekan back perangkat | - | Dialog konfirmasi tampil; sesuai pilihan: token `auth` dihapus; back tidak pernah kembali ke halaman sebelumnya | - | Not Run | P0 | - |
| SES-08 | Logout | Dialog logout → Batal | DT | `AKUN-C`/`AKUN-S` | 1. Buka dialog logout<br>2. Tap `Batal` | - | Tetap di halaman, token utuh, tidak ada request logout | - | Not Run | P1 | - |

---

## 2. Login & Lockout (AUT)

| ID Test Case | Modul/Fitur | Skenario uji | Teknik | Prasyarat | Langkah uji | Data uji (opsional) | Hasil yang diharapkan | Hasil aktual | Status | Prioritas | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| AUT-01 | Login | Email & password benar (customer) | EP | Akun terdaftar | 1. Isi email & password<br>2. Tap Login | `AKUN-C` | Token tersimpan di key `auth`; masuk `CustomerMainNav`; back tidak kembali ke login | - | Not Run | P0 | - |
| AUT-02 | Login | Akun seller masuk ke navigasi seller | EP | Akun seller | 1. Login sebagai seller<br>2. Amati tujuan | `AKUN-S` | `SellerMainNav`; onboarding tampil bila belum completed | - | Not Run | P0 | - |
| AUT-03 | Login | Semua field kosong | EP | - | 1. Kosongkan email & password<br>2. Tap Login | `""` | `Email is required`, `Password is required`; tidak ada request HTTP | - | Not Run | P0 | Pesan validator selalu English |
| AUT-04 | Login | Password di bawah / di batas minimum | BVA | Akun terdaftar | 1. Isi email valid<br>2. Password 5 karakter → Login<br>3. Password 6 karakter → Login | `rahasia` (5), `rahasia1` (6) | 5 → `Password at least 6 characters`; 6 → lolos validasi client | - | Not Run | P0 | - |
| AUT-05 | Login | Format email invalid | BVA | - | 1. Coba `abc@x`, `@x.com`, `a@b.`<br>2. Tap Login | 3 nilai invalid | `Email is invalid`; `a@b.c` diterima | - | Not Run | P1 | - |
| AUT-07 | Login | Password salah 1–4 kali | EP | Akun terdaftar | 1. Ulangi login dengan password salah 4 kali<br>2. Amati snackbar & counter | password berbeda | Snackbar `Email atau kata sandi salah. N percobaan tersisa.` dengan N = 4,3,2,1; teks `Percobaan gagal: N/5` muncul | - | Not Run | P0 | - |
| AUT-08 | Login | Percobaan gagal ke-5 → lock | BVA | Akun terdaftar | 1. Gagal login 4 kali<br>2. Gagal ke-5 | - | Lock 30 detik; snackbar `Terlalu banyak kata sandi salah. Login ditunda selama 30 detik.`; tombol `Tunggu 30 detik` disabled; warning kuning | - | Not Run | P0 | - |
| AUT-09 | Login | Tap saat lock & saat cooldown habis | BVA | Sedang dalam lock | 1. Tap tombol saat lock<br>2. Tunggu 29, 30, 31 detik<br>3. Login benar | - | Tap saat lock tidak berefek; di ~30 detik tombol aktif, counter hilang; login benar berhasil & counter reset | - | Not Run | P0 | - |

---

## 3. Registrasi Akun (REG)

| ID Test Case | Modul/Fitur | Skenario uji | Teknik | Prasyarat | Langkah uji | Data uji (opsional) | Hasil yang diharapkan | Hasil aktual | Status | Prioritas | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| REG-01 | Registrasi | Daftar sebagai customer | EP | `AKUN-NEW` | 1. Pilih tab Customer<br>2. Isi semua field<br>3. Submit | nama, email, `62812xxxxxxxx`, alamat, password 6+ | `POST /register`; dialog `Register Successfuly` / `Pendaftaran Berhasil`; tombol `Login Now` → `LoginPage` | - | Not Run | P0 | - |
| REG-02 | Registrasi | Daftar sebagai seller baru | EP | `AKUN-NEW` | 1. Pilih tab Seller<br>2. Isi field<br>3. Submit | - | `POST /register/seller`; label `Store Name` & alamat workshop; dialog sukses sama | - | Not Run | P1 | - |
| REG-04 | Registrasi | Field wajib berisi spasi | BVA | - | 1. Isi nama/telepon/alamat = `"   "`<br>2. Submit | `"   "` | `Name is required`, `Phone number is required`, `Address is required` (trim) | - | Not Run | P0 | - |
| REG-05 | Registrasi | Password 5 vs 6 karakter | BVA | `AKUN-NEW` | 1. Password 5 karakter → submit<br>2. Password 6 karakter → submit | `rahasia`, `rahasia1` | 5 → `Password must be at least 6 characters`; 6 → lolos | - | Not Run | P1 | - |
| REG-06 | Registrasi | Konfirmasi password kosong / beda | BVA | `AKUN-NEW` | 1. Kosongkan konfirmasi → submit<br>2. Isi beda 1 karakter → submit | - | `Confirm password is required` / `Password does not match` | - | Not Run | P1 | - |
| REG-07 | Registrasi | Variasi format email | BVA | `AKUN-NEW` | 1. Coba `a@b.c`, `a@b.c.d`, `a@@b.c` | 3 nilai | Dua pertama lolos; `a@@b.c` → `Invalid email format` | - | Not Run | P1 | - |
| REG-08 | Registrasi | Pindah tab Customer ↔ Seller | DT | - | 1. Tap tab Seller lalu Customer<br>2. Amati header, hint, tombol | - | Header `Register As Customer` / `Register As Seller`; label & endpoint mengikuti tab; animasi ±250 ms | - | Not Run | P1 | - |

---

## 4. Elevasi Akun Customer → Seller (ELE)

| ID Test Case | Modul/Fitur | Skenario uji | Teknik | Prasyarat | Langkah uji | Data uji (opsional) | Hasil yang diharapkan | Hasil aktual | Status | Prioritas | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ELE-01 | Elevasi | Buka kartu elevasi dari profil customer | EP | `AKUN-C` | 1. Di profil customer, tap kartu **ELEVASI AKUN** | - | Form elevation terbuka dengan tab Seller aktif; header `Elevasi Akun`; email terisi otomatis & disabled/abu; field password + tombol upgrade tampil | - | Not Run | P0 | - |
| ELE-02 | Elevasi | Password customer benar | ST | `AKUN-C` | 1. Isi password akun<br>2. Tap upgrade | `rahasia123` | `PUT /account/upgrade-seller {email,password}`; token baru disimpan; snackbar `Akun berhasil ditingkatkan menjadi penjual`; langsung `SellerMainNav` + onboarding | - | Not Run | P0 | - |
| ELE-03 | Elevasi | Password kosong & 1 karakter | BVA | `AKUN-C` | 1. Kosongkan password → submit<br>2. Isi 1 karakter → submit | `""`, `a` | Kosong → `Password is required`; 1 karakter **lolos validasi client** (min-6 sengaja dilewati) → keputusan di server | - | Not Run | P1 | - |
| ELE-05 | Elevasi | Akun sudah menjadi seller | EG | Server kirim pesan sesuai | 1. Ulangi elevasi pada akun seller<br>2. Balas `{message:"Akun ini sudah menjadi penjual."}` | - | Snackbar error memakai pesan server; tidak navigasi. Client tidak punya pengecekan lokal | - | Not Run | P1 | String hanya ada di peta terjemahan, tidak dipakai UI |
| ELE-06 | Elevasi | Tap tab Customer saat mode elevasi | DT | Form elevasi terbuka | 1. Tap tab Customer<br>2. Amati field & submit | - | Mode elevasi gugur; form lengkap muncul; email bisa diubah; endpoint `POST /register`; tombol `Register Account` | - | Not Run | P1 | - |
| ELE-08 | Elevasi | Token baru diterima tapi role belum berubah | EG | Server token valid, role masih customer | 1. Elevasi sukses<br>2. Restart aplikasi | - | Saat transisi masuk `SellerMainNav`; setelah restart AuthGate mengarahkan ke `CustomerMainNav` — inkonsistensi harus dicatat | - | Not Run | P1 | Role selalu di-refetch dari `/profile` |
| ELE-10 | Elevasi | Restart setelah elevasi sukses | ST | Elevasi berhasil | 1. Tutup aplikasi<br>2. Buka lagi | - | Masuk sebagai seller (`SellerMainNav`) berdasarkan role dari `/profile` | - | Not Run | P0 | - |

---

## 5. Profil Customer (PRC)

| ID Test Case | Modul/Fitur | Skenario uji | Teknik | Prasyarat | Langkah uji | Data uji (opsional) | Hasil yang diharapkan | Hasil aktual | Status | Prioritas | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| PRC-01 | Profil Customer | Tampil data profil | EP | `AKUN-C` | 1. Buka tab Profil | - | Field terisi nama/email/telepon/alamat; avatar URL atau inisial; badge `PELANGGAN JATILUXE`; lokasi fallback `Lokasi belum diatur` bila kosong | - | Not Run | P0 | - |
| PRC-02 | Profil Customer | Ubah nama saja lalu simpan | EP | `AKUN-C` | 1. Ubah nama<br>2. Tap `SIMPAN PERUBAHAN` | nama baru | `PUT /profile` tanpa `current_password`/`password`; snackbar `Profil berhasil disimpan`; field password ikut dikosongkan | - | Not Run | P0 | - |
| PRC-03 | Profil Customer | Simpan tanpa perubahan | EP | `AKUN-C` | 1. Tap `SIMPAN PERUBAHAN` tanpa edit | - | Snackbar `Tidak ada perubahan untuk disimpan`; tidak ada request HTTP | - | Not Run | P1 | - |
| PRC-04 | Profil Customer | Password baru tanpa password saat ini | EP | `AKUN-C` | 1. Isi password baru<br>2. Simpan | `rahasia1` | Snackbar error `Kata sandi saat ini wajib diisi` | - | Not Run | P0 | - |
| PRC-05 | Profil Customer | Password baru 5 vs 6 karakter | BVA | `AKUN-C` | 1. Isi current + password 5 karakter → simpan<br>2. Ulangi dengan 6 karakter | `rahasia`, `rahasia1` | 5 → `Kata sandi baru minimal 6 karakter`; 6 → payload memuat `current_password` & `password` | - | Not Run | P1 | - |
| PRC-06 | Profil Customer | Validasi TLD email | BVA | `AKUN-C` | 1. Coba `a@x.co`, `a@x.c`, `a@x.technology` | 3 nilai | `co` lolos; `c` & `technology` → `Format email tidak valid` (TLD 2–4). Catat beda dengan regex login/register | - | Not Run | P2 | Inkonsistensi regex antar halaman |
| PRC-08 | Profil Customer | Izin kamera ditolak permanen | EP | `IZIN-PERMA` | 1. Tap avatar<br>2. Pilih `Ambil dari Kamera` | - | Snackbar `Izin kamera ditolak. Aktifkan dari pengaturan perangkat.` + aksi `Pengaturan`; tap aksi membuka `openAppSettings()` | - | Not Run | P1 | - |
| PRC-09 | Profil Customer | Izin kamera ditolak sekali | EP | `IZIN-DENY` | 1. Tap avatar → `Ambil dari Kamera` | - | Snackbar `Izin kamera diperlukan untuk mengambil foto`, tanpa aksi Pengaturan | - | Not Run | P1 | - |
| PRC-11 | Profil Customer | Upload foto profil sukses | EP | `IZIN-OK`, file foto | 1. Tap avatar → pilih galeri/kamera<br>2. Pilih foto | `profile.jpg` 1024×1024 | `POST /profile-picture` field `profile`; snackbar `Foto profil berhasil diperbarui`; avatar berubah; `http://` ditampilkan sebagai `https://` | - | Not Run | P1 | - |
| PRC-14 | Profil Customer | Koneksi putus saat memuat profil | EG | `BACKEND-DOWN` | 1. Buka profil saat server mati | - | Error view `Gagal memuat profil` + pesan + tombol `Coba Lagi`; tap tombol → fetch ulang | - | Not Run | P1 | - |
| PRC-15 | Profil Customer | Logout dari ikon AppBar | ST | `AKUN-C` | 1. Tap ikon logout<br>2. Konfirmasi `Keluar` | - | Dialog `Konfirmasi Keluar`; token dihapus; `LoginPage`; back tidak kembali | - | Not Run | P0 | - |

---

## 6. Katalog & Pencarian (CAT)

| ID Test Case | Modul/Fitur | Skenario uji | Teknik | Prasyarat | Langkah uji | Data uji (opsional) | Hasil yang diharapkan | Hasil aktual | Status | Prioritas | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| CAT-01 | Katalog | Buka katalog, data tersedia | EP | `AKUN-C` | 1. Buka tab Katalog | `P1,P2,P3` | Featured `KARYA PILIHAN` + grid 2 kolom; counter `N Desain`; tiap kartu tampil gambar, harga Rupiah, stok; urutan di-shuffle saat load normal | - | Not Run | P0 | - |
| CAT-02 | Katalog | Keyword kosong & spasi | BVA | Katalog terisi | 1. Cari `""` lalu `"   "` | `""`, `"   "` | Keduanya dianggap kosong (`trim`) → semua produk tampil | - | Not Run | P1 | - |
| CAT-03 | Katalog | Cari berdasarkan nama produk | EP | Katalog terisi | 1. Ketik `meja` | `meja` | Hanya produk dengan `product_name` mengandung `meja` tampil (P1) | - | Not Run | P0 | - |
| CAT-04 | Katalog | Cari berdasarkan jenis kayu | EP | Katalog terisi | 1. Ketik `trembesi` | `trembesi` | P1 & P3 cocok, P2 tidak | - | Not Run | P1 | - |
| CAT-06 | Katalog | Cari kategori & kata yang hanya ada di deskripsi | EP | Katalog terisi | 1. Ketik `kursi`<br>2. Ketik `deskripsi unik` | - | `kursi` → P2 tampil; `deskripsi unik` → empty state (deskripsi tidak dicari) | - | Not Run | P1 | - |
| CAT-08 | Katalog | Filter kategori eksak vs substring | EP | Kategori `Meja`, ada produk `Meja Makan` | 1. Pilih tab filter `Meja` | - | Hanya produk dengan `category == 'meja'` tampil; `Meja Makan` **tidak** tampil (equality, bukan `contains`) | - | Not Run | P1 | - |
| CAT-10 | Katalog | Keyword tanpa hasil | EP | Katalog terisi | 1. Ketik `xyz123` | `xyz123` | Empty state `Belum ada furnitur di katalog` / `Coba kata kunci atau kategori lain`, bukan layar kosong/error | - | Not Run | P1 | - |
| CAT-13 | Katalog | Tap produk membuka detail | EP | Katalog terisi | 1. Tap featured / tile P1 | - | `CustomerProductDetailPage` terbuka dengan data P1; Hero tag `customer-product-{id}` tidak error | - | Not Run | P0 | - |
| CAT-14 | Katalog | Stok habis & URL gambar http | BVA | P3 di katalog | 1. Lihat kartu P3 | - | Teks merah `Stok Habis` menggantikan jenis kayu; gambar `http://` ditampilkan sebagai `https://`, tidak crash | - | Not Run | P1 | - |

---

## 7. Detail Produk (DET)

| ID Test Case | Modul/Fitur | Skenario uji | Teknik | Prasyarat | Langkah uji | Data uji (opsional) | Hasil yang diharapkan | Hasil aktual | Status | Prioritas | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| DET-01 | Detail Produk | Detail lengkap tampil | EP | `AKUN-C` | 1. Buka detail P1 | - | Gambar, harga 24px + badge `JatiLuxe`, nama, chip kategori uppercase, chip stok; kartu `SPESIFIKASI KARYA` (kategori, kayu, stok, pengrajin) & `DESKRIPSI & DIMENSI`; deskripsi kosong → `-` | - | Not Run | P0 | - |
| DET-03 | Detail Produk | Stok habis | BVA | P3 (`stock = 0`) | 1. Buka detail P3 | - | Chip & teks `Stok Habis`; stepper plus disabled (max = 1); tombol `Tambah ke Keranjang` & `Beli Langsung` disabled | - | Not Run | P1 | - |
| DET-04 | Detail Produk | Stok tepat 1 | BVA | P2 (`stock = 1`) | 1. Buka detail P2 | - | Qty awal 1; tombol `−` dan `+` disabled (qty == max); tombol aksi aktif | - | Not Run | P1 | - |
| DET-05 | Detail Produk | Stok 4 — stepper mencapai batas | BVA | P1 (`stock = 4`) | 1. Tap `+` sampai qty 4<br>2. Tap `+` lagi & `−` | - | Qty 1→4; di qty 4 tombol `+` disabled; `−` aktif jika qty > 1 | - | Not Run | P1 | - |
| DET-06 | Detail Produk | Tambah ke keranjang sukses | EP | `AKUN-C`, P1 | 1. Atur qty 2<br>2. Tap `Tambah ke Keranjang` | qty 2 | `POST /cart {product_id:12, quantity:2}`; snackbar `Produk ditambahkan ke keranjang`; spinner saat proses; badge keranjang bertambah | - | Not Run | P0 | - |
| DET-08 | Detail Produk | Beli langsung | ST | `AKUN-C`, P1 | 1. Atur qty 2<br>2. Tap `Beli Langsung` | qty 2 | `CheckoutPage` terbuka dengan 1 item P1 × 2; tidak lewat keranjang; label sumber `Produk` | - | Not Run | P0 | - |
| DET-09 | Detail Produk | Produk tidak ditemukan | EG | Server kirim `product: null` | 1. Buka detail id tidak ada | id `999` | Error view `Produk tidak ditemukan` + tombol `Coba Lagi`; data seed tidak dipakai saat error | - | Not Run | P1 | - |

---

## 8. Keranjang (CRT)

| ID Test Case | Modul/Fitur | Skenario uji | Teknik | Prasyarat | Langkah uji | Data uji (opsional) | Hasil yang diharapkan | Hasil aktual | Status | Prioritas | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| CRT-01 | Keranjang | Fetch sukses & semua item terpilih | EP | `AKUN-C`, `CART-2` | 1. Buka tab Keranjang | - | 2 item tampil dengan harga satuan, qty, `Subtotal: Rp …`; checkbox semua tercentang; counter `2 item dipilih`; total `Rp 8.250.000` | - | Not Run | P0 | - |
| CRT-02 | Keranjang | Seleksi dipertahankan saat auto-poll | ST | `CART-2` | 1. Uncheck item 8 → tersisa `{7}`<br>2. Tunggu 15 detik | - | Poll silent hanya membuang ID yang sudah tidak ada; seleksi `{7}` tetap | - | Not Run | P1 | - |
| CRT-04 | Keranjang | Qty minimum 1 | BVA | item 7 qty 1 | 1. Tap `−` | qty 1 | Tombol `−` disabled; tap tidak mengubah data dan tidak memanggil API | - | Not Run | P1 | - |
| CRT-05 | Keranjang | Qty maksimum = stok | BVA | P1 stok 4, item 7 qty 4 | 1. Tap `+` | qty 4 | Tombol `+` disabled; tap tidak mengubah data | - | Not Run | P1 | - |
| CRT-06 | Keranjang | Qty melebihi stok (data stale) | BVA | item 7 qty 5, stok 4 | 1. Tap `−` | qty 5 | `+` disabled, `−` aktif → `PUT /cart/7 {quantity:4}`; spinner 12px saat update | - | Not Run | P2 | - |
| CRT-07 | Keranjang | Produk katalog tidak cocok | BVA | Nama produk di cart diubah | 1. Buka keranjang | - | `_matchedProduct` null → batas qty 999, gambar placeholder `image_outlined`; saat checkout `id_product` menjadi `0`. Catat potensi bug | - | Not Run | P2 | Pencocokan hanya berdasarkan `product_name` |
| CRT-09 | Keranjang | Ubah quantity sukses | EP | `CART-2` | 1. Tap `+` pada item 7 | - | `PUT /cart/7 {quantity:3}`; subtotal item & total berubah sesuai harga × qty; badge nav ikut terupdate | - | Not Run | P0 | - |
| CRT-11 | Keranjang | Hapus item dikonfirmasi | EP | `CART-2` | 1. Tap ikon hapus item 8<br>2. Pilih `Ya, Hapus` | - | Dialog `Hapus item ini dari keranjang?`; `DELETE /cart/8`; snackbar `Item dihapus dari keranjang`; item hilang & total berubah | - | Not Run | P0 | - |
| CRT-12 | Keranjang | Hapus item dibatalkan | DT | `CART-2` | 1. Tap hapus<br>2. Pilih `Batal` | - | Tidak ada `DELETE`; item tetap ada & tetap terpilih; tidak ada snackbar | - | Not Run | P1 | - |
| CRT-13 | Keranjang | Checkout tanpa item dipilih | EP | `CART-2`, semua uncheck | 1. Tap tombol Checkout | - | Snackbar error `Pilih minimal satu item`; tidak pindah halaman | - | Not Run | P0 | - |
| CRT-14 | Keranjang | Checkout dengan item terpilih | EP | `CART-2`, pilih item 7 & 8 | 1. Tap Checkout | - | `CheckoutPage` terbuka dengan 2 item yang diperkaya `id_product` & `picture`; total `Rp 8.250.000`; tidak red screen | - | Not Run | P0 | - |
| CRT-15 | Keranjang | Empty & error state | EP | Keranjang kosong / backend mati | 1. Buka keranjang kosong<br>2. Matikan server lalu buka lagi | - | Empty: `Keranjang masih kosong` + tombol `Jelajahi Katalog` (kembali ke tab 0). Error: `Gagal memuat keranjang` + `Coba Lagi`; bottom bar hilang | - | Not Run | P1 | - |

---

## 9. Checkout (CHK)

| ID Test Case | Modul/Fitur | Skenario uji | Teknik | Prasyarat | Langkah uji | Data uji (opsional) | Hasil yang diharapkan | Hasil aktual | Status | Prioritas | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| CHK-01 | Checkout | Stepper Alamat → Pengiriman → Pembayaran → Ringkasan | ST | `AKUN-C`, `CART-2` | 1. Tap `Lanjut` 3 kali<br>2. Tap back di tiap step | - | 4 indikator menyorot langkah aktif; back disabled di step 0; di step 3 hanya tombol Konfirmasi & Kembali; indikator tidak bisa di-tap untuk loncat | - | Not Run | P0 | - |
| CHK-02 | Checkout | Alamat otomatis dari profil | DT | `AKUN-C`, alamat profil ada | 1. Buka checkout tanpa alamat seed | `Jl. Mawar No. 5, Jepara` | `GET /profile` → field alamat terisi; hint `Alamat dari profil pelanggan` | - | Not Run | P0 | - |
| CHK-04 | Checkout | Alamat kosong tetap bisa lanjut | BVA | Profil alamat kosong / `/profile` gagal | 1. Biarkan alamat kosong<br>2. Lanjut sampai ringkasan | `""` | Tidak ada validator; checkout tetap lanjut & bisa konfirmasi. Catat risiko bisnis | - | Not Run | P0 | `TextFormField` tanpa `validator` |
| CHK-05 | Checkout | Pilih metode pengiriman | EP | Step Pengiriman | 1. Pilih Ekspres / Standar / Next Day | `express`, `standard`, `nextday` | Default `express`; ongkir tampil `Rp 15.000` / `Rp 8.000` / `Rp 12.000`; pilihan **hanya berpengaruh pada tampilan**, tidak dikirim ke backend | - | Not Run | P1 | - |
| CHK-06 | Checkout | Pilih metode pembayaran | EP | Step Pembayaran | 1. Pilih Transfer Bank / E-Wallet / COD | `transfer`, `ewallet`, `cod` | Default `transfer`; payload `POST /order` memuat kode sesuai pilihan | - | Not Run | P0 | - |
| CHK-07 | Checkout | Ringkasan subtotal, ongkir, total | BVA | `CART-2` | 1. Buka step Ringkasan | - | Badge `2 produk`; per item tampil **harga satuan**; baris Subtotal `Rp 8.250.000`, Pengiriman `Rp 15.000`, Total **`Rp 8.250.000`**. Ongkir tidak dijumlahkan ke total — tandai potensi bug | - | Not Run | P0 | `_total => _subtotal`; subtotal hanya muncul sekali |
| CHK-08 | Checkout | Konfirmasi & Bayar sukses | ST | `CART-2` | 1. Tap `Konfirmasi & Bayar` | `id_order: 88` (int) | Spinner saat `_isPlacing`; snackbar `Pesanan berhasil dibuat`; `pushReplacement` ke `PaymentPage`; item keranjang terpilih terhapus | - | Not Run | P0 | - |
| CHK-09 | Checkout | `id_order` bertipe string | BVA | Server kirim string | 1. Konfirmasi dengan response `id_order: "88"` | `"88"` | `as int?` gagal → hanya `_onSuccess()`, **tetap di checkout** tanpa feedback. Catat potensi bug | - | Not Run | P1 | - |
| CHK-11 | Checkout | Direct Buy dari detail | DT | `AKUN-C`, P1 | 1. Beli langsung P1 × 2<br>2. Konfirmasi | qty 2 | `POST /order {items:[{id_product:12,quantity:2}], shipping_address, payment_method:'transfer'}`; alamat profil dipakai bila kosong | - | Not Run | P0 | - |
| CHK-12 | Checkout | Checkout dari keranjang tidak mengirim alamat/metode | DT | `CART-2` | 1. Ubah alamat & metode<br>2. Konfirmasi | `selectedCartIds:[7,8]` | `POST /order/partial {selected_cart_ids:[7,8]}` **tanpa** alamat & payment_method — inkonsistensi kontrak harus dicatat | - | Not Run | P1 | - |
| CHK-13 | Checkout | Tombol "Kembali ke keranjang" | ST | Step Ringkasan | 1. Tap `Kembali ke keranjang` | - | Perilaku aktual: hanya kembali ke step 2 (atau tetap step 0), **tidak** `Navigator.pop` ke keranjang. Tandai potensi bug | - | Not Run | P1 | - |
| CHK-14 | Checkout | Layar kecil 360×640 | EP | Perangkat/ukuran kecil | 1. Buka tiap step<br>2. Scroll ke tombol bawah | 360×640 | `SingleChildScrollView` + `Expanded`; tombol full-width tetap terlihat & bisa diketuk; tidak overflow/red screen | - | Not Run | P0 | - |
| CHK-15 | Checkout | `GET /profile` gagal saat checkout | EG | `BACKEND` partial | 1. Buka checkout<br>2. `/profile` gagal | - | Tidak ada snackbar; alamat kosong; pengguna tetap bisa lanjut & konfirmasi | - | Not Run | P1 | - |

---

## 10. Halaman Pembayaran (PAY)

| ID Test Case | Modul/Fitur | Skenario uji | Teknik | Prasyarat | Langkah uji | Data uji (opsional) | Hasil yang diharapkan | Hasil aktual | Status | Prioritas | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| PAY-01 | Pembayaran | Muncul setelah checkout | ST | Checkout sukses | 1. Konfirmasi pesanan | - | Halaman `PEMBAYARAN` **menggantikan** checkout (`pushReplacement`); back tidak kembali ke checkout | - | Not Run | P0 | - |
| PAY-02 | Pembayaran | Status awal menunggu pembayaran | EP | `ORD-88` belum dibayar | 1. Buka halaman pembayaran | - | Kartu `Menunggu pembayaran` (warning), total, nomor pesanan, tanggal `dd MMM yyyy, HH:mm`; form metode & tombol `Bayar Sekarang` tampil | - | Not Run | P0 | - |
| PAY-03 | Pembayaran | Ganti metode pembayaran | EP | Belum lunas | 1. Pilih Transfer Bank / E-Wallet / COD | - | Pilihan berubah; payload `PUT /payments` mengirim **label** (`Transfer Bank`, `E-Wallet`, `Cash on Delivery`) bukan kode | - | Not Run | P1 | Format ganda dengan kode saat checkout |
| PAY-04 | Pembayaran | Bayar sukses | ST | Belum lunas | 1. Pilih metode<br>2. Tap `Bayar Sekarang` | - | Snackbar `Pembayaran berhasil dikonfirmasi`; `pop(true)`; detail pesanan di-refetch & status berubah | - | Not Run | P0 | - |
| PAY-06 | Pembayaran | Order sudah lunas | EP | `payment_status = 'paid off'` | 1. Buka pembayaran order lunas | `paid off`, `Paid Off` | Kartu `Lunas` hijau; `Pembayaran terverifikasi`; `Pesanan Anda sedang disiapkan pengrajin.`; tombol `Lihat Pesanan`; form & tombol Bayar hilang. Case-insensitive | - | Not Run | P1 | - |
| PAY-07 | Pembayaran | Order dibatalkan dibuka di halaman bayar | EG | Order `canceled`, `payment_status != 'paid off'` | 1. Buka PaymentPage untuk order tersebut | - | Perilaku aktual: form pembayaran tetap tampil (tidak ada guard `canceled`). Tandai celah fungsional | - | Not Run | P1 | - |
| PAY-08 | Pembayaran | Metode tersimpan saat dibuka dari detail | EP | Order punya `payment_method = 'ewallet'` | 1. Di detail pesanan tap `Bayar Sekarang` | - | Pilihan awal tetap **Transfer Bank** (`initialPaymentMethod` tidak dikirim). Catat potensi bug | - | Not Run | P2 | - |
| PAY-11 | Pembayaran | Navigasi back | ST | - | 1. Tekan back / ikon AppBar | - | `pop(false)`; dari checkout kembali ke navigasi utama, dari detail kembali ke detail tanpa perubahan | - | Not Run | P1 | - |
| PAY-12 | Pembayaran | Status `'paid'` / `'Lunas'` | BVA | Server kirim varian status | 1. Buka order dengan `payment_status = 'paid'` | - | Tetap dianggap **belum lunas** (hanya `'paid off'` yang dikenali). Catat jika kontrak backend berbeda | - | Not Run | P2 | - |

---

## 11. Pesanan Customer (ORD)

| ID Test Case | Modul/Fitur | Skenario uji | Teknik | Prasyarat | Langkah uji | Data uji (opsional) | Hasil yang diharapkan | Hasil aktual | Status | Prioritas | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ORD-01 | Pesanan | Pesanan baru langsung tampil | EP | Checkout/pembayaran sukses | 1. Buka tab Pesanan | - | Order terbaru tampil tanpa restart aplikasi; `onOrderCreated()` + refresh saat tab dipilih | - | Not Run | P0 | - |
| ORD-02 | Pesanan | Filter Semua/Berlangsung/Selesai/Dibatalkan | DT | Beberapa order dengan status berbeda | 1. Tap tiap filter | `Process`, `finished`, `canceled`, `Finished` | Semua = semua; Berlangsung = status bukan `finished`/`canceled`; Selesai = `finished` (case-insensitive); Dibatalkan = `canceled` | - | Not Run | P0 | - |
| ORD-03 | Pesanan | Label status kartu | EP | Order dengan status beragam | 1. Lihat badge status | `canceled`, `finished`, `Arrived`, `waiting for payment`, `Out for delivery`, `Process` | Dibatalkan / Selesai / Selesai / Menunggu Pembayaran / Dikirim / Diproses | - | Not Run | P1 | - |
| ORD-04 | Pesanan | Cue aksi pada kartu | DT | `ORD-88` | 1. Lihat kartu | - | `waiting for payment` → `Bayar Sekarang`; `Out for delivery` → `Konfirmasi Terima`; else `Lihat Detail`. Tap kartu tetap membuka detail | - | Not Run | P1 | - |
| ORD-05 | Pesanan | Refresh daftar pesanan | EP | `AKUN-C` | 1. Tap ikon sync `Muat ulang`<br>2. Pull-to-refresh<br>3. Tunggu 15 detik | - | `GET /orders` + `order-tracking` dijalankan; auto-poll hanya saat tab aktif & app resumed; tidak ada shuffle | - | Not Run | P1 | - |
| ORD-06 | Pesanan | Empty & error state | EP | Tidak ada order / server mati | 1. Buka tab Pesanan | - | Empty: `Belum ada pesanan` + tombol `Jelajahi Katalog`. Error: `Gagal memuat daftar pesanan` + `Coba Lagi` | - | Not Run | P1 | - |
| ORD-07 | Pesanan | Detail pesanan lengkap | EP | `ORD-88` | 1. Tap kartu | - | Blok: status+tanggal+no. resi; timeline 4 tahap; upload bukti (jika `Out for delivery`); pembayaran (jika waiting); rincian produk + metode + total; tombol batal (jika diizinkan) | - | Not Run | P0 | - |
| ORD-08 | Pesanan | Timeline 4 tahap | ST | Order berstatus beragam | 1. Buka detail tiap order | - | Pesanan Dibuat selalu done; Diproses Pengrajin done jika paid; Dalam Pengiriman aktif jika Out/Arrived/finished; Pesanan Tiba done jika Arrived/finished. Order canceled → timeline disembunyikan | - | Not Run | P0 | - |
| ORD-09 | Pesanan | Batalkan pesanan | ST | Order `waiting for payment` | 1. Tap `Batalkan Pesanan`<br>2. Konfirmasi | - | Dialog `Batalkan Pesanan` + peringatan tidak bisa dikembalikan; `PUT /order/{id}/cancel {}`; snackbar `Pesanan berhasil dibatalkan`; status → Dibatalkan; detail di-refetch | - | Not Run | P0 | - |
| ORD-10 | Pesanan | Dialog batal → "Kembali" | DT | Order bisa dibatalkan | 1. Buka dialog<br>2. Tap `Kembali` | - | Tidak ada `PUT cancel`; status tidak berubah; tidak ada snackbar | - | Not Run | P1 | - |
| ORD-11 | Pesanan | Batal tidak tersedia pada status lanjutan | DT | Order `Out for delivery` / `Arrived` / `finished` | 1. Buka detail tiap order | - | Tombol batal **tidak tampil** pada ketiga status tersebut | - | Not Run | P1 | - |
| ORD-12 | Pesanan | Izin kamera ditolak saat upload bukti | EP | `IZIN-PERMA` / `IZIN-DENY`, order `Out for delivery` | 1. Tap `Pilih atau Ambil Foto Bukti`<br>2. Pilih kamera | - | Perma: snackbar `Izin kamera ditolak. Aktifkan dari pengaturan perangkat.` + aksi `Pengaturan`. Deny: `Izin kamera diperlukan untuk mengambil foto`. Tidak ada picker | - | Not Run | P0 | - |
| ORD-13 | Pesanan | Preview bukti 9:16 & ganti foto | BVA | `IZIN-OK`, file foto | 1. Pilih foto dari galeri/kamera | `1280×1280` | `AspectRatio(9/16)`, lebar maks 220, `BoxFit.contain` (letterbox, tidak terdistorsi); tombol `Ganti Foto` & `Kirim Bukti Penerimaan` tampil | - | Not Run | P0 | - |
| ORD-14 | Pesanan | Kirim bukti sukses | EP | Preview sudah ada | 1. Tap `Kirim Bukti Penerimaan` | `proof.jpg` | `POST /delivery/{id}/confirm` multipart field `proof`; snackbar `Bukti penerimaan berhasil dikirim ke pengrajin`; preview hilang; detail di-refetch; `_hasChanges = true` | - | Not Run | P0 | - |
| ORD-18 | Pesanan | `delivery_status` huruf kecil | BVA | `delivery_status = 'out for delivery'` | 1. Buka detail | - | Upload bukti **tidak tampil** (perbandingan case-sensitive). Catat jika backend mengirim varian huruf | - | Not Run | P2 | - |
| ORD-19 | Pesanan | Bayar dari detail pesanan | ST | Order `waiting for payment` | 1. Tap `Bayar Sekarang`<br>2. Bayar di PaymentPage | - | `pop(true)` → detail di-refetch; status jadi Diproses; tombol Bayar hilang; saat back ke daftar, daftar ikut di-refetch (`changed == true`) | - | Not Run | P0 | - |
| ORD-20 | Pesanan | Back dari detail setelah ada perubahan | ST | `_hasChanges = true` | 1. Bayar/batal/kirim bukti<br>2. Tekan back / AppBar | - | `PopScope(canPop:false)` mengembalikan hasil ke daftar; daftar di-refetch; tidak keluar halaman terus | - | Not Run | P1 | - |
| ORD-21 | Pesanan | `order_status = Finished` tapi `delivery_status = Arrived` | EP | Data seed sesuai | 1. Buka daftar & detail | - | Label Selesai; timeline semua done; tombol bayar/upload/batal tidak ada; tracking number tampil | - | Not Run | P1 | - |

---

## 12. Onboarding Penjual (ONB)

| ID Test Case | Modul/Fitur | Skenario uji | Teknik | Prasyarat | Langkah uji | Data uji (opsional) | Hasil yang diharapkan | Hasil aktual | Status | Prioritas | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ONB-01 | Onboarding | Muncul otomatis pertama kali | EP | `AKUN-S`, `seller_onboarding_completed = false` | 1. Login seller | - | Tutorial 4 langkah muncul otomatis via `addPostFrameCallback`; langkah 1 `LANGKAH 1 DARI 4` / `Kenali Ruang Kendali Toko`; progress 4 segmen & counter `1/4` | - | Not Run | P1 | - |
| ONB-03 | Onboarding | Skip tutorial | ST | Tutorial terbuka | 1. Tap `LEWATI` di langkah 1 | - | `markCompleted(true)` dipanggil; tutorial tidak muncul lagi setelah restart (skip = selesai dari sisi persistensi) | - | Not Run | P2 | - |
| ONB-04 | Onboarding | Selesaikan sampai langkah 4 | ST | Tutorial terbuka | 1. Lanjut ke langkah 4<br>2. Tap `Mulai Berjualan` | - | Flag completed = true; masuk dashboard; tidak muncul lagi setelah restart | - | Not Run | P1 | - |
| ONB-05 | Onboarding | Buka ulang dari ikon bantuan | EP | Flag sudah completed | 1. Tap ikon `Panduan Toko` di AppBar | - | Tutorial terbuka kembali dari langkah 1; setelah selesai flag tetap `true` | - | Not Run | P2 | - |
| ONB-07 | Onboarding | Ganti bahasa saat tutorial terbuka | EG | Tutorial terbuka | 1. Ganti ID → EN | - | Teks onboarding **tetap Bahasa Indonesia** (tidak memakai `.tr`). Catat inkonsistensi i18n | - | Not Run | P2 | - |

---

## 13. Dashboard Penjual (DSH)

| ID Test Case | Modul/Fitur | Skenario uji | Teknik | Prasyarat | Langkah uji | Data uji (opsional) | Hasil yang diharapkan | Hasil aktual | Status | Prioritas | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| DSH-01 | Dashboard | Ringkasan tampil lengkap | EP | `AKUN-S`, ada transaksi & produk | 1. Buka tab Ringkasan | - | `TOTAL PENDAPATAN TERVERIFIKASI` dari `total_sales`, `N Desain`, `M Unit`, `N Transaksi`; header workshop atau fallback `Workshop Jepara` / `Jepara, Jawa Tengah` | - | Not Run | P0 | - |
| DSH-02 | Dashboard | Buku transaksi penjualan | EP | Ada order selesai | 1. Lihat daftar transaksi | - | Satu baris per pesanan; `Pesanan #id • status`, tanggal `pay_date ?? order_date`, metode `payment_method ?? 'Transfer'`, nominal `total_price`; **tidak ada subtotal ganda** | - | Not Run | P0 | - |
| DSH-03 | Dashboard | Belum ada transaksi | EP | Akun baru | 1. Buka Ringkasan | - | Empty state `Belum ada riwayat transaksi penjualan terbayar`; metrik pendapatan `Rp 0` | - | Not Run | P1 | - |
| DSH-04 | Dashboard | `total_sales` vs jumlah baris tidak konsisten | EG | `total_sales = 100000`, 3 baris × 50000 | 1. Seed data tersebut<br>2. Buka Ringkasan | - | UI menampilkan `Rp 100.000`, `3 Transaksi`, baris 50rb × 3 tanpa validasi silang. Catat potensi bug subtotal/duplikasi | - | Not Run | P1 | - |
| DSH-05 | Dashboard | Partial failure `GET /sales` | DT | `/sales` gagal, endpoint lain sukses | 1. Buat `/sales` gagal<br>2. Buka Ringkasan | - | `Rp 0` & `0 pesanan` & empty transaksi, **tanpa error view** (error ditelan `catchError`) | - | Not Run | P2 | - |
| DSH-06 | Dashboard | Semua endpoint gagal | DT | `BACKEND-DOWN` | 1. Matikan server<br>2. Buka Ringkasan | - | Tetap menampilkan angka 0/default, bukan error view. Catat risiko angka menyesatkan | - | Not Run | P2 | - |
| DSH-07 | Dashboard | Refresh manual & kartu navigasi | EP | `AKUN-S` | 1. Pull-to-refresh<br>2. Tap ikon sync<br>3. Tap kartu `KOLEKSI AKTIF` / `TOTAL STOK KAYU` / ribbon logistik | - | Data di-refetch; kartu metrik → tab Inventaris; ribbon `Otorisasi Logistik & Pengiriman` → tab Logistik | - | Not Run | P1 | - |
| DSH-09 | Dashboard | Upload foto workshop dari dashboard | EP | `AKUN-S`, `IZIN-OK` | 1. Tap avatar → `Ambil dari Kamera` / `Pilih dari Galeri` | - | `POST /profile-picture` field `profile`; snackbar **Inggris** `Profile picture successfully updated` (tidak via `.tr`) — catat inkonsistensi i18n | - | Not Run | P2 | - |
| DSH-10 | Dashboard | Izin kamera ditolak di dashboard | EG | `IZIN-PERMA` | 1. Tap avatar → kamera | - | Tidak ada `Permission.camera.request()` di halaman ini; perilaku tidak konsisten dengan profil. Tandai sebagai potensi bug | - | Not Run | P2 | - |

---

## 14. Inventaris Penjual (INV)

| ID Test Case | Modul/Fitur | Skenario uji | Teknik | Prasyarat | Langkah uji | Data uji (opsional) | Hasil yang diharapkan | Hasil aktual | Status | Prioritas | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| INV-01 | Inventaris | Tambah produk lengkap + foto | EP | `AKUN-S`, `IZIN-OK` | 1. Buka tab Inventaris<br>2. Tambah produk dengan foto<br>3. Submit | `P4` | `POST /product` multipart field `picture` + 6 field; snackbar `Karya mebel jati berhasil didaftarkan ke etalase`; sheet tutup; daftar +1; top bar `N Desain Terdaftar` naik | - | Not Run | P0 | - |
| INV-02 | Inventaris | Tambah produk tanpa foto | EP | `AKUN-S` | 1. Isi field valid, tanpa foto<br>2. Submit | - | Snackbar `Foto karya mebel jati wajib diunggah`; **tidak ada request HTTP**; sheet tetap terbuka | - | Not Run | P0 | - |
| INV-03 | Inventaris | Nama hanya spasi | BVA | `AKUN-S` | 1. Isi nama `"   "`<br>2. Submit | `"   "` | `Nama wajib diisi` (trim) | - | Not Run | P0 | - |
| INV-04 | Inventaris | Harga 0, negatif, desimal | BVA | `AKUN-S` | 1. Coba `0`, `-5000`, `12500000.5` | 3 nilai | `0` & negatif → `Harga tidak valid`; desimal `12500000.5` diterima (`num.tryParse`) — tampilan Rupiah memotong desimal menjadi `12500000` | - | Not Run | P0 | - |
| INV-05 | Inventaris | Stok 0, 1, -1, 1.5 | BVA | `AKUN-S` | 1. Coba tiap nilai stok | `0`, `1`, `-1`, `1.5` | `0` & `1` valid; `0` menampilkan badge `Stok Habis`; `-1` & `1.5` → `Stok >= 0` | - | Not Run | P0 | - |
| INV-06 | Inventaris | Deskripsi kosong | EP | `AKUN-S` | 1. Kosongkan deskripsi → submit | - | `Deskripsi wajib diisi` | - | Not Run | P1 | - |
| INV-07 | Inventaris | Edit tanpa mengganti foto | DT | `AKUN-S`, produk ada | 1. Tap pensil<br>2. Ubah harga 13.000.000<br>3. Simpan tanpa foto | - | `PUT /product/{id}` JSON; snackbar `Karya jati berhasil diperbarui`; gambar lama tetap tampil | - | Not Run | P0 | - |
| INV-08 | Inventaris | Edit dengan foto baru | DT | `AKUN-S` | 1. Ubah data & ganti foto<br>2. Simpan | `meja-baru.jpg` | `putMultipart /product/{id}`; snackbar sukses; gambar berubah | - | Not Run | P1 | - |
| INV-09 | Inventaris | Default kategori & jenis kayu | EP | `AKUN-S` | 1. Buka form tambah | - | Kategori = id pertama dari `/categories`; jenis kayu = `Jati TPK Perhutani`; keduanya tidak bisa null | - | Not Run | P1 | - |
| INV-10 | Inventaris | Data lama dengan kategori/jenis kayu unknown | EG | Produk `id_category = 99`, `wood_type = 'Jati Langka'` | 1. Buka form edit produk tersebut | - | Form tetap terbuka; kategori & jenis kayu lama otomatis ditambahkan ke dropdown (mencegah assert error) | - | Not Run | P1 | - |
| INV-11 | Inventaris | Hapus produk dikonfirmasi | EP | `AKUN-S` | 1. Tap hapus<br>2. Konfirmasi `Hapus` | - | Dialog `Delete Karya Jati` + kalimat konfirmasi; `DELETE /product/{id}`; snackbar `Produk berhasil dihapus dari etalase`; daftar di-refresh | - | Not Run | P0 | - |
| INV-12 | Inventaris | Hapus dibatalkan | DT | `AKUN-S` | 1. Buka dialog hapus<br>2. Tap `Batal` | - | Tidak ada `DELETE`; produk tetap ada; tidak ada snackbar | - | Not Run | P1 | - |
| INV-13 | Inventaris | Cari & filter produk | EP | Beberapa produk | 1. Ketik `JATI`<br>2. Coba `meja ` dengan spasi<br>3. Pilih chip kategori `Meja` | - | Pencarian case-insensitive & di-trim, cocok `product_name`/`wood_type`/`category`; chip filter menyaring kategori; tombol clear muncul | - | Not Run | P1 | - |
| INV-14 | Inventaris | Empty state saat filter tanpa hasil | EG | `AKUN-S` | 1. Cari `xyz123` | - | Muncul `Belum Ada Koleksi Jati` + CTA `Tambah Karya Pertama` (pesan menyesatkan untuk hasil filter). Catat potensi bug | - | Not Run | P2 | - |
| INV-15 | Inventaris | Error state & retry | EG | `BACKEND-DOWN` | 1. Buka Inventaris saat server mati | - | `Gagal Memuat Inventaris` + `Muat Ulang`; response dengan pesan `empty` → daftar kosong bukan error | - | Not Run | P1 | - |
| INV-16 | Inventaris | Izin kamera ditolak saat tambah foto | EG | `IZIN-PERMA` | 1. Form tambah → pilih foto → kamera | - | Perilaku aktual: **tidak ada penanganan permission** di halaman ini (berbeda dengan profil) — bisa silent/gagal tanpa snackbar. Tandai potensi bug | - | Not Run | P1 | Tidak ada `permission_handler` di inventory |
| INV-18 | Inventaris | URL foto `http://` | EP | Produk dengan URL http | 1. Buka form edit produk tersebut | - | URL dinormalisasi ke `https://` sebelum ditampilkan; gambar tampil atau error icon, tidak crash | - | Not Run | P2 | - |

---

## 15. Logistik Penjual (DLV)

| ID Test Case | Modul/Fitur | Skenario uji | Teknik | Prasyarat | Langkah uji | Data uji (opsional) | Hasil yang diharapkan | Hasil aktual | Status | Prioritas | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| DLV-01 | Logistik | Daftar pengiriman aktif & selesai | EP | `AKUN-S`, ada pengiriman | 1. Buka tab Logistik<br>2. Pilih tab Aktif / Selesai | `DLV-17` | Aktif = `In process` atau `Out for delivery`; Selesai = `Arrived` atau `order_status = Finished`; kartu tampil resi, status pill, nama customer, ringkasan produk, total Rupiah | - | Not Run | P0 | - |
| DLV-02 | Logistik | Update status menjadi Out for delivery | ST | Order `In process` | 1. Tap `Perbarui Status`<br>2. Tap `Tandai "Dikirim" — Barang Keluar Gudang` | `id_delivery 17` | `PUT /delivery/17/status {delivery_status:'Out for delivery'}`; snackbar `Status armada diperbarui ke "Out for delivery"`; daftar di-refetch; pill berubah `Dikirim` | - | Not Run | P0 | - |
| DLV-03 | Logistik | Status Out for delivery | ST | Setelah DLV-02 | 1. Buka sheet `Perbarui Status` | - | Panel `Menunggu konfirmasi penerimaan dari pelanggan`; **tidak ada** tombol lanjut ke Arrived dari sisi seller | - | Not Run | P1 | - |
| DLV-04 | Logistik | Bukti diunggah customer → Arrived | EP | Customer kirim bukti | 1. Customer upload proof<br>2. Seller buka Logistik | - | Card pindah ke tab Selesai; pill `Tiba`; ribbon `Transaksi selesai — Barang diterima kolektor` setelah seller selesaikan | - | Not Run | P0 | - |
| DLV-05 | Logistik | Kombinasi tombol aksi pada kartu | DT | Berbagai kombinasi status | 1. Siapkan 7 kombinasi `proof`/`id_apply`/`order_status`/`delivery_status`<br>2. Amati tombol | lihat Catatan | `Perbarui Status` tampil jika `delivery_status != Arrived`; `Selesaikan` tampil jika `proof` ada & `id_apply != null` & order belum Finished. Baris `proof ada + In process` memperlihatkan `Selesaikan` terlalu awal — **temuan bug** | - | Not Run | P1 | `canFinish` tidak mengecek `delivery_status` |
| DLV-06 | Logistik | Lihat & zoom foto bukti | EP | Card dengan `proof` | 1. Tap `Lihat Foto`<br>2. Pinch zoom in/out | `proof.jpg 1080×1920` | Dialog `BUKTI PENERIMAAN BARANG`; `AspectRatio 9/16`, `BoxFit.contain`, `InteractiveViewer` min 0.5 / max 4; tombol `Tutup` berfungsi | - | Not Run | P0 | - |
| DLV-07 | Logistik | Gambar bukti gagal dimuat | EG | URL proof tidak dapat diakses / `http://` | 1. Buka dialog bukti | - | URL http dinormalisasi ke https; box `Gagal memuat gambar bukti`; dialog tidak crash; `Tutup` tetap bekerja | - | Not Run | P2 | - |
| DLV-08 | Logistik | Selesaikan pesanan | ST | `proof` ada, `id_apply` ada, order belum Finished | 1. Tap `Selesaikan`<br>2. Konfirmasi dialog | `id_apply 42` | Dialog `Selesaikan Pesanan`; `PUT /delivery-apply/42/finish {}`; snackbar `Pesanan telah diselesaikan`; ribbon hijau tampil | - | Not Run | P0 | - |
| DLV-09 | Logistik | Dialog selesaikan → Batal | DT | Card bisa diselesaikan | 1. Buka dialog<br>2. Tap `Batal` | - | Tidak ada `PUT finish`; tidak ada snackbar; status tidak berubah | - | Not Run | P1 | - |
| DLV-10 | Logistik | Selesaikan saat status masih In process | EG | `proof` ada tapi `delivery_status = In process` | 1. Buka kartu<br>2. Tap `Selesaikan` | - | Tombol tetap tampil & transaksi bisa diselesaikan lebih awal. Tandai temuan bug alur | - | Not Run | P1 | - |
| DLV-11 | Logistik | Double-tap tombol Selesaikan | EG | Card bisa diselesaikan | 1. Tap `Selesaikan` dua kali cepat | - | Tidak ada guard `_isMutating` → dua request terkirim. Catat risiko duplikasi | - | Not Run | P2 | - |
| DLV-13 | Logistik | Empty state | EP | Tidak ada pengiriman | 1. Buka tab Aktif<br>2. Buka tab Selesai | - | `Tidak ada pengiriman aktif` / `Belum ada pesanan selesai` + sub-teks | - | Not Run | P2 | - |
| DLV-14 | Logistik | Efek ke dashboard penjual | ST | Setelah selesaikan pesanan | 1. Selesaikan<br>2. Buka tab Ringkasan | - | Dashboard **tidak** di-refresh eksplisit; `BUKU TRANSAKSI PENJUALAN` bertambah setelah polling ≤15 detik atau pull/sync manual | - | Not Run | P1 | - |
| DLV-15 | Logistik | Efek ke timeline customer | ST | Seller update status | 1. Seller tandai Dikirim<br>2. Customer buka detail pesanan | - | Timeline step `Dalam Pengiriman` aktif; setelah Arrived/finished step `Pesanan Tiba` done; upload bukti customer tersedia hanya saat `Out for delivery` | - | Not Run | P0 | - |

---

## 16. Lokalisasi, Format & Tampilan (LOC)

| ID Test Case | Modul/Fitur | Skenario uji | Teknik | Prasyarat | Langkah uji | Data uji (opsional) | Hasil yang diharapkan | Hasil aktual | Status | Prioritas | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LOC-01 | Lokalisasi | Ganti Bahasa Indonesia → English | EP | `LanguageSwitcher` tersedia | 1. Pilih `English` | - | Label di halaman utama (login, register, katalog, keranjang, checkout, pembayaran, pesanan, dashboard, inventaris, logistik, profil) berubah ke English | - | Not Run | P1 | - |
| LOC-02 | Lokalisasi | Ganti kembali ke Indonesia | EP | Bahasa `en` | 1. Pilih `Bahasa Indonesia` | - | Label kembali Bahasa Indonesia; `app_language = 'id'` tersimpan | - | Not Run | P1 | - |
| LOC-03 | Lokalisasi | Route yang sudah dibuka ikut berubah | EP | Halaman terbuka | 1. Buka detail produk<br>2. Ganti bahasa | - | `TText` langsung listen ke notifier → teks ikut berubah tanpa rebuild manual | - | Not Run | P2 | Ada test `l10n_rebuild_test.dart` |
| LOC-04 | Lokalisasi | Hint & tooltip | EP | `L10nBuilder` aktif | 1. Ganti bahasa<br>2. Lihat hint/tooltip | - | Hint & tooltip via `.tr(context)` ikut berubah (mis. `Semua` → `All`) | - | Not Run | P2 | - |
| LOC-05 | Lokalisasi | String yang tidak ikut diterjemahkan | EG | Mode ID | 1. Lihat validator login/register<br>2. Buka onboarding seller<br>3. Upload avatar dashboard | - | Validator tetap English; teks onboarding tetap Indonesia; snackbar avatar dashboard tetap `Profile picture successfully updated`. Catat inkonsistensi i18n | - | Not Run | P2 | - |
| LOC-06 | Format | Mata uang Rupiah | BVA | - | 1. Amati harga di katalog/dashboard/checkout | `null`, `abc`, `0`, `999`, `1000`, `3500000`, `-2500`, `1500.99` | `Rp 0`, `Rp 0`, `Rp 0`, `Rp 999`, `Rp 1.000`, `Rp 3.500.000`, `- Rp 2.500`, `Rp 1.500` (desimal dipotong, bukan dibulatkan) | - | Not Run | P2 | - |
| LOC-07 | Format | Tanggal | BVA | - | 1. Amati tanggal order/pengiriman | `null`, `2026-11-29T10:30:00`, `not-a-date` | `-`, `29 Nov 2026, 10:30`, `not-a-date` (string asli dikembalikan saat parse gagal) | - | Not Run | P2 | - |
| LOC-08 | Tampilan | Rotasi ke landscape | EG | Android/iOS | 1. Putar perangkat saat katalog/checkout/detail pesanan terbuka | landscape | Tidak crash; konten tetap bisa di-scroll; grid & preview 9:16 menyesuaikan (mungkin lebih sempit); tidak ada overflow | - | Not Run | P2 | `configChanges` Android & orientasi iOS sudah diizinkan |
| LOC-10 | Tampilan | Dialog bisa ditutup | EP | Semua dialog | 1. Buka dialog hapus/batal/konfirmasi<br>2. Tap `Batal` / back | - | Semua dialog dapat ditutup; tidak ada dialog yang mengunci UI selain dialog sukses register (tap luar tidak menutup, back masih bisa) | - | Not Run | P1 | - |

---

## 17. Alur Lintas Peran / End-to-End (E2E)

| ID Test Case | Modul/Fitur | Skenario uji | Teknik | Prasyarat | Langkah uji | Data uji (opsional) | Hasil yang diharapkan | Hasil aktual | Status | Prioritas | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| E2E-01 | Lintas peran | Siklus pesanan penuh | ST | `AKUN-C`, `AKUN-S`, produk P1 stok > 0 | 1. Customer: checkout P1 → bayar<br>2. Seller: Logistik → tandai Dikirim<br>3. Customer: pesanan → upload bukti<br>4. Seller: verifikasi & selesaikan<br>5. Cek dashboard & timeline customer | - | Status berjalan: Dibuat → Diproses → Dikirim → Arrived → Finished; transaksi tercatat di dashboard seller; timeline customer semua tahap done | - | Not Run | P0 | Uji dengan dua akun berbeda |
| E2E-02 | Lintas peran | Isolasi data antar akun | EP | Dua akun customer & dua seller | 1. Login A → pesan & lihat data<br>2. Logout → login B → lihat data | - | Keranjang, pesanan, dan inventaris tidak tercampur antar akun | - | Not Run | P0 | - |
| E2E-03 | Lintas peran | Elevasi → jual → customer beli | ST | `AKUN-C` | 1. Elevasi menjadi seller<br>2. Tambah produk P4<br>3. Login customer lain → beli P4 | - | Role seller aktif tanpa logout; produk tampil di katalog customer; order masuk ke logistik seller | - | Not Run | P0 | - |
| E2E-04 | Lintas peran | Restart di setiap tahap kritis | ST | `AKUN-C`/`AKUN-S` | 1. Restart setelah login, elevasi, checkout, bayar, upload bukti | - | Sesi bertahan (token `auth`); data tetap konsisten; role di-refetch dari `/profile` | - | Not Run | P1 | - |

---

## Template Lapor Bug

```text
ID Checklist   : CHK-08
Tanggal        : 2026-11-29
Perangkat      : SM A225F / Android 14 / laidar 360x640
Backend        : lokal 10.0.2.2:3000 / hosted
Role           : customer / seller
Bahasa         : Indonesia / English
Langkah ulang  :
  1. ...
  2. ...
Hasil aktual   : ...
Hasil expected : ... (salin dari kolom "Hasil yang diharapkan")
Bukti          : screenshot / logcat / body response
Severity       : P0 / P1 / P2
Status         : Fail / Blocked
Catatan        : ID bug / link issue
```

## Catatan eksekusi

- Isi kolom **Hasil aktual** dengan teks snacksbar/error **apa adanya** sebelum mengedit/normalisasi — ini penting untuk melacak pesan backend.
- Tandai `Blocked` bila endpoint backend belum tersedia; cantumkan endpoint yang dibutuhkan di Catatan.
- Uji ulang setelah setiap perubahan backend, terutama `login`, `upgrade-seller`, `cart-list`, `order`, `payments`, `sales`, `delivery`, dan `delivery-apply`.
- Temuan prioritas yang sudah diidentifikasi dari analisis dan perlu diverifikasi saat eksekusi:
  1. Ongkir tidak dijumlahkan ke Total checkout (CHK-07).
  2. `Selesaikan` tersedia sebelum status `Out for delivery`/`Arrived` (DLV-05, DLV-10).
  3. Tidak ada penanganan izin kamera di inventaris & avatar dashboard (INV-16, DSH-10).
  4. Dashboard menelan error HTTP dan menampilkan angka 0 (DSH-05, DSH-06).
  5. Tombol "Kembali ke keranjang" tidak benar-benar kembali (CHK-13).
  6. Inkonsistensi format `payment_method`: kode saat buat order, label saat bayar (CHK-06, PAY-03).
  7. Validasi email berbeda antar login/register dan profil (AUT-05, PRC-06).
  8. String onboarding & snackbar avatar tidak mengikuti pergantian bahasa (ONB-07, LOC-05).

