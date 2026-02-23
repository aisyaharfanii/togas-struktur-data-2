Gambaran Umum Program

Program ini merupakan latihan Python dasar yang berisi beberapa fungsi pengolahan data serta menu interaktif untuk menjalankan setiap fungsi. Pengguna dapat memilih fitur melalui menu utama.

Penjelasan Setiap Fungsi
1. Deduplicasi

Fungsi deduplikasi(lst) digunakan untuk menghapus data yang duplikat dalam sebuah list.

Cara kerja:
- Program membuat list baru.
- Setiap elemen dicek.
- Jika belum ada di list hasil, maka ditambahkan.

Tujuan: menghasilkan list yang berisi elemen unik saja.

2. Intersection

Fungsi intersection(arr1, arr2) digunakan untuk mencari elemen yang sama pada dua list.

Cara kerja:
- Program memeriksa setiap elemen di list pertama.
- Jika elemen tersebut juga ada di list kedua dan belum masuk hasil, maka ditambahkan.

Tujuan: mendapatkan irisan dua list.

3. Anagram

Fungsi is_anagram(s1, s2) digunakan untuk mengecek apakah dua string merupakan anagram.

Cara kerja:
- Kedua string diurutkan.
- Jika hasil urutan sama, maka keduanya anagram.

Tujuan: mengetahui apakah dua kata memiliki huruf yang sama dengan urutan berbeda.

4. First Recurring Character

Fungsi first_recurring_char(s) digunakan untuk mencari karakter pertama yang muncul lebih dari sekali dalam sebuah string.

Cara kerja:
- Program membandingkan setiap karakter dengan karakter setelahnya.
- Jika ditemukan yang sama, karakter tersebut langsung dikembalikan.

Tujuan: menemukan karakter yang pertama kali berulang.

5. Buku Telepon

Fungsi buku_telepon() merupakan program sederhana untuk menyimpan kontak.

Data disimpan dalam dictionary dengan format:
nama sebagai kunci dan nomor sebagai nilai.

Fitur yang tersedia:
- Menambah kontak
- Mencari nomor berdasarkan nama
- Menampilkan semua kontak
- Keluar dari menu

Menu Utama Program

Bagian akhir program berisi menu yang berjalan dalam perulangan. Pengguna dapat memilih angka untuk menjalankan fungsi yang diinginkan sampai memilih opsi keluar.
