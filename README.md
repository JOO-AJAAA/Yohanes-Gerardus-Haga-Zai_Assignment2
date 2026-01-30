# ♻️ Integrated Circular Economy Hub: Spatial Analysis for Bandung City

Proyek ini bertujuan untuk mengidentifikasi lokasi optimal pembangunan **Integrated Circular Economy Hub** di Kota Bandung. Proyek ini menggabungkan analisis kependudukan, sosial-ekonomi, dan teknik *overlay* spasial untuk menciptakan solusi pengelolaan sampah yang memiliki nilai ekonomi tambahan (*upcycling*) serta pusat edukasi masyarakat.

## 📌 Latar Belakang
Kota Bandung menghadapi tantangan besar dengan timbulan sampah harian mencapai **1.500 - 1.800 ton**. Dengan kondisi TPA Sarimukti yang *overload*, diperlukan pergeseran paradigma dari "Kumpul-Angkut-Buang" menjadi **Ekonomi Sirkular**. Proyek ini hadir untuk menutup celah (*gap*) antara sampah yang terpilah dengan industri daur ulang di tingkat kawasan.

## 📊 Tahapan Analisis

### 1. Analisis Sosial Ekonomi & Kependudukan
Mengklasifikasikan wilayah berdasarkan:
* **Kepadatan Penduduk:** Menentukan titik intervensi utama di area "Sangat Padat".
* **Kelas Ekonomi:** Menargetkan kelas menengah (86.1% wilayah) yang memiliki potensi kesadaran lingkungan dan daya beli produk *upcycling* yang tinggi.

### 2. Location Analysis (GIS Framework)
Kami menggunakan empat pendekatan analisis untuk menentukan lokasi:

* **Descriptive Analysis:** Visualisasi sebaran area penting (Heatmap), kepadatan penduduk, dan titik kompetitor eksisting.
* **Explanatory Analysis:** * **Radius (Buffer) 2 KM:** Mengevaluasi jangkauan layanan dan memetakan kompetitor serta mitra potensial.
    * **Isochrone (20 Menit):** Menganalisis aksesibilitas pekerja dan mobilitas pengangkutan sampah ke titik pusat.
* **Predictive Analysis:** Pemodelan lokasi strategis di daerah **Cipamokolan** dengan jangkauan layanan potensial seluas **2.221,07 hektar**.
* **Prescriptive Analysis:** Rekomendasi akhir lokasi berupa poligon area yang minim kompetitor namun dekat dengan sumber timbulan sampah.

## 🛠️ Toolbox yang Digunakan
* **Heatmap:** Identifikasi konsentrasi area penting.
* **Filter by Radius:** Meninjau area bersinggungan dengan kompetitor.
* **Filter by Isochrone:** Menghitung jangkauan waktu tempuh.
* **Filter by Area:** Seleksi akhir kawasan potensial.

## 🚀 Output Proyek
1.  **Gambaran Sosial Ekonomi:** Profil desa/kelurahan di Bandung.
2.  **Heatmap Visual:** Peta panas area strategis.
3.  **Rekomendasi Kawasan:** Lokasi spesifik berskala area untuk pembangunan Hub.

---
*Proyek ini merupakan bagian dari tugas analisis lokasi menggunakan metode Predictive & Prescriptive Analysis.*