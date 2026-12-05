# 1. Analisis Diagram Arsitektur
## 1.1 Penjelasan setiap peran komponen pada gambar
### A. Service Worker

Ikon "Service Worker" adalah service yang berjalan dedicated dari web apps dan dapat mendukung beberapa fungsi, seperti:

- menyimpan cache agar web page dapat loading lebih cepat
- support untuk proses loading ulang saat jaringan user offline dan online kembali setelahnya 
- menerima push notification

### B. Spring boot framework
ikon spring framework ini berfungsi sebagai service dari sisi aplikasi baik itu mobile application maupun web application yang berfungsi sebagai state yang berinteraksi langsung dengan user melalui UI pada aplikasi. Dalam hal aplikasi pinjol, di dalam source code mobile app dipisahkan menjadi beberapa service untuk menunjang scalability. seperti halnya:
- user profile service untuk management data user nasabah
- pinjaman service untuk management pinjaman yang dilakukan oleh nasabah
- verification/kyc service untuk management proses verifikasi, kelayakan sesuai aturan regulator dan governance perusahaan

### C. SOA — Service-Oriented Architecture
SOA adalah desain arsitektur aplikasi yang berbasis pada service. SOA terdiri dari beberapa service yang saling berinteraksi satu sama lain untuk menyediakan fungsi aplikasi.

### D. Core Banking System
CBS merupakan sistem pusat dari perbankan yang berfungsi untuk management penyimpanan data nasabah, update seluruh proses transaksi yang dilakukan oleh nasabah.

dalam hal perusahaan mengembangkan aplikasi pinjol ada beberapa kemungkinan proses integrasi yang diperlukan meliputi:
- validasi rekening tujuan pencairan pinjaman
- pembuatan dan pencatatan data pinjaman nasabah
- inquiry status transaksi dan detail cicilan serta outstanding pinjaman
- pencatatan mutasi transaksi pembayaran nasabah

### E. OpenAPI 3.1
OpenAPI 3.1 merupakan standarisasi dalam penulisan api yang dapat dibaca oleh manusia dan mesin untuk menjelaskan secara detail API yang dibuat. Detail informasi yang dijelaskan antara lain:
- endpoint dan HTTP method
- path/query/header parameter
- request body dan response body
- tipe data
- authentication/security schema
- HTTP status code dan error response
- contoh request/response

### F. Kibana
Ikon kibana merupakan UI untuk analisa semua log proses yang terjadi pada aplikasi. Tujuan utamanya adalah untuk monitoring, troubleshooting, dan visualisasi data log yang dikumpulkan dari berbagai sumber di dalam aplikasi. Dalam praktiknya kibana digunakan untuk investigasi dan analisa transaksi yang dilaporkan gagal, atau analisa pola dari error trigger dan lain sebagainya

### G. Jenkins
Jenkins merupakan automation server yang digunakan untuk proses integrasi secara berkelanjutan atas perubahan / adjustment aplikasi yang dilakukan oleh developer / programmer ke main source code repository, sehingga perubahan yang dilakukan tidak mengganggu modul existing yang tidak terkait atas adjusment yang dilakukan.

## 1.2 Ringkasan peran antar komponen untuk aplikasi pinjol (proses login mobile apps)
1. User akses login ke mobile apps di handphone
2. aplikasi send login request via https ke API gateway (dilambangkan ikon spring boot sebagai service dari aplikasi)
3. saat ini service worker bekerja salah satu tugasnya adalah menyimpan cache login dan data user agar user dapat mengakses aplikasi dengan lebih cepat dan nyaman saat sedang offline
4. api gateway meneruskan request ke login service berdasarkan principle dari SOA yang berada di core banking system.
5. validasi credential login sesuai data nasabah / user di core banking system, jika sudah sesuai maka akan mengirimkan API respond success ke API gateway
6. API respond kembali ke API gateway di aplikasi dan sukses login untuk nasabah tersebut.
7. semua log proses aplikasi beserta aktivitas dan detailnya tercatat dalam platform terkait untuk analisa, dan user dapat mengaksesnya melalui Kibana
8. Jenkins digunakan dalam proses delivery service dan deployment, tidak termasuk dalam rangkaian proses dari poin no 1-6


