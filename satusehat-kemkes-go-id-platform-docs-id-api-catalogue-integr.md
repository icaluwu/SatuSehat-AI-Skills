# InteroperabilitasTerakhir disunting pada 3 Oktober 2024

Setelah resource yang terkait dengan proses orientasi ( _Prerequisites_) terpenuhi, maka tahap selanjutnya adalah interoperabilitas (transaksi data), yang pada penerapannya akan dibagi-bagi lagi menjadi beberapa alur proses sesuai penggunaannya ( _use case_) baik _use case_ dasar (Modul Pelayanan) maupun _use case_ tematik (Modul Penerapan). Penjelasan terkait ReST API mana saja yang akan digunakan sesuai _use case_-nya tidak termasuk dalam cakupan dokumentasi ini. Pembahasan mengenai hal tersebut akan dijelaskan pada dokumentasi tersendiri.

Semua resource dari ReST API yang akan dijelaskan di bagian ini, digunakan untuk keperluan interoperabilitas (transaksi data), ke atau dari ekosistem SATUSEHAT. Dalam proses interoperabilitas ini, sebagian besar resource yang berkaitan dengan proses _onboarding_ akan secara intensif dipakai, terutama yang berkaitan dengan resource _Patient_.

|     |     |
| --- | --- |
|  | Setiap teks yang berwarna **biru muda**, dapat diklik untuk melompat ke bagian yang direferensikan. |

Akses alamat URL untuk **ReST API SATUSEHAT Terkait Integrasi** mempunyai tiga _endpoint_ berdasarkan jenis lingkungan pengembangannya ( _development environment_) yaitu:

- **Sandbox**: [https://api-satusehat-stg.dto.kemkes.go.id/fhir-r4/v1](https://api-satusehat-stg.dto.kemkes.go.id/fhir-r4/v1)

- **Production**: [https://api-satusehat.kemkes.go.id/fhir-r4/v1](https://api-satusehat.kemkes.go.id/fhir-r4/v1)


|     |     |
| --- | --- |
|  | Semua penerapan, penjelasan, dan contoh yang akan dibahas akan menggunakan _environment sandbox_. |

|     |     |
| --- | --- |
|  | Untuk melakukan beberapa _request_ ke ReST API SATUSEHAT yang akan dijelaskan atau dicontohkan di bagian ini, **WAJIB** melakukan proses autentikasi terlebih dahulu.<br>Setiap _request_ diperlukan sebuah nilai token bertipe `Bearer` yang akan dimasukkan pada _header_`Authorization: Bearer <access_token>`.<br>Nilai `<access_token>` didapatkan dari properti `access_token` dari hasil _response_ yang secara detail dijelaskan di artikel terkait [Akses Token](https://satusehat.kemkes.go.id/platform/docs/id/api-catalogue/authentication/apis/token/). |