# PRD — SPK Gizi Seimbang dan Pemantauan Pertumbuhan

| | |
|---|---|
| **Versi** | 1.0 (menggantikan PRD awal) |
| **Tanggal** | 7 Desember 2026 |
| **Status** | Prototype frontend selesai, backend belum dibuat |
| **Dokumen ini untuk** | Pemilik proyek, dan alat bantu pengembangan (mis. Google Antigravity) |

Dokumen ini adalah acuan tunggal untuk proyek. Batasan prototype saat ini ada di bagian 5A. Bagian 5 dan 12 memuat daftar tugas dengan kotak centang, jadi bisa dipakai langsung untuk melacak pekerjaan di GitHub (Issues atau Projects).

---

## 1. Ringkasan

**SPK Gizi Seimbang** adalah website dashboard untuk membantu kader Posyandu, orang tua balita, dan masyarakat umum memantau status gizi. Sistem menghitung IMT dewasa, rentang berat badan normal, dan status pertumbuhan balita, lalu menampilkan hasilnya dalam grafik, ilustrasi, dan laporan cetak. Tujuan jangka panjangnya adalah mendukung pencegahan stunting lewat pemantauan rutin dan deteksi dini.

**Kondisi saat ini:** prototype frontend (HTML, CSS, JavaScript tanpa framework) sudah berjalan dengan data simulasi yang disimpan di browser. Tahap berikutnya adalah backend, login sungguhan, tabel standar resmi, dan laporan.

## 2. Tujuan dan ukuran keberhasilan

### Tujuan
1. Memudahkan kader mencatat dan memantau pengukuran berkala tanpa buku manual.
2. Memberi orang tua gambaran yang mudah dipahami tentang pertumbuhan anak.
3. Mendeteksi dini balita yang berisiko (stunting, gizi kurang, gizi buruk, gizi lebih) agar cepat ditindaklanjuti tenaga kesehatan.
4. Menghasilkan laporan rekap yang siap dicetak untuk Posyandu atau Puskesmas.
5. Memberi edukasi gizi seimbang yang mudah dipahami.

### Ukuran keberhasilan (usulan, sesuaikan dengan program kerja)
| Ukuran | Target awal |
|---|---|
| Kader dapat menginput satu pengukuran balita sampai hasil tampil | ≤ 1 menit |
| Laporan rekap bulanan dapat dicetak tanpa olah data manual | 100% |
| Hasil perhitungan sama dengan tabel standar resmi (uji sampel) | 100% cocok |
| Halaman terbuka dan terbaca di ponsel 360 px tanpa geser horizontal | Ya |
| Balita aktif yang diukur minimal sekali per bulan | Dipantau di dashboard |

## 3. Pengguna dan hak akses

| Peran | Siapa | Boleh | Tidak boleh |
|---|---|---|---|
| **Tamu** | Masyarakat umum, tanpa login | Kalkulator IMT, rentang berat normal, edukasi. Data tidak disimpan. | Melihat atau menyimpan data responden, memantau balita |
| **Orang tua** | Wali balita, dengan login | Melihat dan mencetak data **anak sendiri** | Melihat data anak lain, mengubah data |
| **Kader** | Kader Posyandu, dengan login | Input dan lihat pengukuran, cetak laporan, ekspor data, **di wilayah/Posyandu sendiri** | Menghapus data, mengelola akun |
| **Admin** | Koordinator Puskesmas/Posyandu | Semua hak kader untuk seluruh wilayah, hapus data, kelola akun dan wilayah | — |

Tabel di atas adalah **target sistem**. Prototype baru memperlihatkan sebagian dengan akun contoh, dan **itu bukan pengamanan**:

| Hal | Di prototype | Di sistem target |
|---|---|---|
| Pergantian peran | Tombol di pojok kanan atas, tanpa kata sandi | Login sungguhan |
| Kader dan wilayah | Kader melihat semua responden; belum ada konsep Posyandu/wilayah | Kader dibatasi ke wilayahnya |
| Kader vs Admin | Beda hanya di hapus data dan "kembalikan data contoh" | Admin juga mengelola akun dan wilayah |
| Orang tua dan anak | Dipatok ke satu anak contoh (Aisyah Putri) | Ditautkan lewat tabel `tautan_ortu` |
| Pengecekan akses | Hanya menyembunyikan menu di browser | Dicek di server |

Pada versi sistem, hak akses wajib dicek di server (lihat bagian 9 dan 10).

## 4. Lingkup

### Dalam lingkup
- Dashboard ringkasan, input data, analisis dewasa, pemantauan balita, visualisasi, edukasi, riwayat dan rekap, laporan cetak.
- Login dan peran, penyimpanan di database, ekspor CSV dan laporan.
- Standar antropometri resmi untuk balita usia 0–60 bulan.

### Di luar lingkup (untuk saat ini)
- Diagnosis medis atau resep. Hasil hanya skrining awal.
- Anak usia 5–18 tahun dan ibu hamil (bisa jadi tahap lanjutan).
- Integrasi dengan sistem nasional (mis. e-PPGBM / SIPGAR / SATUSEHAT). Perlu dipelajari terpisah bila dibutuhkan.
- Aplikasi mobile native.

## 5. Kebutuhan fungsional

Tanda: **[x]** sudah ada di prototype (data simulasi), **[ ]** belum.

### 5.1 Dashboard / Beranda
- [x] FR-01 Menampilkan identitas sistem dan ajakan memulai.
- [x] FR-02 Menampilkan jumlah masyarakat terdata, balita dipantau, indikasi stunting, dan pengukuran bulan ini.
- [x] FR-03 Menampilkan ringkasan kategori status gizi (donat) dan grafik jumlah pengukuran per bulan.
- [x] FR-04 Menampilkan informasi singkat pencegahan stunting.
- [ ] FR-05 Dashboard dapat difilter per wilayah/Posyandu dan periode.

### 5.2 Input data
- [x] FR-10 Pilihan kategori Dewasa atau Balita.
- [x] FR-11 Form: nama/kode, jenis kelamin, usia (dewasa) atau tanggal lahir (balita), tinggi/panjang badan, berat badan, tanggal pengukuran.
- [x] FR-12 Validasi rentang nilai (mis. dewasa 120–220 cm, balita 40–125 cm) dan pesan kesalahan yang jelas.
- [x] FR-13 Menambah pengukuran baru untuk responden yang sudah terdata (dewasa maupun balita).
- [x] FR-14 Tombol hitung menampilkan hasil otomatis dan berpindah ke bagian hasil.
- [ ] FR-15 Cegah data ganda (mis. peringatan bila nama dan tanggal lahir sama).
- [ ] FR-16 Edit data pengukuran yang salah input (saat ini hanya hapus oleh admin).
- [ ] FR-17 Persetujuan (consent) pengumpulan data pribadi saat pendaftaran responden.

- [x] FR-18 Tombol "Isi contoh" untuk mencoba cepat; data tersimpan di `localStorage` browser (per perangkat) dan admin dapat mengembalikan data contoh.
- [x] FR-19 Tamu dapat menghitung IMT tanpa data disimpan.

### 5.3 Analisis berat badan ideal (dewasa)
- [x] FR-20 Menghitung IMT dan menampilkan kategori (sangat kurus, kurus, normal, kelebihan berat badan, obesitas).
- [x] FR-21 Menghitung rentang berat badan normal dari tinggi badan (IMT 18,5–25).
- [x] FR-22 Membandingkan berat saat ini dengan rentang normal dan menyebut selisihnya.
- [x] FR-23 Menampilkan skala IMT, saran gizi per kategori, dan grafik perkembangan IMT bila ada lebih dari satu pengukuran.

### 5.4 Pemantauan pertumbuhan balita
- [x] FR-30 Identitas balita: nama/kode, tanggal lahir, jenis kelamin; usia dihitung otomatis dalam bulan.
- [x] FR-31 Status TB/U (stunting), BB/U (berat kurang), dan BB/TB (gizi kurang/buruk/lebih) berdasarkan z-score.
- [x] FR-32 Tidak memakai IMT dewasa untuk balita.
- [x] FR-33 Grafik tinggi dan berat menurut umur dengan pita normal dan garis −3 SD, median, +3 SD.
- [x] FR-34 Catatan indikasi risiko dan saran tindak lanjut.
- [x] FR-35 Riwayat pengukuran berkala per anak.
- [ ] FR-36 **Ganti tabel aproksimasi dengan tabel standar resmi** (lihat bagian 6). Ini syarat sebelum dipakai di lapangan.
- [ ] FR-37 Pembedaan panjang badan (diukur berbaring, < 24 bulan) dan tinggi badan (berdiri, ≥ 24 bulan), termasuk koreksi 0,7 cm sesuai standar.
- [ ] FR-38 Pengingat jadwal timbang bulan berikutnya dan daftar balita yang belum diukur bulan ini.
- [ ] FR-39 Tanda peringatan pertumbuhan tidak naik (berat badan stagnan atau turun dari pengukuran sebelumnya).

### 5.5 Visualisasi tubuh
- [x] FR-40 Ilustrasi tubuh referensi (IMT normal) dan ilustrasi sesuai kategori hasil, berdampingan.
- [x] FR-41 Slider simulasi IMT yang mengubah ilustrasi, kategori, dan berat badan pada tinggi yang sama.
- [x] FR-42 Grafik pertumbuhan balita di bagian visualisasi.
- [x] FR-43 Keterangan bahwa ilustrasi hanya representasi kategori, bukan bentuk tubuh asli.
- [ ] FR-44 Ilustrasi dibedakan untuk laki-laki dan perempuan.

### 5.6 Edukasi gizi seimbang
- [x] FR-50 Pengertian gizi seimbang, protein/sayur/buah, pola makan sehat, gizi ibu dan anak, pencegahan stunting, pentingnya timbang rutin.
- [x] FR-51 Ilustrasi piring makan bergizi seimbang.
- [ ] FR-52 Konten edukasi diperiksa dan disetujui tenaga gizi atau kesehatan sebelum rilis.
- [ ] FR-53 Konten edukasi dapat dikelola admin (tanpa ubah kode).

### 5.7 Riwayat dan rekapitulasi
- [x] FR-60 Daftar responden dengan hasil terakhir, pencarian nama/kode, dan filter kategori dan status.
- [x] FR-61 Rekap kategori status gizi dan grafik tren pengukuran.
- [x] FR-62 Lihat detail dan hapus (admin, dengan konfirmasi dua langkah).
- [ ] FR-63 Paginasi dan pengurutan kolom untuk data besar.
- [ ] FR-64 Filter periode dan wilayah.

### 5.8 Laporan dan cetak
- [x] FR-70 Laporan rekapitulasi seluruh responden: ringkasan, rekap status, daftar tindak lanjut, daftar pengukuran terakhir, kolom tanda tangan.
- [x] FR-71 Laporan individu dewasa dan balita (lengkap dengan grafik).
- [x] FR-72 Cetak A4 lewat dialog browser dan simpan sebagai PDF; nama Posyandu/Puskesmas dapat diubah.
- [x] FR-73 Ekspor CSV seluruh pengukuran (tombol Unduh CSV dan Salin CSV).
- [ ] FR-74 Laporan per periode (bulanan, triwulan) dan per wilayah.
- [ ] FR-75 Ekspor Excel (.xlsx) dan PDF dari server dengan format baku.
- [ ] FR-76 Logo dan identitas Posyandu/Puskesmas pada kop laporan.

### 5.9 Akun, keamanan, dan administrasi (belum ada)
- [ ] FR-80 Login dengan email/nomor telepon dan kata sandi; lupa kata sandi.
- [ ] FR-81 Peran Tamu, Orang tua, Kader, Admin sesuai bagian 3, dicek di server.
- [ ] FR-82 Admin mengelola akun kader, wilayah/Posyandu, dan menautkan orang tua ke anaknya.
- [ ] FR-83 Catatan audit (siapa mengubah atau menghapus data, kapan).
- [ ] FR-84 Pencadangan data berkala dan kemampuan memulihkan.
- [ ] FR-85 Permintaan penghapusan data pribadi sesuai ketentuan pelindungan data.

## 5A. Batasan prototype saat ini

Hal-hal ini sengaja belum selesai atau perlu diketahui sebelum memakai prototype:

- Tabel balita memakai nilai perkiraan, bukan tabel resmi (bagian 6.3).
- Data hanya ada di browser yang dipakai; berganti perangkat atau menghapus data situs berarti data hilang.
- Peran hanya tampilan; belum ada login, wilayah/Posyandu, atau pengamanan data.
- Tanggal data contoh dibuat relatif terhadap hari pertama halaman dibuka.
- Tombol cetak dan unduh berjalan bila `index.html` dibuka langsung di browser. Di pratinjau yang memblokir `window.print()` atau unduhan, tombol bisa tidak bereaksi (Salin CSV tetap bisa).
- Font Plus Jakarta Sans dimuat dari Google Fonts; tanpa internet, tampilan memakai font sistem.
- Ikon memakai emoji, sehingga bentuknya berbeda antar sistem operasi.
- Daftar belum punya paginasi atau pengurutan kolom (FR-63).
- Pengujian baru berupa uji manual dan skrip uji sekali jalan; belum ada uji otomatis di repositori.
- Belum ada berkas `.gitignore` dan lisensi (`LICENSE`) di repositori; tentukan lisensinya sebelum dipublikasikan.

## 6. Aturan perhitungan

### 6.1 Dewasa (≥ 18 tahun)
- IMT = berat (kg) ÷ tinggi (m)².
- Kategori yang dipakai di prototype: < 17 sangat kurus; 17–< 18,5 kurus; 18,5–25 normal; > 25–27 kelebihan berat badan; > 27 obesitas.
- Rentang berat normal = 18,5 × tinggi² sampai 25 × tinggi².
- **Perlu dikonfirmasi** dengan pedoman Kemenkes terbaru sebelum rilis, karena ambang batas dapat berbeda antar pedoman.

### 6.2 Balita (0–60 bulan)
Tiga indikator dihitung dengan z-score, dibandingkan terhadap median dan simpangan baku menurut jenis kelamin:

| Indikator | Dibandingkan dengan | Kegunaan |
|---|---|---|
| TB/U | Umur (bulan) | Pendek/sangat pendek (stunting) |
| BB/U | Umur (bulan) | Berat badan kurang/lebih |
| BB/TB | Panjang/tinggi badan | Gizi kurang, gizi buruk, gizi lebih, obesitas |

Klasifikasi yang dipakai di prototype (sesuai pola standar antropometri anak):

| Indikator | Kategori berdasarkan z-score |
|---|---|
| TB/U | < −3 sangat pendek; −3 s/d < −2 pendek; −2 s/d +3 normal; > +3 tinggi |
| BB/U | < −3 sangat kurang; −3 s/d < −2 kurang; −2 s/d +1 normal; > +1 risiko berat badan lebih |
| BB/TB | < −3 gizi buruk; −3 s/d < −2 gizi kurang; −2 s/d +1 gizi baik; > +1 s/d +2 berisiko gizi lebih; > +2 s/d +3 gizi lebih; > +3 obesitas |

Status keseluruhan seorang balita = yang paling berat di antara ketiga indikator.

### 6.3 Penting: tabel acuan masih aproksimasi
File `js/reference.js` berisi median dan SD **perkiraan** untuk demo. Sebelum dipakai di lapangan:
1. Ambil tabel resmi (Permenkes No. 2 Tahun 2020 tentang Standar Antropometri Anak, atau tabel WHO Child Growth Standards) per bulan umur dan per sentimeter panjang/tinggi.
2. Gunakan metode LMS atau tabel SD resmi, bukan interpolasi dari beberapa titik.
3. Uji minimal 30 kasus (campuran normal, batas, dan ekstrem) dengan alat resmi, mis. kalkulator WHO atau aplikasi gizi Kemenkes, dan catat hasilnya sebagai uji otomatis.
4. Minta tenaga gizi atau kesehatan memverifikasi.

## 7. Kebutuhan non-fungsional

| Area | Kebutuhan |
|---|---|
| **Privasi dan keamanan** | Data tinggi, berat, nama, dan tanggal lahir anak adalah data pribadi. Wajib login, akses per peran dan wilayah di server, koneksi HTTPS, kata sandi di-hash, catatan audit. Patuhi UU Pelindungan Data Pribadi (UU PDP): ada persetujuan, tujuan yang jelas, dan kemampuan menghapus data. |
| **Akurasi** | Hasil perhitungan harus identik dengan tabel resmi (lihat 6.3). Semua rumus punya uji otomatis. |
| **Kegunaan** | Dapat dipakai kader awam. Bahasa Indonesia sederhana. Pesan kesalahan menjelaskan cara memperbaiki. |
| **Responsif** | Nyaman di ponsel (≥ 360 px) dan laptop. Tidak ada geser horizontal pada halaman. |
| **Aksesibilitas** | Kontras warna cukup, bisa dioperasikan dengan keyboard, grafik punya label teks dan tooltip. |
| **Performa** | Halaman utama tampil < 3 detik pada koneksi 4G biasa. Daftar besar memakai paginasi. |
| **Koneksi terbatas** | Posyandu sering minim sinyal. Pertimbangkan PWA dengan input offline lalu sinkron (tahap lanjutan). |
| **Cetak** | Laporan A4 rapi, tabel tidak terpotong, grafik terbaca. Sudah ada di prototype. |
| **Ketersediaan data** | Pencadangan harian, dan pemulihan diuji. |

## 8. Desain UI/UX

- **Gaya:** dashboard kesehatan modern, bersih, dan ramah. Warna dominan hijau sage, putih, dan krem. Kartu bersudut membulat. Ikon dan ilustrasi sederhana.
- **Tipografi:** Plus Jakarta Sans.
- **Warna status:** hijau = normal, kuning = perlu perhatian, merah = berisiko. Status juga ditulis dalam teks agar tidak hanya bergantung pada warna.
- **Struktur halaman:** satu halaman gulir dengan menu atas yang menyorot bagian aktif: Beranda, Input Data, Berat Ideal, Balita, Visualisasi, Edukasi, Riwayat, Laporan. Menu mengikuti peran.
- **Ponsel:** menu berubah menjadi tombol ☰; tabel digeser di dalam wadahnya sendiri.
- **Pada versi sistem:** pertimbangkan memisah halaman per rute (mis. `/balita/:id`) agar tautan bisa dibagikan dan dibuka langsung.

## 9. Arsitektur dan teknologi

### Saat ini (prototype)
HTML + CSS + JavaScript murni, tanpa build. Semua modul berbagi namespace `window.SPK`. Data di `localStorage`.

### Target (usulan)
| Lapisan | Usulan | Alasan |
|---|---|---|
| Frontend | Tetap JavaScript, atau migrasi ke React/Vue/Svelte bila fitur makin banyak | `calc.js`, `reference.js`, `report.js` tidak bergantung pada DOM sehingga bisa dipakai ulang |
| Backend, database, login | **Supabase** (PostgreSQL + Auth + Row Level Security) atau **Firebase** | Login, penyimpanan, dan aturan akses per peran sudah tersedia, jadi tidak perlu dibangun dari nol |
| Perhitungan resmi | Fungsi di server (atau Edge Function) memakai tabel LMS resmi | Satu sumber kebenaran, tidak bisa diubah dari browser |
| Laporan PDF/Excel | Dibuat di server | Format baku dan konsisten antar perangkat |
| Hosting | Vercel / Netlify / GitHub Pages (frontend) | Gratis atau murah, mudah dari GitHub |

Pilihan akhir bergantung pada jawaban pertanyaan terbuka nomor 1 dan 2 (bagian 14).

### Titik sambung dari prototype
`js/data.js` (objek `S.store`) adalah satu-satunya lapisan data. Ganti isinya dengan pemanggilan API tanpa mengubah tampilan: `persons`, `person()`, `history()`, `latest()`, `addPerson()`, `addMeasurement()`, `removePerson()`, `removeMeasurement()`, `assess()`, `toCsv()`.

## 10. Model data (usulan)

```
wilayah          id, nama, tipe (posyandu | puskesmas), induk_id
pengguna         id, nama, email/telepon, peran (admin | kader | ortu), wilayah_id, aktif
responden        id, kode, nama, kategori (dewasa | balita), jenis_kelamin,
                 tanggal_lahir (balita) | usia_tahun (dewasa), wilayah_id,
                 consent_at, dibuat_oleh, dibuat_pada
tautan_ortu      pengguna_id, responden_id            -- orang tua ↔ anak
pengukuran       id, responden_id, tanggal, tinggi_cm, berat_kg,
                 cara_ukur (berbaring | berdiri), dibuat_oleh, dibuat_pada
hasil            pengukuran_id, imt | z_tbu, z_bbu, z_bbtb, status_tbu, status_bbu,
                 status_bbtb, versi_tabel_acuan        -- disimpan agar bisa diaudit
audit_log        id, pengguna_id, aksi, tabel, rekaman_id, waktu, ringkasan
konten_edukasi   id, judul, isi, urutan, disetujui_oleh, disetujui_pada
```

**Aturan akses (Row Level Security atau setara):**
- Kader: baca dan tulis `responden` serta `pengukuran` hanya untuk `wilayah_id` miliknya.
- Orang tua: baca saja, hanya responden yang ada di `tautan_ortu` miliknya.
- Admin: semua, ditambah hapus dan kelola akun.
- Tamu: tidak ada akses ke tabel; kalkulator berjalan di browser.

## 11. Struktur repositori

```
spk-gizi/
├── README.md                # cara menjalankan, ringkasan
├── docs/
│   └── PRD.md               # dokumen ini
├── index.html
├── css/styles.css
└── js/
    ├── reference.js         # tabel acuan balita (GANTI dengan tabel resmi)
    ├── calc.js              # IMT, z-score, klasifikasi (tanpa DOM)
    ├── data.js              # lapisan data (GANTI dengan API)
    ├── charts.js            # grafik SVG
    ├── body.js              # ilustrasi tubuh
    ├── auth.js              # peran contoh (GANTI dengan login asli)
    ├── ui.js                # helper tampilan bersama
    ├── report.js            # laporan cetak
    └── app.js               # antarmuka
```

Usulan alur Git: cabang `main` selalu bisa dijalankan; satu cabang per fitur (mis. `fitur/tabel-resmi`); satu Issue per butir kebutuhan di bagian 5.

## 12. Peta jalan

### Tahap 0 — Prototype (selesai)
- [x] Semua bagian halaman, perhitungan dewasa dan balita (tabel aproksimasi), grafik, ilustrasi, edukasi, riwayat, peran contoh, laporan cetak, CSV.

### Tahap 1 — Akurasi dan kelayakan lapangan
- [ ] FR-36, FR-37: tabel standar resmi dan penanganan panjang/tinggi badan.
- [ ] Uji otomatis perhitungan terhadap alat resmi (bagian 6.3).
- [ ] FR-52: konten edukasi diverifikasi tenaga gizi/kesehatan.
- [ ] Putuskan pertanyaan terbuka 1–3.

### Tahap 2 — Backend dan akun
- [ ] Siapkan database dan model data (bagian 10).
- [ ] FR-80 sampai FR-83: login, peran, aturan akses per wilayah, catatan audit.
- [ ] Ganti `data.js` dan `auth.js` dengan versi yang memanggil backend.
- [ ] FR-15, FR-16, FR-17: cegah data ganda, edit data, persetujuan data pribadi.

### Tahap 3 — Laporan dan operasional
- [ ] FR-74 sampai FR-76: laporan per periode dan wilayah, Excel dan PDF dari server, kop resmi.
- [ ] FR-38, FR-39: pengingat dan peringatan pertumbuhan.
- [ ] FR-05, FR-63, FR-64: filter, paginasi, pengurutan.
- [ ] FR-84, FR-85: pencadangan dan penghapusan data.

### Tahap 4 — Penyempurnaan
- [ ] PWA dan input offline.
- [ ] FR-53: pengelolaan konten edukasi oleh admin.
- [ ] Uji coba terbatas di satu Posyandu, kumpulkan masukan kader.
- [ ] Evaluasi integrasi dengan sistem nasional (bila diperlukan).

## 13. Kriteria penerimaan (per tahap)

**Tahap 1 selesai bila:**
- 30 kasus uji balita cocok 100% dengan alat resmi.
- Tenaga kesehatan menyetujui konten edukasi dan teks saran.

**Tahap 2 selesai bila:**
- Kader hanya bisa melihat dan mengubah data wilayahnya; orang tua hanya melihat anaknya; diuji dengan akun nyata, bukan hanya tampilan.
- Data tetap ada setelah ganti perangkat atau peramban.
- Setiap perubahan dan penghapusan tercatat di audit.

**Tahap 3 selesai bila:**
- Laporan bulanan satu Posyandu dapat dicetak A4 dan diunduh sebagai Excel tanpa olah manual.
- Daftar balita yang belum ditimbang bulan ini muncul otomatis.

## 14. Risiko dan pertanyaan terbuka

### Risiko
| Risiko | Dampak | Penanganan |
|---|---|---|
| Tabel acuan salah atau aproksimasi dipakai di lapangan | Salah mendeteksi stunting atau gizi buruk | Wajib selesaikan Tahap 1 sebelum dipakai; tampilkan catatan prototype sampai itu |
| Kebocoran data anak | Pelanggaran privasi dan hukum | Login, akses per peran di server, HTTPS, audit, batasi data yang dikumpulkan |
| Kader sulit memakai | Sistem tidak dipakai | Uji coba dengan kader, form singkat, bahasa sederhana |
| Sinyal buruk di lapangan | Data tidak terinput | PWA dengan input offline (Tahap 4) |
| Hasil dianggap diagnosis | Salah penanganan | Pertahankan catatan "skrining, bukan diagnosis" dan saran rujukan ke tenaga kesehatan |

### Pertanyaan terbuka (perlu Anda putuskan)
1. **Skala pemakaian:** satu Posyandu, satu Puskesmas, atau banyak wilayah? Menentukan struktur wilayah dan hak akses.
2. **Siapa yang mengelola server dan data** (Puskesmas, dinas, atau Anda sendiri)? Menentukan pilihan hosting dan tanggung jawab data.
3. **Apakah harus terhubung dengan sistem pencatatan resmi** yang sudah dipakai di daerah Anda?
4. **Siapa yang memverifikasi** konten edukasi dan aturan klasifikasi (ahli gizi, bidan, dokter)?
5. **Apakah orang tua perlu login sendiri**, atau cukup kader yang mencetak hasil untuk mereka?
6. **Apakah cakupan perlu diperluas** ke anak usia sekolah atau ibu hamil?

## 15. Istilah

| Istilah | Arti |
|---|---|
| IMT | Indeks Massa Tubuh: berat (kg) dibagi tinggi (m) kuadrat; untuk dewasa |
| TB/U, BB/U, BB/TB | Tinggi badan menurut umur, berat badan menurut umur, berat badan menurut tinggi badan; indikator balita |
| Z-score | Jarak nilai anak dari median anak seumur, dalam satuan simpangan baku (SD) |
| Stunting | Tinggi badan anak jauh di bawah standar usianya akibat kekurangan gizi kronis (TB/U < −2 SD) |
| Posyandu | Pos pelayanan terpadu tempat timbang dan ukur balita berkala |
| Kader | Warga terlatih yang menjalankan kegiatan Posyandu |
| 1.000 HPK | 1.000 Hari Pertama Kehidupan: sejak kehamilan sampai anak usia 2 tahun |
| MP-ASI | Makanan pendamping ASI, mulai usia 6 bulan |
| RLS | Row Level Security: aturan akses per baris data di database |

## 16. Catatan memakai dokumen ini dengan Google Antigravity

- Letakkan file ini di `docs/PRD.md` dan minta agen membaca bagian 5 sampai 11 sebelum mengerjakan tugas.
- Beri satu tugas per permintaan, mis. "Kerjakan FR-36: ganti `js/reference.js` dengan tabel resmi dan tambahkan uji otomatis, jangan ubah tampilan."
- Minta agen **menjalankan uji** dan menunjukkan hasilnya sebelum menyatakan selesai.
- Untuk Tahap 2, mulai dengan satu hal: skema database dan aturan akses (bagian 10), baru sambungkan ke tampilan.
- Setelah satu tugas selesai, centang kotaknya di dokumen ini dan buat commit.
