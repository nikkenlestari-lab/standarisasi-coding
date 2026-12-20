\# Analisis Kasus: Tim dengan 15 Developer



\## 1. Identifikasi Masalah



Berdasarkan skenario:

\- 15 developer, semua commit langsung ke `main`

\- Tidak ada CI/CD

\- Test coverage 25%

\- Bug production setiap minggu



\### Masalah Utama:



| # | Masalah | Dampak |

|---|---|---|

| 1 | Tidak ada branch strategy | Konflik merge, main sering rusak |

| 2 | Tidak ada code review | Kode berkualitas rendah masuk |

| 3 | Tidak ada CI/CD | Bug tidak terdeteksi sebelum production |

| 4 | Coverage 25% | Regresi tidak terdeteksi |

| 5 | Tidak ada quality gate | Tidak ada standar minimum kualitas |



\### Akar Masalah:



\*\*"Kurangnya standarisasi proses integrasi kode"\*\* — semua developer bekerja tanpa kontrak yang jelas tentang bagaimana kode diintegrasikan.



\## 2. Standar yang Harus Diterapkan Pertama



\### Prioritas 1 (Minggu 1-2): Branch Protection + Code Review



\- Alasan: Menghentikan pendarahan (stop the bleeding). Tanpa ini, semua perbaikan lain akan sia-sia karena `main` tetap bisa rusak.

\- Aksi: Aktifkan branch protection di `main`, wajib 1 reviewer.



\### Prioritas 2 (Minggu 3-4): CI Sederhana



\- Alasan: Deteksi dini masalah sebelum masuk ke production.

\- Aksi: GitHub Actions minimal — lint + test.



\### Prioritas 3 (Minggu 5-8): Naikkan Coverage Bertahap



\- Alasan: Tidak bisa langsung 80% dari 25% (terlalu besar lompatan).

\- Aksi: Target +10% per 2 minggu.

