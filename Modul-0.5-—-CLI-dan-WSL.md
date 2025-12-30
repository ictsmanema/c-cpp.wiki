# 🖥️ Modul 0.5 — CLI & WSL (Ubuntu)
<p align="center">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" width="80"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/ubuntu/ubuntu-original.svg" width="80"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/bash/bash-original.svg" width="80"/>
</p>

<p align="center">

![Terminal](https://img.shields.io/badge/Terminal-Bash-black?logo=gnu-bash)
![Terminal](https://img.shields.io/badge/Terminal-WSL2-0078D6?logo=gnu-bash)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04%20LTS-E95420?logo=ubuntu)
![Linux](https://img.shields.io/badge/Linux-Environment-FCC624?logo=linux)
![Compiler](https://img.shields.io/badge/Compiler-GCC-orange?logo=gnu)
<img src="https://img.shields.io/badge/Level-Intermediate-yellow.svg"/>

</p>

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
- Termux (Mobile)
- WSL Ubuntu

**Berbeda dengan GUI** (Graphical User Interface) yang menggunakan mouse dan klik.

---

## Kenapa Programmer Harus Bisa CLI?

Karena:
- Compiler C/C++ dijalankan lewat terminal
- Lebih cepat dan ringan
- Digunakan di server & sistem Linux
- Hampir semua error log muncul di CLI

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
wsl
```
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/462e4908-b5df-405d-a8a6-186c2b88b3e1" /> <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/09aed4db-8ff8-4be6-9483-c82338637e6b" /> <br>
Error tersebut muncul karena WSL belum terdapat distro Linux. Cek lagi, apakah WSL sudah berada di versi 2 atau belum dengan menggunakan command di powershell atau cmd : <br>

```powershell
wsl --version
```
<br>
Maka akan keluar seperti gambar :<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/75f055c0-a5a0-45a8-8182-4e0af10ae7fe" /> <br>

Jika belum di versi 2, coba gunakan command powershell/cmd berikut:<br>
```powershell
wsl --set-default-version 2
```

<img width="800" alt="Image" src="https://github.com/user-attachments/assets/3ed61c52-0304-4823-980a-054f49222910" /> <br>

Kalau masih belum bisa, teman2 bisa cek tutorial ini:<br>
[Tutorial WSL yang ngeyel g mau berubah dari WSL 1 ke WSL 2](https://youtu.be/mWG-ck2h34E?si=Z7lS_FqqIQe5Wdst) <br>
Atau sumber lain yang teman2 temuin. <br>

---

### 2️⃣ Install Ubuntu

Ketik pada command : <br>
```powershell
wsl --list --online
```
Lalu teman2 bebas mau memilih distro mana, tapi disarankan `Ubuntu` karena ramah buat pemula.<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/226deeed-0c8f-49be-868c-4c3be40dcbe1" /> <br>
Ketik command berikut
```powershell
wsl --install -d ubuntu
```
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/9b171785-bc16-4111-853c-29305e421f42" /> <br>

Setelah itu akan muncul tampilan seperti ini (tergantung device), klik yes.<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/52636d55-5c5b-4e66-b8b6-da93e71ac4ba" /> <br>

Ntar bakal langsung nginstall seperti gambar, tunggu aja sampai instalasi selesai semua.<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/da5689a1-c092-420c-a635-71565ef03d95" /> <br>

Kalau sudah selesai, maka seperti tampilan pada gambar. <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/09c4e2ea-5099-4c59-bb43-492b8bb766bc" /> <br>
Kalo udah seperti gambar, maka bisa di close silang terminal atau cmd nya. Terus masuk lagi di terminal (bukan yang CMD). <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/80054d90-253d-4d82-9325-443de2eeea91" /> <br>
Pilih yang ada panah ke bawah. <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/eb1cd480-9010-473d-a89b-3899dd0b9172" /> <br>
Lalu akan ada muncul `Ubuntu`. Nah, bisa diklik.<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/5548d668-e09e-4ea9-bdf1-39cf260ad0ee" /> <br>

---

### 3️⃣ Setup Ubuntu

Saat pertama kali dibuka: <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/f81a7884-dca2-4292-b115-6e5ae966b4a2" /> <br>

* Buat **username** (nama bebas sesuai selera teman2).<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/2ac4eaf1-a9cc-4cc6-aa44-0e881b3f4a3e" /> <br>
* Buat **password** (juga bebas, sesuai selera teman2. Yang penting mudah dihafal dan singkat aja) (tidak tampil saat diketik).<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/82cb2c02-042e-4332-8e7d-1226dea4d591" /> <br>

Tunggu prosesnya seperti gambar sampai selesai. <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/93b8c606-b2f9-4eb7-9db9-fe76d3c72a6f" /> <br>

Kalau sudah tampilannya bakal seperti ini (bisa seperti yang ada di page belakang atau depannya). <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/27eee315-792d-4521-a754-e9e520cc7f9a" /> <br>

できた!! WSL Ubuntu sudah siap untuk dipakai.

---

## 🧪 Cek Instalasi Compiler di WSL
Langkah paling awal saat di WSL Ubuntu, teman2 bisa gunakan command ini untuk update package dari Ubuntu ke yang terbaru. <br>
```bash
sudo apt update && sudo apt upgrade -y
```
Untuk mengecek apakah compiler gcc & g++ sudah ada apa belum bisa command ini
```bash
gcc --version
g++ --version
```

Jika belum ada:

```bash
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
