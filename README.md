# Ninja Konoha — Rilis Client Resmi

Repo ini adalah **kanal distribusi binary client Ninja Konoha untuk pemain**.
Source code server dan client tidak ada di sini (berada di repo private
terpisah) — repo ini hanya berisi artefak rilis agar bisa diunduh publik
tanpa perlu akun GitHub.

## Unduh

Versi terbaru selalu ada di halaman
[Releases](../../releases/latest). Ambil file
`NinjaKonoha-Setup-<versi>.exe`, jalankan, lalu ikuti wizard instalasi.
Tidak perlu Flash Player atau Adobe AIR terpisah.

Segiap rilis juga menyertakan `SHA256SUMS.txt` untuk memverifikasi file:

```bash
sha256sum -c SHA256SUMS.txt
```

## Instalasi

1. Unduh `NinjaKonoha-Setup-<versi>.exe`.
2. Jalankan installer-nya (Windows 10/11 64-bit, RAM 4 GB, ruang disk 500 MB).
3. Buka Ninja Konoha dari shortcut desktop yang dibuat installer.

> **Catatan SmartScreen:** installer belum ditandatangani sertifikat komersial,
> jadi Windows mungkin menampilkan peringatan "Windows protected your PC".
> Klik **More info → Run anyway**. File di repo ini adalah build resmi dari
> sumber private project; checksum di atas bisa dipakai untuk memastikan
> file yang kamu unduh tidak berubah di tengah jalan.

## Versi

| Versi | Tanggal | Catatan |
| --- | --- | --- |
| 0.56.0 | 2026-12-30 | Rilis publik pertama lewat kanal ini |

Update berikutnya diumumkan lewat versi Release baru di repo ini —
cukup unduh installer versi terbaru dan timpa instalasi sebelumnya.
