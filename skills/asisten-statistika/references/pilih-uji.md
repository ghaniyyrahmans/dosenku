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

Catatan frekuensi (data kategorikal): chi-square goodness-of-fit (1 variabel), chi-square independensi (2 variabel kategorikal).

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
