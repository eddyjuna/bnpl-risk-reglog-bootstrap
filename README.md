<p align="center">
  <img src="Images/BNPL_Payment_Delay_Risk_Infographic.png" alt="Banner Analisis Risiko Keterlambatan Pembayaran BNPL" width="100%">
</p>
<h1 align="center">Analisis Faktor-Faktor yang Memengaruhi Risiko Keterlambatan Pembayaran pada Layanan Buy Now, Pay Later (BNPL)</h1>
<p align="center"><b>Pemrograman Statistika (STA2561) • Menggunakan Regresi Logistik Biner & Bootstrap </b></p>

---

## 📖 Pendahuluan

Proyek ini menganalisis **faktor-faktor yang memengaruhi risiko keterlambatan pembayaran** (*late payment* dan *defaulted*) pada layanan *Buy Now, Pay Later* (BNPL) menggunakan pendekatan **Regresi Logistik Biner** dan uji kestabilan parameter dengan **_resampling Bootstrap_**. Analisis ini bertujuan memberikan gambaran kuantitatif dan dasar evaluasi risiko kredit (*credit scoring*) yang andal dan tervalidasi.

## 💡 Latar Belakang

Layanan *Buy Now, Pay Later* (BNPL) berkembang pesat karena menawarkan kemudahan cicilan tanpa agunan dengan proses *underwriting* minimal. Namun, kemudahan tersebut turut meningkatkan risiko kerentanan likuiditas, keterlambatan pembayaran, hingga gagal bayar. 

Oleh karena itu, penyedia layanan membutuhkan model prediksi risiko kredit yang mampu mengklasifikasikan transaksi berisiko secara akurat sekaligus stabil terhadap variasi sampel melalui validasi *resampling Bootstrap*.

## 🎯 Tujuan Penelitian

1. **Mengeksplorasi** karakteristik dan pola transaksi pengguna layanan BNPL sebagai dasar pemahaman awal terhadap distribusi risiko keterlambatan pembayaran.
2. **Mengidentifikasi** faktor-faktor yang berpengaruh signifikan terhadap peluang keterlambatan pembayaran atau gagal bayar (*defaulted*) pada layanan BNPL melalui model Regresi Logistik Biner dan nilai *Odds Ratio* (OR).
3. **Mengevaluasi** performa klasifikasi model prediksi risiko kredit menggunakan metrik evaluasi komprehensif serta membandingkan efektivitas *threshold* standar dan *threshold* optimal.
4. **Menguji kestabilan dan konsistensi** estimasi koefisien model menggunakan metode *resampling Bootstrap* untuk memvalidasi keandalan internal model.

## 📊 Data dan Variabel

* 📌 **Sumber Data:** [Kaggle - *Buy Now, Pay Later (BNPL) Dataset* (Viraj Bhanage)](https://www.kaggle.com/datasets/bhanageviraj/buy-now-pay-later-bnpl-dataset) 
* 📍 **Unit Analisis:** 50.000 baris transaksi
* 🧩 **Variabel:** 11 variabel prediktor (`X1`–`X11`) dan 1 variabel respon biner (`Risk`)

| Kode / Variabel | Tipe | Peran | Keterangan |
| :--- | :--- | :--- | :--- |
| `Customer_Age` | Numerik | Prediktor (X1) | Usia pelanggan (tahun) |
| `Gender` | Kategorik | Prediktor (X2) | Jenis kelamin pelanggan |
| `Annual_Income` | Numerik | Prediktor (X3) | Pendapatan tahunan pelanggan |
| `Credit_Score` | Numerik | Prediktor (X4) | Skor kelayakan kredit pelanggan |
| `Purchase_Category` | Kategorik | Prediktor (X5) | Kategori produk yang dibeli |
| `BNPL_Provider` | Kategorik | Prediktor (X6) | Penyedia layanan BNPL (Affirm, Afterpay, dll.) |
| `Purchase_Amount` | Numerik | Prediktor (X7) | Nominal transaksi pembelian |
| `Device_Type` | Kategorik | Prediktor (X8) | Perangkat yang digunakan (Desktop, Mobile, Tablet) |
| `Connection_Type` | Kategorik | Prediktor (X9) | Jenis koneksi internet (4G/5G, WiFi, VPN) |
| `Checkout_Time_Second` | Numerik | Prediktor (X10) | Durasi proses *checkout* (detik) |
| `Browser` | Kategorik | Prediktor (X11) | Peramban yang digunakan |
| `Risk` | Biner (0/1) | Respon (Y) | `0` = Tidak Berisiko (*Paid On Time*), `1` = Berisiko (*Late/Default*) |

## ⚙️ Metodologi Penelitian

1. **Data Wrangling:** Impor data, pengecekan *missing value*/duplikasi, pembentukan target biner `Risk`, dan konversi tipe *factor* untuk peubah kategorik.
2. **Exploratory Data Analysis (EDA):** Analisis distribusi status risiko, variabel numerik, proporsi risiko per kategori, serta korelasi antar variabel numerik.
3. **Regresi Logistik Biner:** Pembagian data _training_ (80%) dan data _testing_ (20%) secara terstratifikasi, estimasi MLE, uji signifikansi (LRT & Wald), evaluasi *Confusion Matrix*, kurva ROC/AUC, dan optimasi *threshold*.
4. **Resampling Bootstrap:** Pengambilan sampel ulang (*with replacement*) sebanyak `B = 500` replikasi untuk menghitung rata-rata koefisien, *standard error bootstrap*, dan interval kepercayaan 95%.

## 📈 Ringkasan Hasil & Visualisasi

### 1. Eksplorasi Data (EDA)
Dari 50.000 transaksi, sebanyak **38.399 transaksi (76,80%)** berstatus Tidak Berisiko (*Paid On Time*) dan **11.601 transaksi (23,20%)** Berisiko (14,73% *Late Payment* dan 8,47% *Defaulted*). Korelasi antar variabel prediktor numerik sangat rendah sehingga potensi multikolinearitas relatif kecil.

<p align="center">
  <img src="Images/distribusi_risiko_bnpl.png" alt="Distribusi Risiko BNPL" width="48%">
  <img src="Images/heatmap_korelasi_bnpl.png" alt="Heatmap Korelasi" width="48%">
</p>
<p align="center">
  <img src="Images/proporsi_kategorik_risiko_bnpl.png" alt="Proporsi Kategorik Risiko BNPL" width="48%">
  <img src="Images/boxplot_numerik_risiko_bnpl.png" alt="Boxplot Numerik" width="48%">
</p>

### 2. Pemodelan Regresi Logistik Biner
Secara simultan, variabel prediktor berpengaruh signifikan terhadap risiko keterlambatan pembayaran (*Likelihood Ratio Test*: Chi-Square = `4.634,556`, df = `22`, p < 0,05). Berikut ringkasan pengaruh secara parsial (α = 5%):

**Variabel Signifikan:**
- **Connection_Type (VPN):** `OR = 3,1371` : faktor kategorik terkuat; transaksi dengan VPN memiliki *odds* berisiko sekitar **3,14 kali** dibanding koneksi 4G/5G.
- **BNPL_Provider (Afterpay):** `OR = 1,1747` : pengguna Afterpay memiliki *odds* berisiko **17,47% lebih tinggi** dibanding Affirm.
- **Credit_Score:** `β = -0,0041` | `OR = 0,9959` : setiap kenaikan 1 satuan skor kredit menurunkan *odds* berisiko sekitar **0,41%**.
- **Annual_Income:** berpengaruh negatif signifikan (p < 0,05) : semakin tinggi pendapatan tahunan, kecenderungan risiko semakin rendah.
- **Checkout_Time_Seconds:** `OR = 0,9995` : setiap tambahan 1 detik waktu *checkout* menurunkan *odds* berisiko sekitar **0,05%**.

**Variabel Tidak Signifikan:**
- **Customer_Age:** `β = 0,0014` (p = `0,1165`) : usia pelanggan tidak berpengaruh signifikan terhadap risiko keterlambatan.
- **Purchase_Amount:** (p = `0,7516`) : nominal transaksi tidak berpengaruh signifikan terhadap risiko keterlambatan.

<p align="center">
  <img src="Images/forest_plot_or_bnpl.png" alt="Forest Plot Odds Ratio" width="75%">
</p>

### 3. Evaluasi Performa Model (Data Testing)

| Metrik Evaluasi | Threshold Standar (0,5) | Threshold Optimal (0,1964) |
| :--- | :---: | :---: |
| **Akurasi** | 78,20% | 59,29% |
| **Sensitivitas (TPR)** | 11,46% | 78,11% |
| **Spesifisitas (TNR)** | 98,73% | 53,61% |
| **F1-Score** | 19,62% | 47,11% |
| **AUC (ROC)** | 0,6991 | 0,6991 |

Optimasi *threshold* dengan **indeks Youden** (`0,1964`) meningkatkan sensitivitas (`11,46%` → **`78,11%`**) dan F1-Score (`19,62%` → **`47,11%`**), meski akurasi (`59,29%`) dan spesifisitas (`53,61%`) menurun. Nilai ini lebih cocok jika fokus utama adalah meminimalkan transaksi berisiko yang terlewat.

<p align="center">
  <img src="Images/kurva_roc_bnpl.png" alt="Kurva ROC" width="48%">
</p>

### 4. Uji Stabilitas Bootstrap (B = 500)
Hasil *resampling Bootstrap* mengonfirmasi bahwa estimasi koefisien untuk variabel **Credit_Score**, **Annual_Income**, **Purchase_Category (Home & Furniture)**, **BNPL_Provider (Afterpay)**, **Connection_Type (VPN)**, dan **Checkout_Time_Seconds** stabil karena interval kepercayaan 95%-nya tidak mencakup angka nol. Sebaliknya, **Customer_Age** dan **Purchase_Amount** masih mencakup angka nol.

| Parameter | Rata-rata Bootstrap | SE Bootstrap | CI 95% Bawah | CI 95% Atas |
| :--- | :---: | :---: | :---: | :---: |
| **Intercept** | 1,118887 | 0,085324 | 0,954282 | 1,283518 |
| **Credit_Score** | -0,004134 | 0,000084 | -0,004307 | -0,003972 |
| **Purchase_Amount** | -0,000009 | 0,000032 | -0,000074 | 0,000053 |
| **Customer_Age** | 0,001445 | 0,000979 | -0,000516 | 0,003304 |
| **Annual_Income** | -0,000003 | 0,000000* | -0,000004 | -0,000002 |

<p align="center">
  <img src="Images/ci_bootstrap_kecil_bnpl.png" alt="CI Bootstrap 95%" width="48%">
  <img src="Images/bootstrap_credit_score_bnpl.png" alt="Bootstrap Credit Score" width="48%">
</p>

## 💎 Kesimpulan & Manfaat

Penelitian ini memberikan gambaran mengenai faktor-faktor utama yang memengaruhi risiko keterlambatan pembayaran pada layanan BNPL, dengan penggunaan koneksi **VPN**, skor kredit, dan pendapatan tahunan sebagai determinan yang signifikan serta stabil secara statistik. Selain itu, penerapan *threshold* optimal terbukti mampu meningkatkan kemampuan model dalam mendeteksi transaksi berisiko. Secara umum, hasil ini dapat dimanfaatkan oleh penyedia layanan BNPL untuk memperkuat sistem penilaian risiko kredit (*credit scoring*) agar lebih tepat sasaran, sekaligus menjadi landasan bagi penelitian selanjutnya dalam mengembangkan model prediksi menggunakan metode klasifikasi lain maupun data transaksi aktual.

## 👥 Tim Penyusun

* [**Eddy Junaidi**](https://github.com/eddyjuna) (`X1005261002`)
* [**Olivia Firdaus**](https://github.com/oliviaafrds) (`M0501261071`)
* [**Juryke Prasetyaning Tyas**](https://github.com/13juryke) (`M0501261024`)
