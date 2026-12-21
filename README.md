# Dashboard Owner — Kopi Kawi

## 1. Persona

**Owner** — berfokus pada profitabilitas dan evaluasi performa lima cabang Kopi Kawi untuk membantu penyusunan rencana bisnis 2027.

**Pertanyaan bisnis:** Cabang mana yang menghasilkan laba kotor paling rendah jika dibandingkan secara adil berdasarkan jumlah bulan aktif, dan apakah perbedaan tersebut disebabkan oleh margin yang lebih rendah?

**Isi dashboard:**

- **3 KPI:** pendapatan, laba kotor, dan margin kotor.
- **Grafik 1:** tren pendapatan dan laba kotor per bulan, Januari–November 2026.
- **Grafik 2:** laba kotor per cabang per bulan aktif.
- **Tabel:** ringkasan pendapatan, laba kotor, margin, bulan aktif, serta rata-rata pendapatan dan laba kotor per bulan aktif untuk setiap cabang.
- **Filter:** bulan. Saat satu bulan dipilih, KPI, tabel, dan perbandingan laba kotor cabang menampilkan periode terpilih; pilihan "Semua periode" menampilkan ringkasan Januari–November dan perbandingan per bulan aktif.

File dashboard: [`dashboard/dashboard-owner-kopi-kawi.html`](dashboard/dashboard-owner-kopi-kawi.html)

## 2. Keputusan yang diusulkan

**Prioritaskan evaluasi kinerja cabang Sawojajar pada Triwulan I 2027 (Januari–Maret), sebelum memutuskan perubahan operasional yang besar.**

### What — Apa yang terlihat di data?

Pada data bersih Januari–November 2026, Sawojajar menghasilkan laba kotor **Rp9.347.500** selama **11 bulan aktif**, atau rata-rata **Rp849.773 per bulan aktif**. Angka ini merupakan yang terendah di antara lima cabang. Sebagai pembanding yang adil, rata-rata seluruh cabang adalah **Rp1.337.420 laba kotor per bulan aktif** (Rp66.871.000 dibagi 50 bulan-cabang aktif). Rata-rata Sawojajar sekitar **36,5% di bawah** angka pembanding tersebut.

Margin kotor Sawojajar adalah sekitar **66,3%**, relatif sejalan dengan margin cabang lain. Dengan demikian, data belum menunjukkan bahwa rendahnya laba kotor Sawojajar disebabkan oleh margin yang lebih buruk.

### So What — Apa artinya bagi bisnis?

Sawojajar layak menjadi prioritas evaluasi karena menghasilkan laba kotor bulanan terendah setelah masa operasional disetarakan. Karena marginnya relatif serupa dengan cabang lain, pemeriksaan awal sebaiknya mencari tahu apakah selisih berasal dari pendapatan atau volume transaksi yang lebih rendah, perbedaan bauran produk/kanal, pola jam transaksi, atau faktor biaya operasional.

Penyebab tersebut **belum dapat dipastikan** dari dataset ini. Data hanya berupa sampel penjualan dan laba kotor belum dikurangi sewa, gaji, serta biaya operasional lainnya.

### Now What — Apa tindakan konkretnya?

Pada **Januari–Maret 2027**, lakukan evaluasi bulanan khusus di **cabang Sawojajar**:

1. Bandingkan pendapatan, transaksi, AOV, dan laba kotor per bulan dengan cabang lain menggunakan periode pembanding yang sama.
2. Periksa produk dan kanal penjualan yang paling banyak menyumbang pendapatan serta laba kotor.
3. Tinjau distribusi transaksi berdasarkan jam dan hari untuk menemukan periode yang perlu diperiksa lebih lanjut.
4. Rekonsiliasi hasil dengan laporan POS/tutup kasir dan data biaya operasional aktual.
5. Tentukan tindakan perbaikan setelah penyebabnya terverifikasi. Jangan memutuskan penutupan cabang atau pengurangan staf hanya berdasarkan sampel ini.

## 3. Bukti validasi KPI

Sumber angka: [`checkpoints/clean_data.csv`](https://github.com/joevly/techspire-2026-vibe-analytics/blob/main/checkpoints/clean_data.csv) dan [`checkpoints/metrics.md`](https://github.com/joevly/techspire-2026-vibe-analytics/blob/main/checkpoints/metrics.md). Definisi dan toleransi mengikuti [skill `kpi-validator`](https://github.com/joevly/techspire-2026-vibe-analytics/blob/main/.agents/skills/kpi-validator/SKILL.md).

Angka utama dashboard direkonsiliasi terhadap seluruh 4.154 baris `clean_data.csv` menggunakan rumus KPI dan toleransi yang ditetapkan skill: toleransi relatif 0,2% untuk KPI numerik umum dan toleransi absolut 0,6 poin persentase untuk margin.

| Klaim pada dashboard | Nilai klaim | Nilai hasil hitung dari data bersih | Status |
|---|---:|---:|---|
| Pendapatan | Rp100.825.000 | Rp100.825.000 | **COCOK** |
| Transaksi unik | 2.295 | 2.295 | **COCOK** |
| AOV | Rp43.932 | Rp43.932,46 | **COCOK** (pembulatan) |
| Laba kotor | Rp66.871.000 | Rp66.871.000 | **COCOK** |
| Margin kotor | 66,3% | 66,3238% | **COCOK** (pembulatan) |

### Pemeriksaan kualitas / sanity check

Pemeriksaan terhadap `clean_data.csv` menghasilkan:

| Pemeriksaan | Hasil |
|---|---|
| Total pendapatan sama dengan jumlah per cabang | **LULUS** — Rp100.825.000 |
| Total pendapatan sama dengan jumlah per bulan | **LULUS** — Rp100.825.000 |
| Tidak ada qty, pendapatan, atau laba kotor negatif | **LULUS** — 0 baris |
| Tidak ada baris duplikat persis | **LULUS** — 0 baris |
| Nama cabang sesuai daftar resmi | **LULUS** — 5 cabang |
| Format tanggal `YYYY-MM-DD` | **LULUS** — seluruh baris |
| Pendapatan = qty × harga satuan | **LULUS** — seluruh baris |
| Laba kotor = pendapatan − HPP total | **LULUS** — seluruh baris |
| AOV ≥ rata-rata nilai per item | **LULUS** — Rp43.932,46 ≥ Rp24.271,79 |

### Validasi angka cabang Sawojajar

Nilai cabang yang menjadi dasar evaluasi:

| KPI | Nilai |
|---|---:|
| Pendapatan Sawojajar | Rp14.098.000 |
| Transaksi unik Sawojajar | 329 |
| AOV Sawojajar | Rp42.851 |
| Laba kotor Sawojajar | Rp9.347.500 |
| Margin kotor Sawojajar | 66,3% |
| Bulan aktif | 11 |
| Laba kotor per bulan aktif | Rp849.773 |

Laba kotor per bulan aktif merupakan metrik turunan: Rp9.347.500 ÷ 11 bulan. Rata-rata seluruh jaringan dihitung sebagai Rp66.871.000 ÷ 50 bulan-cabang aktif = Rp1.337.420. Angka turunan ini bukan KPI bawaan terpisah pada opsi `--klaim`; total laba kotor cabang, transaksi, AOV, dan margin dapat diperiksa dengan perintah khusus cabang di bawah.

### Perintah untuk mengulang validasi dengan script resmi

Jalankan dari folder root repository:

```bash
python3 .agents/skills/kpi-validator/cek_kpi.py --klaim pendapatan=100825000 transaksi=2295 aov=43932 laba_kotor=66871000 margin=66.3%
```

Validasi khusus Sawojajar:

```bash
python3 .agents/skills/kpi-validator/cek_kpi.py --cabang Sawojajar --klaim pendapatan=14098000 transaksi=329 aov=42851 laba_kotor=9347500 margin=66.3%
```

Jika semua klaim cocok dan sanity check lulus, script mengembalikan exit code `0`. Script resmi hanya dapat dijalankan dari root repository yang mempunyai `checkpoints/clean_data.csv`.

**Catatan transparansi:** pemeriksaan angka dan seluruh sanity check di atas dihitung ulang dari file CSV lengkap dengan rumus serta toleransi yang tertulis dalam skill. Eksekusi CLI `cek_kpi.py` belum dilakukan dalam lingkungan penyusunan dokumen ini karena file dataset belum tersedia sebagai file lokal bersama script. Dua perintah di atas disediakan agar output terminal resmi dapat dihasilkan dan diperiksa langsung dari salinan repository.

## 4. Ketidakpastian dan batasan data

- Periode yang tersedia hanya **1 Januari–30 November 2026**. Data Desember 2026 tidak tersedia.
- Dataset adalah sampel sintetis: 4.154 baris item dan 2.295 transaksi unik, bukan keseluruhan penjualan Kopi Kawi.
- Dari data mentah ditemukan 295 baris duplikat persis. Setelah deduplikasi, 27 baris tidak memiliki `qty` dan dibuang sesuai aturan resmi.
- Pendapatan resmi adalah **Rp100.825.000**. Rentang sensitivitas jika 27 `qty` yang kosong diasumsikan sampai sebesar qty maksimum yang tercatat (3) adalah **Rp100.825.000–Rp102.469.000**. Batas atas hanya skenario, bukan angka penjualan terverifikasi.
- Dalam uji sensitivitas tersebut, urutan cabang berdasarkan laba kotor per bulan aktif tetap sama dan Sawojajar tetap berada pada posisi terendah. Konfirmasi akhir tetap memerlukan sumber independen seperti laporan POS/tutup kasir.
- Araya baru beroperasi pada 6 Juni 2026, sehingga perbandingan antarcabang dinormalisasi berdasarkan bulan aktif.
- Laba yang dianalisis adalah **laba kotor**, belum dikurangi sewa, gaji, dan biaya operasional lainnya. Tidak ada dasar untuk menyimpulkan laba bersih, kepuasan pelanggan, atau kebutuhan jumlah staf.

## 5. Referensi

- [Studi kasus Kopi Kawi](https://github.com/joevly/techspire-2026-vibe-analytics/blob/main/studi-kasus.pdf)
- [KPI Validator — SKILL.md](https://github.com/joevly/techspire-2026-vibe-analytics/blob/main/.agents/skills/kpi-validator/SKILL.md)
- [Script cek_kpi.py](https://github.com/joevly/techspire-2026-vibe-analytics/blob/main/.agents/skills/kpi-validator/cek_kpi.py)
- [Checkpoint metrics.md](https://github.com/joevly/techspire-2026-vibe-analytics/blob/main/checkpoints/metrics.md)
- [Data cabang](https://github.com/joevly/techspire-2026-vibe-analytics/blob/main/data/cabang.csv)
- [Data produk](https://github.com/joevly/techspire-2026-vibe-analytics/blob/main/data/produk.csv)
