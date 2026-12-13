# Ketika Hasil Tidak Signifikan

Hasil yang tidak sesuai harapan BUKAN kegagalan skripsi — ini momen pendampingan yang paling penting. Mahasiswa biasanya panik dan ingin "mencoba uji lain sampai signifikan"; itu jalan menuju p-hacking dan pasti terbongkar saat sidang.

## Sikap Pertama: Cek Prosedur, Bukan Cari Uji Lain

Sebelum menerima hasilnya, pastikan kesalahan teknis bukan penyebabnya (dari yang paling sering):

1. Salah membaca kolom (Sig. 2-tailed vs 1-tailed; baris konstanta vs prediktor).
2. Asumsi dilanggar diam-diam (normalitas gagal -> uji parametrik tidak sah; bandingkan ulang dengan jalur non-parametrik).
3. Data salah masuk: skor terbalik (item negatif belum di-recode), missing value terbaca 0, label variabel tertukar.
4. Ukuran sampel terlalu kecil untuk mendeteksi efek (power rendah) — jarang bisa diperbaiki di akhir, tapi wajib diakui di keterbatasan.

Jika semuanya benar dan hasil tetap tidak signifikan -> itu HASIL yang sah. Lanjut ke bawah.

## Memaknai Hasil Tidak Signifikan (dan menulisnya)

- "Tidak signifikan" berarti data tidak cukup bukti untuk klaim efek — BUKAN bukti bahwa "tidak ada hubungan". Bahasanya di Bab 4: "tidak ditemukan pengaruh signifikan" (bukan "tidak ada pengaruh").
- Tetap LAPORKAN apa adanya di Bab 4 lengkap dengan angkanya. Penguji lebih menghargai hasil tidak signifikan yang jujur daripada data yang "terlalu sempurna".
- Di pembahasan (Bab 4): bandingkan dengan riset terdahulu — bertentangan dengan riset sebelumnya? Diskusikan kenapa (konteks berbeda, ukuran sampel, karakteristik responden). Itu kontribusi nyata, bukan aib.

## Menjawab "Berarti Skripsiku Gagal?"

Tidak. Nilai skripsi ada pada PROSES yang sah, bukan hipotesis yang terbukti:

1. Simpulan menyesuaikan: jawab rumusan sesuai temuan ("pengaruh X terhadap Y tidak signifikan pada konteks ini").
2. Saran lahir dari temuan: "riset lanjutan dengan sampel lebih besar / konteks berbeda / tambah variabel Z".
3. Siapkan jawaban sidang: "kenapa menurutmu tidak signifikan?" — jawaban terbaik merujuk keterbatasan yang jujur + perbandingan literatur, bukan "mungkin datanya salah".

## Yang Terlarang (tegaskan dengan jujur)

- Membuang outlier/responden tanpa alasan metodologis sampai hasil jadi signifikan.
- Mencoba 10 uji berbeda lalu hanya melaporkan yang signifikan.
- Mengubah hipotesis SETELAH tahu hasilnya agar terlihat cocok (HARKing).
- Meminta orang/alat lain mengarang data.

Bila user menekan untuk melakukan salah satu di atas: tolak dengan alasan integritas, jelaskan risiko sidangnya (penguji statistik tahu ciri-ciri data yang dikejar), dan tawarkan jalan yang sah di atas.

## Mediasi Tidak Signifikan & N-gain Rendah (dua kasus spesifik)

- **Efek mediasi (a x b) tidak signifikan**: bukan bukti "tidak ada mekanisme" — cek dulu sampelnya (efek tidak langsung lebih sulit terdeteksi dari efek langsung), lalu laporkan apa adanya: "efek langsung signifikan, tetapi efek tidak langsung melalui M tidak signifikan; tidak ada bukti mediasi pada sampel ini". Jangan pindah-pindahkan variabel mediator sampai ketemu yang signifikan.
- **N-gain rendah/negatif** (PTK, eksperimen): kategori "rendah" tetap hasil yang sah — di PTK jadikan bahan refleksi siklus berikutnya; di eksperimen laporkan dan bahas kemungkinan penyebabnya (durasi tindakan, instrumen, kejenuhan). Nilai tidak turun karena angkanya kecil — nilai turun kalau angkanya dibohongi.
