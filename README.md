# Sales Analysis – Superstore Dataset

## Project Overview
Proyek ini bertujuan untuk menganalisis data penjualan dari **Sample Superstore Dataset** (Kaggle).  
Analisis difokuskan pada kategori produk, regional sales, serta produk terlaris untuk menemukan insight bisnis yang dapat mendukung pengambilan keputusan.

---

## Dataset
- Sumber: [Kaggle – Sample Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)  
- Format: CSV (`Superstore.csv`)  
- Jumlah data: ± 10.000 baris transaksi  
- Fitur utama:
  - `Category` → kategori produk  
  - `Region` → wilayah penjualan  
  - `Sales` → total penjualan  
  - `Profit` → keuntungan  
  - `Order Date` → tanggal transaksi  
  - `Product Name` → nama produk  

---

## Tools & Libraries
- Python 3  
- Pandas → data wrangling  
- Matplotlib & Seaborn → visualisasi data  
- Jupyter Notebook  

---

## Business Questions
1. Bagaimana performa penjualan berdasarkan **kategori produk**?  
2. Region mana yang memiliki kontribusi penjualan terbesar?  
3. Apa saja **10 produk terlaris** di Superstore?  

---

## Analysis & Visualization

### 1. Total Sales by Category
![category](images/sales_by_category.png)  
**Insight:**  
- **Technology** mendominasi penjualan, diikuti Furniture dan Office Supplies.  
- Artinya, revenue utama Superstore berasal dari produk teknologi.  

---

### 2. Total Sales by Region
![region](images/sales_by_region.png)  
**Insight:**  
- Region **West** memiliki penjualan tertinggi, sedangkan **South** terendah.  
- Strategi bisnis bisa difokuskan untuk meningkatkan penetrasi di **South Region**.  

---

### 3. Top 10 Best-Selling Products
![products](images/top_products.png)  
**Insight:**  
- Produk dengan penjualan tertinggi adalah **Canon imageCLASS 2200 Advanced Copier**.  
- Produk teknologi kantor (copier, printer, videoconferencing) mendominasi daftar top seller.  

---

## Key Insights
1. Produk **Technology** adalah pendorong utama revenue Superstore.  
2. **West Region** paling kuat dalam kontribusi penjualan, sementara **South Region** masih lemah.  
3. Produk high-value seperti **copier & office electronics** mendominasi daftar top 10.  

---

## Conclusion
- Fokuskan strategi pemasaran dan distribusi di **kategori Technology** untuk meningkatkan profit.  
- Perlu ada strategi khusus di **South Region** agar sales lebih merata antar wilayah.  
- Pastikan stok dan layanan purna jual untuk produk-produk high-value tetap terjaga, karena menjadi backbone revenue.

---
