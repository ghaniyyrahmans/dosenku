# Membaca Output

Cara membaca output SPSS (dan padanannya di software lain) berurutan. Minta user menempelkan output aslinya — jangan menafsirkan yang tidak terlihat.

## Urutan Baca (jangan terbalik)

1. Uji validitas -> 2. reliabilitas -> 3. normalitas/asumsi -> 4. uji hipotesis -> 5. interpretasi.

## Validitas & Reliabilitas

- **Validitas item (SPSS: korelasi Corrected Item-Total)**: bandingkan r-hitung dengan r-tabel (n diketahui). Item di bawah r-tabel = invalid -> kandidat dikeluarkan (dengan catatan di Bab 3/4, bukan diam-diam).
- **Cronbach's alpha**: >= 0,7 reliabel. 0,6-0,7 = marginal, jelaskan. Di bawah 0,6 = instrumen bermasalah, kembali ke Bab 3.
- **PLS**: loading >= 0,7 (ideal) / 0,5 (minimal), CR >= 0,7, AVE >= 0,5.

## Normalitas & Asumsi

- **Shapiro-Wilk / K-S**: baca nilai Sig. Sig. > 0,05 = normal (parametrik sah). Sig. <= 0,05 = tidak normal -> non-parametrik.
- **Levene (homogenitas)**: Sig. > 0,05 = varians homogen.
- **Regresi**: VIF < 10 (multikolinearitas aman); Durbin-Watson mendekati 2 (autokorelasi aman); plot residual untuk heteroskedastisitas.

## Uji Hipotesis — cara baca tiap uji

| Uji | Angka yang dibaca | Keputusan |
|---|---|---|
| uji-t (independen/berpasangan) | Sig. (2-tailed) | Sig. < 0,05 = ada beda signifikan |
| ANOVA | Sig. | Signifikan -> lanjut post-hoc (Tukey/Bonferroni) untuk tahu kelompok mana yang beda |
| Korelasi Pearson/Spearman | Sig. + nilai r | r: 0,10-0,29 kecil; 0,30-0,49 sedang; >= 0,50 besar (ikon arah +/- wajib disebut) |
| Regresi | Sig. F (model), Sig. t (per prediktor), koefisien B | Interpretasi: "setiap kenaikan 1 satuan X, Y naik B satuan, variabel lain tetap" |
| R square | kontribusi model | "X menjelaskan R2% variasi Y" — jangan klaim sebab-akibat lebih dari itu |
| Chi-square | Sig. | Sig. < 0,05 = ada hubungan antar variabel kategorikal |
| PLS (path) | koefisien path, p, f2 | Lihat inner model; efek kecil/sedang/besar dari f2 |

Aturan keputusan universal: **Sig. < 0,05 = tolak H0** — dan tuliskan APA H0-nya, karena banyak mahasiswa salah menyebut arah keputusannya.

## Dari Angka ke Kalimat Bab 4

Pola kalimat interpretasi yang aman:
- "Hasil uji-t menunjukkan Sig. sebesar 0,003 (< 0,05), sehingga H0 ditolak: terdapat perbedaan [Y] antara [kelompok A] dan [kelompok B]. Rata-rata [A] (M = ..., SD = ...) lebih tinggi daripada [B]."
- "Koefisien regresi X sebesar 0,42 (Sig. 0,000) menunjukkan pengaruh positif X terhadap Y: setiap kenaikan 1 satuan X meningkatkan Y sebesar 0,42 satuan dengan asumsi variabel lain tetap."

**Etika bimbingan**: tuliskan SATU contoh kalimat per jenis uji, lalu minta user menuliskan sendiri interpretasi sisanya dan kirim ulang untuk dicek — jangan menuliskan seluruh Bab 4 untuknya (lihat Prinsip 2 SKILL.md).

## Pertanyaan Penguji yang Harus Diantisipasi

- "Kenapa memilih uji ini? Buktikan normalitasnya."
- "Koefisien 0,42 itu artinya apa dalam bahasa sehari-hari?"
- "Kenapa X tidak signifikan? Menurutmu kenapa?"
- "R square-nya cuma 0,3 — berarti modelmu buruk dong?" (jawaban: kontribusi prediktor terbatas, bukan model gagal; sebut keterbatasan)
