# ⚙️ Modul 0 — Instalasi dan Persiapan Lingkungan C/C++

<p align="center">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/c/c-original.svg" width="80"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/cplusplus/cplusplus-original.svg" width="80"/>
  <img src="https://raw.githubusercontent.com/github/explore/main/topics/visual-studio-code/visual-studio-code.png" width="80"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/bash/bash-original.svg" width="80"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C-blue.svg"/>
  <img src="https://img.shields.io/badge/Language-C++-00599C.svg"/>
  <img src="https://img.shields.io/badge/Level-Pemula-success.svg"/>
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-lightgrey.svg"/>
  <img src="https://img.shields.io/badge/Compiler-GCC%20%7C%20G++-orange.svg"/>
</p>

## 🎯 Tujuan Pembelajaran
Setelah mempelajari modul ini, kamu akan mampu:
- Memahami perbedaan bahasa C dan C++
- Mengetahui peran compiler dan IDE
- Menginstal compiler dan editor sesuai sistem operasi
- Menjalankan program pertama di C dan C++
- Mengompilasi lewat terminal
- Menyusun struktur folder proyek dengan rapi

---

## 💡 Apa itu Bahasa C dan C++

### Bahasa C
C adalah bahasa pemrograman tingkat menengah yang dikembangkan oleh Dennis Ritchie pada tahun 1972.  
Bahasa ini cepat, efisien, dan menjadi dasar bagi banyak bahasa lain seperti C++, Java, dan Python.

C digunakan untuk:
- Sistem operasi (misalnya Linux)
- Embedded system (mikrokontroler)
- Aplikasi performa tinggi

### Bahasa C++
C++ dikembangkan oleh Bjarne Stroustrup sebagai pengembangan dari C.  
Ia menambahkan fitur **Object-Oriented Programming (OOP)** seperti `class`, `object`, dan `inheritance`.

C++ digunakan untuk:
- Game development
- Aplikasi desktop
- Software simulasi dan grafis 3D

🧠 **Kesimpulan singkat:**
> C = Procedural Programming  
> C++ = C + Object-Oriented Programming

---

## 🧱 Compiler vs IDE

| Istilah | Pengertian |
|:--------|:------------|
| **Compiler** | Program yang menerjemahkan kode C/C++ menjadi file executable (.exe, .out). Contoh: `gcc`, `g++`. |
| **IDE (Integrated Development Environment)** | Aplikasi yang menyediakan editor, terminal, debugger, dan auto-complete dalam satu tempat. Contoh: Code::Blocks, Visual Studio Code. |

Keduanya bisa dipakai bersama:
> Menulis kode di IDE → Dijalankan menggunakan compiler.

---

## 💻 Instalasi Compiler & IDE

### 🪟 **Windows**
Karena IDE VSCode paling mudah dan banyak digunakan, maka kita akan fokus menggunakan VSCode + MinGW

#### VSCode + MinGW
**1. Unduh [VSCode](https://code.visualstudio.com/download).** <br>
**2. Unduh [MinGW](https://nuwen.net/mingw.html), klik pada tulisan `mingw-19.0.exe`** <br>
**3. Setelah mendownload, klik file `mingw-19` yang teman2 download. Biasanya ada di folder download. Lalu teman2 bisa memilih mau ditaruh dimana folder mingw ini nanti. Saya sarankan default saja (direktori `C:\`). Atau kalau teman2 nggak ingin di C bisa klik titik tiga yang sudah ditandai warna merah. Kalau sudah sesuai, bisa klik ok.** <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/4913bead-b9e3-4fd6-adbd-5568a8e7d581" />
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/d4f44c80-034f-4b57-8dc0-36be90c06c98" /> <br>
**4. Kalau sudah, teman2 bisa ke tempat dimana folder MinGW disimpan. Klik dua kali.** <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/9eed24a0-89c6-450c-a74c-02cdcf60a72f" /> <br>
**5. Klik folder bin 2 kali.** <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/295dd088-35f1-48ab-a58d-67d49c2700dd" /> <br>
**6. Salin path yang ada di atas.** <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/23b3dae0-cba6-483e-80f5-78a24ddb48b2" /> <br>
**7. Pergi ke taskbar di laptop masing2, search `env` dan klik `Edit the system environment variables.` Akan muncul System Properties.** <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/b6012dd1-0035-4519-9b00-4236342085a9" />
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/f5a4df22-ea96-4833-bf05-0d94d3138d93" /> <br>
**8. Klik `Environment Variables`.** <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/f484473d-0a30-4c60-b9d5-d31ee2aba583" /> <br>
**9. Pada system environment, pilih `path`, dan klik `edit`.** <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/0511f05d-205a-4fcb-8ab0-273b9d29d069" /> <br>
**10. Pilih `new`, paste path yang sudah dicopy tadi. Klik enter.** <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/88536a54-ac00-4e3a-8d0e-ae0c45b0ef2a" /> <br>
**11. Kalo udah, bakal muncul path yg dipaste tadi, klik ok, ok, dan ok** <br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/bdbdfe07-8246-466f-bd15-8fcc4ab813ba" />
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/b50a7b39-28ad-4204-91f5-97fa24571fd6" />
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/1ced0fd2-e3a5-4ab2-95b7-c331a3fb7d39" /> <br>

---

## 🎛️ Set up VSCode

**1. Masuk ke VSCode. Untuk awalan, teman2 bisa menyesuaikan saja. Di sini fokus pada VSCode untuk C/C++.**<br>
**2. Di menu kiri, klik ekstension yang ditandai warna merah. Pada search, ketik c++.**<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/ae749613-1281-44b5-9b13-3b8ca8aa1ad9" /> <br>
**3. Download 3 ekstensi tersebut (Code Runner, C/C++, C/C++ Extension Pack).**<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/89b0ace6-426d-4ca9-b5c9-85b11e16adc5" />
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/cb50a779-3c30-4a4b-90d8-904c57646ee2" />
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/e9419432-ef1c-40c5-b9cd-34727a456314" /> <br>
**4. Ke menu atas, klik `File` terus ke `Preferences`..**<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/902e5a68-fbb0-477d-9ca6-c094a4ce861f" /> <br>
**5. Pilih `Setting`.**<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/ef9194ad-eb11-4764-98a4-f025dbd4c462" /> <br>
**6. Pada menu setting, search `code runner`. Scroll ke bawah sampai menemukan setting `Run in Terminal` dan `Save File Before Run`.**<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/65d4c5d3-6ad7-4191-9258-8324704c2711" /> <br>
**7. Klik centang keduanya.**<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/e25853f1-6757-4dbc-bf9e-ef76d9c7efca" /> <br>
**8. Kembali ke halaman home VSCode.**<br>

---

## 🎛️ Ngoding time🤩🧑‍💻👩‍💻
**1. Buat folder dulu di file explorer. Diwajibkan bikin folder yang udah ada mingwnya. Misal di direktori C ada folder mingwnya, nah buat foldernya di direktori C:/**<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/0ee38e2c-2625-4c18-98ed-f22a6d1fff9a" /> <br>
**2. Balik ke VSCode, pilih `file` lalu `open folder` dan pilih folder yg udah dibuat tadi.**<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/b387f823-9e86-427f-b38b-a53770ccf5d3" />
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/ad2c5463-9da9-404b-961a-2b7faf5ae362" /> <br>
**3. Pilih `New File`.**<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/53158628-d700-4a86-80c5-ae2efb0301e2" /> <br>
**4. Buat nama file, misal `test.c` atau `test.cpp`. Kalau bahasa c, tuliskan codenya seperti di gambar:**<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/e9448edd-fb6e-4ba7-bc61-eb4b972838ae" /> <br>
**5. Cek dulu `gcc --version` & `g++ --version`, kalo keluar seperti gambar berarti udah bisa ngerun code c & c++. Lalu ketik `clear` buat bersihin terminal.**<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/34922840-48c9-4841-85b6-cde3beb7c34a" />
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/f5ca809b-b4f0-4d57-9bc2-8a6844394f78" />
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/e965031b-bc7b-4409-afe7-f6e9be887480" />
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/d3842904-8b4a-4f30-8ddb-5b9abf936036" />
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/a2dfc58e-7f1a-483c-a0a9-f1eae65a60ab" /> <br>

---

## 🎛️ Cara ngerun code🧑‍💻👩‍💻
Ada 3 cara buat ngerun code:<br>
**1. Klik kanan mouse pada bagian grid buat ngoding, lalu pilih `run code`.**<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/5568e181-0419-43d9-9798-21c5c7b854a5" />
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/d017db52-f4cf-49c0-ae6c-a82d5f2de25a" /> <br>
**2. Klik tombol play pada ujung kanan atas.**<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/51659933-dda6-44ca-ae03-fb038bf08447" />
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/dcdf162e-b768-4776-81a4-8914a54c6ad8" /> <br>
**3. Pada terminal, ketik `gcc {nama file c mu} -o {nama file buat ngeksekusi nanti, bebas terserah}`. Lalu enter. Ketik lagi `./{nama file yg buat ngeksekusi}`. Klik enter dan voilà~ program berhasil dijalankan.**<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/ec787737-9a9a-4503-b7e4-19e9f6f52126" />
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/d31c7f81-3063-4771-9e5b-8fc33fef2c37" /> <br>
**Bonus buat yang C++**<br>
**1. Lakukan hal yang sama, buat file baru dengan format `.cpp`, lalu ketik code seperti di gambar bawah:**<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/ac777c91-284c-404b-94bb-a840a97527b9" /> <br>
**2. Buat njalaninnya sama kayak yg c tadi. Cuma yg njalaninnya ngetik di terminal hanya berubah di `gcc` jadi `g++` saja.**<br>
<img width="800" alt="Image" src="https://github.com/user-attachments/assets/f5123f77-0a42-4053-9749-d3a41a29c409" /> <br>


---

## 📑 Penugasan
**Yaa segitu aja tutorial modul 0 ini, waktunya... Penugasan~🤩🤩**<br>
Tugasnya simpel aja, buatlah code c atau c++ yang menampilkan nama dan kelas kalian.<br>
Sekian, terima kasih.. sampai jumpa di modul berikutnya. Semangat belajar✊..


## ⏭️ Modul Selanjutnya

➡️ [Modul Spesial — CLI & WSL (Ubuntu)](https://github.com/ictsmanema/c-cpp/wiki/Modul-Spesial-%E2%80%94-CLI-dan-WSL)
