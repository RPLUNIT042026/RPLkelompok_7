# DIAGRAM USE CASE
## SISTEM INFORMASI MANAJEMEN KOS
### KELOMPOK 7

Diagram Use Case menggambarkan interaksi antara aktor dengan sistem informasi manajemen kos.

```mermaid
flowchart LR
    Admin([Admin])
    Pemilik([Pemilik Kos])
    Penghuni([Penghuni Kos])

    subgraph Sistem["Sistem Informasi Manajemen Kos"]
        UC1([Login])
        UC2([Mengelola Data Pengguna])
        UC3([Mengelola Data Kamar])
        UC4([Mengelola Data Penghuni])
        UC5([Mengelola Pembayaran])
        UC6([Melihat Laporan])
        UC7([Melihat Informasi Kamar])
        UC8([Melihat Tagihan])
        UC9([Melakukan Konfirmasi Pembayaran])
        UC10([Mengelola Profil])
    end

    Admin --> UC1
    Admin --> UC2
    Admin --> UC3
    Admin --> UC4
    Admin --> UC5
    Admin --> UC6

    Pemilik --> UC1
    Pemilik --> UC3
    Pemilik --> UC4
    Pemilik --> UC5
    Pemilik --> UC6

    Penghuni --> UC1
    Penghuni --> UC7
    Penghuni --> UC8
    Penghuni --> UC9
    Penghuni --> UC10
```
