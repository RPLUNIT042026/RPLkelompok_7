# DIAGRAM SEQUENCE
## SISTEM INFORMASI MANAJEMEN KOS
### KELOMPOK 7

Diagram Sequence menggambarkan urutan interaksi antara penghuni, aplikasi web, database, dan admin dalam proses pembayaran kos.

```mermaid
sequenceDiagram
    actor P as Penghuni
    participant A as Aplikasi Web
    participant D as Database
    actor AD as Admin

    P->>A: Login
    A->>D: Memeriksa akun
    D-->>A: Hasil validasi
    A-->>P: Menampilkan dashboard

    P->>A: Membuka menu tagihan
    A->>D: Meminta data tagihan
    D-->>A: Mengirim data tagihan
    A-->>P: Menampilkan tagihan

    P->>A: Mengirim bukti pembayaran
    A->>D: Menyimpan bukti pembayaran
    D-->>A: Konfirmasi penyimpanan
    A-->>AD: Notifikasi pembayaran baru

    AD->>A: Memeriksa pembayaran
    A->>D: Memperbarui status pembayaran
    D-->>A: Status berhasil diperbarui
    A-->>P: Menampilkan status pembayaran
```

## Penjelasan Diagram Sequence

Diagram Sequence menggambarkan urutan komunikasi dan pertukaran pesan antara pengguna dengan komponen sistem berdasarkan waktu.

Terdapat empat komponen utama:

- **Penghuni:** Melakukan login, melihat tagihan, dan mengirimkan bukti pembayaran.
- **Aplikasi Web:** Menerima permintaan pengguna dan menjalankan proses sistem.
- **Database:** Menyimpan dan mengambil data pengguna, tagihan, serta pembayaran.
- **Admin:** Memeriksa bukti pembayaran dan memperbarui status pembayaran.

Proses dimulai ketika penghuni login melalui aplikasi web. Aplikasi memeriksa data pengguna melalui database. Setelah berhasil masuk, penghuni dapat melihat tagihan dan mengunggah bukti pembayaran. Selanjutnya, admin memeriksa bukti tersebut. Jika pembayaran valid, status pembayaran diperbarui di dalam database.

Diagram ini menjelaskan bagaimana setiap komponen saling berkomunikasi untuk menjalankan proses pembayaran.
