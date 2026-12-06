# Kantin Kampus

Aplikasi pemesanan makanan kantin berbasis Flutter. Mahasiswa memilih menu, mengatur porsi, mengisi keranjang, lalu checkout dengan nomor meja.

Proyek ini dibuat untuk **Praktikum Pertemuan 5: State Management, Navigasi, dan Form** pada mata kuliah **Pemrograman Aplikasi Bergerak (SIF1505)**.

## Identitas

| | |
|---|---|
| Nama | Almas Yuri Aprilian |
| NIM | 2410020106 |
| Kelas | SI 5A Reg BJB |
| Mata kuliah | Pemrograman Aplikasi Bergerak (SIF1505), Semester 5 |

## Fitur

- **Daftar menu** dengan tab kategori Makanan dan Minuman (`TabBar`).
- **Halaman detail menu** dengan pengatur porsi 1 sampai 10 (`setState`).
- **Keranjang bersama** dengan badge jumlah item di NavigationBar (`Provider` dan `ChangeNotifier`).
- **Navigasi antar-layar** memakai named routes, mengirim dan menerima data (`Navigator.pushNamed` dan `pop`).
- **Navigasi utama** tiga menu: Menu, Keranjang, Profil (`NavigationBar` dan `IndexedStack`).
- **Form checkout** dengan validasi nama, NIM, nomor meja, dan metode pembayaran.

### Latihan mandiri yang dikerjakan

1. **Ubah jumlah di keranjang:** tombol + dan − pada tiap item; jika jumlah menjadi 0, item dihapus.
2. **Konfirmasi hapus:** `AlertDialog` dengan tombol Batal dan Hapus sebelum item dihapus.
3. **Profil mahasiswa:** `ProfilViewModel` (nama dan NIM) yang didaftarkan dengan `MultiProvider`, serta halaman Profil berisi form tervalidasi.

## Konsep yang dipakai

| Konsep | Dipakai di |
|---|---|
| `setState` (state lokal) | Pengatur porsi, index NavigationBar, pilihan metode pembayaran |
| `Provider`, `ChangeNotifier` (state bersama) | `KeranjangViewModel`, `ProfilViewModel` |
| Named routes | `/`, `/detail`, `/checkout` |
| `NavigationBar`, `IndexedStack`, `TabBar` | Halaman utama dan halaman menu |
| `Form`, `validator`, `TextEditingController` | Checkout dan Profil |

## Struktur folder

```
lib/
├── main.dart
├── routes.dart
├── data/daftar_menu.dart
├── models/menu.dart
├── utils/format.dart
├── viewmodels/
│   ├── keranjang_viewmodel.dart
│   └── profil_viewmodel.dart
└── pages/
    ├── main_page.dart
    ├── menu_page.dart
    ├── detail_menu_page.dart
    ├── keranjang_page.dart
    ├── checkout_page.dart
    └── profil_page.dart
```

## Cara menjalankan

**Prasyarat:** Flutter SDK 3.x yang stabil (minimal 3.7) dan Google Chrome, atau emulator Android.

```bash
# 1. Clone repository
git clone <URL-REPOSITORY-INI>
cd <NAMA-FOLDER-REPOSITORY>

# 2. Ambil package
flutter pub get

# 3. Jalankan (pilih salah satu)
flutter run -d chrome
```

Untuk emulator atau HP Android, cek perangkat yang tersedia dengan `flutter devices`, lalu jalankan `flutter run`.

## Aturan validasi form

| Field | Aturan |
|---|---|
| Nama pemesan | Wajib, minimal 3 karakter |
| NIM | Wajib, hanya angka, tepat 10 digit |
| Nomor meja | Wajib, angka 1 sampai 30 |
| Metode pembayaran | Wajib dipilih: Tunai atau QRIS |
| Catatan | Opsional, maksimal 100 karakter |

## Tangkapan layar

Tangkapan layar lengkap ada di laporan praktikum.

## Teknologi

- [Flutter](https://flutter.dev) (Material 3)
- [provider](https://pub.dev/packages/provider)
