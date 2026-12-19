<p align="center">
  <img src="Images/BNPL_Payment_Delay_Risk_Infographic.png" alt="Banner Analisis Risiko Keterlambatan Pembayaran BNPL" width="100%">
</p>
<h1 align="center">Analisis Faktor-Faktor yang Memengaruhi Risiko Keterlambatan Pembayaran pada Layanan Buy Now, Pay Later (BNPL)</h1>
<p align="center"><b>Pemrograman Statistika (STA2561) • Menggunakan Regresi Logistik Biner & Bootstrap </b></p>

---

## 📖 Pendahuluan

Proyek ini menganalisis **faktor-faktor yang memengaruhi risiko keterlambatan pembayaran** (*late payment* dan *defaulted*) pada layanan *Buy Now, Pay Later* (BNPL) menggunakan pendekatan **Regresi Logistik Biner** dan uji kestabilan parameter dengan **resampling Bootstrap**. Analisis ini bertujuan memberikan gambaran kuantitatif dan dasar evaluasi risiko kredit (*credit scoring*) yang andal dan tervalidasi.

## 💡 Latar Belakang

Layanan *Buy Now, Pay Later* (BNPL) berkembang pesat karena menawarkan kemudahan cicilan tanpa agunan dengan proses *underwriting* minimal. Namun, kemudahan tersebut turut meningkatkan risiko kerentanan likuiditas, keterlambatan pembayaran, hingga gagal bayar. 

Oleh karena itu, penyedia layanan membutuhkan model prediksi risiko kredit yang mampu mengklasifikasikan transaksi berisiko secara akurat sekaligus stabil terhadap variasi sampel melalui validasi *resampling Bootstrap*.

## 🎯 Tujuan Penelitian

1. **Mengeksplorasi** karakteristik dan pola transaksi pengguna layanan BNPL.
2. **Mengidentifikasi** faktor-faktor yang berpengaruh signifikan terhadap risiko keterlambatan pembayaran melalui Regresi Logistik Biner dan *Odds Ratio* (OR).
3. **Mengevaluasi** performa klasifikasi model serta membandingkan *threshold* standar (`0,5`) dengan *threshold* optimal (*Youden Index*).
4. **Menguji kestabilan** estimasi koefisien model menggunakan *resampling Bootstrap* (`B = 500`).

## 📊 Data dan Variabel

* 📌 **Sumber Data:** Kaggle - *Buy Now, Pay Later (BNPL) Dataset* (Viraj Bhanage) 
* 📅 **Tahun:** 2026
* 📍 **Unit Analisis:** 50.000 baris transaksi (data sintetis, 0 *missing value* & 0 duplikat)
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
3. **Regresi Logistik Biner:** Pembagian data latih (80% / 39.999 observasi) dan data uji (20% / 10.001 observasi) secara terstratifikasi, estimasi MLE, uji signifikansi (LRT & Wald), evaluasi *Confusion Matrix*, kurva ROC/AUC, dan optimasi *threshold*.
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
Secara simultan, variabel prediktor berpengaruh signifikan (*Likelihood Ratio Test*: Chi-Square = `4.634,556`, df = `22`, p < 0,05). Variabel yang signifikan secara parsial (α = 5%) meliputi:
* **Connection_Type (VPN):** `OR = 3,1371` — faktor kategorik terkuat; transaksi dengan VPN memiliki *odds* berisiko sekitar **3,14 kali** dibanding 4G/5G.
* **BNPL_Provider (Afterpay):** `OR = 1,1747` — *odds* berisiko **17,47% lebih tinggi** dibanding Affirm.
* **Credit_Score:** `OR = 0,9959` — setiap kenaikan 1 poin menurunkan *odds* berisiko sekitar **0,41%**.
* **Annual_Income:** berpengaruh negatif signifikan (semakin tinggi pendapatan, risiko makin rendah).
* **Purchase_Category (Home & Furniture):** `OR = 0,9077` — berpengaruh signifikan menurunkan risiko.
* **Checkout_Time_Second:** `OR = 0,9995` — berpengaruh negatif signifikan.

<p align="center">
  <img src="Images/forest_plot_or_bnpl.png" alt="Forest Plot Odds Ratio" width="75%">
</p>

### 3. Evaluasi Performa Model (Data Uji)

| Metrik Evaluasi | Threshold Standar (0,5) | Threshold Optimal (0,1964) |
| :--- | :---: | :---: |
| **Akurasi** | 78,20% | 59,29% |
| **Sensitivitas (TPR)** | 11,46% | 78,11% |
| **Spesifisitas (TNR)** | 98,73% | 53,61% |
| **F1-Score** | 19,62% | 47,11% |
| **AUC (ROC)** | 0,6991 | 0,6991 |

<p align="center">
  <img src="Images/confusion_matrix_bnpl.png" alt="Confusion Matrix" width="60%">
</p>

### 4. Uji Stabilitas Bootstrap (B = 500)
Hasil *resampling Bootstrap* mengonfirmasi bahwa estimasi koefisien untuk variabel **Credit_Score**, **Annual_Income**, **Purchase_Category (Home & Furniture)**, **BNPL_Provider (Afterpay)**, **Connection_Type (VPN)**, dan **Checkout_Time_Seconds** stabil karena interval kepercayaan 95%-nya tidak mencakup angka nol. Sebaliknya, **Customer_Age** dan **Purchase_Amount** masih mencakup angka nol.

<p align="center">
  <img src="Images/bootstrap_credit_score_bnpl.png" alt="Bootstrap Credit Score" width="48%">
  <img src="Images/ci_bootstrap_kecil_bnpl.png" alt="CI Bootstrap 95%" width="48%">
</p>

## 💎 Kesimpulan & Manfaat

Penelitian ini mengidentifikasi faktor utama risiko keterlambatan pembayaran BNPL serta membuktikan bahwa penggunaan *threshold* optimal (`0,1964`) jauh lebih efektif dalam mendeteksi transaksi berisiko dibandingkan *threshold* standar (`0,5`). Hasil ini dapat dimanfaatkan penyedia layanan BNPL untuk memperkuat sistem *credit scoring*—khususnya dengan memperhatikan skor kredit, pendapatan tahunan, serta deteksi penggunaan koneksi **VPN**.

## 👥 Tim Penyusun

* **Eddy Junaidi** (`X1005261002`)
* **Olivia Firdaus** (`M0501261071`)
* **Juryke Prasetyaning Tyas** (`M0501261024`)
```[cite: 16, 17, 18, 19, 20, 21, 22, 23, 24, 25]

*(Catatan kecil: saya juga melihat Anda memiliki file `distribusi_numerik_bnpl.png` di folder gambar[cite: 22]. Jika ingin ikut ditampilkan, cukup tambahkan `<img src="Images/distribusi_numerik_bnpl.png" width="48%">` di bagian EDA).*
