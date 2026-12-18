# AutentikasiTerakhir disunting pada 23 April 2024

Untuk melakukan transaksi data dari ekosistem **SATUSEHAT**, perlu dilakukan proses autentikasi terlebih dahulu agar mendapatkan akses semua resource yang tersedia. Autentikasi yang digunakan oleh ekosistem SATUSEHAT mengikuti standar protokol OAuth 2 dengan tipe pemberian akses ( _grant type_) adalah `client_credentials`.

Autentikasi menggunakan _grant type_`client_credentials` adalah proses autentikasi yang dilakukan antara _server to server_, sehingga tidak ada proses registrasi atau _log in_ di sini. Autentikasi dengan tipe tersebut hanya memerlukan data berupa `client_id` dan `client_server`, di mana nilai tersebut didapatkan ketika pihak yang ingin menggunakan atau mengakses ekosistem SATUSEHAT ini telah melakukan pengajuan, terdaftar, serta mendapatkan persetujuan dari **Kementerian Kesehatan Republik Indonesia**.

|     |     |
| --- | --- |
|  | Setiap teks yang berwarna **biru muda**, dapat diklik untuk melompat ke bagian yang direferensikan. |

|     |     |
| --- | --- |
|  | **Berikut ini ketentuan Kode Akses API:**<br>1. **Client ID** ( **Client Secret**) hanya dapat digunakan oleh 1 **Organization ID**.<br>   <br>2. Terdapat validasi apabila **Client ID** ( **Client Secret**) mengirimkan data **Organization ID** yang berbeda. _Response error_ sebagai berikut:<br>   <br>   <br>   <br>   <br>   <br>```json<br>"text": "resource cannot be accessed due to business rule"<br>```<br>   <br>   <br>   <br>json![copy icon](https://satusehat.kemkes.go.id/platform/docs/_/img/octicons-16.svg#view-clippy)Copied!<br>   <br>3. Kode Akses API bersifat **RAHASIA** di mana unik, personal, dan khusus disediakan hanya untuk Partner Interoperabilitas SATUSEHAT yang telah terverifikasi di SATUSEHAT Platform (SSP).<br>   <br>4. Partner Interoperabilitas SATUSEHAT, **DILARANG** menduplikasi, mempublikasi, dan/atau mendistribusikan dalam bentuk apapun, sebagian/keseluruhan informasi kode akses API kepada pihak yang tidak sah dan tidak berkepentingan. |

Pada bagian ini akan dijelaskan spesifikasi untuk **ReST API SATUSEHAT Terkait Autentikasi**, yang mempunyai dua URL berdasarkan jenis lingkungan pengembangannya ( _development environment_) yaitu:

- **Sandbox**: [https://api-satusehat-stg.dto.kemkes.go.id/oauth2/v1](https://api-satusehat-stg.dto.kemkes.go.id/oauth2/v1)

- **Production**: [https://api-satusehat.kemkes.go.id/oauth2/v1](https://api-satusehat.kemkes.go.id/oauth2/v1)


|     |     |
| --- | --- |
|  | Semua penerapan, penjelasan, dan contoh yang akan dibahas akan menggunakan _environment sandbox_. |