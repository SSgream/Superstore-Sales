# Superstore Sales Dashboard (Power BI)

Dashboard 1 halaman untuk menganalisis performa penjualan Superstore periode 2014–2017. Project ini dibuat sebagai tugas bootcamp Data Analyst.

![Dashboard Preview](Dashboard_Overview.png)

## Tujuan

Menjawab pertanyaan bisnis dasar:

- Bagaimana tren penjualan dari bulan ke bulan?
- Kategori dan region mana yang paling besar kontribusinya?
- Sub-category dan state mana yang menghasilkan untung, dan mana yang rugi?

## Dataset

- **Sumber:** [Superstore Dataset (Kaggle)](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- **Format:** 1 tabel (CSV), data transaksi retail 2014–2017
- **Kolom yang dipakai:** Order ID, Order Date, Segment, Region, State, Category, Sub-Category, Sales, Profit, Quantity

## Isi Dashboard

| Bagian | Visual | Keterangan |
|---|---|---|
| Filter | Slicer | Year, Region, Segment |
| KPI | Card | Total Sales, Total Profit, Profit Margin, Total Orders |
| Tren | Line chart | Total Sales per bulan |
| Kategori | Bar chart | Total Sales per Category |
| Wilayah | Bar chart | Total Sales per Region |
| Profitabilitas | Bar chart | Total Profit per Sub-Category (nilai negatif berwarna merah) |
| Ranking | Table | Top 5 State berdasarkan Total Sales |

## Measure DAX

```dax
Total Sales   = SUM(Orders[Sales])
Total Profit  = SUM(Orders[Profit])
Profit Margin = DIVIDE([Total Profit], [Total Sales])
Total Orders  = DISTINCTCOUNT(Orders[Order ID])
```

## Insight

- **State dengan penjualan besar belum tentu untung.** Dari Top 5 State berdasarkan Sales, Texas (profit -$25.7K) dan Pennsylvania (profit -$15.6K) justru merugi, sedangkan California (+$76.4K), New York (+$74.0K), dan Washington (+$33.4K) untung.

## Langkah Pengerjaan

1. Download dataset dari Kaggle dan import ke Power BI Desktop.
2. Cek dan rapikan data di Power Query (tipe data, nilai kosong, duplikat).
3. Buat measure DAX untuk KPI.
4. Susun visual dalam 1 halaman, lalu tambahkan slicer.
5. Atur warna dan layout supaya mudah dibaca.

## Tools

- Power BI Desktop (Power Query, DAX)
- Kaggle (sumber data)

## Cara Membuka

1. Clone repo ini atau download file `.pbix`.
2. Buka dengan Power BI Desktop.
3. Kalau data tidak muncul, ubah path sumber data di **Transform data → Data source settings** ke lokasi file CSV di komputermu.

## Struktur Repo

```
├── Superstore Sales Dashboard.pbix
├── Dashboard_Overview.png
├── Superstore.csv
└── README.md
```

## Author

**Selwin**
Universitas Hasanuddin
