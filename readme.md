Tugas Individu 7: Praktik Machine Learning - Computer Vision (OpenCV)
=
Informasi	Detail
-
Nama: M. Irvan Maulana Putra

NIM: 231001071

Kelas: Informatika C

Mata Kuliah Machine Learning

📝 Deskripsi Tugas
-
Tugas ini bertujuan untuk memahami dasar-dasar pengolahan citra (Computer Vision) menggunakan library OpenCV pada bahasa pemrograman Python. Praktikum mencakup bagaimana komputer membaca gambar sebagai matriks, melakukan manipulasi piksel (Numpy Slicing), menampilkan gambar, mengatasi perbedaan format warna (BGR vs RGB), hingga memproses video dan akses Webcam secara realtime.

🔗 Referensi Video Pembelajaran: OpenCV : Load, Display & Save (Image & Video)

🚀 Langkah-Langkah Praktik & Analisis Kode
-
1. Inisialisasi dan Representasi Gambar
Pada tahap awal, dilakukan import library cv2. Gambar dibaca menggunakan fungsi cv2.imread("lena.jpg").
Analisis: Komputer tidak melihat gambar sebagai gambar, melainkan sebagai objek numpy.ndarray (Matriks multidimensi). Hal ini dibuktikan dengan fungsi type(img) dan img.shape yang mengembalikan nilai (Tinggi, Lebar, Channel).

2. Eksplorasi Matriks dan Memori
Dilakukan analisis mendalam mengenai kapasitas memori gambar.
Analisis: Terdapat perbedaan signifikan antara ukuran file fisik di harddisk (yang sudah dikompresi/terkompresi, dicek menggunakan os.path.getsize) dengan ukuran matriks di RAM (dicek menggunakan img.nbytes). Rentang nilai piksel juga dibuktikan berada di standar 8-bit, yaitu 0 hingga 255 menggunakan img.min() dan img.max().

3. Numpy Slicing (Channel Warna & Piksel Individual)
Analisis: OpenCV membaca warna dalam format BGR (Blue, Green, Red), berbeda dari kebiasaan umum RGB. Melalui teknik slicing img[baris, kolom, channel], kita dapat memisahkan masing-masing layer warna:
img[:, :, 0] -> Mengambil seluruh citra dengan channel Biru saja.
img[:, :, 1] -> Mengambil seluruh citra dengan channel Hijau saja.
img[:, :, 2] -> Mengambil seluruh citra dengan channel Merah saja.
Selain itu, kita bisa mengambil nilai warna pada titik koordinat spesifik (x,y) menggunakan slicing seperti (B, G, R) = img[200, 200].

4. Visualisasi: OpenCV GUI vs Matplotlib
Terdapat dua metode menampilkan gambar yang dianalisis:
GUI OpenCV (cv2.imshow): Membutuhkan fungsi cv2.waitKey(0) untuk menahan jendela agar tidak langsung tertutup secara paksa.
Matplotlib (plt.imshow): Terjadi konflik warna. Karena OpenCV adalah BGR dan Matplotlib membaca RGB, gambar akan terlihat aneh jika langsung ditampilkan. Solusinya adalah melakukan konversi warna terlebih dahulu menggunakan cv2.cvtColor(img, cv2.COLOR_BGR2RGB).

5. Konversi Warna dan Menyimpan Gambar
Dilakukan konversi gambar berwarna menjadi Grayscale menggunakan cv2.cvtColor(img, cv2.COLOR_BGR2GRAY). Gambar hasil olahan ini kemudian disimpan kembali ke komputer menggunakan fungsi cv2.imwrite('output.jpg', variabel_gambar).

6. Pemrosesan Video dan Akses Webcam
Analisis: Video pada dasarnya adalah kumpulan frame gambar (matriks) yang dibaca secara berurutan cepat.

Membaca Video: Menggunakan cv2.VideoCapture('file.mp4'). Proses pembacaan frame dimasukkan ke dalam perulangan while True: dengan kondisi berhenti jika ret bernilai False (video habis) atau tombol 'q' ditekan.
Akses Webcam: Menggunakan cv2.VideoCapture(0) (angka 0 merepresentasikan kamera bawaan). Ditambahkan fungsi cv2.flip(frame, 1) untuk membalik gambar secara horizontal agar tampilan webcam menjadi mirip seperti cermin, yang lebih intuitif bagi pengguna.

✨ Kesimpulan
-
Melalui praktik ini, diketahui bahwa pengolahan citra (Computer Vision) sangat bergantung pada manipulasi matriks menggunakan NumPy. Pemahaman mengenai struktur array, teknik slicing, serta perbedaan format warna (BGR vs RGB) menjadi fondasi yang sangat krusial sebelum melangkah ke algoritma yang lebih kompleks seperti deteksi wajah (Face Detection) atau pengenalan objek (Object Detection).
