# Risk Management Memo — Evaluasi Portofolio & Hasil Stress-Test

Risk Management Memo
Evaluasi Portofolio & Hasil Stress-Test  
---

## 1. Tujuan Memo
Memo ini merangkum profil risiko portofolio pinjaman ritel berdasarkan **32.409 data pinjaman bersih** (hasil pembersihan otomatis dari **32.581 baris mentah**) serta hasil *stress-test* beban cicilan (*Debt-to-Income / DTI*) terhadap skenario kenaikan suku bunga dan penurunan pendapatan nasabah.

## 2. Ringkasan Kondisi Portofolio (Baseline)
- **Total Pinjaman & Eksposur:** 32.409 data pinjaman senilai **$310.882.900** dengan rata-rata suku bunga **11,02%**.
- **Tingkat Gagal Bayar (*Default Rate*):** **21,87%** secara keseluruhan, dengan estimasi kerugian (*Realized Loss Proxy* = pokok pinjaman gagal bayar × asumsi LGD 40%–70%) sebesar **$39.012.592,50**.
- **Beban Cicilan Awal (*Baseline DTI*):** Rata-rata porsi cicilan terhadap pendapatan kotor bulanan berada di **5,14%**, dengan tingkat pelanggaran batas aman DTI (>30%) sebesar **0,093%** pada level individu.

## 3. Temuan Risiko Utama
1. **Separuh Kerugian Terkonsentrasi pada Grade D–G:**  
   Pinjaman *Grade A* dan *B* menyumbang porsi eksposur terbesar (**$195,19 juta** atau **62,8%** portofolio) dengan *default rate* **9,96%** dan **16,32%**, sedangkan *Grade C* (**$59,34 juta**) sudah melewati ambang *warning* 15% di angka **20,76%**. Sementara itu, **Grade D–G hanya mencakup 15,1% jumlah pinjaman (4.887 pinjaman / 18,1% eksposur), tetapi menyumbang 50,2% ($19,60 juta) dari total estimasi kerugian**, dengan lonjakan *default rate*: *Grade D* (**59,05%**, kerugian dolar terbesar **$12,51 juta**), *E* (**64,49%**), *F* (**70,54%**), hingga *G* (**98,44%**, namun hanya **64 pinjaman / $1,10 juta**).
2. **Tujuan Pinjaman Paling Berisiko (*Debt Consolidation* & *Medical*):**  
   Tingkat gagal bayar tertinggi berada pada **Debt Consolidation (28,68%; kerugian $8,53 juta)**, diikuti **Medical (26,76%; kerugian terbesar $9,32 juta)**, dan **Home Improvement (26,15%)**. Kedua segmen teratas tersebut menyumbang **45,8%** dari total estimasi kerugian. Menariknya, segmen **Medical** juga mencatat rasio pelanggaran DTI *baseline* tertinggi (**0,480%** dibandingkan **0,018%** di *Personal* dan **0,000%** di kategori lain). Sebaliknya, **Venture (14,86%)** dan **Education (17,26%)** memiliki tingkat gagal bayar terendah.
3. **Penurunan Pendapatan Menekan DTI Lebih Besar daripada Kenaikan Bunga:**  
   Pada skenario *Mild Shock* (bunga **+1,5 pp / +150 bps**, pendapatan **-10%**), rata-rata DTI portofolio naik dari **5,14%** ke **5,85%** (dengan *Grade G* naik dari **9,07%** ke **10,31%**), dan pada *Severe Shock* (**+3 pp / -20%**) menjadi **6,75%**. Berdasarkan matriks sensitivitas:
   - Jika **pendapatan tetap** tetapi bunga naik **+5 pp (+500 bps)**, rata-rata DTI naik menjadi **5,57%** (**+0,43 pp**).
   - Jika **bunga tetap** tetapi pendapatan turun **-30%**, rata-rata DTI melonjak menjadi **7,35%** (**+2,21 pp** — sekitar **5× lebih besar** dampaknya).
   - Pada kombinasi terburuk (**bunga +5 pp** dan **pendapatan -30%**), rata-rata DTI mencapai **7,96%** (**+2,82 pp**).

## 4. Rekomendasi Tindak Lanjut
1. **Perketat Persetujuan di Grade D–G (*Default Rate* >25%):** Terapkan plafon pinjaman lebih konservatif atau syarat tambahan (agunan/penjamin) pada segmen *Grade D–G* karena sudah jauh melampaui batas toleransi risiko 25%, sambil mengevaluasi ambang *warning* 15% untuk *Grade B–C*.
2. **Prioritaskan Verifikasi Stabilitas Penghasilan:** Dalam rentang skenario yang diuji, guncangan pendapatan terbukti jauh lebih menekan kemampuan bayar dibanding kenaikan bunga. Tim *underwriting* perlu memperketat verifikasi kestabilan pekerjaan dan arus kas bulanan calon debitur.
3. **Evaluasi Skema *Debt Consolidation* & *Medical*:** Lakukan pemantauan rutin pada dua segmen penyumbang kerugian terbesar ini. Penawaran opsi tenor lebih panjang dapat dipertimbangkan untuk meringankan cicilan bulanan (terutama pada *Medical* yang dalam model diasumsikan ber-tenor pendek 24 bulan), dengan tetap memperhitungkan *trade-off* kenaikan total beban bunga dan masa eksposur risiko.

## 5. Keterbatasan Model & Asumsi
- Dataset sumber tidak menyediakan kolom tenor asli, sehingga angsuran bulanan (`PMT`) dihitung menggunakan asumsi tenor standar per `loan_intent` (24–60 bulan).
- Nilai kosong pada `person_emp_length` diisi median (4 tahun) di Power Query, sedangkan `loan_int_rate` diisi rata-rata (*mean*) suku bunga per `loan_grade` melalui rumus Excel.
- Nilai LGD (**40%–70%**) dan ambang batas *risk appetite* (DTI **20%/30%**, *default rate* **15%/25%**) merupakan asumsi kebijakan awal (*benchmark*) untuk keperluan pemodelan.
- Rata-rata DTI **5,14%** pada kondisi *baseline* hanya menghitung beban **satu pinjaman dalam dataset** terhadap pendapatan kotor pada profil agregat per *grade*—tidak mencakup kewajiban utang lain di luar dataset (pada level individu tetap terdapat kasus yang melampaui 30%).
- Simulasi *stress-test* dijalankan pada profil rata-rata per `loan_grade` agar perhitungan *Data Table* di Excel tetap ringan dan responsif.