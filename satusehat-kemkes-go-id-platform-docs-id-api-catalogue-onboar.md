# PrerequisitesTerakhir disunting pada 8 November 2024

Semua resource dari ReST API yang akan dijelaskan di bagian ini, adalah inti dari semua transaksi data yang akan dilakukan pada bagian integrasi nanti, ke atau dari ekosistem SATUSEHAT. Dalam proses orientasi ( _onboarding_) ini (yang selanjutnya disebut _prerequisites_), resource yang harus tersedia datanya adalah: _Patient_, _Practicioner_, _Organization_, dan _Location_.

|     |     |
| --- | --- |
|  | Setiap teks yang berwarna **biru muda**, dapat diklik untuk melompat ke bagian yang direferensikan. |

Akses alamat URL untuk **ReST API SATUSEHAT Terkait Orientasi ( _Onboarding_)** mempunyai tiga _endpoint_ berdasarkan jenis lingkungan pengembangannya ( _development environment_) yaitu:

- **Sandbox**: [https://api-satusehat-stg.dto.kemkes.go.id/fhir-r4/v1](https://api-satusehat-stg.dto.kemkes.go.id/fhir-r4/v1)

- **Production**: [https://api-satusehat.kemkes.go.id/fhir-r4/v1](https://api-satusehat.kemkes.go.id/fhir-r4/v1)


|     |     |
| --- | --- |
|  | Semua penerapan, penjelasan, dan contoh yang akan dibahas akan menggunakan _environment sandbox_. |

|     |     |
| --- | --- |
|  | Untuk melakukan beberapa _request_ ke ReST API SATUSEHAT yang akan dijelaskan atau dicontohkan di bagian ini, **WAJIB** melakukan proses autentikasi terlebih dahulu.<br>Setiap _request_ diperlukan sebuah nilai token bertipe `Bearer` yang akan dimasukkan pada _header_`Authorization: Bearer <access_token>`.<br>Nilai `<access_token>` didapatkan dari properti `access_token` dari hasil _response_ yang secara detail dijelaskan di artikel terkait [Akses Token](https://satusehat.kemkes.go.id/platform/docs/id/api-catalogue/authentication/apis/token/). |