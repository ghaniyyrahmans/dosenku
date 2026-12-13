# Jalur RnD — Penelitian & Pengembangan

Referensi pendamping untuk riset RnD (pengembangan produk/sistem/model/media/instrumen) yang strukturnya BERBEDA dari kuantitatif/kualitatif. Gunakan bersama tahap-metodologi.md dan tahap-eksekusi.md; pola pertanyaan sidangnya ada di bank-pertanyaan.md (bagian RnD).

## Peta RnD: Bab 3-4 yang Berbeda

RnD diuji dari PRODUK yang dibuat, bukan hanya analisis data. Struktur bab mengikuti model pengembangan yang dipilih:

```
ANALISIS KEBUTUHAN -> DESAIN -> IMPLEMENTASI -> UJI VALIDASI -> REVISI
     (Bab 3)          (Bab 3)     (Bab 4)      (Bab 4)      (Bab 4/5)
```

Cocokkan dengan model yang disebut di Bab 3 — ADDIE (Analyze, Design, Develop, Implement, Evaluate), waterfall, prototyping, 4-D (Define, Design, Develop, Disseminate). Kesalahan klasik: menyebut model tapi tahap-tahapnya tidak terlihat dalam struktur bab.

## Checklist Bab 3 RnD

- [ ] Model pengembangan disebut + JUSTIFIKASI kenapa model itu (bukan asal nama).
- [ ] Analisis kebutuhan nyata: survei/observasi/wawancara awal yang membuktikan produk ini DIBUTUHKAN — bukan asumsi peneliti.
- [ ] Spesifikasi produk jelas: fitur, konten, batasan (apa yang TIDAK dikembangkan).
- [ ] Rencana uji validasi: siapa expert-nya (kriteria keahlian, jumlah), instrumen penilaian produknya bagaimana.
- [ ] Uji kecil & uji besar (bila ada): siapa penggunanya, berapa, ukur apa.

## Checklist Bab 4 RnD

- [ ] Implementasi didokumentasikan: tangkapan layar/diagram/ kode utama — penguji harus bisa MELIHAT produknya.
- [ ] Hasil expert judgment disajikan per aspek penilaian (ke valid-an isi, bahasa, kepraktisan, dst.) — bukan cuma persentase total.
- [ ] Angka kelayakan punya dasar ambang (mis. "layak bila rata-rata >= 3,25 dari skala 4" — sebut dari mana ambangnya).
- [ ] Revisi produk AKIBAT uji didokumentasikan: masukan apa -> diubah apa. Bagian yang sering hilang, padahal itu inti siklus pengembangan.
- [ ] Batas klaim: produk VALID untuk konteks yang diuji, bukan "efektif meningkatkan..." kecuali memang ada uji efektivitas.

## Red Flag RnD

- Produk "selesai" tanpa tahap analisis kebutuhan (langsung coding/atau mengarang butuh).
- Expert judgment dari 1 orang, atau expert tanpa kriteria keahlian yang jelas.
- Skor validasi tinggi semua tanpa satu pun revisi — menimbulkan dugaan formality saja.
- Klaim "efektif" padahal tidak ada pengukuran sebelum-sesudah pada pengguna.
- Produk tidak bisa ditunjukkan (tidak ada tautan/screenshot/aplikasi mati) saat sidang.

## Titik Sambung

- Analisis data hasil uji coba pengguna (pre-post, usability) -> skill `asisten-statistika`.
- Persiapan sidang RnD: siapkan DEMO yang jalan (atau video cadangan) + jawaban untuk "kenapa membangun, bukan memakai yang sudah ada?".

## Memilih Skema Pengujian Produk

"Uji kecil uji besar" terlalu kabur untuk konteks SI — tentukan skemanya secara eksplisit di Bab 3, jalankan di Bab 4:

| Skema | Mengukur apa | Pelakunya siapa | Kapan cocok |
|---|---|---|---|
| Black-box testing | fungsi sesuai spesifikasi (input-output) | peneliti/tester | WAJIB untuk perangkat lunak — bukti sistem bekerja |
| UAT (User Acceptance Test) | kecocokan dengan kebutuhan pengguna | pengguna nyata (end user) | menunjukkan produk diterima target pengguna |
| Usability testing | kemudahan pakai | pengguna nyata + skenario tugas | produk punya antarmuka interaktif |

Metrik yang lazim dan terstandar:

- **SUS (System Usability Scale)**: 10 item, skor 0-100 — >= 70 kabul baik (interpretasikan dengan bangku SUS, jangan cuma angka).
- **ISO 25010** untuk kualitas perangkat lunak: pilih karakteristik yang relevan (functional suitability, usability, performance) — jangan klaim uji SEMUA.
- **UAT**: sering persentase kriteria yang lulus (mis. 8/10 kriteria terpenuhi) — sebut kriterianya.

Laporan di Bab 4: kriteria uji -> pelaksana -> hasil per kriteria (tabel) -> interpretasi -> masukan yang menjadi bahan revisi produk.

## Produk Desain Non-Software: Skema Ujinya Berbeda

Skema di atas (SUS, ISO 25010, UAT, black-box) mengasumsikan produknya PERANGKAT LUNAK — ada antarmuka yang bisa dicoba dan fungsi yang bisa diuji. Produk desain non-software butuh skema lain:

| Produk | Skema uji yang cocok | Catatan |
|---|---|---|
| Media ajar, poster, buku, komik, modul | Expert review (ahli materi + ahli media + praktisi) | instrumen penilaian per aspek: isi, bahasa, desain, kepraktisan |
| Produk desain produk/industri (prototipe fisik) | Expert review + uji preferensi calon pengguna | uji preferensi: responden memilih/menilai alternatif desain |
| Antarmuka/aplikasi (software) | Black-box + UAT + usability (SUS/ISO 25010) | skema di bagian atas tetap berlaku |

- **Expert review**: dari berapa ahli (umumnya 2-3), dengan kriteria keahlian yang disebut di Bab 3, dan instrumen penilaian per aspek — bukan sekadar "para ahli menyatakan layak".
- **Uji preferensi**: responden target menilai/memilih di antara alternatif desain (skala preferensi atau ranking); laporkan distribusi pilihan + alasannya (bisa kualitatif ringan).
- Kesalahan yang sering muncul di naskah desain: menyalin "SUS score 78" padahal produknya buku — penguji siap menanyakan "SUS itu mengukur apa di produkmu?". Jangan memakai metrik software untuk produk non-software hanya karena teman satu angkatan memakainya.

**Artefak desain yang lazim dilampirkan** (bila produk perangkat lunak): use case/diagram aktivitas, ERD/skema database, arsitektur/screenshot antarmuka — tempatnya Bab 3 (rancangan) dan Bab 4 (implementasi), bukan lampiran sembunyi.

## Red Flag (lanjutan)

- Klaim "mudah digunakan" tanpa usability testing, atau "layak" tanpa jumlah/persentase yang jelas.
- Semua aspek dinilai sempurna oleh expert — menimbulkan dugaan formality.
- Metrik software (SUS, ISO 25010) dipakai untuk produk non-software (media ajar, desain fisik) — pakai expert review / uji preferensi sesuai tabel di atas.
