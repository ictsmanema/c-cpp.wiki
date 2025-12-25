# 🖥️ Modul Spesial — CLI & WSL (Ubuntu)

> Modul ini disarankan dipelajari sebelum masuk ke Modul 1  
> karena hampir seluruh proses kompilasi dan debugging C/C++  
> akan menggunakan **Command Line Interface (CLI)**.


## 🎯 Tujuan Modul

Setelah mempelajari modul ini, peserta mampu:
- Memahami apa itu CLI dan fungsinya
- Menggunakan perintah dasar terminal
- Memahami konsep WSL (Windows Subsystem for Linux)
- Menginstal dan menggunakan Ubuntu di WSL
- Menjalankan program C/C++ melalui terminal Linux

---

## Apa itu CLI (Command Line Interface)?

### CLI adalah:
Antarmuka berbasis **teks** untuk berinteraksi langsung dengan sistem operasi menggunakan **perintah (command)**.

Contoh CLI:
- Terminal (Linux / macOS)
- Command Prompt (Windows)
- PowerShell
- WSL Ubuntu

**Berbeda dengan GUI** (Graphical User Interface) yang menggunakan mouse dan klik.

---

## Kenapa Programmer Harus Bisa CLI?

Karena:
- Compiler C/C++ dijalankan lewat terminal
- Lebih cepat dan ringan
- Digunakan di server & sistem Linux
- Hampir semua error log muncul di CLI

> Programmer tanpa CLI ibarat montir tanpa kunci

---

## ⌨️ Perintah Dasar CLI (WAJIB HAFAL)

| Perintah | Fungsi |
|--------|-------|
| `pwd` | Menampilkan lokasi folder saat ini |
| `ls` | Melihat isi folder |
| `cd` | Pindah folder |
| `mkdir` | Membuat folder |
| `touch` | Membuat file |
| `rm` | Menghapus file |
| `clear` | Membersihkan layar |
| `nano` | Edit file teks |
| `gcc` | Compile program C |
| `g++` | Compile program C++ |

---

### Contoh Penggunaan
```bash
pwd
ls
cd Documents
mkdir modul_c
cd modul_c
touch hello.c
````

---

## 🐧 Apa itu WSL?

**WSL (Windows Subsystem for Linux)** adalah fitur Windows yang memungkinkan kita menjalankan **Linux (Ubuntu)** langsung di Windows **tanpa virtual machine**.

Dengan WSL:

* Kita bisa pakai `gcc`, `g++`
* Lingkungan Linux asli
* Sangat cocok untuk belajar C/C++

---

## 💻 Kenapa Pakai WSL?

✔ Sama seperti Linux di server <br>
✔ Lebih stabil untuk compiler <br>
✔ Dipakai di dunia kuliah & kerja <br>
✔ Tidak ribet dual boot

---

## ⚙️ Instalasi WSL + Ubuntu (Windows)

### 1️⃣ Aktifkan WSL

Buka **PowerShell (Run as Administrator)** lalu jalankan:

```powershell
wsl --install
```

> Jika diminta restart, **restart Windows**.

---

### 2️⃣ Install Ubuntu

Biasanya Ubuntu akan terinstal otomatis.
Jika belum:

* Buka **Microsoft Store**
* Cari **Ubuntu**
* Install **Ubuntu 22.04 LTS**

---

### 3️⃣ Setup Ubuntu

Saat pertama kali dibuka:

* Buat **username**
* Buat **password** (tidak tampil saat diketik)

---

## 🧪 Cek Instalasi Compiler di WSL

```bash
gcc --version
g++ --version
```

Jika belum ada:

```bash
sudo apt update
sudo apt install gcc g++
```

---

## 🧪 Program C Pertama di WSL

### 1️⃣ Buat Folder Proyek

```bash
mkdir belajar_c
cd belajar_c
```

### 2️⃣ Buat File

```bash
nano hello.c
```

Isi:

```c
#include <stdio.h>

int main() {
    printf("Hello dari WSL!\n");
    return 0;
}
```

Simpan:

* `CTRL + O` → Enter
* `CTRL + X`

---

### 3️⃣ Compile & Jalankan

```bash
gcc hello.c -o hello
./hello
```

Output:

```
Hello dari WSL!
```

---

## 📂 Struktur Folder yang Disarankan

```text
belajar-c-cpp/
├── modul0/
│   └── hello.c
├── modul1/
│   └── dasar_c.c
└── notes/
    └── cli.txt
```

📌 **Tips organisasi:**

* Satu folder = satu modul
* Nama file jelas
* Jangan campur `.c` dan `.cpp`

---

## 🧩 Latihan Modul Spesial

### 🧪 Latihan 1

* Buka Ubuntu (WSL)
* Jalankan `pwd`, `ls`, `cd`

### 🧪 Latihan 2

* Buat folder `latihan_cli`
* Buat file `test.c`
* Isi dengan `printf("Belajar CLI\n");`

### 🧪 Latihan 3

* Compile dan jalankan lewat terminal

---

## 🚨 Kesalahan Umum Pemula

❌ Mengetik command di folder salah <br>
❌ Lupa `./` saat menjalankan program <br>
❌ Salah ekstensi file (`.c` vs `.cpp`) <br>
❌ Takut terminal :v

---

## ✅ Checklist

☑ Paham apa itu CLI
☑ Bisa pakai perintah dasar
☑ Bisa install & buka WSL
☑ Bisa compile C di Ubuntu
☑ Siap masuk Modul 1

---

## ⏭️ Modul Selanjutnya

➡️ **Modul 1 — Dasar Pemrograman C**
