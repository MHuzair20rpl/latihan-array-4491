# LATIHAN JAVASCRIPT — ARRAY

## Identitas

- **Nama:** M. Huzair Wahyudi
- **Kelas:** XI RPL 2
- **NIS:** 4491
- **Sekolah:** SMKN 4 Tanjungpinang

## Deskripsi

Dokumen ini berisi lima latihan JavaScript tentang penggunaan Array. Latihan mencakup pembuatan array, menampilkan isi array, mengakses elemen berdasarkan indeks, mengubah nilai elemen, serta menggunakan properti `length`.

---

## 1. Menampilkan Data Siswa, Nilai Ujian, dan Mata Pelajaran

**Nama file:** `soal_1.js`

### Deskripsi
Program ini digunakan untuk membuat dan menampilkan tiga array, yaitu daftar siswa, nilai ujian, dan mata pelajaran.

### Kode Program

```javascript
const daftarSiswa = ["Habibi", "Afif", "Dimas", "Arif", "Ray"];

const nilaiUjian = [85, 90, 95, 78, 88];

const mataPelajaran = [
    "Matematika",
    "Bahasa Indonesia",
    "Bahasa Inggris",
    "Pemrograman Web"
];

console.log("Daftar Siswa:");
console.log(daftarSiswa);

console.log("Nilai Ujian:");
console.log(nilaiUjian);

console.log("Mata Pelajaran:");
console.log(mataPelajaran);
```

### Konsep yang Digunakan
- `const`: Membuat variabel.
- Array: Menyimpan beberapa data dalam satu variabel.
- `console.log()`: Menampilkan data ke console.

---

## 2. Menampilkan Isi Array Berdasarkan Indeks

**Nama file:** `soal_2.js`

### Deskripsi
Program ini digunakan untuk menampilkan setiap bahasa pemrograman yang tersimpan dalam array berdasarkan indeksnya.

### Kode Program

```javascript
const pemrogramanWeb = [
    "JavaScript",
    "PHP",
    "Python",
    "Java",
    "C#"
];

console.log("Bahasa pertama : " + pemrogramanWeb[0]);
console.log("Bahasa kedua : " + pemrogramanWeb[1]);
console.log("Bahasa ketiga : " + pemrogramanWeb[2]);
console.log("Bahasa keempat : " + pemrogramanWeb[3]);
console.log("Bahasa kelima : " + pemrogramanWeb[4]);
console.log("Bahasa keenam : " + pemrogramanWeb[5]); // undefined, karena indeks 5 tidak ada dalam array pemrogramanWeb
console.log("Bahasa ketujuh : " + pemrogramanWeb[6]); // undefined, karena indeks 6 tidak ada dalam array pemrogramanWeb
```

### Konsep yang Digunakan
- Array: Menyimpan daftar bahasa pemrograman.
- Indeks array: Digunakan untuk mengakses elemen.
- Indeks array dimulai dari angka `0`.

---

## 3. Mengubah Nilai Elemen Array

**Nama file:** `soal_3.js`

### Deskripsi
Program ini digunakan untuk mengubah nilai pada elemen array berdasarkan indeks tertentu, kemudian menampilkan hasil perubahannya.

### Kode Program

```javascript
const nilaiSiswa = [75, 80, 65, 90, 85];

nilaiSiswa[1] = 88;
nilaiSiswa[2] = 78;

console.log("Array setelah perubahan: " + nilaiSiswa);

console.log("Nilai pertama: " + nilaiSiswa[0]);

console.log("Nilai terakhir: " + nilaiSiswa[4]);
```

### Konsep yang Digunakan
- Mengakses elemen array menggunakan indeks.
- Mengubah nilai elemen array.
- Menampilkan elemen pertama dan terakhir.

---

## 4. Menampilkan Informasi Daftar Produk

**Nama file:** `soal_4.js`

### Deskripsi
Program ini digunakan untuk menampilkan informasi dari array daftar produk, seperti jumlah produk, indeks terakhir, produk terakhir, dan produk tengah sebelah kiri.

### Kode Program

```javascript
const daftarProduk = [
    "Keyboard",
    "Mouse",
    "Monitor",
    "Flashdisk",
    "Headset",
    "Webcam"
];

console.log("Jumlah produk: " + daftarProduk.length);

console.log("Indeks terakhir: " + (daftarProduk.length - 1));

console.log("Produk terakhir: " + daftarProduk[daftarProduk.length - 1]);

console.log("Produk tengah sebelah kiri: " + daftarProduk[Math.floor((daftarProduk.length - 1) / 2)]);
```

### Konsep yang Digunakan
- `length`: Menghitung jumlah elemen dalam array.
- `length - 1`: Mendapatkan indeks terakhir array.
- `Math.floor()`: Membulatkan hasil perhitungan ke bawah.
- Mengakses elemen array menggunakan indeks.

### Hasil Output

```text
Jumlah produk: 6
Indeks terakhir: 5
Produk terakhir: Webcam
Produk tengah sebelah kiri: Monitor
```

---

## 5. Mengelola Data Nama dan Nilai Siswa

**Nama file:** `soal_5.js`

### Deskripsi
Program ini digunakan untuk mengelola data nama siswa dan nilai siswa menggunakan dua array. Program menampilkan jumlah siswa, informasi siswa pertama dan terakhir, mengubah nilai siswa, serta menampilkan informasi siswa ketiga dan daftar nama beserta nilai.

### Kode Program

```javascript
const namaSiswa = [
    "Andi",
    "Budi",
    "Citra",
    "Dewi",
    "Eko"
];

const nilaiSiswa = [
    80,
    75,
    90,
    85,
    70
];

console.log("Jumlah Siswa: " + namaSiswa.length);

console.log("Siswa pertama: " + namaSiswa[0] + " dengan nilai: " + nilaiSiswa[0]);

console.log("Siswa terakhir: " + namaSiswa[namaSiswa.length - 1] + " dengan nilai: " + nilaiSiswa[nilaiSiswa.length - 1]);

nilaiSiswa[1] = 88;
nilaiSiswa[4] = 82;

console.log("Siswa ketiga: " + namaSiswa[2] + " dengan nilai: " + nilaiSiswa[2]);

console.log("Daftar Siswa dan Nilai:" + nilaiSiswa + namaSiswa);
```

### Konsep yang Digunakan
- Array: Menyimpan nama dan nilai siswa.
- `length`: Menghitung jumlah siswa.
- Indeks array: Mengakses data siswa dan nilainya.
- Mengubah elemen array: Memperbarui nilai siswa pada indeks tertentu.
- Penggabungan string: Menggabungkan teks dengan isi array.

### Hasil Output

```text
Jumlah Siswa: 5
Siswa pertama: Andi dengan nilai: 80
Siswa terakhir: Eko dengan nilai: 70
Siswa ketiga: Citra dengan nilai: 90
Daftar Siswa dan Nilai:80,88,90,85,82Andi,Budi,Citra,Dewi,Eko
```

---

## Cara Menjalankan Program

1. Pastikan Node.js sudah terinstal di komputer.
2. Buka folder tempat file JavaScript disimpan.
3. Buka terminal atau PowerShell pada folder tersebut.
4. Jalankan program menggunakan perintah berikut:

```bash
node soal_1.js
```

Ganti nama file sesuai program yang ingin dijalankan:

```bash
node soal_2.js
node soal_3.js
node soal_4.js
node soal_5.js
```

## Kesimpulan

Dari kelima latihan tersebut, dapat dipahami bahwa Array dalam JavaScript digunakan untuk menyimpan dan mengelola banyak data dalam satu variabel. Array memungkinkan pengguna mengakses elemen berdasarkan indeks, mengubah nilai elemen, menghitung jumlah data, serta mengelola data yang saling berhubungan seperti nama dan nilai siswa.
