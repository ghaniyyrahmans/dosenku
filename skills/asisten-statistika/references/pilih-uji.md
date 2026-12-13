# Memilih Uji Statistik

Acuan memetakan desain riset -> uji yang sah. Aturan emas: tanyakan skala data dan tujuan analisis DULU, baru sebutkan nama uji.

## Peta Keputusan

1. Berapa variabel dan apa perannya (prediktor/hasil, perbandingan kelompok, hubungan)?
2. Apa skala datanya per variabel (nominal/ordinal/interval/rasio)?
3. Berapa kelompok/sampel, apakah saling bebas atau berpasangan (pre-post, orang yang sama)?
4. Cek asumsi (normalitas dulu untuk parametrik) — baru kunci ujinya.

## Uji per Tujuan (paling sering dipakai skripsi)

| Tujuan analisis | Data parametrik | Data non-parametrik |
|---|---|---|
| Bandingkan 2 kelompok bebas | uji-t independen | Mann-Whitney U |
| Bandingkan 2 kondisi (pasangan/pre-post) | uji-t berpasangan | Wilcoxon signed-rank |
| Bandingkan 3+ kelompok bebas | ANOVA satu arah | Kruskal-Wallis |
| Hubungan 2 variabel metrik | korelasi Pearson | korelasi Spearman |
| Prediksi (1 prediktor) | regresi linier sederhana | — |
| Prediksi (2+ prediktor) | regresi linier berganda | regresi ordinal/logistik (sesuai skala Y) |
| Efek variabel laten/persepsi | SEM-PLS (SmartPLS) | — |
| Uji beda skor rata-rata 1 sampel vs standar | uji-t satu sampel | uji tanda/Wilcoxon |
| Uji proporsi terhadap nilai standar | z-test proporsi 1 sampel | uji binomial |
| Bandingkan proporsi 2 kelompok | z-test proporsi 2 sampel | chi-square (2x2) / uji Fisher bila sel kecil |

Catatan frekuensi (data kategorikal): chi-square goodness-of-fit (1 variabel), chi-square independensi (2 variabel kategorikal).

## Post-hoc: setelah ANOVA/Kruskal-Wallis Signifikan

ANOVA signifikan hanya bilang "ada beda di SUATU tempat" — post-hoc yang menjawab DI MANA:

| Kondisi | Uji post-hoc |
|---|---|
| Varians homogen, kelompok sama banyak | Tukey HSD (paling umum) |
| Varians homogen, kelompok beda banyak | Bonferroni (konservatif) / Scheffe |
| Varians TIDAK homogen | Games-Howell |
| Kruskal-Wallis (non-parametrik) | Dunn (dengan koreksi Bonferroni) |

Aturan: jangan pakai uji-t berulang sebagai gantinya — tiap perbandingan tambahan menggelembungkan error Type I.

## Effect Size: SIGNIFIKAN belum CUKUP

P value hanya bilang efek itu "ada" — effect size menjawab "seberapa besar", dan penguji sering menanyakannya. Wajib dilaporkan bersama uji utama:

| Statistik | Kecil | Sedang | Besar | Untuk |
|---|---|---|---|---|
| Cohen's d | 0,2 | 0,5 | 0,8 | uji-t |
| eta kuadrat (η²) | 0,01 | 0,06 | 0,14 | ANOVA |
| r | 0,10 | 0,30 | 0,50 | korelasi |
| f² | 0,02 | 0,15 | 0,35 | regresi/PLS |

Interpretasi yang jujur: efek kecil pada sampel besar bisa signifikan tapi praktis remeh; efek besar pada sampel kecil menjanjikan tapi butuh replikasi. Kalimat Bab 4 yang baik menyertakan keduanya: "beda signifikan (t(58) = 3,1, p = 0,003, d = 0,8 — efek besar)".

## Power & Ukuran Sampel (di desain, bukan sesudah)

Ukuran sampel sebaiknya DIHITUNG sebelum pengumpulan data, bukan asal "100 responden":

- **Cara paling praktis untuk skripsi**: pakai G*Power / software kalkulasi online — input: efek yang diharapkan (biasanya medium, d = 0,5 atau f² = 0,15), alpha 0,05, power 0,8 -> keluar n minimum.
- **Aturan kasar** bila perlu cepat: regresi berganda butuh minimal 10-15 responden per prediktor (sumber: aturan praktis, sebutkan); uji-t ~64/kelompok untuk efek sedang.
- **PLS**: 10x aturan (10x jumlah jalur terbanyak menuju satu konstruk) atau power analysis untuk PLS.
- Bila n yang realistis < kebutuhan: jujur di keterbatasan + turunkan ambang klaim, BUKAN lanjut diam-diam.

## Data Sekunder & Ekonometrika (ekonomi, akuntansi, demografi)

Datanya bukan dari responden tapi dari BPS, laporan keuangan, dataset publik — strukturnya TIME (waktu) dan/atau PANEL (banyak unit, banyak periode). Uji yang dipakai BERBEDA dari cross-section:

### Regresi Panel (data banyak unit x banyak periode)

Urutan klasik yang diuji penguji ekonomi:

1. **Uji Chow** (common vs fixed effect) -> 2. **Uji Hausman** (fixed vs random effect) -> 3. **Uji LM Breusch-Pagan** (random vs common).

| Hasil uji | Kesimpulan model |
|---|---|
| Chow sig. + Hausman sig. | Fixed Effect Model (FEM) |
| Chow sig. + Hausman tak sig. | Random Effect Model (REM) |
| Chow tak sig. + LM sig. | REM |
| Semua tak sig. | Common Effect (pooled) |

Software: EViews/Stata/R (plm). Asumsi tambahan di panel: heteroskedastisitas antar-unit (uji Breusch-Pagan-Godfrey), autokorelasi (uji Wooldridge), multikolinearitas — dan pengujian karena data sekunder biasanya memakai robust standard errors bila asumsi gagal.

### Time Series Dasar (satu unit, banyak periode)

1. **Stasioneritas** dulu: uji ADF (Augmented Dickey-Fuller)/PP — data tak stasioner pada level, diff-kan (unit root).
2. Tanpa cek stasioneritas -> risiko **regresi palsu (spurious regression)**: R square tinggi padahal hubungan tidak nyata.
3. Uji jangka panjang: cointegration (Engle-Granger untuk 2 variabel) bila semua terintegrasi orde yang sama.
4. Asumsi: autokorelasi (Durbin-Watson/Breusch-Godfrey), heteroskedastisitas (White), normalitas residual (Jarque-Bera).

### Yang Berubah vs Data Primer

- Validitas/reliabilitas instrumen dan normalitas SKALA RESPONDEN: tidak ada — yang diuji adalah properti DERET DATA (stasioneritas, heteroskedastisitas, autokorelasi).
- Ukuran sampel = jumlah observasi (unit x periode), bukan responden.
- Interpretasi koefisien tetap sama; justru penguji ekonomi sering menanyakan "kenapa periode itu, dari mana datanya, cek sumbernya".

## Sebelum Uji Hipotesis (urutan wajib)

1. **Validitas instrumen**: item valid bila r-hitung > r-tabel (atau loading faktor >= 0,5 di PLS).
2. **Reliabilitas**: Cronbach's alpha >= 0,7 (atau composite reliability >= 0,7, AVE >= 0,5 di PLS).
3. **Normalitas** (untuk uji parametrik): Shapiro-Wilk jika n < 50, Kolmogorov-Smirnov jika lebih. Tidak normal -> jalur non-parametrik di tabel atas.
4. **Asumsi lain sesuai uji**: homogenitas varians (Levene) untuk uji beda; multikolinearitas (VIF < 10 / tolerance > 0,1), heteroskedastisitas, autokorelasi (Durbin-Watson ~2) untuk regresi.

Jangan biarkan user melompat ke uji hipotesis sebelum 1-3 — ini temuan penguji yang paling pasti keluar.

## Pertanyaan Pemantik saat Membimbing

- "Apa skala datamu untuk X — bagaimana cara mengukurnya?" (banyak mahasiswa salah mengklaim interval untuk data Likert 1-5; bila ragu, ordinal lebih aman)
- "Kelompokmu berpasangan atau tidak — responden yang sama atau beda orang?"
- "Rumusan masalahmu menanyakan BEDA atau HUBUNGAN atau PENGARUH?" (beda = uji beda; hubungan = korelasi; pengaruh = regresi/SEM)
- "Sudah cek normalitas? Tunjukkan outputnya."

## Red Flag

- Menguji pengaruh dengan korelasi (korelasi hanya menunjukkan hubungan, bukan arah pengaruh).
- Uji parametrik padahal normalitas gagal dan n kecil.
- Membandingkan 3+ kelompok pakai uji-t berulang (inflasi error; pakai ANOVA + post-hoc).
- Skala Likert diperlakukan interval padahal template kampus/keterangan metodologi menyebut ordinal.
- Chi-square pada sel dengan frekuensi harapan < 5 di lebih dari 20% sel.
