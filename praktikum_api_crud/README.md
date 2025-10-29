## PRAKTIKUM CRUD DAN STYLING

# Nama: Husnul Alisah
# NIM: 362458302038
# Kelas: 2D TRPL


## Tujuan Praktikum

Tujuan dari praktikum ini adalah agar mahasiswa memahami cara menggunakan dan menghubungkan aplikasi dengan API eksternal menggunakan metode CRUD (Create, Read, Update, Delete).

## Dasar Teori

API adalah penghubung antara aplikasi dengan server atau system lain. Dengan API, aplikasi flutter bisa mengambil atau mengirim data tanpa perlu berhubungan langsung dengan database.

REST API digunakan dalam pengembangan web dan mobile. REST menggunakan metode HTTP standar seperti:
• GET untuk mengambil semua data,
• POST untuk menambahkan data,
• PUT/PATCH untuk memperbarui data, dan
• DELETE untuk menghapus data.

JSON adalah format data yang digunakan untuk bertukar informasi antara server dan aplikasi. Format ini mudah dibaca manusia dan mudah diproses oleh komputer.

Package HTTP ini digunakan untuk mengirim dan menerima data melalui internet. Dengan package ini, flutter dapat melakukan permintaan HTTP seperti GET, POST, PUT, dan DELETE untuk berkomunikasi dengan server.

## LANGKAH-LANGKAH IMPLEMENTASI

1. Membuat project baru dulu dengan printah flutter create praktikum_api_crud
2. Menambahkna package http di file pubspec.yaml

dependencies:
  flutter:
    sdk: flutter
  http: ^1.2.1

3. menajalankan dengan printah flutter run
4. file di user_model.dart ini digunakan untuk membuat struktur data yang menampung hasil dari api.
5. Kemudian menambahkan add_user_page digunakan untuk menambhkan pengguna baru mengirim data name dan job ke api, lalu setelah dikirim aplikasi akan menampilkan notifikasi ada user berhasil di tambahkan.
6. Edit_user_page digunakan untuk memperbarui data pengguna yang sudah ada data baru dikirim ke api dengan metode PUT.
7. pada setiap daftar pengguna ada tombol untuk menghapus ketika ditekan muncul konfirmasi jika disetujui data akan dikirim ke api menggunakan metode delete.

## HASIL PENGUJIAN 

1. TAMPILAN DAFTAR PENGGUNA READ
   
![Read](images/Read.jpg)



3. TAMBAH PENGGUNA CREATE
   
![Create](images/Create.jpg)



5. EDIT PENGGUNA UPDATE


![Update](images/Update.jpg)



7. HAPUS PENGGUNA DELETE

   
![Delete](images/Delete.jpg)





## KESIMPULAN DAN SARAN

Kesimpulan dari praktikum ini  API di Flutter membantu aplikasi berhubungan dengan server untuk melakukan CRUD (buat, lihat, ubah, dan hapus data). Dengan package http, kita bisa mengambil dan mengirim data dalam bentuk JSON, lalu menampilkannya di tampilan aplikasi. Praktikum ini juga mengajarkan cara membuat model data, memberi validasi input, dan menangani loading atau error supaya aplikasi berjalan dengan baik.

Saran Secara keseluruhan, praktikum ini memberikan pengalaman yang sangat baik dalam memahami konsep API dan penerapannya di flutter. Mahasiswa dapat belajar bagaimana aplikasi mobile modern berinteraksi dengan server melalui REST API.





