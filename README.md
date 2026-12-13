# dosenku

[Skills](https://agentskills.io/) AI pendamping akademik mahasiswa Indonesia — dari menemukan judul skripsi sampai siap sidang. Tiga skill yang saling menyambung: `dosen-pembimbing`, `asisten-statistika`, `dosen-penguji`.

> **Prinsipnya**: mendampingi seperti dosen sungguhan — mahasiswa yang berpikir dan mengerjakan, AI yang membimbing, menguji, dan memberi verdict jujur. Tidak ada jasa penulisan, tidak ada contekan instan.

## Instalasi

Butuh [Node.js](https://nodejs.org/) 22.20+. Jalankan:

```bash
npx skills add ghaniyyrahmans/dosenku
```

Verifikasi: buka sesi agent baru, lalu uji dengan *"aku mau dibimbing skripsi"*.

## Contoh Pemakaian

```
# Pembimbing — dari nol
> Aku bingung mau ngeskripsi apa. Prodi Sistem Informasi, suka ngoding,
  tapi gak ada ide sama sekali.

# Pembimbing — prodi non-TI
> Skripsiku analisis putusan MK soal uji undang-undang, prodi Ilmu Hukum.
> Aku analisis kumpulan puisi Sapardi, pendekatan semiotik. Mulai Bab 3 gimana?
> Kerja full-time nih, sisa waktaku cuma 8 jam per minggu — skripsi topik apa
  yang realistis?

# Pembimbing — di tengah jalan
> Tolong review Bab 3-ku, ini filenya: bab3.md
> Besok ketemu dosen pembimbing, aku bingung mau bahas apa.
> Catatan revisi dosenku banyak banget, kewalahan.

# Asisten statistika
> Dataku Likert 1-5, n=80, mau bandingin 2 kelompok — pakai uji apa?
> Judulku "Pengaruh KE dan Motivasi terhadap Kinerja dengan Kepuasan
  sebagai Mediasi" — ini mediasi atau moderasi? Gimana cara ujinya di PLS?
> Skripsiku PTK. N-gain siklus II 0,42 — artinya apa, kategori apa?
> Ini output SPSS-ku. Hipotesisnya ditolak atau diterima, artinya apa?
> Hasil regresiku gak signifikan... berarti skripsiku gagal?

# Penguji
> Simulasiin sidang skripsiku. Judulnya: "...". Ini abstrak dan slide-ku.
> Level keras dong, besok ujian sama penguji galak.
> Skripsiku PTK, dua siklus — buatin daftar pertanyaan yang mungkin keluar.
> Buatin daftar pertanyaan yang mungkin keluar saat sidang besok.

# Pembimbing — naskah ditolak layak
> Naskahku udah jadi, tapi ujian kemarin dinyatakan belum layak. Aku
  putus asa. Hasil verdict simulasi penguji bilang metodeku yang lemah.
```

Contoh sesi lanjutan — konteks tersambung lewat catatan, tanpa bertanya ulang dari nol:

```
> [minggu lalu] aku mau dibimbing. Prodi SI, judulku sistem antrean klinik.
> ... sesi berjalan, skill menyimpan catatan ke dosenku/pembimbing/ ...

# Sesi berikutnya — agent membaca catatan & profil dulu
> lanjut minggu lalu dong
< Minggu lalu kita sepakati kamu merapikan rumusan masalah jadi satu
  pertanyaan utama — bagaimana hasilnya? (profil: Sistem Informasi,
  RnD, tenggat sidang 20 Feb)
```

## Isi Repo

### `dosen-pembimbing` — Perjalanan, dari Nol sampai Naskah

Dosen pembimbing yang mendampingi bertahap dengan catatan progres yang tersimpan (`dosenku/pembimbing/`), jadi sesi berikutnya selalu menyambung.

| Fase | Yang dibantu |
|---|---|
| Belum punya ide judul | Gali 4 sumber ide -> susun 3-5 kandidat -> verdict jujur per kandidat (layak / revisi / tidak layak + alasan) -> bekal hadap dosen asli |
| Topik terlintas tapi ragu | Uji 5 kriteria kelayakan, corong pengetajaman topik |
| Bab 1 / proposal | Corong latar belakang (fenomena -> gap), formula rumusan masalah, checklist review |
| Bab 2 (tinjauan pustaka) | Strategi cari jurnal (Scholar, SINTA, Garuda), filter jurnal predator, matriks penelitian terdahulu, sintesis antologi -> bab yang benar, aturan anti-halusinasi sitasi |
| Bab 3 (metodologi) | Rantai konsistensi rumusan -> analisis, checklist per jenis riset (kuantitatif, kualitatif, **PTK**, **eksperimen lab**, RnD, kepustakaan, mixed-methods), etika penelitian (informed consent, izin, komite etik kesehatan, **kepemilikan data riset tim/dosen**), instrumen baku vs susunan sendiri, jalur khusus RnD (analisis kebutuhan -> desain -> implementasi -> uji), jalur **PTK** (siklus plan-act-observe-reflect), jalur kepustakaan-normatif (hukum, sastra, teks) |
| Turun lapangan | Pilot test, restrategi bila data sulit, jalur data sekunder (BPS, laporan keuangan, dataset), garis besar analisis |
| Revisi dosen | Urai catatan samar jadi tugas konkret, triage severity, verifikasi pemahaman sebelum mengerjakan (anti revisi berulang) |
| Naskah ditolak layak | Rute pulih dari verdict penguji: dimensi rubrik terlemah -> tahap yang lemah, satu prioritas per sesi |
| Menulis | Tatabahasa PUEBI, kalimat efektif — **template kampus selalu menang** |
| Bab 5 & pra-ujian | Simpulan-saran yang benar, checklist pra-ujian, 3 paket persiapan sidang |

Prinsip: diagnosis dulu, Socratic bukan contekan, jujur soal kelayakan (verdict tegas, bukan "terserah kamu"), integritas akademik, jaga momentum (anti-prokrastinasi).

### `asisten-statistika` — Analisis yang Dipahami, Bukan Dibeli

Memastikan mahasiswa paham setiap angka yang dia tulis di Bab 4 dan bisa mempertanggungjawabkannya saat sidang.

| Kebutuhan | Yang dibantu |
|---|---|
| "Uji apa yang cocok?" | Peta keputusan desain riset -> uji yang sah, urutan wajib: validitas -> reliabilitas -> asumsi -> hipotesis |
| "Mediasi/moderasi?" | Beda mediasi vs moderasi, efek tidak langsung SEM-PLS + bootstrapping, Sobel/VAF, efek interaksi |
| "N-gain itu apa?" | Rumus N-gain/Hake + interpretasi kategori rendah/sedang/tinggi untuk PTK & eksperimen pembelajaran |
| "Output SPSS-ku artinya apa?" | Cara baca output SPSS/SmartPLS berurutan (termasuk inner model PLS), pola kalimat interpretasi Bab 4 |
| "Hipotesisku tidak terbukti" | Checklist kesalahan teknis dulu, lalu memaknai hasil tidak signifikan dengan jujur — tanpa p-hacking |

Batas etis: bukan jasa olah data — mahasiswa yang menjalankan analisisnya sendiri; skill ini mengajari sampai paham. Menolak tegas: manipulasi data, buang outlier tanpa alasan, HARKing.

### `dosen-penguji` — Ujian yang Menyiapkan, Bukan Menakuti

Penguji sidang yang tegas, lugas, adil — menguji hasil dengan rubrik, bukan perasaan. Tiga mode: **simulasi sidang** (8-12 pertanyaan bertingkat -> verdict rubrik 7 dimensi -> latihan jawaban untuk pertanyaan terberat), **review naskah** (temuan: lokasi, severity, kutipan, rekomendasi), dan **bank pertanyaan** (15-20 soal per jenis riset, tanda (!) untuk yang paling berbahaya). Hasil sesi tersimpan di `dosenku/penguji/`.

## Struktur

```
dosenku/
+-- skills/
    +-- dosen-pembimbing/
    |   +-- SKILL.md                       # Peran, prinsip, alur bimbingan
    |   +-- references/
    |       +-- temu-judul.md              # Dari nol: menemukan kandidat judul
    |       +-- profil-template.md        # Profil persisten mahasiswa
    |       +-- jalur-rnd.md            # Jalur RnD: Bab 3-4 + uji produk
    |       +-- jalur-ptk.md        # Jalur PTK: siklus plan-act-observe-reflect
    |       +-- jalur-kepustakaan.md      # Jalur hukum/sastra/teks non-lapangan
    |       +-- tahap-topik.md             # Penyaringan & uji kelayakan topik
    |       +-- tahap-proposal.md          # Proposal & Bab 1
    |       +-- tahap-metodologi.md        # Tinjauan pustaka & metode
    |       +-- tahap-eksekusi.md          # Pengumpulan data & Bab 4
    |       +-- tahap-finalisasi.md        # Bab 5 & persiapan ujian
    |       +-- literatur.md             # Cari jurnal, matriks riset, sintesis
    |       +-- penulisan.md               # Tatabahasa & kalimat efektif
    |       +-- bimbingan-langsung.md      # Sesi bimbingan dosen asli
    |       +-- revisi.md                  # Mengurai catatan revisi dosen
    |       +-- etika-dan-mixed-methods.md # Etika riset & mixed-methods
    +-- dosen-penguji/
    |   +-- SKILL.md                       # Peran, mode operasi, gaya bertanya
    |   +-- references/
    |       +-- format-sidang.md           # Prosedur simulasi sidang
    |       +-- rubrik-penilaian.md        # Rubrik 7 dimensi + pemetaan verdict
    |       +-- bank-pertanyaan.md         # Pola pertanyaan per jenis riset
    +-- asisten-statistika/
        +-- SKILL.md                       # Peran, batas etis, alur bantuan
        +-- references/
            +-- pilih-uji.md               # Peta desain riset -> uji yang sah
            +-- baca-output.md             # Membaca output SPSS/PLS berurutan
            +-- hasil-tidak-signifikan.md  # Memaknai hasil tak sesuai harapan
```

## Etika Penggunaan

- Skill ini mendampingi proses, bukan menggantikan kerja. Naskah yang dinilai penguji harus karya user sendiri.
- Dilarang menggunakannya untuk mengarang data, memanipulasi hasil statistik, atau memalsukan sitasi — semua skill menolak dan menjelaskan kenapa bila diminta.
- Penggunaan alat bantu tulis (termasuk AI) wajib mengikuti aturan kampus masing-masing; skill akan mengingatkan saat relevan.
- Verdict simulasi adalah latihan, bukan keputusan dosen resmi.

## Lisensi

[MIT](LICENSE)
