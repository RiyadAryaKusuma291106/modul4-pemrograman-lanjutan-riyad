# Modul 4: Modul dan Package Python

Project ini berisi contoh dan latihan dasar Python tentang penggunaan modul, package, serta library. Cocok untuk pemula yang ingin belajar memecah program ke beberapa file dan menggunakan fitur yang sudah tersedia di Python.

## Materi yang dipelajari

- Tipe data dasar: integer, float, string, dan boolean.
- Mengimpor modul bawaan Python seperti `math` dan `datetime`.
- Menggunakan alias saat mengimpor modul.
- Membuat dan menggunakan modul sendiri.
- Membuat package sederhana.
- Memasang dan menggunakan library pihak ketiga `requests`.

## Persiapan

Pastikan Python sudah terpasang. Periksa melalui terminal:

```bash
python --version
```

Sebagian contoh menggunakan library `requests`. Pasang library tersebut dengan:

```bash
python -m pip install requests
```

Contoh lain hanya menggunakan modul bawaan Python sehingga tidak memerlukan instalasi tambahan.

## Cara menjalankan

Buka terminal di folder project, lalu jalankan file yang ingin dipelajari. Contoh:

```bash
python main.py
```

Program `main.py` meminta dua angka dan pilihan operasi hitung. Masukkan angka dan pilih operasi yang tersedia.

Contoh lain:

```bash
python ImportModul_math.py
python LatihanImportDateTime.py
python main_package.py
```

Jalankan setiap file secara terpisah. Beberapa file meminta input dari pengguna, sedangkan `TestRequest.py` membutuhkan koneksi internet.

## Daftar file

| File/folder | Kegunaan |
| --- | --- |
| `ContohTipeData.py` | Contoh tipe data dasar Python. |
| `ImportModul_math.py` | Contoh memakai fungsi dari modul bawaan `math`. |
| `ImportModul_BuiltIn.py` | Contoh memakai modul `math` dan `datetime`. |
| `PaketModulBawaan.py` | Contoh lain penggunaan modul bawaan Python. |
| `AliasingModul.py` | Contoh memberi alias `m` saat mengimpor modul sendiri. |
| `matematika.py` | Modul buatan sendiri berisi fungsi tambah, kurang, kali, dan bagi. |
| `main.py` | Program kalkulator sederhana yang memakai `matematika.py`. |
| `LatihanImportMath.py` | Latihan akar kuadrat, sinus, dan faktorial dengan `math`. |
| `LatihanImportDateTime.py` | Latihan tanggal, waktu, dan menghitung selisih hari. |
| `InstalPaketPIP.py` | Contoh mengirim HTTP request menggunakan `requests`. |
| `TestRequest.py` | Contoh request ke sebuah situs; memerlukan internet. |
| `expl.py` | Contoh sederhana menghitung akar kuadrat dengan metode Newton-Raphson. |
| `my_package/` | Package sederhana yang berisi fungsi sapaan. |
| `main_package.py` | Contoh mengimpor dan menjalankan modul dari `my_package`. |

## Catatan

- Jalankan perintah dari folder project agar Python dapat menemukan file modul dan package.
- `requests` harus dipasang sebelum menjalankan `InstalPaketPIP.py` atau `TestRequest.py`.
- Program latihan menerima input, jadi ikuti petunjuk yang tampil di terminal.
