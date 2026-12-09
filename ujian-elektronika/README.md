# Ujian Pemrograman dan Sistem Kendali Elektronika
**Teknik Elektronika Industri** — aplikasi ujian praktik dengan simulator Arduino 3D (LED, buzzer, seven segment).

- **Aplikasi** online lewat **GitHub Pages** (gratis).
- **Hasil ujian** tersimpan online di **Supabase** (paket gratis), project `ujian-elektronika`. Sudah tersambung — tidak perlu pengaturan lagi.

## Mengaktifkan link ujian (sekali saja)

1. Di repo ini buka **Settings → Pages**.
2. **Source:** Deploy from a branch · **Branch:** `ujian-elektronika` · folder **/(root)** → **Save**.
3. Tunggu 1–2 menit. Link ujian:
   `https://ajidhona002-rgb.github.io/simulator-arduino/ujian-elektronika/`

Bagikan link itu ke siswa. Siswa **tidak perlu login** apa pun.

## Uji coba sebelum ujian

1. Buka link — pojok kanan atas harus tertulis **Server aktif**.
2. Isi data siswa percobaan, tekan **Kumpulkan jawaban** → harus muncul *"Jawabanmu sudah terkirim ke guru"*.
3. Tab **Guru**, PIN awal **`guru123`** → nama siswa percobaan muncul.
4. **Segera ganti PIN** dengan tombol **Ganti PIN** (berlaku di semua perangkat).
5. Hapus data percobaan dengan tombol **Hapus hasil**.

## Penggunaan

- **Siswa:** buka link → isi Nama, Nomor ujian, Kelas → kerjakan 5 soal → **Kumpulkan jawaban** (di sebelah tombol Jalankan). Waktu 90 menit; habis waktu = terkumpul otomatis.
- **Guru:** buka link yang sama → tab **Guru** → PIN. Tabel diperbarui otomatis tiap 30 detik. Klik nama siswa untuk melihat kode, rincian nilai, dan menjalankan kodenya di simulator. **Salin CSV** untuk ditempel ke Excel.
- Data mentah juga bisa dilihat di dasbor Supabase: project **ujian-elektronika → Table Editor → hasil**.

## Keamanan

- Kunci Supabase di `index.html` adalah kunci **publik**: aman, karena siswa hanya bisa *mengirim* jawaban. Membaca, menghapus, dan mengganti PIN wajib memakai PIN guru (PIN disimpan terenkripsi).

## Catatan paket gratis Supabase

- Project gratis **dijeda otomatis jika tidak dipakai sekitar 7 hari**. Sebelum ujian, buka <https://supabase.com/dashboard>, pilih project **ujian-elektronika**, dan klik **Restore** bila statusnya *Paused*. Data tidak hilang.
- Kapasitas gratis (500 MB) jauh lebih dari cukup untuk ribuan hasil ujian.

## Mengubah sesuatu

| Yang diubah | Di mana (`index.html`) |
|---|---|
| Lama ujian | `const DURASI=90;` (menit) |
| Teks soal | daftar `const SOAL=[ ... ]` |
