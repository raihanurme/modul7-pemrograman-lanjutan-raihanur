# Modul 7: Inheritance dan Overriding

Folder ini berisi contoh program Python untuk mempelajari dua konsep pemrograman berorientasi objek: **inheritance** (pewarisan) dan **overriding** (mengganti perilaku metode).

Bahasa sederhananya, inheritance memungkinkan sebuah kelas memakai kemampuan kelas lain. Overriding memungkinkan kelas anak mengubah cara kerja kemampuan yang diwarisinya.

## Daftar isi

- [Persiapan](#persiapan)
- [Cara menjalankan program](#cara-menjalankan-program)
- [Konsep yang dipelajari](#konsep-yang-dipelajari)
- [Daftar file contoh](#daftar-file-contoh)
- [Ringkasan istilah](#ringkasan-istilah)

## Persiapan

Pastikan Python 3 sudah terpasang di komputer. Tidak ada pustaka tambahan yang perlu dipasang untuk menjalankan contoh-contoh dalam folder ini.

Untuk memeriksa apakah Python tersedia, buka Terminal atau PowerShell lalu jalankan:

```powershell
python --version
```

Jika perintah `python` tidak dikenali, coba:

```powershell
py --version
```

## Cara menjalankan program

1. Buka Terminal atau PowerShell.
2. Pindah ke folder project ini.
3. Jalankan salah satu file, misalnya:

```powershell
python KonsepInheritance.py
```

Pada Windows, jika perintah `python` tidak tersedia, bisa gunakan `py`:

```powershell
py KonsepInheritance.py
```

Setiap file adalah contoh atau latihan terpisah. Jalankan satu file pada satu waktu untuk melihat hasilnya.

## Konsep yang dipelajari

### 1. Inheritance (pewarisan)

Inheritance adalah cara membuat kelas baru berdasarkan kelas yang sudah ada.

- **Superclass** atau **kelas induk** adalah kelas yang memberikan data atau metode.
- **Subclass** atau **kelas anak** adalah kelas yang menerima warisan.

Contohnya, `Dog` dapat menjadi kelas anak dari `Animal`. Karena itu, objek `Dog` dapat memakai metode yang dibuat di `Animal`, selain metode khusus milik `Dog`.

### 2. Pewarisan bertingkat

Kelas anak juga dapat menjadi induk bagi kelas lain. Misalnya `Penguin` mewarisi `Bird`, dan `Bird` mewarisi `Animal`. Dengan begitu, `Penguin` dapat memakai kemampuan yang diwariskan dari kedua kelas tersebut.

### 3. `super()`

`super()` digunakan untuk memanggil metode dari kelas induk. Ini berguna ketika kelas anak ingin menggunakan proses yang sudah dibuat di kelas induk, lalu menambahkan proses khususnya sendiri.

Contohnya, `Car` dapat meminta kelas `Vehicle` mengisi data merek dan model, lalu menambahkan data jumlah pintu.

### 4. Overriding

Overriding terjadi ketika kelas anak membuat metode dengan nama yang sama seperti metode di kelas induk. Saat metode itu dipanggil dari objek anak, versi milik kelas anak yang dijalankan.

Contohnya, kelas induk `Animal` dapat memiliki metode `sound()`, sedangkan kelas `Dog` mengganti metode tersebut agar menghasilkan suara anjing.

### 5. Overloading di Python

Overloading biasanya berarti memiliki beberapa metode dengan nama sama tetapi jumlah atau jenis parameter berbeda. Python tidak mendukung pola tersebut secara langsung: jika sebuah nama metode didefinisikan ulang di kelas yang sama, definisi terakhir akan menggantikan definisi sebelumnya.

Salah satu cara sederhana untuk menerima argumen tambahan adalah memakai parameter dengan nilai default, misalnya `c=0`.

## Daftar file contoh

| File | Isi singkat |
|---|---|
| `KonsepInheritance.py` | Contoh dasar kelas anak mewarisi metode kelas induk. |
| `SingleInheritance.py` | Satu kelas anak mewarisi satu kelas induk. |
| `SubclassdariSuperclass.py` | Contoh `__init__` dan penggunaan `super()` untuk data kelas induk. |
| `PewarisanBertingkat.py` | Pewarisan berantai dari `Animal` ke `Bird`, lalu ke `Penguin`. |
| `KonsepOverriding.py` | Kelas anak mengganti metode yang diwarisinya. |
| `OverridingMetode.py` | Memanggil metode induk dengan `super()`, lalu menambah perilaku khusus. |
| `MetodeSuper().py` | Menggunakan `super()` untuk mengisi data dan menampilkan informasi. |
| `LatihanInheritance.py` | Contoh pewarisan untuk `Person`, `Student`, dan `Teacher`. |
| `TugasInheritance.py` | Contoh kelas `Product`, `Book`, dan `Laptop`. |
| `TokoOnlineInheritance.py` | Contoh pewarisan pada produk elektronik dan pakaian. |
| `LatihanOverriding.py` | Metode sapaan berbeda untuk `Student` dan `Teacher`. |
| `StudiKasusOverriding.py` | Perbedaan suku bunga pada jenis rekening bank. |
| `TugasBankAccountOverriding.py` | Menghitung bunga menggunakan metode yang dioverride. |
| `OverloadingTidakDidukungPython.py` | Menjelaskan perilaku definisi metode berulang dan parameter default. |

## Ringkasan istilah

| Istilah | Arti sederhana |
|---|---|
| Class / kelas | Cetak biru untuk membuat objek. |
| Object / objek | Sesuatu yang dibuat berdasarkan kelas. |
| Method / metode | Fungsi yang dimiliki oleh kelas. |
| Inheritance | Kelas anak mewarisi data atau metode kelas induk. |
| Overriding | Kelas anak mengganti perilaku metode kelas induk. |
| `super()` | Cara memanggil metode dari kelas induk. |

**Inti Modul 7:** inheritance membantu menggunakan kembali kode, sedangkan overriding membantu menyesuaikan perilaku kelas anak.
