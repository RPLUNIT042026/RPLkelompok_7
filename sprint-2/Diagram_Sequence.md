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
