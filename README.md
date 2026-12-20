# Loan Portfolio Risk Monitoring & Stress-Test Simulator (Excel)

Proyek portofolio *end-to-end* untuk memantau kesehatan portofolio pinjaman ritel dan menguji ketahanan beban cicilan nasabah (*Debt-to-Income / DTI*) menggunakan **Microsoft Excel** (Power Query, Financial Modeling, What-If Analysis, dan Interactive Dashboard).

## Ringkasan Proyek
Menggunakan dataset publik **Credit Risk Dataset** dari Kaggle (**32.581 baris mentah** → **32.409 baris bersih** setelah pembersihan otomatis), *workbook* ini dirancang untuk menjawab dua pertanyaan utama manajemen risiko:
1. Segmen pinjaman mana yang paling banyak menyumbang risiko gagal bayar dan potensi kerugian?
2. Bagaimana perubahan rasio cicilan (*DTI*) portofolio jika suku bunga naik dan pendapatan nasabah turun?

## Preview Dashboard & Simulator

### 1. Executive Dashboard (1 Halaman Interaktif)
![Executive Dashboard](figures/01_executive_dashboard.png)

### 2. Stress-Test Simulator & Sensitivity Matrix
![Stress-Test Simulator](figures/02_stress_test_simulator.png)

### 3. Alur Pembersihan Data Otomatis (Power Query)
![Power Query Flow](figures/03_power_query_flow.png)

## Ringkasan Temuan Utama
- **Profil Portofolio:** 32.409 data pinjaman dengan total eksposur **$310,88 juta**, rata-rata suku bunga **11,02%**, *default rate* **21,87%**, dan estimasi kerugian **$39,01 juta** (*Realized Loss Proxy* = pokok pinjaman gagal bayar × asumsi LGD 40%–70%).
- **Segmen Risiko Tinggi:** *Default rate* melonjak di **Grade D–G (59,05% – 98,44%)**. Meski *Grade G* punya rasio tertinggi (**98,44%**), jumlahnya hanya **64 pinjaman** ($1,10 juta)—kerugian dolar terbesar justru berasal dari **Grade D ($12,51 juta; 3.619 pinjaman)**. Untuk tujuan pinjaman, risiko tertinggi ada di **Debt Consolidation (28,68%)** dan **Medical (26,76%; kerugian terbesar $9,32 juta)**.
- **Komposisi Kepemilikan Rumah:** Eksposur didominasi oleh nasabah berstatus **RENT (46,68%)** dan **MORTGAGE (45,50%)**.
- **Hasil Stress-Test:** Pada skenario *Mild Shock* (bunga **+1,5 pp / +150 bps**, pendapatan **-10%**), rata-rata DTI portofolio naik dari **5,14%** ke **5,85%** (pada *Severe Shock* **+3 pp / -20%** menjadi **6,75%**). Matriks sensitivitas menunjukkan bahwa **penurunan pendapatan (-30% → DTI 7,35%)** jauh lebih membebani cicilan dibandingkan **kenaikan suku bunga (+5 pp / +500 bps → DTI 5,57%)**.

Rekomendasi lengkap untuk manajemen risiko dapat dibaca pada file [`docs/risk_memo.md`](docs/risk_memo.md) dan versi PDF dashboard tersedia di [`docs/executive_dashboard.pdf`](docs/executive_dashboard.pdf).

## Struktur Workbook Excel (`excel/risk_management_stress_test.xlsx`)
| Nama Sheet | Fungsi Utama |
| :--- | :--- |
| `00_Cover_&_Guide` | Halaman sampul, ringkasan proyek, navigasi, dan keterbatasan data. |
| `01_Executive_Dashboard` | Ringkasan visual 1 halaman berisi 5 kartu KPI, 4 grafik, dan 3 *Slicer*. |
| `02_Stress_Test_Simulator` | Dropdown skenario krisis dan matriks sensitivitas (*Two-Variable Data Table*). |
| `03_Portfolio_Analysis` | Rekap portofolio per *grade* & *intent*, *Balance Check*, dan *heatmap* risiko. |
| `04_Assumptions_&_Thresholds` | Panel terpusat asumsi tenor, LGD, batas aman DTI, dan definisi skenario. |
| `05_Clean_Model` | Data bersih hasil Power Query lengkap dengan kolom kalkulasi finansial. |
| `99_Pivot_Helper` | Tabel *Pivot* pendukung grafik dan koneksi *Slicer* pada *Dashboard*. |

## Fitur & Rumus Excel yang Digunakan
* **Power Query:** Tarik CSV otomatis, hapus duplikat, filter anomali usia (`>100`) & masa kerja (`>60`), serta imputasi nilai kosong.
* **Lookup & Logika:** `XLOOKUP`, `IF`, `IFS`, `IFERROR`, `ISBLANK`.
* **Finansial & Agregasi:** `PMT`, `SUMIFS`, `COUNTIFS`, `AVERAGEIFS`.
* **Simulasi & Interaktivitas:** *Data Validation* (dropdown), *What-If Analysis (Two-Variable Data Table)*, *Pivot Tables*, *PivotCharts*, *Slicers*, dan *Conditional Formatting*.

## Struktur Repositori
```text
project-3-risk-management-excel/
├── data/
│   └── credit_risk_dataset.csv          # Dataset sumber dari Kaggle
├── excel/
│   └── risk_management_stress_test.xlsx # File utama portofolio
├── figures/
│   ├── 01_executive_dashboard.png
│   ├── 02_stress_test_simulator.png
│   └── 03_power_query_flow.png
├── docs/
│   ├── executive_dashboard.pdf          # Ekspor PDF 1 halaman
│   └── risk_memo.md                     # Rekomendasi kebijakan risiko
└── README.md
```

## Cara Menggunakan
1. Unduh dan buka `excel/risk_management_stress_test.xlsx` menggunakan Microsoft Excel 2021 / Microsoft 365.
2. Mulai dari tab `00_Cover_&_Guide` untuk panduan singkat.
3. Di tab `01_Executive_Dashboard`, gunakan *Slicer* untuk memfilter data per *grade*, tujuan pinjaman, atau kepemilikan rumah.
4. Di tab `02_Stress_Test_Simulator`, ubah *dropdown* skenario (`Baseline`, `Mild Shock`, `Severe Shock`, `Custom`) untuk melihat dampaknya terhadap DTI.

> *Catatan: Data bersih sudah termuat di dalam workbook sehingga file langsung siap digunakan. Jika ingin menjalankan ulang fitur Refresh All di Power Query, sesuaikan path sumber `credit_risk_dataset.csv` di Query Settings → Source.*

## Keterbatasan Data
- Dataset asli tidak memiliki kolom tenor, sehingga kalkulasi `PMT` menggunakan asumsi tenor standar per `loan_intent`.
- Nilai kosong pada `person_emp_length` diisi median (4 tahun) di Power Query, sedangkan `loan_int_rate` diisi rata-rata (*mean*) suku bunga per `loan_grade` melalui rumus Excel.
- Perhitungan DTI (`5,14%` pada *baseline*) merepresentasikan rata-rata beban cicilan **satu pinjaman ini saja** terhadap pendapatan kotor pada profil agregat per *grade*—tidak mencakup kewajiban utang lain di luar dataset (pada level individu tetap terdapat pinjaman yang melewati batas 30%).
- Simulasi *stress-test* dijalankan pada profil rata-rata per `loan_grade` untuk menjaga performa *workbook*.

## Sumber Data

Dataset yang digunakan adalah [Credit Risk Dataset](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) dari Kaggle oleh laotse.

Data mentah berjumlah 32.581 baris. Setelah pembersihan di Power Query, tersisa 32.409 pinjaman yang dianalisis.