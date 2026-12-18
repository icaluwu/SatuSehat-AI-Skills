# Validasi InteroperabilitasTerakhir disunting pada 7 Juni 2024

Ketika melakukan pengiriman data FHIR melalui ReST API yang disediakan, khususnya terkait _resource_ Interoperabilitas, sistem akan melakukan proses validasi terhadap kode-kode terminologi yang digunakan. Kode-kode terminologi ini mencakup ICD-10, ICD-9 CM, LOINC, SNOMED-CT, dan _codesystem_ lainnya sesuai standar FHIR HL7 yang dapat dilihat pada menu [**Terminologi**](https://satusehat.kemkes.go.id/platform/docs/id/terminology/#terminologi)

|     |     |
| --- | --- |
|  | Setiap teks yang berwarna **biru muda**, dapat diklik untuk melompat ke bagian yang direferensikan. |

## Proses Validasi

![Alur Validasi Interoperabilitas FHIR](https://satusehat.kemkes.go.id/platform/docs/id/api-catalogue/_images/diagram-validasi-fhir.png)

Gambar 1. Alur Validasi Interoperabilitas FHIR

Berdasarkan alur di atas dapat dijelaskan sebagai berikut:

1. Faskes melakukan pemanggilan terhadap API SATUSEHAT.

2. API _Gateway_ SATUSEHAT melakukan pengecekan terlebih dahulu ke FHIR _Processor_ SATUSEHAT, terhadap _request_ yang dikirimkan fasyankes.

3. Jika terdapat kesalahan pada _request_, maka SATUSEHAT akan mengembalikan pesan kegagalan.

4. Jika tidak terdapat kesalahan pada _request_, maka _request_ akan dilanjutkan ke FHIR _Server_ SATUSEHAT.

5. Setelah data berhasil tersimpan, maka API SATUSEHAT akan mengembalikan pesan sukses.


## Response 4xx

Sistem akan mengembalikan pesan _error_ bila pengiriman data tidak sesuai dengan format atau ketentuan yang berlaku pada sistem.

### Struktur Data

```erlang
DATA STRUCTURE:
{ (1)
  *resourceType: string (2)
  *issue: [{ (3)
    *severity: string
    *code: string
    *details: {
      *text: string
    }
    expression: [
      string
    ]
  }]
}
```

erlang![copy icon](https://satusehat.kemkes.go.id/platform/docs/_/img/octicons-16.svg#view-clippy)Copied!

|     |     |
| --- | --- |
| **1** | Respon yang diterima berupa `object`. |
| **2** | Properti `resourceType` bertipe `string`, berisi nilai `OperationOutcome` (Resource FHIR untuk informasi hasil pemrosesan sistem). |
| **3** | Properti `issue` bertipe `array of objects` berisi informasi terkait galat yang terjadi. |
| **4** | Properti `issue.severity` bertipe `string`, terkait jenis isu yang diinformasikan:<br>- `error` terdapat kesalahan yg ditemukan oleh sistem. |
| **5** | Properti `issue.code` bertipe `string`, menandakan kode kategori validasi:<br>- `duplicate`, mengirim _encounter_ yang berulang dengan nilai yang sama;<br>  <br>- `format`, format yang dikirimkan tidak sesuai;<br>  <br>- `value`, nilai yang dikirimkan tidak sesuai atau tidak diperbolehkan. |
| **6** | Properti `issue.details` bertipe `object`, berisi informasi detail terkait kesalahan yang ditemukan oleh sistem. |
| **7** | Properti `issue.expression` bertipe `array of string`, berisi informasi `resource` dan `field` yang ditemukan oleh sistem. |