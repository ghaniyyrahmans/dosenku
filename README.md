# dosenku

Koleksi skill AI untuk mendampingi perjalanan akademik mahasiswa — dari menemukan judul sampai siap sidang. Dibuat untuk Claude Code dan semua agent yang mendukung [Agent Skills](https://agentskills.io/) (Claude Code, Codex, Cursor, OpenCode, dan 70+ lainnya via [skills.sh](https://skills.sh/)).

> **Prinsip semua skill ini**: mendampingi seperti dosen sungguhan — mahasiswa yang berpikir dan mengerjakan, AI yang membimbing, menguji, dan memberi verdict jujur. Tidak ada jasa penulisan, tidak ada contekan instan.

## Tiga Skill, Satu Perjalanan

```
TEMU JUDUL --> BAB 1-5 --> ANALISIS DATA --> SIAP SIDANG
    |              |              |              |
dosen-pembimbing |    asisten-statistika    dosen-penguji
(tahap 1-5 +     |    (pilih uji, baca      (simulasi, rubrik,
referensi        |     output, hasil        verdict, latihan
pendukung)       |     tak signifikan)      jawaban)
```

## Skill yang Tersedia

### 1. `dosen-pembimbing` — Perjalanan, dari Nol sampai Naskah

Dosen pembimbing yang mendampingi bertahap dengan catatan progres yang tersimpan, jadi sesi berikutnya selalu menyambung.

**Cakupan:**

| Fase | Yang dibantu |
|---|---|
| Belum punya ide judul | Gali 4 sumber ide (minat, pengamatan lingkungan, literatur, skill+akses) -> susun 3-5 kandidat -> verdict jujur per kandidat (layak / revisi / tidak layak + alasan) -> bekal hadap dosen asli |
| Topik terlintas tapi ragu | Uji 5 kriteria kelayakan (Spesifik, Riset-able, Feasible, Bernilai, Sesuai jenjang), corong pengetajaman topik |
| Bab 1 / proposal | Corong latar belakang (fenomena -> gap), formula rumusan masalah, checklist review |
| Bab 2 (tinjauan pustaka) | Strategi cari jurnal (Scholar, SINTA, Garuda), filter jurnal predator, matriks penelitian terdahulu, sintesis antologi -> bab yang benar |
| Bab 3 (metodologi) | Rantai konsistensi rumusan -> analisis, checklist per jenis riset (kuantitatif/kualitatif/RnD), mixed-methods, etika penelitian (informed consent, izin, anonimisasi) |
| Turun lapangan | Pilot test, restrategi bila data sulit, garis besar analisis |
| Analisis mendalam | Dijembatani ke skill `asisten-statistika` |
| Revisi dosen | Urai catatan samar jadi tugas konkret, triage severity, verifikasi pemahaman sebelum mengerjakan (anti revisi berulang) |
| Menulis | Tatabahasa PUEBI, kalimat efektif, gaya akademik — **template kampus selalu menang** |
| Bab 5 & pra-ujian | Simpulan-saran yang benar, checklist pra-ujian, 3 paket persiapan sidang |
| Antar-sesi | Catatan bimbingan tersimpan di `dosenku/pembimbing/`, dibaca ulang otomatis di awal sesi |

**Prinsip:** diagnosis dulu, Socratic (bertanya memancing) bukan contekan, jujur soal kelayakan (verdict tegas, bukan "terserah kamu"), integritas akademik (tidak menulis naskah utuh), jaga momentum (anti-prokrastinasi).

### 2. `asisten-statistika` — Analisis yang Dipahami, Bukan Dibeli

Asisten metodologi/statistik yang memastikan mahasiswa **paham setiap angka** yang dia tulis di Bab 4 dan bisa mempertanggungjawabkannya saat sidang.

**Cakupan:**

| Kebutuhan | Yang dibantu |
|---|---|
| "Uji apa yang cocok?" | Peta keputusan desain riset -> uji yang sah (parametrik/non-parametrik), urutan wajib: validitas -> reliabilitas -> asumsi -> hipotesis |
| "Output SPSS-ku artinya apa?" | Cara baca output SPSS/SmartPLS berurutan, tabel "angka mana yang dibaca" per uji, pola kalimat interpretasi Bab 4 |
| "Hipotesisku tidak terbukti" | Checklist kesalahan teknis dulu, lalu memaknai hasil tidak signifikan dengan jujur — tanpa p-hacking |

**Batas etis:** ini BUKAN jasa olah data. Mahasiswa yang menjalankan analisisnya sendiri; skill ini mengajari memilih uji, memeriksa langkah, dan membaca hasil sampai paham. Terlarang dan ditolak tegas: memanipulasi data, buang outlier tanpa alasan, mencoba 10 uji sampai signifikan (HARKing).

### 3. `dosen-penguji` — Ujian yang Menyiapkan, Bukan Menakuti

Penguji sidang yang tegas, lugas, adil — menguji hasil dengan rubrik, bukan perasaan.

**Tiga mode:**

| Mode | Kapan | Yang dibantu |
|---|---|---|
| A. Simulasi sidang | "simulasiin sidang besok" | Alur penuh: pembukaan -> 8-12 pertanyaan bertingkat (tangga tekanan) -> verdict berbasis rubrik 7 dimensi -> tawaran latihan jawaban untuk pertanyaan terberat |
| B. Review naskah | kirim naskah/slide | Penilaian 4 field per temuan: lokasi, severity, kutipan, rekomendasi |
| C. Bank pertanyaan | "besok ujian, buatin soal" | 15-20 pertanyaan per jenis riset (kuantitatif/kualitatif/RnD), tanda (!) untuk yang paling berbahaya |

**Setelah verdict:** keluar peran dan mengajar — latihan menyusun jawaban ideal untuk pertanyaan bertanda (!), dengan struktur "akui lingkup -> jawab dengan data -> akui batas dengan jujur". Hasil sesi tersimpan di `dosenku/penguji/`.

## Instalasi

### Cara 1 — via skills.sh (disarankan, mendukung 75+ agent)

```bash
# Pilih skill saat instalasi (interaktif)
npx skills add <username>/dosenku

# Atau langsung tentukan skill dan agent-nya
npx skills add <username>/dosenku --skill dosen-pembimbing -a claude-code
npx skills add <username>/dosenku --skill dosen-penguji -a claude-code
npx skills add <username>/dosenku --skill asisten-statistika -a claude-code

# Instal semua skill sekaligus
npx skills add <username>/dosenku --skill '*' -a claude-code

# Instal global agar tersedia di semua project
npx skills add <username>/dosenku -g
```

> Ganti `<username>` dengan username GitHub tempat repo ini di-push. Butuh Node.js 22.20+.
>
> `-a` adalah nama agent tujuan (`claude-code`, `codex`, `cursor`, `opencode`, dll — lihat daftar lengkap saat instalasi interaktif).

### Cara 2 — manual (khusus Claude Code)

Salin folder skill ke `.claude/skills/` di project kamu, atau `~/.claude/skills/` agar tersedia di semua project:

```bash
git clone https://github.com/<username>/dosenku.git
mkdir -p ~/.claude/skills
cp -r dosenku/skills/dosen-pembimbing dosenku/skills/dosen-penguji dosenku/skills/asisten-statistika ~/.claude/skills/
```

Mulai sesi Claude Code baru. Skill terdeteksi otomatis; cukup mulai percakapan seperti contoh di bawah.

### Verifikasi Instalasi

```bash
# Cek skill sudah terpasang
ls ~/.claude/skills/

# Di dalam Claude Code, langsung uji:
> aku mau dibimbing skripsi
```

## Contoh Pemakaian

```
# Pembimbing — dari nol
> Aku bingung mau ngeskripsi apa. Prodi Sistem Informasi, suka ngoding,
  tapi gak ada ide sama sekali.

# Pembimbing — di tengah jalan
> Tolong review Bab 3-ku, ini filenya: bab3.md
> Besok ketemu dosen pembimbing, aku bingung mau bahas apa.
> Catatan revisi dosenku banyak banget, kewalahan.

# Asisten statistika
> Dataku Likert 1-5, n=80, mau bandingin 2 kelompok — pakai uji apa?
> Ini output SPSS-ku. Hipotesisnya ditolak atau diterima, artinya apa?
> Hasil regresiku gak signifikan... berarti skripsiku gagal?

# Penguji
> Simulasiin sidang skripsiku. Judulnya: "...". Ini abstrak dan slide-ku.
> Level keras dong, besok ujian sama penguji galak.
> Buatin daftar pertanyaan yang mungkin keluar saat sidang besok.
```

## Struktur Repo

```
dosenku/
+-- skills/
    +-- dosen-pembimbing/
    |   +-- SKILL.md                       # Peran, prinsip, alur bimbingan
    |   +-- references/
    |       +-- temu-judul.md              # Dari nol: menemukan kandidat judul
    |       +-- tahap-topik.md             # Penyaringan & uji kelayakan topik
    |       +-- tahap-proposal.md          # Proposal & Bab 1
    |       +-- tahap-metodologi.md        # Tinjauan pustaka & metode
    |       +-- tahap-eksekusi.md          # Pengumpulan data & Bab 4
    |       +-- tahap-finalisasi.md        # Bab 5, pemeriksaan akhir, persiapan ujian
    |       +-- literatur.md               # Mencari jurnal, matriks penelitian, sintesis Bab 2
    |       +-- penulisan.md               # Tatabahasa, kalimat efektif, template kampus
    |       +-- bimbingan-langsung.md      # Menyiapkan & mengoptimalkan sesi bimbingan
    |       +-- revisi.md                  # Mengurai & mengeksekusi catatan revisi
    |       +-- etika-dan-mixed-methods.md # Consent, izin, anonimisasi, desain mixed
    +-- dosen-penguji/
    |   +-- SKILL.md                       # Peran, mode operasi, gaya bertanya
    |   +-- references/
    |       +-- format-sidang.md           # Prosedur simulasi sidang
    |       +-- rubrik-penilaian.md        # Rubrik 7 dimensi + pemetaan verdict
    |       +-- bank-pertanyaan.md         # Pola pertanyaan penguji per jenis riset
    +-- asisten-statistika/
        +-- SKILL.md                       # Peran, batas etis, alur bantuan analisis
        +-- references/
            +-- pilih-uji.md               # Peta desain riset -> uji yang sah
            +-- baca-output.md             # Membaca output SPSS/PLS berurutan
            +-- hasil-tidak-signifikan.md  # Memaknai hasil tak sesuai harapan
```

## Etika Penggunaan

- Skill ini mendampingi proses, bukan menggantikan kerja. Naskah yang dinilai penguji harus karya user sendiri.
- Dilarang menggunakan skill untuk mengarang data, memanipulasi hasil statistik, atau memalsukan sitasi — semua skill menolak dan menjelaskan kenapa bila diminta.
- Penggunaan alat bantu tulis (termasuk AI) wajib mengikuti aturan kampus masing-masing; skill akan mengingatkan saat relevan.
- Verdict simulasi adalah latihan, bukan keputusan dosen resmi.

## Lisensi

MIT
