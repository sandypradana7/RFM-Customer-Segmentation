# E-Commerce Customer Segmentation using RFM Analysis

Project ini dibuat untuk menjawab satu pertanyaan penting dalam bisnis ritel: Dari sekian banyak pelanggan yang kita miliki, siapa saja yang benar-benar memberikan profit, dan siapa yang hampir pergi meninggalkan kita?

Daripada mengirimkan promo diskon ke semua orang secara acak (yang berujung pada pemborosan budget), project ini bertujuan untuk mengelompokkan pelanggan berdasarkan perilaku belanja mereka agar strategi marketing bisa lebih tepat sasaran.

## Dataset & Pembersihan Data
Saya menggunakan dataset historis transaksi dari e-commerce yang berbasis di UK. Seperti data di dunia nyata pada umumnya, dataset ini masih mentah dan butuh proses pembersihan.

Beberapa langkah data cleaning yang saya lakukan:
- Membuang sekitar 24% baris data transaksi yang tidak memiliki ID Pelanggan. Tanpa ID, kita tidak bisa melacak perilaku individunya.
- Menghapus transaksi anomali, seperti jumlah barang (quantity) yang minus karena indikasi retur atau pembatalan pesanan.
- Menghitung total nilai dari tiap struk transaksi untuk mendapatkan angka pendapatan bersih.

## Metode Analisis
Saya menggunakan pendekatan RFM Analysis untuk memberikan skor pada tiap pelanggan. RFM adalah singkatan dari:
- Recency: Menghitung jarak hari dari transaksi terakhir pelanggan hingga tanggal analisis. Semakin kecil angkanya, semakin bagus.
- Frequency: Menghitung berapa kali pelanggan tersebut melakukan transaksi.
- Monetary: Menghitung total uang yang dihabiskan pelanggan di toko kita.

Setelah angka mentahnya didapat, tiap pelanggan saya berikan skor 1 sampai 4 menggunakan metode Kuartil untuk mengelompokkan mereka secara adil.

## Hasil & Insight Segmentasi Pelanggan
Dari penggabungan skor RFM tersebut, saya berhasil memetakan pelanggan ke dalam 5 segmen utama:

![RFM Bar Chart](images/rfm_bar_chart.png)

1. Champions (VIP): Ini adalah pelanggan emas kita. Mereka baru saja belanja, sangat sering bertransaksi, dan menghabiskan uang paling banyak.
2. Loyal Customers: Pelanggan setia yang rajin belanja dan menyumbang omset besar, walaupun mungkin transaksi terakhirnya tidak sebaru kelompok Champions.
3. Potential Loyalist: Pelanggan baru yang mulai menunjukkan frekuensi belanja yang bagus. Punya potensi besar untuk naik kelas.
4. At Risk: Pelanggan yang dulunya sering belanja, tapi belakangan ini mulai tidak aktif. Butuh perhatian khusus agar tidak pindah ke kompetitor.
5. Lost: Pelanggan yang sudah sangat lama tidak belanja dan nilai transaksinya kecil.

Jika dilihat dari persebaran antara Recency dan Monetary di bawah ini, terlihat jelas bahwa kelompok Champions dan Loyal Customers adalah mesin pencetak uang utama bagi perusahaan saat ini.

![RFM Scatter Plot](images/rfm_scatter_plot.png)

## Rekomendasi Bisnis untuk Tim Marketing
Dari data yang sudah disegmentasi ini, ada beberapa tindakan nyata yang bisa dilakukan:
- Retensi VIP: Pelanggan Champions dan Loyal tidak perlu sering-sering diberi diskon besar karena mereka sudah setia. Cukup berikan akses eksklusif untuk produk baru atau program poin agar mereka merasa dihargai.
- Win-back Campaign: Fokuskan budget diskon besar atau penawaran waktu terbatas (limited time offer) khusus untuk kelompok 'At Risk' melalui email blast. Tujuannya memancing mereka untuk kembali berbelanja sebelum benar-benar hilang.
- Up-Selling: Berikan rekomendasi paket bundling untuk kelompok 'Potential Loyalist' untuk pelan-pelan menaikkan nilai belanja (Monetary) mereka.

---
Ditulis dan dianalisis oleh: Sandy Yuliadi Pradana
Link Profil: https://www.linkedin.com/in/sandy-pradana16/
Tools: Python, Pandas, Seaborn, Matplotlib