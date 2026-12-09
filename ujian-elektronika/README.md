# Ujian Pemrograman dan Sistem Kendali Elektronika
**Teknik Elektronika Industri** — aplikasi ujian praktik dengan simulator Arduino 3D (LED, buzzer, seven segment).

- **Tampilan aplikasi** di-online-kan lewat **GitHub Pages** (gratis).
- **Hasil ujian siswa** disimpan di **Google Sheets** lewat **Google Apps Script** (gratis).
  GitHub Pages hanya bisa menampilkan halaman, tidak bisa menyimpan data, jadi butuh Google Sheets sebagai tempat penyimpanan.

Isi folder:

| File | Fungsi |
|---|---|
| `index.html` | Aplikasi ujian (diunggah ke GitHub) |
| `Code.gs` | Server penyimpanan (ditempel di Google Apps Script, **bukan** di GitHub) |
| `README.md` | Panduan ini |

---

## Langkah 1 — Siapkan Google Sheets (tempat data)

1. Buka <https://sheets.google.com>, buat **spreadsheet kosong**, beri nama misalnya `Hasil Ujian Elektronika`.
2. Klik menu **Ekstensi → Apps Script**.
3. Hapus semua kode yang ada, lalu **tempel seluruh isi `Code.gs`**. Klik ikon **Simpan** (💾).
4. Klik **Terapkan → Deployment baru**.
   - Klik ikon ⚙ di samping "Pilih jenis" → pilih **Aplikasi web**.
   - **Jalankan sebagai:** Saya (akun Anda)
   - **Yang memiliki akses:** **Siapa saja** (wajib, supaya siswa tanpa login bisa mengirim jawaban)
   - Klik **Terapkan**, lalu **Otorisasi akses** → pilih akun Google Anda → *Lanjutan* → *Buka (tidak aman)* → **Izinkan**.
5. **Salin URL Aplikasi web** (berakhiran `/exec`).

> Sheet bernama **Hasil** akan dibuat otomatis saat siswa pertama mengumpulkan.
> Setiap baris berisi: waktu kumpul, nama, no. ujian, kelas, nilai S1–S5, nilai akhir, dan data lengkap (kode siswa).

## Langkah 2 — Tempel URL ke `index.html`

Buka `index.html` dengan editor teks (Notepad / VS Code), cari baris ini (di bagian atas `<script>`):

```js
const API_URL='';
```

Ubah menjadi (pakai URL milik Anda):

```js
const API_URL='https://script.google.com/macros/s/XXXXXXXX/exec';
```

Simpan file.

## Langkah 3 — Unggah ke GitHub & aktifkan GitHub Pages

1. Buka <https://github.com/new>, buat repository baru, misalnya `ujian-elektronika`, pilih **Public**, klik **Create repository**.
2. Klik **uploading an existing file** → seret `index.html` (dan `README.md` jika mau) → klik **Commit changes**.
   *Jangan* unggah `Code.gs` bila tidak perlu — file itu dipakai di Google Apps Script.
3. Buka **Settings → Pages**.
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `(root)` → **Save**.
4. Tunggu 1–2 menit. Link ujian muncul di halaman itu, bentuknya:
   `https://NAMA-AKUN.github.io/ujian-elektronika/`

Bagikan link tersebut ke siswa. Siswa **tidak perlu login** apa pun.

## Langkah 4 — Uji coba sebelum ujian

1. Buka link, lihat pojok kanan atas: harus tertulis **Server aktif**.
2. Isi data sebagai siswa percobaan, kerjakan, tekan **Kumpulkan jawaban** → harus muncul *"Jawabanmu sudah terkirim ke guru"*.
3. Buka tab **Guru**, masukkan PIN `guru123` → nama siswa percobaan muncul. Cek juga sheet **Hasil** di Google Sheets.
4. **Segera ganti PIN** lewat tombol **Ganti PIN** (PIN disimpan di server, berlaku di semua perangkat).
5. Hapus data percobaan dengan tombol **Hapus hasil**.

## Penggunaan sehari-hari

- **Siswa:** buka link → isi Nama, Nomor ujian, Kelas → kerjakan 5 soal → **Kumpulkan jawaban** (di sebelah tombol Jalankan). Waktu ujian 90 menit; habis waktu = terkumpul otomatis.
- **Guru:** buka link yang sama → tab **Guru** → PIN. Tabel diperbarui otomatis tiap 30 detik (atau tekan **Muat ulang**). Klik nama siswa untuk melihat kode, rincian penilaian, dan menjalankan kodenya di simulator. **Salin CSV** untuk ditempel ke Excel. Data lengkap juga ada di Google Sheets.

## Mengubah sesuatu

| Yang diubah | Di mana |
|---|---|
| Lama ujian | `index.html` → `const DURASI=90;` (menit) |
| Teks soal | `index.html` → daftar `const SOAL=[ ... ]` |
| PIN awal | `Code.gs` → `PIN_AWAL` (atau lewat tombol Ganti PIN) |

Setelah mengubah `Code.gs`, terapkan ulang: **Terapkan → Kelola deployment → ✏ Edit → Versi: Versi baru → Terapkan** (URL tetap sama).

## Masalah umum

- **"Server tidak menjawab" / jawaban belum terkirim** → pastikan URL di `API_URL` benar (berakhiran `/exec`) dan akses deployment **Siapa saja**. Siswa bisa menekan **Kirim ulang ke guru** di menu Data Siswa; jawabannya tetap aman tersimpan di perangkatnya.
- **Perubahan di GitHub belum muncul** → tunggu 1–2 menit lalu muat ulang halaman (Ctrl+F5).
