# SATUSEHAT AI Skills

Skill AI untuk membantu programmer membangun, mengintegrasikan, menguji, dan men-debug sistem yang terhubung dengan ekosistem SATUSEHAT Kementerian Kesehatan Republik Indonesia.

## Cakupan

Skill ini membekali AI dengan panduan untuk:

- HL7 FHIR dan profil FHIR Indonesia.
- OAuth 2 `client_credentials`, Organization ID, Client ID, dan Client Secret.
- Pemisahan environment Sandbox/Staging dan Production.
- Registrasi fasyankes, sistem RME/vendor, dan partner interoperability.
- Resource FHIR, Bundle, reference, profile, cardinality, invariant, dan validasi.
- Terminologi ICD-10, ICD-9-CM, ICD-O, ICD-MM, ICD-PM, ICD-IM, LOINC, SNOMED CT, KPTL, serta lampiran terminologi.
- Modul pelayanan dan use case interoperabilitas SATUSEHAT.
- Postman environment/collection, monitoring transaksi, log FHIR, dan DICOM.
- Keamanan credential, privasi data kesehatan, logging aman, retry, timeout, dan pengujian integrasi.

## Status cakupan

Skill ini mencakup **kerangka pengetahuan dan prosedur kerja utama** ekosistem SATUSEHAT, tetapi bukan salinan seluruh dokumentasi resmi atau jaminan bahwa semua endpoint dan aturan selalu mutakhir. Detail API, profile, terminology, dan aturan bisnis dapat berubah.

Ketika informasi berpotensi kedaluwarsa, skill memerintahkan AI untuk mempelajari ulang dokumentasi resmi sebelum memberikan solusi. AI juga wajib menyatakan apabila dokumentasi tidak dapat diakses dan tidak boleh mengarang kontrak API.

## Instalasi lintas IDE dan agent

Format utama skill adalah `SKILL.md`. Gunakan direktori atau mekanisme skills yang didukung oleh IDE/agent Anda.

Untuk Trae, salin file ini ke:

```text
~/.trae/skills/satusehat-kemenkes-programmer/SKILL.md
```

Pada Windows:

```text
%USERPROFILE%\\.trae\\skills\\satusehat-kemenkes-programmer\\SKILL.md
```

## Sumber resmi

- [Dokumentasi SATUSEHAT](https://satusehat.kemkes.go.id/platform/docs/id/)
- [HL7 FHIR](https://www.hl7.org/fhir/)
- [Postman SATUSEHAT Public](https://www.postman.com/satusehat/workspace/satusehat-public/overview)

Selalu verifikasi endpoint, URL environment, profile, terminology, dan payload terhadap dokumentasi resmi terbaru.

## Keamanan

Jangan memasukkan Client Secret, access token, private key, atau data pasien nyata ke repository. Gunakan placeholder dan secret manager/environment variable.

## Lisensi

Proyek ini dirilis di bawah [MIT License](LICENSE).
