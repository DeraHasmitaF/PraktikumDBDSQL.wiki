# TUGAS 5 FUNGSI SAKLAR
Dibawah ini merupakan langkah pengerjaan praktikum serta hasil screenshot pengerjaan Praktikum Modul 4 FUNGSI SKALAR DAN FUNGSI AGREGASI

## Langkah Pengerjaan
1. Penggunaan use untuk mengindikasikan penggunaan database " sampel_university" untuk dilakukan langkah langkah selanjutnya

syntax : `use sample_university`

![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/240c458f-62a3-4fc3-ae38-ac6b965806ed)

2. Perintah `select concat_ws(' ',ID,Name) as profil from student;`
perintah ini akan menggabungkan kolom id dan name pada tabel student di database sample_university menggunakan spasi sebagai pemisah diantaranya, dan memberikan label "profil" pada tambpilan yang dihasilkan

![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/b9f25a83-6257-4a08-a5ea-4ec54b9d066d)

3. perintah `select substring_index(dept_name ,' ',1) as department from department ;`
peirntah ini akan mengambil kata pertama dari kolom dengan nama "dept_name" dari tabel "departement" dan memberikan label "departement" pada output yang dihasilkan 

![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/b141bde9-866e-4261-bc3d-35f95107cd94)

4. perintah `select substr(title ,1,3) as course from course;`
perintah ini akan mengambil substring pertama dari kolom dengan nama "title" dari tabel "course" sepanjang 3 karakter, dan memberikan label "course" pada output yang dihasilkan
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/e4af1d3c-546c-47d9-b01d-e4cce014b234)

5. perintah `select room_number ,length (room_number) as classroom from classroom;`
perintah ini akan mengambil nomor ruangan dari kolom 'room_number' dari tabel 'classroom', dan menghitung panjangnya. Output yang dihasilkan akan menunjukkan nomor ruangan dan panjangnya.
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/ee9986e2-0e46-437e-8bb6-c0926df9da84)

6. perintah `select name, replace (name,'Madden','DERA') as nama_baru from student;`
perintah Ini menggantikan setiap kemunculan string 'Madden' dengan string 'DERA' dalam kolom 'name' dari tabel 'student', dan memberikan label 'nama_baru' pada hasilnya. 
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/b46724e4-4896-4fba-a43d-665c53073824)

7. perintah `SELECT ABS(ID) FROM instructor;`
Perintah ini akan mengembalikan nilai absolut dari setiap nilai dalam kolom 'ID' dari tabel 'instructor'.
output yang dihasilkan : 
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/12b0eeef-d4d5-4a20-adf6-721d46424850)

8. perintah `SELECT CEILING(ID) FROM takes;`
perintah ini akan mengembalikan nilai terkecil yang lebih besar dari atau sama dengan setiap nilai dalam kolom 'ID' dari tabel 'takes'. berikut outputnya : 
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/a732d5d0-3b27-43b5-a7ba-c42af94339da)

9. perintah `SELECT FLOOR(Course_id) FROM prereq;`
perintah ini akan mengembalikan nilai terbesar yang kurang dari atau sama dengan setiap nilai dalam kolom 'Course_id' dari tabel 'prereq'. outputnya adalah sebagai berikut : 
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/f2dde619-0924-4e85-831b-706b75113cec)

10. perintah `SELECT ROUND(ID) FROM instructor;`
perintah ini akan mengembalikan nilai yang sudah dibulatkan dari setiap nilai dalam kolom 'ID' dari tabel 'instructor'. outputnya adalah : 
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/f37abb9b-fa0a-4dfa-973e-475a54f38d33)

11. perintah `select sqrt(prereq_id) from prereq ;`
perintah ini akan menghitung akar kuadrat dari setiap nilai dalam kolom 'prereq_id' dari tabel 'prereq'. outputnya sebagai berikut : 
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/667a3da6-b23e-494c-a9d0-5cce42e9a56c)

12. perintah `SELECT CURDATE();`
perintah ini memunculan tanggal saat ini dari sistem
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/3a1a8101-e6a5-4b3e-9368-440f1d7e23b7)

13. perintah `SELECT CURTIME();`
perintah ini akan menampilkan waktu saat ini dari sistem
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/ed09b3e6-6981-498c-a956-990ef3bdf0bf)

14. perintah `SELECT TIMESTAMP("27-07-23")`
perintah ini akan mengonversi string "27-07-23" menjadi format waktu
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/fab8d393-da30-4f41-ae76-97a79db87e1e)

15. perintah `SELECT SUM(building) FROM department;`
perintah ini akan menjumlahkan nilai pada  kolom 'building' dari tabel 'department'.
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/0da7a48c-bd9d-4f32-ab32-39f38c5b060a)

16. perintah `SELECT AVG(ID) as rata_rata, SUM(ID) as jumlah FROM instructor;`
perintah ini akan menghitung rata-rata dan jumlah dari setiap nilai dalam kolom 'ID' dari tabel 'instructor'.
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/9059ad49-9454-4fd3-ba20-732752878767)

17. perintah `SELECT COUNT(course_id) FROM course;`
perintah ini akan menghitung jumlah baris dalam kolom 'course_id' dari tabel 'course'.
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/d3cb364e-17cd-4509-b795-822c756ae501)

18. perintah `SELECT AVG(ID), ID FROM instructor GROUP BY ID HAVING AVG(ID) > 2;`
perintah ini akan menghitung rata-rata nilai dalam kolom 'ID' dari tabel 'instructor' untuk setiap grup yang memiliki nilai 'ID' yang lebih besar dari 2.
![image](https://github.com/DeraHasmitaF/PraktikumDBDSQL/assets/148057648/ce7f0287-b911-4ae7-92ca-983b5db4b3bc)

