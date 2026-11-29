# DIAGRAM KONTEKS
## SISTEM INFORMASI MANAJEMEN KOS
### KELOMPOK 7

```mermaid
flowchart LR
    A[Admin]
    B[Pemilik Kos]
    C[Penghuni]
    S((Sistem Informasi Manajemen Kos))

    A -->|Login dan pengelolaan data| S
    S -->|Informasi data kos| A

    B -->|Data kamar dan pembayaran| S
    S -->|Laporan kamar dan pembayaran| B

    C -->|Data diri dan pembayaran| S
    S -->|Informasi kamar dan tagihan| C
```
