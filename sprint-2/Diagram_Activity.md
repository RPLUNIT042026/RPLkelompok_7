# DIAGRAM ACTIVITY
## SISTEM INFORMASI MANAJEMEN KOS
### KELOMPOK 7

Diagram Activity menggambarkan alur aktivitas pengguna dalam menggunakan Sistem Informasi Manajemen Kos, mulai dari login hingga proses pembayaran kos selesai.

```mermaid
flowchart TD
    A([Mulai]) --> B[Pengguna Membuka Sistem]
    B --> C[Memasukkan Username dan Password]
    C --> D{Login Berhasil?}

    D -->|Tidak| E[Tampilkan Pesan Kesalahan]
    E --> C

    D -->|Ya| F[Masuk ke Dashboard]
    F --> G[Memilih Menu Tagihan]
    G --> H[Melihat Tagihan Kos]
    H --> I[Melakukan Pembayaran]
    I --> J[Mengirim Bukti Pembayaran]
    J --> K[Admin Memeriksa Pembayaran]
    K --> L{Pembayaran Valid?}

    L -->|Tidak| M[Admin Menolak Pembayaran]
    M --> I

    L -->|Ya| N[Admin Mengonfirmasi Pembayaran]
    N --> O[Sistem Memperbarui Status Pembayaran]
    O --> P[Penghuni Melihat Status Lunas]
    P --> Q([Selesai])
```
## Penjelasan Diagram Activity

Diagram Activity menggambarkan urutan aktivitas dalam proses pembayaran pada Sistem Informasi Manajemen Kos, mulai dari awal hingga proses selesai.

Proses dimulai ketika penghuni membuka aplikasi dan melakukan login. Sistem kemudian memeriksa username dan password yang dimasukkan. Jika data tidak valid, penghuni diminta untuk melakukan login kembali. Jika valid, penghuni diarahkan ke halaman dashboard.

Selanjutnya, penghuni melihat tagihan, melakukan pembayaran, dan mengunggah bukti pembayaran. Admin kemudian memeriksa bukti pembayaran tersebut.

- Jika bukti pembayaran tidak valid, penghuni diminta mengirimkan bukti pembayaran kembali.
- Jika bukti pembayaran valid, admin memperbarui status pembayaran menjadi lunas.

Diagram ini membantu menjelaskan tahapan proses pembayaran dan keputusan yang terjadi selama aktivitas berlangsung.
buat penjelasannya yang jelas dan konsep sama sama yang diatas tapi lebih kreatif lagi
