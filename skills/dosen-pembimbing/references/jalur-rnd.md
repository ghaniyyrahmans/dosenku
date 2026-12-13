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
