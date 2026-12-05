# 2. Assumption dan Design Decision
## 2.1 Asumsi untuk model API
1. User sudah login dan memperoleh access token -> Identitas nasabah/user diambil dari token/session tervalidasi
2. API menggunakan HTTPS dan JSON -> menggunakan HTTP REST dan payload JSON
3. Mata uang adalah IDR -> Nilai nominal adalah integer rupiah
4. Pengajuan membutuhkan proses approval -> method POST mengembalikan `202 Accepted` setelah pengajuan tersimpan durable
5. field `application_id` merupakan id unik pengajuan -> digunakan untuk status inquiry dan foreign key lintas service
6. Client dapat melakukan resubmit data pengajuan pinjaman -> method POST menggunakan `Idempotency-Key`
7. User hanya boleh melihat pengajuannya sendiri -> terdapat validasi dan otorisasi di object-level pada method GET

## 2.2 Desain
1. Menggunakan method POST untuk pengajuan pinjaman yang baru
2. Menggunakan method GET untuk inquiry data dari CBS tanpa ada update atas data pinjaman tersebut
3. Method POST return status code "202" karena hanya sukses request pengajuan pinjaman, bukan sukses sudah diapprove
4. Menggunakan `Idempotency-Key` untuk mitigasi user melakukan input ganda saat timeout atau terputus sesaat
