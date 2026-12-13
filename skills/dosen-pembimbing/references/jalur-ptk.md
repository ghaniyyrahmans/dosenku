# Jalur PTK — Penelitian Tindakan Kelas

Referensi pendamping untuk PTK (Penelitian Tindakan Kelas / classroom action
research): riset yang meningkatkan praktik pembelajaran di kelas melalui
siklus perbaikan. Ini salah satu jenis skripsi terbanyak di prodi keguruan
(PGSD, PGPAUD, pendidikan matematika/bahasa/IPA, dan lain-lain) — jadi kalau
kamu mahasiswa keguruan yang panik karena teman seangkatan "sudah pada PTK",
tenang: PTK justru salah satu jalur yang paling manusiawi. Kamu tidak butuh
ribuan responden; kamu butuh kelasmu sendiri, satu masalah nyata di dalamnya,
dan kemauan memperbaikinya bertahap.

Gunakan bersama tahap-metodologi.md dan tahap-eksekusi.md; pola pertanyaan
sidangnya ada di `bank-pertanyaan.md` skill dosen-penguji (blok pendidikan).
Kebutuhan etikanya (izin sekolah, persetujuan orang tua siswa) ada di
`etika-dan-mixed-methods.md`.

## Inti PTK: Siklus Plan-Act-Observe-Reflect

PTK bukan eksperimen sekali jalan, melainkan siklus perbaikan yang berulang
sampai indikator keberhasilan tercapai (umumnya 2 siklus):

```
MASALAH KELAS (masih terasa dari pengalaman/observasi awal)
     |
     v
+------------------ SIKLUS I -------------------+
|  PLAN -> ACT -> OBSERVE -> REFLECT            |
+-----------------------------------------------+
     |
     +-- indikator keberhasilan tercapai? -- ya --> SELESAI, tulis hasil
     |              |
     |            tidak
     v
+------------------ SIKLUS II ------------------+
|  PLAN (diperbaiki dari refleksi) -> ACT      |
|  -> OBSERVE -> REFLECT                       |
+-----------------------------------------------+
     |
     v
   STOP (tercapai / 2 siklus cukup + alasan jujur)
```

Minta mahasiswa bercerita dalam siklus ini, bukan dalam istilah: "Apa masalah
di kelasmu? Kamu rencanakan apa? Lalu apa yang benar-benar terjadi, dan apa
pelajaranmu untuk tindakan berikutnya?" Cerita yang menyambung = desain yang
menyambung.

## Struktur Bab 3-4 per Siklus

Bedanya dengan kuantitatif biasa: Bab 3 merancang SIKLUS, dan Bab 4
menyajikan SATU SUB-BAB per siklus — bukan satu bab hasil rata-rata.

**Bab 3 (Metodologi) — rancangan siklus:**

- [ ] Posisi penelitian tindakan jelas: siapa peneliti (guru/kelas siapa),
      di mana, kapan (semester/tahun ajaran).
- [ ] Masalah kelas didukung data awal (observasi, hasil tes awal, dokumen)
      — bukan asumsi "anak-anak lemah di matematika".
- [ ] Rumusan masalah PTK: "Bagaimana penerapan [tindakan/model X] untuk
      meningkatkan [Y] di kelas [Z]?" — bukan rumusan pengaruh/korelasi.
- [ ] Indikator keberhasilan ditetapkan SEBELUM siklus dimulai (mis. >= 75%
      siswa mencapai KKM, aktivitas kolaboratif meningkat ke kategori tinggi)
      — ini yang menjadi dasar "siklus dilanjutkan atau tidak".
- [ ] Prosedur tiap fase siklus (plan-act-observe-reflect) dijelaskan
      konkret: apa rencananya, apa tindakannya, apa yang diamati, siapa yang
      mengamati (kolaborator/teman sejawat sangat dianjurkan).
- [ ] Instrumen pengamatan: lembar observasi aktivitas siswa/guru, lembar
      tes (pre dan post per siklus), pedoman refleksi.
- [ ] Rencana analisis: deskriptif presentase/aktivitas + gain (N-gain)
      bila ada skor pre-post — rumus dan interpretasinya di `pilih-uji.md`
      skill asisten-statistika.
- [ ] Etika terpenuhi: izin kepala sekolah, persetujuan orang tua/wali
      (pesertanya ANAK), anonimisasi nama siswa di foto/video/naskah.

**Bab 4 (Hasil dan Pembahasan) — satu sub-bab per siklus:**

1. **Siklus I**: rancangan tindakan -> pelaksanaan -> hasil observasi dan
   tes (tabel) -> refleksi: apa yang berhasil, apa yang belum, dan
   REKOMENDASI perbaikan untuk siklus II.
2. **Siklus II**: tindakan yang sudah DIPERBAIKI dari refleksi siklus I ->
   hasil -> refleksi penutup: indikator tercapai atau tidak, dengan jujur.
3. **Penutup**: perbandingan antar siklus (dapat berupa tabel/gain) dan
   simpulan terhadap indikator keberhasilan.

Titik paling sering gagal: hasil siklus I membaik, lalu siklus II mengulang
tindakan yang sama persis. Siklus II TANPA perubahan dari refleksi = siklus
hiasan; penguji selalu menanyakan "apa beda tindakan siklus II dengan
siklus I?".

## Red Flag PTK

- Rumusan memakai kata "pengaruh/efektivitas terhadap" ala kuantitatif
  korelasional — PTK menanyakan "bagaimana penerapan X untuk meningkatkan Y".
- Indikator keberhasilan muncul belakangan (disesuaikan dengan hasil) —
  kecurigaan klasik penguji.
- Siklus dilanjutkan padahal indikator sudah tercapai di siklus I (atau
  sebaliknya, berhenti tanpa alasan) — keputusan siklus harus konsisten
  dengan indikator yang dinyatakan di Bab 3.
- Data observasi hanya "baik, sangat baik" tanpa kutipan kejadian konkret.
- Nama siswa/seragam/foto wajah muncul tanpa anonimisasi.

## Titik Sambung

- Menghitung dan menafsirkan N-gain/Hake, uji beda pre-post bila diminta:
  `pilih-uji.md` dan `baca-output.md` skill **asisten-statistika**.
- Informed consent khusus anak dan izin institusi: `etika-dan-mixed-methods.md`.
- Simulasi sidang: minta blok pertanyaan **pendidikan** di bank-pertanyaan.md
  skill dosen-penguji (PTK, eksperimen, N-gain punya pola pertanyaannya
  sendiri).
