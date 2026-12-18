# My Asiatop (repo `trainingasiatop/myasiatop`)

Dashboard profil dengan 3 pintu login: **Karyawan**, **Management Trainee**, **Talent Management**.
Live nanti: https://trainingasiatop.github.io/myasiatop/

## Tidak punya database sendiri
| Pintu | Akun | Data yang dibaca |
|---|---|---|
| Karyawan / MT | akun `people` server LMS (diisi dari Competency Hub › Pengaturan › Peserta LMS) | `lca_login`, `lca_me`, `lca_my_events`, `lca_get_content` |
| Talent Management | akun admin LMS | `lca_login` (admin), `lca_admin_get(people)`, `lca_admin_events(submission, form)` |

- Sesi Karyawan/MT = kunci `lca_person_v1`, sama dengan LMS → login di My Asiatop berarti sudah login di LMS.
- Sesi TM di sessionStorage (`mya_admin_v1`), berlaku 12 jam, hilang saat tab ditutup.
- MT dikenali dari jabatan berisi "Management Trainee" atau track `mt` di akun LMS.
- Kompetensi tampil kalau akun punya field `kompetensi` = `{status, periode, updated, items:[{kode,nama,target,nilai}]}` (perlu tambahan di sinkron Peserta LMS di Hub).

## Link tombol
- Karyawan & MT → halaman SharePoint (`?env=WebView`).
- TM → link GitHub langsung, tab baru.
- Atur di konstanta `LINK` di bagian atas script.

## Pintu dari beranda
Tombol Section 01 di beranda menyimpan pilihan pintu ke `localStorage.mya_door`, lalu membuka
`SitePages/My-Asiatop.aspx?env=WebView`. Halaman SharePoint ini **perlu dibuat**: Embed web part → iframe ke
`https://trainingasiatop.github.io/myasiatop/` (full screen seperti LMS). Bisa juga dibuka langsung dengan `#karyawan`, `#mt`, atau `#tm`.

## Belum
- MT Hub (tombol masih "Segera").
- Ringkasan kompetensi dari Hub.
- Sekali login untuk Talent Hub (Hub masih meminta password TM sendiri).
