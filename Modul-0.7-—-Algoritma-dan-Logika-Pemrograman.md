# 🧠 Modul 0.7 — Algoritma & Logika Pemrograman

<p align="center">
  <img src="https://img.shields.io/badge/Level-Pemula-green?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Konsep-Dasar-blue?style=for-the-badge"/>
</p>

<p align="center">
  <img width="150" alt="Image" src="https://github.com/user-attachments/assets/801b2421-0daa-427d-a3b5-cddee4e63260" />
  <img width="154" alt="Image" src="https://github.com/user-attachments/assets/5a468048-9e16-4b7b-b403-23bdf99ad57f" />
</p>

> **Harus dipahami sebelum menulis kode C/C++**,  
> karena algoritma dan logika adalah **pondasi utama pemrograman**.

---

## Tujuan Modul

Setelah mempelajari modul ini, member ICTSmanema mampu:
- Memahami konsep **algoritma**
- Membedakan **algoritma, flowchart, dan pseudocode**
- Membuat flowchart sederhana
- Menulis pseudocode dari suatu masalah
- Melatih logika sebelum menulis kode C/C++

---

## Apa Itu Algoritma?

### Definisi Algoritma
**Algoritma** adalah:
> Serangkaian langkah **logis, sistematis, dan berurutan**  
> untuk menyelesaikan suatu masalah.

### Ciri-ciri Algoritma yang Baik
- Memiliki **awal dan akhir**
- Langkahnya **jelas & tidak ambigu**
- Bisa dijalankan (finite)
- Efisien dan logis

---

## Contoh Algoritma dalam Kehidupan Sehari-hari

### Contoh: Membuat Mi Sukses isi 2🤤
1. Siapkan panci
2. Isi panci dengan air secukupnya
3. Nyalakan kompor
4. Tunggu air hingga mendidih
5. Masukkan 2 bungkus Mi Sukses
6. Masukkan bumbu ke dalam mangkuk
7. Aduk mi hingga matang
8. Matikan kompor
9. Tuang mi dan kuah ke dalam mangkuk
10. Aduk hingga bumbu tercampur rata
11. Sajikan
12. Selesai

 **Tanpa algoritma → asal ada, tidak ada prosedur runtut, menimbulkan kebingungan**  
 **Dengan algoritma → terstruktur, mudah dipahami, runtut**

---

## Representasi Algoritma

Algoritma dapat direpresentasikan dalam 3 bentuk utama:

| Bentuk | Fungsi |
|------|-------|
| Algoritma Narasi | Penjelasan dengan bahasa manusia |
| Flowchart | Diagram alur visual |
| Pseudocode | Bentuk mirip kode, tapi bukan bahasa pemrograman |

---

## Flowchart

### Apa Itu Flowchart?
**Flowchart** adalah diagram alur yang menggambarkan langkah algoritma secara **visual** menggunakan simbol tertentu.

---

### Simbol Dasar Flowchart

![Image](https://github.com/user-attachments/assets/c3374b26-b870-47d2-8f90-7235b4193cd5) <br>
| Simbol | Nama | Fungsi |
|------|-----|------|
| Oval | Start / End | Awal dan akhir |
| Jajar Genjang | Input / Output | Masukan & keluaran |
| Persegi Panjang | Process | Proses |
| Belah Ketupat | Decision | Percabangan |
| Panah | Flowline | Arah alur |

---

### Contoh Flowchart: Menentukan Bilangan Genap / Ganjil

1. Start  
2. Input angka  
3. Apakah angka % 2 == 0?  
4. Ya → Genap  
5. Tidak → Ganjil  
6. End  

---

### Ilustrasi Flowchart
#### Contoh 1

```

        ┌───────────────┐
        │     START     │
        │ (Terminator)  │
        └───────┬───────┘
                │
                ▼
        ┌───────────────────┐
        │   Input angka     │
        │     (Input)       │
        └─────────┬─────────┘
                  │
                  ▼
        ◇───────────────────────────────◇
        │         angka % 2 == 0 ?       │
        │           (Decision)           │
        ◇───────┬──────────────────┬────◇
            Ya  │                   │   Tidak
                │                   │
                │                   │
                ▼                   ▼
┌──────────────────────┐   ┌────────────────────────┐
│ Tampilkan "Genap"    │   │ Tampilkan "Ganjil"     │
│      (Output)        │   │      (Output)          │
└───────────┬──────────┘   └─────────────┬──────────┘
            │                            │
            └──────────────┬─────────────┘
                           ▼
                   ┌───────────────┐
                   │      END      │
                   │ (Terminator)  │
                   └───────────────┘


```

#### Contoh 2
<p align="center">
<img width="500" alt="Image" src="https://github.com/user-attachments/assets/01264d32-5357-403a-932a-a711ba7ee524" />
</p>

---

## Pseudocode

### Apa Itu Pseudocode?
**Pseudocode** adalah:
> Penulisan algoritma dengan gaya mirip kode program  
> tetapi **tidak terikat bahasa tertentu**.

Jembatan antara **logika** dan **kode bahasa pemrograman**

---

### Aturan Umum Pseudocode
- Gunakan bahasa bebas
- Fokus pada logika
- Tidak harus sintaks valid
- Mudah dibaca manusia

---

### Contoh Pseudocode: Genap / Ganjil

```pascal

BEGIN
INPUT angka
IF angka MOD 2 == 0 THEN
PRINT "Genap"
ELSE
PRINT "Ganjil"
ENDIF
END

```

---

## Perbandingan: Flowchart vs Pseudocode

| Aspek | Flowchart | Pseudocode |
|----|---------|----------|
| Bentuk | Visual | Teks |
| Cocok untuk | Pemula | Programmer |
| Mudah diubah ke kode | ❌ | ✅ |
| Digunakan sebelum coding | ✅ | ✅ |

---

# Logika Pemrograman Dasar

## Apa itu Logika Pemrograman?

**Logika pemrograman** adalah cara berpikir **terstruktur dan sistematis** untuk menyelesaikan masalah menggunakan komputer.

> Fokus utama logika pemrograman bukan pada bahasa (C/C++), <br>
> tetapi pada **alur berpikir sebelum menulis kode**. <br>

✔ Logika benar → program berjalan  
❌ Logika salah → program error meskipun sintaks benar  

---

## Elemen Utama Logika Pemrograman

Logika pemrograman dasar terdiri dari **empat elemen utama**:

1. **Input**
2. **Proses**
3. **Kondisi (Decision)**
4. **Output**

---

## Input (Masukan)

**Input** adalah data awal yang dimasukkan ke dalam program.

Contoh input:
- Angka
- Nama
- Nilai

Contoh kasus:
Input: angka
Contoh di bahasa C:
```c
scanf("%d", &angka);
```

Contoh di bahasa C++:
```cpp
cin >> angka;
```

## Proses

**Proses** adalah langkah pengolahan data input.

Contoh proses:
- Operasi aritmatika
- Perbandingan
- Perhitungan logika

Contoh:
```pascal
angka % 2
```

Artinya: mencari sisa pembagian angka dengan 2.

---

## Kondisi (Decision)

**Kondisi** digunakan untuk menentukan keputusan (benar atau salah).

Operator perbandingan yang umum digunakan:
- `==` sama dengan
- `!=` tidak sama dengan
- `<` lebih besar
- `>` lebih kecil
- `>=` lebih besar sama dengan
- `<=` lebih kecil sama dengan

Contoh kondisi:

```pascal
angka % 2 == 0
```

Makna:
- Benar → Genap
- Salah → Ganjil

---

## Output (Keluaran)

**Output** adalah hasil akhir yang ditampilkan oleh program.

Contoh output:
- Teks
- Angka hasil perhitungan

Contoh:
```c
printf("Genap");
```

```cpp
cout << Genap;
```

## Pola Logika Pemrograman Dasar
1. Sequential (Urutan)<br>
Instruksi dijalankan berurutan dari atas ke bawah.<br>
Contoh:
```pascal
Input angka
Hitung sisa bagi
Tampilkan hasil
```

Dalam bahasa C :
```c
#include <stdio.h>

int main() {
    int angka;

    printf("Masukkan angka: ");
    scanf("%d", &angka);

    int sisa = angka % 2;

    printf("Sisa bagi dengan 2: %d\n", sisa);

    return 0;
}
```

Dalam bahasa C++ :
```cpp
#include <iostream>
using namespace std;

int main() {
    int angka;

    cout << "Masukkan angka: ";
    cin >> angka;

    int sisa = angka % 2;

    cout << "Sisa bagi dengan 2: " << sisa << endl;

    return 0;
}
```

2. Selection (Percabangan)<br>
Menentukan jalur berdasarkan kondisi.<br>
Contoh:
```pascal
Jika angka % 2 == 0
    Tampilkan "Genap"
Jika tidak
    Tampilkan "Ganjil"
```

Dalam bahasa C :
```c
#include <stdio.h>

int main() {
    int angka;

    printf("Masukkan angka: ");
    scanf("%d", &angka);

    if (angka % 2 == 0) {
        printf("Genap\n");
    } else {
        printf("Ganjil\n");
    }

    return 0;
}
```

Dalam bahasa C++ :
```cpp
#include <iostream>
using namespace std;

int main() {
    int angka;

    cout << "Masukkan angka: ";
    cin >> angka;

    if (angka % 2 == 0) {
        cout << "Genap" << endl;
    } else {
        cout << "Ganjil" << endl;
    }

    return 0;
}
```

3. Iteration (Perulangan)<br>
Mengulang instruksi selama kondisi terpenuhi.<br>
Contoh:
```pascal
Selama input salah
    Minta input ulang
```

Dalam bahasa C :
```c
#include <stdio.h>

int main() {
    int angka;

    do {
        printf("Masukkan angka positif: ");
        scanf("%d", &angka);
    } while (angka <= 0);

    printf("Input valid: %d\n", angka);

    return 0;
}
```

Dalam bahasa C++:
```cpp
#include <iostream>
using namespace std;

int main() {
    int angka;

    do {
        cout << "Masukkan angka positif: ";
        cin >> angka;
    } while (angka <= 0);

    cout << "Input valid: " << angka << endl;

    return 0;
}
```

## Contoh Logika: Menentukan Genap atau Ganjil<br>
Narasi Logika <br>
1. Program dimulai<br>
2. User memasukkan angka<br>
3. Program mengecek sisa pembagian angka dengan 2<br>
4. Jika sisa 0 → tampilkan "Genap"<br>
5. Jika bukan → tampilkan "Ganjil"<br>
6. Program selesai<br> 

Pseudocode:
```pascal
START
INPUT angka
IF angka % 2 == 0 THEN
    OUTPUT "Genap"
ELSE
    OUTPUT "Ganjil"
END IF
END
```

## Kesalahan Logika yang Sering Terjadi
Kesalahan | Contoh
-- | --
Salah urutan | Mengecek kondisi sebelum input
Salah operator | Menggunakan = bukan ==
Tidak ada else | Output tidak muncul
Tidak ada akhir | Program looping terus


---

## Latihan Modul 0.7

### Latihan 1 — Algoritma Narasi
Buat algoritma **menghitung luas lahan pertanian (bentuk persegi panjang)**.

---

### Latihan 2 — Flowchart
Buat flowchart untuk:
- Menghitung luas lahan pertanian (bentuk persegi panjang)

---

### Latihan 3 — Pseudocode
Buat pseudocode program:
- Input 2 bilangan
- Tampilkan hasil luas lahan pertanian (bentuk persegi panjang)

---


