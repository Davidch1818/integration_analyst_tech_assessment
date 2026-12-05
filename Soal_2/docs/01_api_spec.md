# 1. Rancangan API Specification — Proses Pengajuan Pinjaman (Loan Application)
## 1.1 Tujuan dan ruang lingkup
API dirancang untuk mendukung fitur **pengajuan pinjaman (Loan Application)** pada mobile app PT XYZ. Ruang lingkup meliputi:

1. membuat pengajuan pinjaman baru
2. membaca status dan ringkasan pengajuan berdasarkan `applicationId`.

## 1.2 API inventory
| Method | Endpoint | Tujuan | Status respon |
|---|---|---|---|
| `POST` | `/v1/loan-applications` | Membuat pengajuan pinjaman baru | `202 Accepted` |
| `GET` | `/v1/loan-applications/{applicationId}` | Melihat status pengajuan pinjaman | `200 OK` |

## 1.3 Authentication dan request headers
| Header | Mandatory | Keterangan |
|---|---:|---|
| `Authorization` | Y | `Bearer <access-token>`; token harus divalidasi oleh server |
| `Content-Type` | POST: Y | `application/json` |
| `Accept` | Y | `application/json` |
| `Idempotency-Key` | POST: Y | unique key untuk mencegah insert data ganda ketika request diulang |

## 1.4 POST `/v1/loan-applications` — submit pengajuan pinjaman

### Tujuan
Submit data pengajuan pinjaman baru ke dalam sistem pinjol

### Request body
Contoh:

```json
{
  "product_id": "PL-USER01-202612040001",
  "requested_amount": 15000000,
  "CCY": "IDR",
  "tenor_months": 12,
  "purpose": "HOUSE LOAN",
  "disbursement_account_id": "123456789",
}
```

| Field | Type | Mandatory | Keterangan |
|---|---|---:|---|
| `product_id` | string | Y | Primary key produk pinjaman |
| `requested_amount` | integer | Y | Nominal pinjaman yang direquest |
| `CCY` | string | Y | Mata uang; contoh `IDR` |
| `tenor_months` | integer | Y | Tenor dalam bulan |
| `purpose` | string | Y | Tujuan penggunaan pinjaman |
| `disbursement_account_id` | string | Y | nomor rekening tujuan; kepemilikan/kelayakan rekening harus diverifikasi oleh server |

### Response sukses — `202 Accepted`

Contoh:

```json
{
  "application_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "product_id": "PL-USER01-202612040001",
  "status": "REQUESTED",
  "message": "Pengajuan pinjaman berhasil diterima dan akan diproses.",
  "submitted_at": "2026-12-04 15:10:45",
  "status_url": "/v1/loan-applications/3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

menggunakan status sukses `202 Accepted` karena request diterima dan disimpan, tetapi verifikasi/KYC, credit assessment, atau pemeriksaan manual belum tentu selesai pada saat response dikirim. `202` bukan berarti pinjaman telah disetujui.

## 1.5 GET `/v1/loan-applications/{applicationId}` — inquiry data request pinjaman yang sudah disubmit
### Tujuan
Fetching data pinjaman yang sudah disubmit untuk melihat detail pinjaman yang sudah disubmit, termasuk fungsi untuk tracking proses pengajuan pinjaman

### Path parameter

| Parameter | Tipe | Mandatory | Keterangan |
|---|---|---:|---|
| `applicationId` | UUID | Y | ID pengajuan yang diperoleh dari response POST |

Contoh:

```http
GET /v1/loan-applications/3fa85f64-5717-4562-b3fc-2c963f66afa6
Authorization: Bearer <access-token>
Accept: application/json
```
### Response sukses — `200 OK`

```json
{
  "application_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "product_id": "PL-USER01-202612040001",
  "requested_amount": 15000000,
  "CCY": "IDR",
  "tenor_months": 12,
  "status": "CREDIT_ASSESSMENT",
  "customer_message": "Pengajuan Anda sedang dalam proses penilaian kredit.",
  "submitted_at": "2026-12-04 15:10:45",
  "updated_at": "2026-12-06 10:45:02"
}
```

## 1.6 Status lifecycle

| Status | Arti |
|---|---|
| `REQUESTED` | Pengajuan diterima oleh sistem |
| `IDENTITY_VERIFICATION` | Verifikasi identitas sedang berjalan |
| `KYC_REQUIRED` | User perlu melengkapi langkah KYC |
| `CREDIT_ASSESSMENT` | Penilaian kelayakan kredit sedang berjalan |
| `MANUAL_REVIEW` | Membutuhkan pemeriksaan manual |
| `APPROVED` | Pengajuan telah disetujui secara internal |
| `OFFERED` | Penawaran pinjaman disampaikan kepada user |
| `REJECTED` | Pengajuan tidak disetujui |
| `CANCELLED` | Pengajuan dibatalkan sesuai aturan |
| `DISBURSEMENT_PENDING` | Proses pencairan sedang berlangsung |
| `DISBURSED` | Pencairan telah dikonfirmasi berhasil |

## 1.7 Error handling

Format error menggunakan pola `application/problem+json` dengan tambahan `code` dan `correlation_id`.

Contoh:

```json
{
  "title": "Validation Error",
  "status": 422,
  "detail": "Tenor yang diajukan tidak tersedia untuk produk ini.",
  "code": "BUSINESS_VALIDATION_FAILED",
  "correlation_id": "PL-USER02-202612010001"
}
```

| HTTP status | Kode error | Keterangan |
|---:|---|---|
| `400` | `INVALID_REQUEST` | JSON/parameter tidak valid atau tidak dapat diparsing |
| `401` | `UNAUTHORIZED` | Token tidak ada, tidak valid, atau kedaluwarsa |
| `404` | `NOT_FOUND` | Aplikasi tidak ditemukan atau tidak bisa diakses oleh user |
| `409` | `IDEMPOTENCY_CONFLICT` | Idempotency key dipakai ulang dengan payload berbeda |
| `422` | `BUSINESS_VALIDATION_FAILED` | Request tidak sesuai dengan business rules |
| `429` | `RATE_LIMIT_EXCEEDED` | Batas request terlampaui |
| `500` | `INTERNAL_SERVER_ERROR` | Kesalahan tidak terduga pada internal server |
| `503` | `SERVICE_UNAVAILABLE` | API tidak dapat menerima/melayani request sementara |

## 1.8 File OpenAPI

Desain lengkap ada di [`../api/openapi.yaml`](../api/openapi.yaml). Contoh payload terpisah ada di folder [`../api/contoh_json/`](../api/contoh_json/).