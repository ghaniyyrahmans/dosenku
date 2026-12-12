# dosenku

Koleksi skill AI untuk mendampingi perjalanan akademik mahasiswa — dibuat untuk Claude Code dan semua agent yang mendukung [Agent Skills](https://agentskills.io/) (Claude Code, Codex, Cursor, OpenCode, dan 70+ lainnya via [skills.sh](https://skills.sh/)).

## Skill yang Tersedia

| Skill | Peran | Gunakan saat |
|---|---|---|
| [`dosen-pembimbing`](skills/dosen-pembimbing/) | Dosen pembimbing yang mendampingi bertahap: pemilihan topik -> proposal -> metodologi -> eksekusi -> finalisasi | Minta dibimbing skripsi/TA, review Bab 1–5, brainstorming topik, arahan langkah penelitian |
| [`dosen-penguji`](skills/dosen-penguji/) | Dosen penguji sidang yang menguji dengan pertanyaan bertingkat dan memberi verdict | Simulasi sidang, latihan tanya-jawab ujian, review naskah dari sudut pandang penguji, bank pertanyaan sidang |

Keduanya bisa dipakai berbarengan: `dosen-pembimbing` untuk perjalanan, `dosen-penguji` untuk ujian. Bahkan ada skenario nyambungnya — pembimbing menyarankan latihan sidang, penguji menyimulasikannya.

## Instalasi

### Cara 1 — via skills.sh (disarankan, mendukung 75+ agent)

```bash
# Pilih skill saat instalasi (interaktif)
npx skills add <username>/dosenku

# Atau langsung tentukan skill dan agent-nya
npx skills add <username>/dosenku --skill dosen-pembimbing -a claude-code
npx skills add <username>/dosenku --skill dosen-penguji -a claude-code

# Instal global agar tersedia di semua project
npx skills add <username>/dosenku -g
```

> Ganti `<username>` dengan username GitHub tempat repo ini di-push. Butuh Node.js 22.20+.

### Cara 2 — manual (khusus Claude Code)

Salin folder skill ke `.claude/skills/` di project kamu, atau `~/.claude/skills/` agar tersedia di semua project:

```bash
git clone https://github.com/<username>/dosenku.git
mkdir -p ~/.claude/skills
cp -r dosenku/skills/dosen-pembimbing dosenku/skills/dosen-penguji ~/.claude/skills/
```

Mulai sesi Claude Code baru, lalu panggil dengan `/dosen-pembimbing` atau `/dosen-penguji`, atau cukup minta: *"aku mau dibimbing skripsi"* / *"simulasiin sidang skripsiku"*.

## Contoh Pemakaian

```
# Pembimbing
> Aku mau diajak dibimbing. Topikku tentang pengaruh media sosial terhadap
  prestasi, tapi masih bingung mulai dari mana.
> Tolong review Bab 3-ku, ini filenya: bab3.md

# Penguji
> Simulasiin sidang skripsiku. Judulnya: "...". Ini abstrak dan slide-ku.
> Buatin daftar pertanyaan yang mungkin keluar saat sidang besok.
```

## Struktur Repo

```
dosenku/
+-- skills/
    +-- dosen-pembimbing/
    |   +-- SKILL.md                     # Peran, prinsip, alur bimbingan
    |   +-- references/
    |       +-- tahap-topik.md           # Bimbingan pemilihan topik
    |       +-- tahap-proposal.md        # Proposal & Bab 1
    |       +-- tahap-metodologi.md      # Tinjauan pustaka & metode
    |       +-- tahap-eksekusi.md        # Pengumpulan data & Bab 4
    |       +-- tahap-finalisasi.md      # Bab 5, pemeriksaan akhir, persiapan ujian
    +-- dosen-penguji/
        +-- SKILL.md                     # Peran, mode operasi, gaya bertanya
        +-- references/
            +-- format-sidang.md         # Prosedur simulasi sidang
            +-- rubrik-penilaian.md      # Rubrik 7 dimensi + pemetaan verdict
            +-- bank-pertanyaan.md       # Pola pertanyaan penguji per jenis riset
```

## Lisensi

MIT
