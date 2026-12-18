# FHIRTerakhir disunting pada 13 November 2024

**SATUSEHAT** menggunakan **HL7** FHIR dalam pengimplementasian standar data model dan Application Programming Interface (API).

_Fast Healthcare Interoperability Resources_ FHIR adalah sebuah standar global (internasional) yang menetapkan format data beserta elemen-elemennya (yang disebut " _resources_") dan sebuah standar antarmuka pemrograman aplikasi (API/ _Application Programming Interface_) untuk pertukaran informasi (interoperabilitas SATUSEHAT) yang pada penerapannya akan dibagi-bagi lagi menjadi beberapa alur proses sesuai penggunaannya ( _use case_) baik _use case_ dasar maupun _use case_ tematik. FHIR dibaca “ _fire_” dalam bahasa Inggris (/faier/).

Standar ini dibuat oleh _Health Level Seven International_ (HL7), yaitu sebuah organisasi standar pelayanan kesehatan ( _healthcare standards organization_). Situs terkait: [https://www.hl7.org/fhir/](https://www.hl7.org/fhir/).

Masing-masing pengguna FHIR memiliki profil di mana profil FHIR Indonesia dapat dilihat di sini Simplifier FHIR Profiles.

Akronim FHIR:

F: Fast

H: Healthcare

I: Interoperability

R: Resources

HL7 FHIR merupakan standar terkini dalam pertukaran data dan informasi kesehatan, telah digunakan di berbagai negara termasuk _World Health Organization_ (WHO) dan berbagai fasilitas layanan kesehatan. Menggunakan fitur API yang sudah dikenal oleh pengembang sistem informasi.

Kemudahan pertukaran data akan mengurangi waktu pengaturan interoperabilitas antar sistem dan mendorong perkembangan teknologi yang lebih maju.

|     |     |
| --- | --- |
|  | Silakan klik setiap teks yang berwarna **biru muda**, untuk membaca panduan lebih detail/lanjut ke bagian yang direferensikan. |

## Tipe Data

Penjelasan terkait tipe data pada FHIR , diantaranya:

1. [Primitif](https://satusehat.kemkes.go.id/platform/docs/id/fhir/data-type/primitive/);

2. [Umum](https://satusehat.kemkes.go.id/platform/docs/id/fhir/data-type/general/);

3. [Metadata](https://satusehat.kemkes.go.id/platform/docs/id/fhir/data-type/metadata/);

4. [Khusus](https://satusehat.kemkes.go.id/platform/docs/id/fhir/data-type/special/).


## Resources - Prerequisites

Tahap ini disebut tahap persiapan sebelum Anda masuk kedalam proses interoperabilitas lebih dalam (Integrasi) berdasarkan modul pelayanan maupun penerapan (use case) sesuai dengan panduan interoperabilitas. Informasi lebih lengkap silakan klik [**di sini**](https://satusehat.kemkes.go.id/platform/docs/id/fhir/prerequisites/#prerequisites).

## Resources - Interoperability (Integrasi)

Setelah resource yang terkait dengan proses orientasi (Prerequisites) terpenuhi, maka tahap selanjutnya adalah interoperabilitas (transaksi data/integrasi), yang pada penerapannya akan dibagi-bagi lagi menjadi beberapa alur proses sesuai penggunaannya (use case) baik use case dasar (Modul Pelayanan) maupun use case tematik (Modul Penerapan). Informasi lebih lengkap silakan klik [**di sini**](https://satusehat.kemkes.go.id/platform/docs/id/fhir/resources/#interoperability).

## Framework FHIR

Pada bagian ini akan dijelaskan secara singkat beberapa landasan yang mendefinisikan framework FHIR beserta struktur JSON-nya, yaitu `Element`, `Resource`, `DomainResource`, dan `Bundle`. Informasi lebih lengkap silakan klik [**di sini**](https://satusehat.kemkes.go.id/platform/docs/id/fhir/framework/).