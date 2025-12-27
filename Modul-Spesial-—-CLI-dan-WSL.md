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

## 🛂 Persyaratan Sebelum Instalasi WSL
**Step 1** <br>
Cek ke bagian setting Windows.<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/66cb2e39-24be-45f4-8363-4de90c626271" /> <br>
Ke menu `system`.<br> 
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/9bbcfd91-4fc1-4ce0-9c59-c3e69b9303b6" /> <br>
Scroll ke bawah cari `About`. <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/5834419b-0b59-4d0e-a3b2-d840c7af28f2" /> <br>
Cek di bagian `This operating system`. Pastikan `OS build`nya di atas angka 18362, karena bisa menggunakan WSL 2.<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/6b883205-34b1-4eb5-97ad-fd32ac85a4b3" /> <br>

**Step 2** <br>
Balik ke menu setting. Pada pencarian cari `Developer`, lalu klik `Use developer features`.<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/c5008de3-d8f9-454d-a74f-36a1b6e92f1c" /> <br>
Scroll ke bawah sampai menemukan `Developer Mode`. Hidupkan opsi tersebut. Kalau muncul pop-up tinggal di "yes" saja.<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/54c62cd9-0f89-4373-bc74-bdf5fd8c96b3" /> <br>

**Step 3** <br>
Balik lagi ke menu setting. Pada pencarian cari `Turn Windows features`. <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/7606ba64-1e9a-41d2-8a70-9bc8fc71bd0f" /> <br>
Setelah muncul. Scroll ke bawah, cari `Virtual Machine Platform` dan `Windows Subsystem for Linux`. Centang keduanya. Klik `OK`. <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/9e847075-2f39-4bc3-b3a4-4233f20c928d" /> <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/ad239c84-e8ac-481e-8a37-547f45f82d4d" /> <br>
<img width="800" halt="Image" src="https://github.com/user-attachments/assets/0a28fc2e-874b-4efe-87d0-540b5d05af1a" /> <br>
Tunggu prosesnya selesai hingga Windows ngeluarin pop-up buat ngerestart. Silakan restart juga device teman2.<br>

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

---

## Latihan Modul Spesial

### Latihan 1

* Buka Ubuntu (WSL)
* Jalankan `pwd`, `ls`, `cd`

### Latihan 2

* Buat folder `latihan_cli`
* Buat file `test.c`
* Isi dengan `printf("Belajar CLI\n");`

### Latihan 3

* Compile dan jalankan lewat terminal

---

## 🚨 Kesalahan Umum Pemula

❌ Mengetik command di folder salah <br>
❌ Lupa `./` saat menjalankan program <br>
❌ Salah ekstensi file (`.c` vs `.cpp`) <br>
❌ Takut terminal :v

---

## ✅ Checklist

☑ Paham apa itu CLI <br>
☑ Bisa pakai perintah dasar <br>
☑ Bisa install & buka WSL <br>
☑ Bisa compile C di Ubuntu <br>

---

## ⏭️ Modul Selanjutnya

➡️ **Modul 1 — Dasar Pemrograman C**
