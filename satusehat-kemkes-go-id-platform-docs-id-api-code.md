# Kode Akses APITerakhir disunting pada 15 Agustus 2024

Berikut ini informasi terkait langkah-langkah mendapatkan kode akses API ( **Organization ID**, **Client ID**, dan **Client Secret**), yang terdiri dari:

|     |     |
| --- | --- |
|  | **Berikut ini ketentuan Kode Akses API:**<br>1. **Client ID** ( **Client Secret**) hanya dapat digunakan oleh 1 **Organization ID**.<br>   <br>2. Terdapat validasi apabila **Client ID** ( **Client Secret**) mengirimkan data **Organization ID** yang berbeda. _Response error_ sebagai berikut:<br>   <br>   <br>   <br>   <br>   <br>```json<br>"text": "resource cannot be accessed due to business rule"<br>```<br>   <br>   <br>   <br>json![copy icon](https://satusehat.kemkes.go.id/platform/docs/_/img/octicons-16.svg#view-clippy)Copied!<br>   <br>3. Kode Akses API bersifat **RAHASIA** di mana unik, personal, dan khusus disediakan hanya untuk Partner Interoperabilitas SATUSEHAT yang telah terverifikasi di SATUSEHAT Platform (SSP).<br>   <br>4. Partner Interoperabilitas SATUSEHAT, **DILARANG** menduplikasi, mempublikasi, dan/atau mendistribusikan dalam bentuk apapun, sebagian/keseluruhan informasi kode akses API kepada pihak yang tidak sah dan tidak berkepentingan. |

|     |     |
| --- | --- |
|  | Silakan klik setiap teks yang berwarna **biru muda**, untuk membaca panduan lebih detail/lanjut ke bagian yang direferensikan. |

## [Kode Akses API Sandbox](https://satusehat.kemkes.go.id/platform/docs/id/api-code/access-sandbox/\#access-api-code-dummy)

Bagian ini menjelaskan terkait langkah-langkah mendapatkan Organization ID, Client ID, dan Client SecretSandbox(Staging) untuk Anda yang belum/sudah terverifikasi di SATUSEHAT Platform (SSP).

## [Kode Akses API Production](https://satusehat.kemkes.go.id/platform/docs/id/api-code/access-production/\#access-api-code-prod)

### Fasyankes

Otoritas yang diberikan kepada fasyankes (Menggunakan Penyedia Sistem RME/Menggunakan Sistem RME Mandiri) adalah:

- Mendapatkan Kode Akses API Production pada aplikasi DFO/REGFASYANKES/RS ONLINE.

- Dapat memberikan kode akses API Production-nya kepada penyedia sistem RME/mitra ( **_partners system_**) yang terverifikasi di SATUSEHAT Platform (SSP).

- Fasyankes dapat mengatur pemberian kode akses API-nya atau menghentikan kode akses API yang sudah diberikan kepada _partner system_ tersebut.


### Penyedia Sistem RME/Mitra/Vendor ( _Partner System_)

_Partner system_ yang terverifikasi tidak memiliki kode akses API Production. Akun SATUSEHAT Platform (SSP) sebagai _partner system_ pada tampilan _environment_ Production akan menampilkan kode akses API Production semua fasyankes yang menjadi mitranya, apabila pada saat proses pemuktahiran data sistem RME di DFO/REGFASYANKES/RS ONLINE fasyankes tersebut memilih sistem RME yang Anda kembangkan.