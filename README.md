# CBT-AI

Aplikasi Computer Based Test untuk ujian pilihan ganda (PG) dan esai.

## Cara menjalankan
Letakkan folder `csv` di tempat yang sama dengan `bljr.py`.

    python bljr.py

Versi web: jalankan `python server.py`, lalu buka http://127.0.0.1:8000

Hanya memakai pustaka bawaan Python 3.

## Fitur
- **Mahasiswa:** konfirmasi pembayaran, mengerjakan ujian (harus LUNAS dan punya token aktif), melihat nilai.
- **Dosen:** mengelola soal, membuat token ujian, mengoreksi esai tanpa identitas, melihat statistik kelas.
- **Admin keuangan:** mendaftarkan, mengubah, dan menghapus peserta, serta memverifikasi pembayaran.

## Penilaian
Nilai akhir = (poin PG + poin esai) / total bobot x 100

Predikat: Sangat Baik (85 ke atas), Baik (70 ke atas), Cukup (60 ke atas), Perlu Perbaikan (di bawah 60).

## Berkas data
| Berkas | Isi |
|---|---|
| akun_dosen.csv | akun dosen (PIN ter-hash SHA-256) |
| akun_admin.csv | akun admin keuangan (PIN ter-hash SHA-256) |
| bank_soal.csv | soal PG dan esai, kunci, bobot, pemilik soal |
| jawaban_esai.csv | jawaban esai, skor, catatan |
| ujian.csv | token ujian, status, durasi, paket soal |

Berkas lain: pembayaran.csv, jawaban_pg.csv, rekap_nilai.csv.

## Akun uji (fiktif)
| Peran | ID / NIM | PIN |
|---|---|---|
| Dosen | DSN01, DSN02, DSN03 | 1234, 5678, 2468 |
| Admin | ADM01, ADM02 | 9999, 1122 |
| Mahasiswa (LUNAS, belum ujian) | 2401000003 | - |

Token aktif: PY2026, WEB101. Token nonaktif: NET202.

Pembayaran hanya simulasi. Jangan memasukkan data bank asli.

## Anggota kelompok
| Nama | NIM | Tanggung jawab |
|---|---|---|
| Zian Sisti Agustin | 6726600014 | Python, CSV, PPT |
| M. Adnan Firdaus SyahBilly | 6726600018 | HTML, CSS, JavaScript, UI/UX, hosting |
