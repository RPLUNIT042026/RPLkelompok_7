# DIAGRAM DEVELOPMENT
## SISTEM INFORMASI MANAJEMEN KOS
### KELOMPOK 7

Diagram Development menggambarkan rancangan teknologi yang digunakan untuk mengembangkan Sistem Informasi Manajemen Kos.

```mermaid
flowchart TD
    A[Pengguna]
    B[Web Browser]
    C[Aplikasi Laravel]
    D[Database MySQL]
    E[Developer]
    F[Visual Studio Code]
    G[GitHub]

    A --> B
    B --> C
    C --> D

    E --> F
    F --> C
    F --> G
    G --> F
```
