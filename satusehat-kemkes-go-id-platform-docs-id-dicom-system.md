# Sistem DICOMTerakhir disunting pada 12 September 2023

## Latar Belakang

Seiring dengan semakin kompleksnya prosedur-prosedur medis dan seiring berkembangnya kebutuhan untuk menyimpan data rekam medis pasien dalam bentuk digital, dikembangkanlah sistem yang diberi nama _electronic medical record_. Kebutuhan akan sistem elektronik ini muncul akibat dari masalah pengarsipan data rekam medis yang semakin banyak di rumah sakit, khususnya Rumah Sakit besar.

Sebagai contoh, data rekam medis seperti, **USG** _(Ultrasonography)_, **ECG** _(Electrocardiography)_, **CT SCAN** _(Computed Tomography)_, maupun **MRI** _(Magnetic Resonance Imaging)_ biasanya dicetak di atas kertas, dan disimpan dalam bentuk _hardcopy_ dalam sebuah map yang berisi _medical record_ milik pasien. Penyimpanan data ini memerlukan ruangan yang besar untuk menyimpan semua _hardcopy_ data pasien yang mudah rusak maupun biaya yang mahal untuk mencetak _hardcopy_ data rekam medis pasien.

Untuk itulah perlu dilakukan transformasi rekam medis pasien dalam bentuk digital untuk mengatasi permasalahan tersebut, salah satunya adalah dengan adanya **DICOM** ( _Digital Imaging and Communications in Medicine_). DICOM adalah standar Internasional untuk mengirimkan, menyimpan, mengambil, mencetak, memproses, dan menampilkan informasi pencitraan medis, dan merupakan standar pencitraan medis utama yang diterima di seluruh layanan kesehatan dengan menggunakan ekstensi `.DCM`. Dengan adanya sistem DICOM ini, pihak Rumah Sakit akan sangat terbantu untuk mengelola data-data rekam medis milik pasien mereka.

Berikut adalah hierarki pencitraan pada DICOM dari yang paling umum hingga yang paling spesifik:

- _Study_ (Studi): Studi merupakan entitas tertinggi dalam hierarki DICOM. Ini mewakili serangkaian pemeriksaan yang dilakukan pada pasien dalam satu sesi. Sebuah studi biasanya berisi beberapa seri ( _series_) dan dapat mencakup berbagai jenis gambar medis yang terkait dengan pemeriksaan tersebut, misalnya, gambar MRI, CT scan, atau gambar sinar-X.

- _Series_ (Seri): Seri adalah kumpulan gambar medis yang dihasilkan oleh perangkat medis dalam satu pengaturan yang sama. Misalnya, satu seri dapat berisi serangkaian gambar yang diambil dengan parameter yang sama, seperti orientasi, posisi, atau protokol pemindaian yang serupa. Sebuah studi dapat terdiri dari beberapa seri.

- _Instance_ (Instansi): Instansi adalah representasi tunggal dari gambar medis dalam satu seri. Setiap gambar atau data gambar medis dalam satu seri dianggap sebagai instansi. Jadi, satu seri bisa memiliki beberapa instansi, tergantung pada jumlah gambar yang diambil dalam seri tersebut.

- _Frame_ (Frame): Frame adalah subbagian dari instansi yang digunakan untuk merepresentasikan data gambar medis dalam bentuk frame (frame individual dalam rangkaian gambar medis). Frame digunakan dalam format gambar yang bergerak, seperti _cine loop_ (urutan gambar bergerak) dalam _echocardiography_ atau studi angiografi yang dinamis.


## Tujuan

Tujuan dibuatkannya Sistem DICOM _(Digital Imaging and Communications in Medicine)_ ini adalah untuk membantu pihak Rumah Sakit untuk mengelola data-data rekam medis milik pasien mereka secara digital tanpa memerlukan ruangan yang besar dan biaya yang mahal.