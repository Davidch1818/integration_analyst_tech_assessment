# Technical Assessment — Integration Analyst

**Case study:** PT XYZ — pengembangan aplikasi mobile fintech dengan fitur pinjaman online  
**Disiapkan oleh:** `David Christoper`  
**Tanggal:** 4 Desember 2026

## Ringkasan

Repository ini berisi jawaban technical assessment untuk lamaran kerja posisi Integration Analyst. Fokus pengerjaan adalah analisis komponen pada diagram yang diberikan dan rancangan spesifikasi API untuk fitur **Pengajuan Pinjaman (Loan Application)**.

## Ruang lingkup

1. **Analisis arsitektur** — menjelaskan Service Worker, spring framework, SOA, Core Banking System, OpenAPI 3.1, Kibana, dan Jenkins.
2. **API specification** — merancang endpoint untuk membuat pengajuan pinjaman dan melihat detail data pinjaman dan statusnya.
3. **Asumsi dan keputusan desain** — mencatat batasan, asumsi, dan hal yang perlu dikonfirmasi sebelum implementasi.

## Struktur repository

```text
README.md
Soal1/
    diagram_analysis.md
Soal2/
    api/
        contoh_json/
            get-loan-application-status.json
            submit-loan-application.json
        openapi.yaml
    diagrams/
        loan_submit_sequence.mmd
        loan_view_data_sequence.mmd
    docs/
        01_api_spec.md
        02_assumption_decisions.md
```

## Navigasi dokumen

| Dokumen | Isi |
|---|---|
| [Soal no 1](Soal_1/diagram_analysis.md) | Penjelasan mengenai diagram pada soal nomor 1 |
| [API Specification](Soal_2/docs/01_api_spec.md) | Detail dari API soal nomor 2 dengan detail berupa: Endpoint, header, request, response, status, dan error |
| [Asumsi & Keputusan Desain](Soal_2/docs/02_assumption_decisions.md) | Asumsi eksplisit dan hal yang perlu dikonfirmasi |
| [OpenAPI 3.1 YAML](Soal_2/api/openapi.yaml) | Desain API yang dapat dibuka di Swagger Editor |
| [Sequence Diagram Pengajuan Pinjaman](Soal_2/diagrams/loan_submit_sequence.mmd) | Diagram urutan request dan proses pengajuan pinjaman |
| [Sequence Diagram Inquiry Pinjaman](Soal_2/diagrams/loan_view_data_sequence.mmd) | Diagram urutan request dan proses pengajuan pinjaman |

File YAML ini adalah **dokumentasi API**, bukan implementasi backend yang sudah berjalan. Tidak ada server aplikasi atau database yang dibangun dalam repository ini.
