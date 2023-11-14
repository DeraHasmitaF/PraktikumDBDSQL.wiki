# TUGAS UNION DAN SUBQUERY
Nama : Dera Hasmita
NIM : 225150601111002
berikut ini adalah tugas praktikum DBDSQL bab Union dan subquery
## Langkah Pengerjaan
1. penggunaan syntax `use akademik;` untuk menggunakan/mengambil data dari database akademik
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/8adf0843-c4d2-4f58-bbd2-315b01fb9feb)
2. Penggunaan syntax insert into sebagai berikut 
`INSERT INTO AKADEMIK.MAHASISWA VALUES('155150408', 1,212,'JESSY',2016,'1999-2-10','BANDUNG','P'), ('155150409', 2 ,219,'BAMBANG',2014,'1996-9-27','MAKASSAR','P');`
syntax tersebut digunakan untuk  memasukkan data ke dalam tabel AKADEMIK.MAHASISWA. Data yang dimasukkan adalah kolom NIM, ID_JENJANG, ID_PROGRAM_STUDI, NAMA, ANGKATAN, TGL_LAHIR, KOTA_LAHIR, dan JENIS_KELAMIN.
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/0aeb4e93-65ed-40e2-a74e-d1d328227bfd)

3. perintah create database `CREATE TABLE AKADEMIK.MAHASISWA_PINDAHAN(
   NIM VARCHAR(15) NOT NULL PRIMARY KEY,
   ID_SELEKSI_MASUK SMALLINT,
   FOREIGN KEY (ID_SELEKSI_MASUK) REFERENCES AKADEMIK.SELEKSI_MASUK(ID_SELEKSI_MASUK),
   ID_PROGRAM_STUDI SMALLINT,
   FOREIGN KEY (ID_PROGRAM_STUDI) REFERENCES AKADEMIK.PROGRAM_STUDI(ID_PROGRAM_STUDI),
   NAMA VARCHAR(45),
   ANGKATAN SMALLINT,
   TGL_LAHIR DATE,
   KOTA_LAHIR VARCHAR(60),
   JENIS_KELAMIN CHAR(1) CHECK (JENIS_KELAMIN IN ('M','F'))
);
`
perintah tersebut digunakan untuk membuat tabel AKADEMIK.MAHASISWA_PINDAHAN. Tabel ini memiliki kolom NIM, ID_SELEKSI_MASUK, ID_PROGRAM_STUDI, NAMA, ANGKATAN, TGL_LAHIR, KOTA_LAHIR, dan JENIS_KELAMIN.
<img width="960" alt="image" src="https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/c48a43e5-d672-4d92-a8d7-cbc141014479">

4. penggunaan insert into `INSERT INTO AKADEMIK.MAHASISWA_PINDAHAN VALUES ('155150500', 1, 211, 'BUDI', 2015, '1997-3-3', 'BANYUWANGI', 'M'),('155150501', 2, 212, 'ANDI', 2015, '1997-2-21', 'JAKARTA', 'M'),('155150502', 2, 211, 'DIMAS', 2015, '1998-4-11', 'SURABAYA', 'M'),('155150503', 2, 211, 'DIDIN', 2015, '1997-2-26', 'BANDUNG', 'M');`
perintah ni digunakan untuk  memasukkan data ke dalam tabel AKADEMIK.MAHASISWA_PINDAHAN.

![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/02e16658-d456-4072-a403-3055171f00f9)

5. penggunaan query pertama dengan syntax `SELECT NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
FROM AKADEMIK.MAHASISWA
WHERE KOTA_LAHIR LIKE 'B%'
UNION
SELECT NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
FROM AKADEMIK.MAHASISWA_PINDAHAN
WHERE NAMA LIKE 'D%'
ORDER BY NIM;`

perintah tersebut dgunakan untuk mengambil data mahasiswa dari dua tabel, MAHASISWA dan MAHASISWA_PINDAHAN.Data yang diambil hanya jika kota lahir dimulai dengan huruf B dari tabel MAHASISWA atau nama dimulai dengan huruf D dari tabel MAHASISWA_PINDAHAN. Hasilnya disatukan menggunakan UNION. Hasil akhir akan diurutkan berdasarkan NIM.
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/6158cbc9-cee2-4792-b912-92bab07b9927)

6. penggunaan query kedua dengan syntax`SELECT NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
FROM AKADEMIK.MAHASISWA
WHERE ANGKATAN = 2015
UNION
SELECT NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
FROM AKADEMIK.MAHASISWA_PINDAHAN
WHERE KOTA_LAHIR LIKE 'M%'
ORDER BY NIM;`

perintah tersebut mengambil data mahasiswa dari kedua tabel yaitu mahasiswa dan mahasiswa_pindahan. Data diambil hanya jika angkatan adalah 2015 dari tabel MAHASISWA atau jika kota lahir dimulai dengan huruf M dari tabel MAHASISWA_PINDAHAN. Hasilnya disatukan menggunakan UNION. Hasil akhir akan  diurutkan berdasarkan NIM.
<img width="960" alt="image" src="https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/b3cf7fea-41ef-4543-abc5-ec8c36958369">

7. Penggunaan query ketiga dengan syntax `SELECT M.NIM, M.NAMA, M.ANGKATAN
FROM AKADEMIK.MAHASISWA M
JOIN AKADEMIK.MAHASISWA_PINDAHAN MP ON M.KOTA_LAHIR = MP.KOTA_LAHIR
WHERE MP.NAMA = 'BUDI';`

perintah tersebut menggunakan perintah JOIN untuk menggabungkan data dari dua tabel berdasarkan kota lahir. Hanya data yang memiliki nama 'BUDI' di tabel MAHASISWA_PINDAHAN yang akan diambil. Data yang diambil berisi NIM, NAMA, dan ANGKATAN dari tabel MAHASISWA.

![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/3b48a584-ae1b-4d18-abd5-6ee499f53048)

8. Penggunaan query keempat dengan syntax `SELECT M.NIM, M.NAMA, M.ANGKATAN
FROM AKADEMIK.MAHASISWA M
JOIN AKADEMIK.MAHASISWA_PINDAHAN MP ON M.KOTA_LAHIR = MP.KOTA_LAHIR;`

perintah ini  menggunakan perintah JOIN untuk menggabungkan data dari dua tabel berdasarkan kota lahir. Data yang akan diambil berisi NIM, NAMA, dan ANGKATAN dari tabel MAHASISWA. kriteria yang digunakan adalah untuk penggabungan kota lahir.
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/217ac3c4-2dd1-4d92-8e5b-5213a9ab014f)

screnshoot keseluruhan : 
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/e93b8f19-ae92-4373-b837-538675fbee71)
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/8eb7ea6c-4a8b-484e-8afd-e3471b175b55)



