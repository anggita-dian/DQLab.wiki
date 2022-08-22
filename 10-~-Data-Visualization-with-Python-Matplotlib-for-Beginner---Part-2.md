# 1. Jenis-Jenis Visualisasi Data dan Tujuannya

## Mengenal Jenis-Jenis Visualisasi Data dan Tujuannya
Ada banyak sekali jenis visualisasi data, dari yang sederhana hingga yang kompleks. Setiap jenis visualisasi biasanya lebih tepat digunakan untuk suatu tujuan tertentu. Secara garis besar, ada empat tujuan visualisasi yang disampaikan oleh Andrew Abela sesuai gambar berikut.

![DQ-10-01-00](https://user-images.githubusercontent.com/111625355/185733731-177bf9bd-9f2c-4fee-a32a-91641f466679.png)

Berikut penjelasannya:

1. Perbandingan/Komparasi
Jika ingin membandingkan suatu sekumpulan nilai dengan nilai lainnya, ingin melihat mana yang lebih besar, mana yang lebih tinggi, mana yang naik, dsb. Untuk data yang terkait dengan waktu, visualisasi yang digunakan biasanya berupa line-chart. Sedangkan, jika yang dibandingkan adalah kategorikal, maka lebih cocok menggunakan bar-chart.

2. Distribusi
Bila ingin melihat distribusi/persebaran data di suatu variabel. Visualisasi yang lazim digunakan adalah histogram. Bisa melihat apakah datanya banyak terkumpul di nilai-nilai kecil, berat di kanan, atau simetris, ataupun berdistribusi normal. Untuk melihat distribusi di dua variabel, scatterplot juga bisa digunakan.

3. Komposisi
Digunakan untuk melihat komposisi dari suatu variabel, jika di-breakdown terhadap suatu dimensi data. Visualisasi yang biasa digunakan adalah stacked bar-chart untuk data kategorikal, atau stacked line-chart untuk data terkait waktu.

4. Keterhubungan/Relasi
Ketika ingin melihat keterhubungan antara suatu variabel dengan variabel lain. Misalnya ingin cek, jika variabel A semakin tinggi, apakah variabel B juga semakin tinggi, atau justru lebih rendah, atau tidak ada keterhubungannya. Visualisasi yang biasa digunakan untuk tujuan ini adalah scatter-plot.

## Quiz
Histogram biasanya digunakan untuk tujuan ...
* Komposisi
* Komparasi
* Relasi
* **Distribusi**

## Quiz
Jika ada tiga atau lebih variabel yang akan digunakan untuk menyajikan suatu data ke dalam grafik agar dapat digambarkan relasinya, jenis grafik manakah yang akan digunakan?
* Scatter plot
* Stacked bar chart
* Waterfall chart
* **Scatter plot with bubble size**

## Quiz
Untuk kasus perubahan volume penjualan tiap minggunya dalam satu tahun dengan telah berhasilnya beberapa produk dijual, grafik manakah yang cocok digunakan untuk memvisualisasikan data demikian?
* Pie chart
* Stacked area chart
* **Line chart**
* Tree chart

## Quiz
Untuk kasus perubahan volume penjualan tiap minggunya dalam satu tahun, dan ingin dilihat komposisi untuk masing-masing segment, grafik manakah yang cocok digunakan untuk memvisualisasikan data demikian?
* Pie chart
* **Stacked area chart**
* Line chart
* Tree chart

# 2. Membuat Multi-line Chart dan Kustomisasi Lanjutan

## Membuat Multi-Line Chart
“Satu lagi, Untuk pekerjaan ini, kamu akan dibantu Senja karena perlu berkomunikasi langsung dengan kepala cabang.”

“Oke, Ndra. Aku breakdown datanya berdasarkan dimensi yah, misalnya berdasarkan brand atau province. Nanti akan terlihat bagian mana yang paling berperan dalam kenaikan GMV ini,” jawabku mantap sambil mulai menyusun kodenya.

Kode untuk membaca dataset dan penambahan kolom baru dataset telah diberikan.

![DQ-10-02-01](https://user-images.githubusercontent.com/111625355/185814314-0c1018a7-a660-45b3-abb8-2b3bdbdd7033.png)

[DQ-10-02-01](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-10-02-01)

Setelah mengetikkan baris-baris perintah, diperoleh output grafik multi-line chart seperti berikut:

![DQ-10-02-00](https://user-images.githubusercontent.com/111625355/185734363-0bc701c6-592d-44b6-bd42-d62471b3160d.png)

## Kustomisasi Legend
“Kalau saya lihat, kita punya komponen baru ya di sini, namanya legend. Berhubung brand-nya ada banyak, dan default-nya di tengah makanya jadi menutupi grafiknya. Solusinya adalah kita pakai function khusus ya,” ujar Senja memberi masukan terhadap hasil kerjaku. Senangnya
Senja masih bersedia membantuku lagi.

Atur komponen legend menggunakan function plt.legend() seperti yang ditunjukkan oleh potongan kode berikut ini:

`plt.legend(loc='right', bbox_to_anchor=(1.6, 0.5), shadow=True, ncol=2)`

Beberapa parameter yang bisa ditambahkan untuk legend:

1. loc: untuk menentukan posisi legend, berikut beberapa lokasi legend yang bisa didefinisikan:
* 'upper left', 'upper right', 'lower left', 'lower right':legend diletakkan di pojok dari axes (atas kiri, atas kanan, bawah kiri, atas kiri)
* 'upper center', 'lower center', 'center left', 'center right': legend diletakkan di tepi axes (atas tengah, bawah tengah, tengah kiri, tengah kanan)
* 'center': legend diletakkan di tengah-tengah axes
* 'best': matplotlib akan memilih satu dari sekian kemungkinan lokasi legend di atas yang paling tidak overlap dengan isi grafik
2. bbox_to_anchor: biasanya digunakan untuk adjust lokasi dari legend. Bisa berisi 2 angka yang menunjukkan koordinat x dan y (misal (1.6,0.5) berarti geser 1.6 ke kanan dan 0.5 ke atas). Bisa juga berisi 4 angka, angka ketiga dan keempat menyatakan width (lebar) dan height (tinggi) dari legend.
3. shadow: jika diisi True, maka kotak legend akan memiliki bayangan.
4. ncol: jumlah kolom dari isi legend, default-nya adalah 1
5. fontsize: ukuran huruf pada legend
6. title: memberikan judul pada legend
7. title_fontsize: ukuran huruf pada judul legend

[Code: DQ-10-02-02](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-10-02-02)

Dengan menjalankan keseluruhan kode di code editor, selanjutkan akan diperoleh tampilan grafik multi-line chart yang telah dikustomisasi legend-nya

![DQ-10-02-02](https://user-images.githubusercontent.com/111625355/185814457-f26e293b-ae35-4182-b1d5-648b5e43738c.png)

## Quiz
Mana yang bukan nilai parameter loc yang benar untuk legend?
* center
* best
* **inside**
* lower right

## Kustomisasi Colormap
“Kalau sudah di breakdown by brand seperti ini terlihat ya trend sepanjang Oktober-Desember 2019 ini mirip semua. Jadi kemungkinan tidak ada faktor dari brand yang membuat GMV kita naik. Aksara, coba perlihatkan data breakdown by province” perintah Senja sambil menunjuk layar laptopku.

Kalau tidak pernah dibimbing Senja sebelumnya, aku mungkin akan berpikir Senja tipe yang perfeksionis sekali. Tapi aku tahu ini sudah jadi kebiasaannya untuk lebih teliti. Caranya justru membuat hasil kerjaku lebih maksimal.

“Siap!” Aku pun segera mengganti brand menjadi province. Sekaligus buat legend-nya di bawah dengan judulnya dengan detail seperti ini:

![DQ-10-02-03](https://user-images.githubusercontent.com/111625355/185814511-eee571df-b96b-4756-bc42-02fd62362998.png)

[Code: DQ-10-02-03](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-10-02-03)

Dengan menjalankan kode yang telah dibuat, diperoleh tampilan grafik multi-line chart yang baru seperti yang ditunjukkan berikut ini:

![DQ-10-02-04](https://user-images.githubusercontent.com/111625355/185814518-472ad6af-0fda-41b3-9603-c14fdbb21da2.png)

## Membuat Line Chart GMV Breakdown by Top Provinces

“Oke, sudah terlihat cukup jelas jika kenaikan GMW disebabkan oleh provinsi. Berhubung kita fokusnya ke provinsi-provinsi yang GMV-nya besar, kalau begitu kita highlight untuk top 5 provinsi saja, yang lainnya kita gabungkan menjadi ‘other’,” ujar Senja menyimpulkan.

Aku berusaha membantu dengan segera mengecek lima provinsi dengan GMV tertinggi terlebih dulu:

![DQ-10-02-05](https://user-images.githubusercontent.com/111625355/185814642-bc0ad958-290a-454a-b019-7403ba576a04.png)

dengan output dari statement pada baris ke-7 berupa:

![DQ-10-02-06](https://user-images.githubusercontent.com/111625355/185814647-4f43ece2-02a2-44eb-8e7d-cca07531d87f.png)

Setelah itu, membuat kolom baru, misalnya ‘province_top’. Seperti sebelumnya, manfaatkan function apply & lambda.

![DQ-10-02-07](https://user-images.githubusercontent.com/111625355/185814652-324b9a55-0ffa-4a2f-808e-d8bb87fc08c3.png)

Kemudian, setelah memiliki kolom baru, grafiknya bisa di update. Sebagai catatan, untuk mengubah ukuran figure, juga bisa menggunakan function plt.gcf().set_size_inches yang diletakkan di akhir code, sebelum plt.show(). 

![DQ-10-02-08](https://user-images.githubusercontent.com/111625355/185814663-87310551-245e-44f2-b6e8-4526b35f7e13.png)

[Code: DQ-10-02-04](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-10-02-04)

Hasil grafiknya menjadi seperti ini:

![DQ-10-02-09](https://user-images.githubusercontent.com/111625355/185814676-45382fb9-b97e-49eb-abb2-719d36918e48.png)

## Quiz
Parameter cmap dimasukkan ke dalam function ...
* **plot**
* legend
* unstack
* groupby

## Membuat Anotasi
Setelah mengutak-atik anotasi, aku sedikit bingung. “Nja, ini gimana ya?” tanyaku akhirnya. Senja yang sedang duduk di sebelahku memperhatikan kodeku.

“Begini, Aksara. Anotasi itu mirip seperti teks, hanya saja ada suatu titik tertentu yang kita tunjuk untuk diberikan informasi tambahan. Selain itu, kita bisa menambahkan panah melalui anotasi,” jelas Senja sambil mengambil buku catatan dan menulis di sana.

Aku diam memperhatikan:
Untuk membuat annotate, gunakan function plt.annotate. Parameter pertama adalah isi teksnya, dan parameter kedua adalah koordinat dari point yang dianotasi.

Selain itu ada beberapa parameter untuk anotasi yang bisa ditambahkan:

1. xytext: Koordinat dari teks. Jika tidak diisi,maka teks akan diletakkan di koordinat point yang dianotasi (parameter kedua)
2. arrowprops:Konfigurasi dari panah yang ditambahkan di anotasi, berupa dictionary. Beberapa hal yang bisa diset:
* arrowstyle: menentukan bentuk dari panah penunjuk. Isinya bisa berupa bentuk seperti '->', '-|>', '<->', '-[', dsb. Bisa juga berupa tulisan seperti 'fancy', 'simple', 'wedge', etc.
* connectionstyle: menentukan bentuk dari garis panahnya. Ada beberapa nilai yang bisa digunakan, misalnya 'arc' dan 'arc3' yang berupa garis lurus, 'angle' untuk garis berbelok siku, 'angle3' untuk garis berbelok lengkung, atau 'bar' untuk berbelok siku dua kali.
* color: menentukan warna dari panah
 
Berikut adalah kode yang digunakan untuk menganotasi multi-line chart dari 5 provinsi dengan GMV tertinggi:
<img width="430" alt="DQ-10-02-10" src="https://user-images.githubusercontent.com/111625355/185814769-cb2690ed-32e7-4954-8e63-e48e76dbdd84.png">

[Code: DQ-10-02-05](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-10-02-05)

Setelah menuliskan kedua perintah anotasi di atas di code editor, jalankanlah kode program tersebut dan kemudian akan diperoleh tampilan grafik seperti berikut ini:

![DQ-10-02-11](https://user-images.githubusercontent.com/111625355/185814782-0fc376c3-6b9b-4668-ba1b-6b03cbfb2840.png)

# 3. Membuat Pie-Chart dan Bar-Chart

Membuat Subset Data
“Sudah aku sampaikan ke kepala cabang. Ini insight yang menarik menurut beliau. Ada rikues kalau provinsi ‘other’ ini, kita analisis lagi di lain waktu saja dan fokuskan untuk analisis behavior transaksi di DKI Jakarta pada bulan Oktober-Desember 2019 ini, karena trend-nya mirip dengan overall GMV. Kita fokuskan ke sana ya,” pinta Senja.

“Oke, aku coba cek dulu perbandingan GMV di kota-kota di DKI Jakarta itu seperti apa,” sahutku segera beraksi.

“Iya, berhubung kita mau fokus ke provinsi DKI Jakarta dan bulan Oktober-Desember 2019, kita filter saja datanya dan disimpan ke dataframe baru", tukas Senja sembari membantu mengarahkan kursorku untuk memberikan contoh menggunakan dataframe dataset_dki_q4.

`dataset_dki_q4 = dataset[(dataset['province']=='DKI Jakarta') & (dataset['order_month'] >= '2019-10')] `

`print(dataset_dki_q4.head())`

[code:DQ-10-03-01](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-10-03-01)

Jika dijalankan, diperoleh tampilan 5 data teratas dari dataset dataset_dki_q4

![DQ-10-03-01](https://user-images.githubusercontent.com/111625355/185814904-0198c027-af32-43eb-84e1-39d984ab97a2.png)

## Membuat Pie Chart
“Ini nanti dibuat pie chart-nya juga ya, Aksara. Aku jelaskan sebentar caranya.  Kita perlu membuat dulu dataframe agregat,.” Aku selalu suka mendengar penjelasan Senja karena ia selalu berusaha memaparkan langkah per langkah. Berikut cara yang dipaparkan Senja padaku:

Misalnya gmv_per_city_dki_q4, masukkan datanya ke function plt.pie().

Beberapa parameter yang bisa dimodifikasi:
* labels: array yang berisikan label/tulisan yang ditunjukkan untuk masing-masing bagian pie.
* colors: array yang berisikan warna untuk masing-masing bagian pie.
* autopct: format untuk nilai persentase yang ditampilkan, bisa berupa string atau function.
* shadow: jika diisi True, maka ada bayangan untuk pie chart-nya. Default-nya adalah False.
* radius: jari-jari dari pie-chart.
 
Perhatikan kode berikut:

![DQ-10-03-02](https://user-images.githubusercontent.com/111625355/185815027-f02a746f-f776-4ae3-8084-55f3ed5916d5.png)

[DQ-10-03-02](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-10-03-02)
 
Jika telah selesai dituliskan ke code editor dengan benar dan dijalankan dengan , maka diperoleh tampilan grafik pie-chart seperti berikut:

![DQ-10-03-03](https://user-images.githubusercontent.com/111625355/185815029-16d2d99b-9984-45fa-83dd-ce209289948d.png)


## Membuat Bar Chart
“Selain menggunakan pie chart, kita bisa pakai bar chart, tidak Nja?”

Kulihat matanya berbinar mendengar pertanyaanku. Senja mengangguk cepat dan menjawab, “Alternatif lain untuk membandingkan GMV tiap kota adalah dengan barchart. Saya lebih menyukai visualisasi ini karena lebih mudah terlihat perbandingan antar kota.”

Syntax dalam praktik membuat bar chart mirip dengan line chart, tentukan nilai untuk sumbu-x dan sumbu-y, lalu tambahkan parameter kind='bar' seperti berikut ini:

![DQ-10-03-04](https://user-images.githubusercontent.com/111625355/185815175-2eed86cb-f208-488b-92e7-b7249a4f5a4a.png)

[DQ-10-03-03](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-10-03-03)

Setelah menuliskan kode di atas dengan benar dan dijalankan dengan  dapat dipeoleh grafik bar-chart seperti berikut ini:

![DQ-10-03-05](https://user-images.githubusercontent.com/111625355/185815179-de038473-f425-4e7a-93ca-cace580f49ea.png)

Perhatikan di sini juga ditambahkan parameter rotation di plt.xtick() untuk memutar label di sumbu-x.

Sebagai catatan, jika ingin barchart-nya horizontal, maka bisa mengganti parameternya menjadi kind='barh', dengan tentu saja tidak lupa juga harus menyesuaikan sumbu x dan y-nya.


## Membuat Multi-Bar Chart
“Aksara, dari grafik ini, kelihatannya Jakarta Selatan dan Jakarta Pusat lumayan mendominasi GMV. Tapi apakah ini konsisten di setiap bulan? Bisa tolong tampilkan?”

“Bisa, Nja. Bentar yah, ini aku buatkan dulu multi-barchart untuk analisisnya,” ujarku.

Ini kode yang kutuliskan untuk membuat multi-barchart:

![DQ-10-03-06](https://user-images.githubusercontent.com/111625355/185815305-8fd76068-3fc3-47b8-ae92-83850ab14b9d.png)

[DQ-10-03-04](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-10-03-04) 

Setelah ditulis dengan benar dan dijalankan dengan  diperoleh tampilan multi-bar chart berikut ini:

![DQ-10-03-07](https://user-images.githubusercontent.com/111625355/185815345-41e5979a-706c-4939-beff-6c4b58a11992.png)


## Membuat Stacked Chart
“Ini udah lebih jelas. Sebagai pembanding saja, bagaimana kalau kita ubah multi-bar chart sebelumnya menjadi stacked barchart?”

Aku mengangguk sembari mengubah sedikit kodenya, seperti ini:

![DQ-10-03-08](https://user-images.githubusercontent.com/111625355/185815407-a273282e-7b35-4eae-8e3e-52e81bd998bd.png)

[DQ-10-03-05](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-10-03-05)

“Begini hasinya, Nja,” aku memutar laptopku ke Senja.

![DQ-10-03-09](https://user-images.githubusercontent.com/111625355/185815409-a839af74-cbf2-4a4a-a2e1-abf9ea66ca69.png)

"Dari kedua chart tersebut, kita sama-sama bisa melihat pola bahwa kebanyakan GMV turun dari bulan Oktober ke November, tetapi lalu naik pesat di bulan Desember. Untuk di Jakarta Barat, GMV November justru naik dari Oktober. Sedangkan di Jakarta Selatan, GMV Desember justru lebih kecil daripada GMV Oktober", jelasku. 

"Hmm, padahal Jakarta Selatan adalah penyumbang GMV paling besar ya. Berarti kita harus menyarankan tim bisnis untuk genjot lagi penjualan di sana, agar trend-nya naik kembali, seperti kota-kota lainnya. Akan saya bawa kembali hasil temuan kamu ini ke Andra dan kepala cabang. Terima kasih, Aksara.”

## Quiz
Apa yang harus ditambahkan di code untuk membuat stacked bar chart?
* Parameter kind=’stacked_barchart’ di function plot
* **Parameter kind=’bar’ dan stacked=True di function plot**
* Parameter stacked=’bar’ di function plot
* Function stack() sebelum plot


# 4. Membuat Histogram dan Scatterplot

## Membuat Agregat Data Customer
“Oke, data ini sudah bisa jadi dasar bagi kami untuk membuat kampanye yang meningkatkan transaksi. Kalau dilihat, ini di Jakarta Barat potensinya lagi baik ya. Tiap bulan growth-nya positif,” ujar seorang bapak dari video call di ponsel Senja.

Dari Senja, kuketahui kalau beliau adalah kepala cabang A yang menerima hasil dataku kemarin.

“Bagaimana dengan customer kita di DKI Jakarta? Apakah ada pola-pola menarik, terutama di Q4 2019?” tanya beliau kembali.

“Untuk itu, coba kita lihat dulu summary untuk tiap customer kita ya, Pak,” sahut Senja sembari memberi instruksi padaku.

Aku pun membuat dataframe baru bernama data_per_customer_dki_q4.

![DQ-10-04-01](https://user-images.githubusercontent.com/111625355/185815640-de5b8dcc-2580-415d-9367-b6b3954169bc.png)

[DQ-10-04-01](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-10-04-01)

Jika dijalankan menghasilkan:

![DQ-10-04-02](https://user-images.githubusercontent.com/111625355/185815685-e24e7ece-456f-41dd-895d-9683aed5dec0.png)

Di sini menggunakan function agg untuk melakukan agregasi data. Data agregat per customer yang diambil yaitu jumlah orders (banyaknya unique order_id), total quantity, dan total GMV.

Lalu didapatkan 711 customers yang bertransaksi di DKI Jakarta pada Q4 2020.

Jika diurutkan dari jumlah order terbanyak, bisa dilihat bahwa customer_id 12748 telah melakukan 29 transaksi dengan jumlah quantity mencapai 557, dan GMV lebih dari 175 Juta! Luar biasa ya. Customer-customer seperti ini harus tetap dijaga agar semakin loyal dengan produk. 


## Membuat Histogram - Part 1
“Dari dataframe baru ini kita bisa melihat persebaran datanya sekaligus untuk masing-masing variabel. Jadi, pakai histogram bukan?” tanyaku.

“Iya, langsung dikerjakan saja, Aksara.”

Aku pun menggunakan function plt.hist dan memasukkan variabel yang ingin dicek. Parameter lain yang bisa ditambahkan yaitu:

* bins: jumlah bin (kelompok nilai) yang diinginkan
* range: nilai minimum dan maksimum yang ditampilkan
* orientation: ‘horizontal’ atau ‘vertikal’
* color: warna bar di histogram

Mulai dari variabel orders, dimulai tanpa parameter apapun.

![DQ-10-04-03](https://user-images.githubusercontent.com/111625355/185816040-f10d5592-ccb1-4372-aeb3-1660a2d39ceb.png)

[DQ-10-04-02](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-10-04-02)

tampilan plot untuk histogram pertama:

![DQ-10-04-04](https://user-images.githubusercontent.com/111625355/185816049-16da3314-d8e4-4559-9eea-124f1cb2700d.png)

Terlihat bahwa datanya terlalu berat ke kiri, hampir semua customer hanya bertransaksi kurang dari 10, maka dari itu perlu set range-nya, misalnya hanya dari 1 sampai 5.

![DQ-10-04-05](https://user-images.githubusercontent.com/111625355/185816055-4b171b8f-595c-4032-87db-b99c0f48a088.png)

tampilan plot untuk histogram kedua:

![DQ-10-04-06](https://user-images.githubusercontent.com/111625355/185816060-2e61246c-f233-40f8-ba61-951b176e6180.png)


## Membuat Histogram - Part 2
Kalau seperti ini, aku bisa membuat histogram untuk quantity juga.

Caranya seperti berikut ini:

![DQ-10-04-07](https://user-images.githubusercontent.com/111625355/185816773-a770415a-484f-43fb-9272-dede3e27e502.png)

[DQ-10-04-03](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-10-04-03)

Jika dijalankan dengan  akan menapilkan histogram berupa:

![DQ-10-04-08](https://user-images.githubusercontent.com/111625355/185816778-0aee30fe-0d51-4fcb-8e8c-845f8a15392d.png)


## Membuat Histogram - Part 3
“Aksara, kalau untuk GMV, agak berbeda. Kamu paham maksud saya?” ujar Senja mengingatkan.

Aku mengangguk. Aku harus menormalisasi ticks label di sumbu-x karena angka yang menunjukkan GMV bisa jadi terlalu panjang. Aku menunjukkanya pada Senja:


Jika dijalankan dengan  akan menghasilkan histogram:


Ternyata ketiga variabel tersebut memiliki distribusi yang mirip, grafiknya condong ke kiri.




# 5. Mini Project


