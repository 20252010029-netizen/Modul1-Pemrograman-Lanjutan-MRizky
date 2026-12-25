# Modul 1: Fungsi Python

Repository ini berisi kumpulan contoh kode Python untuk mempelajari dasar-dasar fungsi. Materi disusun sederhana agar mudah dipahami oleh pemula, terutama saat mulai mengenal cara membuat fungsi, mengirim data ke fungsi, mengambil hasil fungsi, dan menggunakan variabel.

## Tujuan Pembelajaran

Setelah mempelajari contoh dalam repository ini, diharapkan Anda dapat:

- Memahami apa itu fungsi dan kegunaannya.
- Membuat dan memanggil fungsi Python.
- Menggunakan parameter dan argumen.
- Menggunakan argumen fleksibel (`*args`) dan argumen kata kunci.
- Mengembalikan nilai dari fungsi menggunakan `return`.
- Membandingkan variabel global dan variabel lokal.

## Daftar Contoh

| Nama file | Materi yang dipelajari |
|---|---|
| `FungsiPython.py` | Membuat dan memanggil fungsi sederhana |
| `Fuungsi_SalamPagi.py` | Fungsi dengan satu parameter |
| `Fungsi_2Parameter.py` | Fungsi dengan dua parameter |
| `Fungsi_Keyword.py` | Memanggil fungsi menggunakan argumen kata kunci |
| `FungsiReturn.py` | Mengembalikan nilai dengan `return` |
| `Fungsi_ArgFleksibel.py` | Menjumlahkan beberapa argumen dengan `*args` |
| `FungsiInput_ArgFleksibel.py` | Membaca bilangan dari input pengguna dengan pemisah spasi |
| `FungsiInput2_ArgFleksibel.py` | Membaca sejumlah bilangan secara berurutan |
| `FungsiVar_GlobalLocal.py` | Perbedaan variabel global dan lokal |
| `FungsiVar_GlobalLocal2.py` | Lingkup variabel global dan lokal |
| `NotFungsi.py` | Contoh kode berulang tanpa fungsi |

## Persyaratan

- Python 3.
- Terminal/Command Prompt/PowerShell atau aplikasi editor Python, misalnya Visual Studio Code.

Untuk mengecek apakah Python sudah terpasang, buka terminal dan jalankan:

```bash
python --version
```

Jika perintah tersebut belum dikenali, coba:

```bash
py --version
```

## Cara Menjalankan

1. Unduh repository ini atau kloning ke komputer Anda:

   ```bash
   git clone https://github.com/20252010029-netizen/Modul1-Pemrograman-Lanjutan-MRizky.git
   cd Modul1-Pemrograman-Lanjutan-MRizky
   ```

2. Jalankan salah satu contoh, misalnya:

   ```bash
   python FungsiPython.py
   ```

   Pada Windows, Anda juga dapat menggunakan:

   ```bash
   py FungsiPython.py
   ```

Untuk mencoba file lain, ganti nama file pada perintah tersebut, misalnya `py FungsiReturn.py`.

## Konsep Singkat

### Fungsi

Fungsi adalah kumpulan instruksi yang diberi nama agar dapat dipanggil kembali. Contohnya:

```python
def sapa():
    print("Halo!")

sapa()
```

### Parameter

Parameter adalah data yang diterima fungsi saat dipanggil:

```python
def sapa(nama):
    print("Halo", nama)

sapa("Adi")
```

### Argumen Fleksibel

`*args` memungkinkan fungsi menerima jumlah argumen yang fleksibel:

```python
def jumlahkan(*angka):
    return sum(angka)
```

### Variabel Global dan Lokal

- Variabel global didefinisikan di luar fungsi dan dapat diakses pada lingkup program yang sesuai.
- Variabel lokal didefinisikan di dalam fungsi dan umumnya hanya dapat digunakan di dalam fungsi tersebut.

## Struktur Project

```text
Modul1-Pemrograman-Lanjutan-MRizky/
├── FungsiPython.py
├── Fuungsi_SalamPagi.py
├── Fungsi_2Parameter.py
├── Fungsi_Keyword.py
├── FungsiReturn.py
├── Fungsi_ArgFleksibel.py
├── FungsiInput_ArgFleksibel.py
├── FungsiInput2_ArgFleksibel.py
├── FungsiVar_GlobalLocal.py
├── FungsiVar_GlobalLocal2.py
└── NotFungsi.py
```

## Repository

[GitHub repository](https://github.com/20252010029-netizen/Modul1-Pemrograman-Lanjutan-MRizky)

## Kontribusi

Anda dapat menambahkan contoh baru, memperbaiki penulisan, atau memperjelas komentar pada kode. Sebelum mengirim perubahan, pastikan file Python dapat dijalankan tanpa error.
