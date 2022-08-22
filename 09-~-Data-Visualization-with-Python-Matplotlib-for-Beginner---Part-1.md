# 1. Pengenalan Matplotlib dan Persiapan Dataset

## Apa dan Kenapa Matplotlib
Dalam menganalisa data, sering kali menggunakan visualisasi data untuk memahami karakteristik maupun trend di dalam data yang dimiliki. 
Salah satu library di python yang biasa digunakan untuk keperluan visualisasi data adalah matplotlib.

Dalam modul ini, akan dijelaskan beberapa hal yang dapat dilakukan dengan matplotlib. Di antaranya:
* Pengolahan dataset (menggunakan library NumPy & Pandas).
* Membuat grafik dasar menggunakan matplotlib.
* Melakukan modifikasi komponen visualisasi, seperti axis, labels, title, dan legend.
* Menyimpan plot visualisasi yang sudah dibuat
 
## Pengenalan Dataset
Berbeda seperti hari-hari sebelumnya, hari ini aku berkesempatan hadir dalam rapat bersama Andra.

“Halo rekan-rekan semua, selamat datang di meeting ini untuk melihat performa bisnis kita. Aksara, tolong perlihatkan isi file raw data penjualan yang saya share tadi. Nanti akan saya jelaskan isinya,” pinta Andra membuka rapat pertama yang kuikuti sejak berada di divisi baru ini.

“Oke. Datanya ada di file 'https://storage.googleapis.com/dqlab-dataset/retail_raw_reduced.csv' ini, sebentar aku buka isinya,” jawabku cepat sembari mengetikkan kode berikut di code editor:

![DQ-09-01-01](https://user-images.githubusercontent.com/111625355/185819241-8598176e-0a84-4d72-948e-1fc2a72e80b7.png)

[DQ-09-01-01](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-09-01-01)

Lalu aku jalankan, data pun tercetak di console:

![DQ-09-01-02](https://user-images.githubusercontent.com/111625355/185819249-fc0ac497-9215-4a9c-b669-f03e46884118.png)

Di sini terlihat bahwa kita punya 5000 baris data, dan terdiri dari 9 kolom.

## Penjelasan Dataset
“Berikut ini tampilan data transaksi supermarket kita sepanjang tahun 2019, lengkap dengan masing-masing penjelasannya untuk tiap kolom. Bisa kita simak bersama untuk pertimbangan strategi kita ke depan,” jelas Andra.

Aku dan teman-teman di ruangan rapat sibuk menyimak penjelasan ini:
* order_id : ID dari order/transaksi, 1 transaksi bisa terdiri dari beberapa produk, tetapi hanya dilakukan oleh 1 customer
* order_date : tanggal terjadinya transaksi
* customer_id : ID dari pembeli, bisa jadi dalam satu hari, 1 customer melakukan transaksi beberapa kali
* city : kota tempat toko terjadinya transaksi
* province : provinsi (berdasarkan city)
* product_id : ID dari suatu product yang dibeli
* brand : brand/merk dari product. Suatu product yang sama pasti memiliki brand yang sama
* quantity : Kuantitas/banyaknya product yang dibeli
* item_price : Harga dari 1 product (dalam Rupiah). Suatu product yang sama, bisa jadi memiliki harga yang berbeda saat dibeli

“Jika penjelasan data barusan sudah dapat dicerna, saya akan menampilkan Gross Merchandise Value atau total uang yang dibayarkan customer. Aksara tolong tampilkan grafiknya pada layar.”

“Oke.” Aku pun beranjak dari tempat duduk dan mengganti dokumen.

## Quiz
Dalam dataset retail_raw.csv, satu order_id pasti hanya memiliki satu …
* product_id
* brand
* **customer_id**
* quantity

## Penambahan Kolom Order Month pada Dataset
Salah satu peserta rapat mengacungkan tangan, serta-merta aku melirik padanya begitu juga Andra, “Emangnya di data kita tadi ada info GMV ya? Gimana mau bikin grafik kalau kolomnya tidak ada?”

Aku mendapati Andra tersenyum sebelum menjawab, “Makanya, sebelum membuat grafiknya, kita pastikan dulu bahwa datanya sudah siap. Kita bisa memanfaatkan library pandas dan numpy untuk mengolah data. Bisa bantu jelaskan, Aksara?”

“Untuk membuat grafik GMV bulanan, bayangan kita tentu adalah sebuah line chart dengan sumbu-x berupa bulan, dan sumbu-y adalah total GMV di bulan tersebut. Pasti bisa,” lanjutku.

Aku tahu kalau aku dan Andra belum punya kolom bulan, baru ada order_date yang merupakan tanggal transaksi. Tapi, tidak masalah. Aku bisa membuat kolom baru order_month dengan kode seperti ini:

![DQ-09-01-03](https://user-images.githubusercontent.com/111625355/185819562-ab317ea8-454f-4d8c-ac4c-a1e96da9d092.png)

 [DQ-09-01-02](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-09-01-02)

Ada beberapa function yang berperan di sini:
* apply & lambda biasa digunakan untuk membuat kolom baru, berdasarkan suatu kolom lain yang sudah ada (misal .apply(lambda x: x*2) berarti setiap input x di dalam kolom, akan diubah menjadi x*2). Dalam hal ini kolom yang sudah ada adalah dataset['order_date'], lalu tiap nilai di dalamnya kita proses agar menjadi month-nya saja
* Function datetime.datetime.strptime digunakan untuk mengubah date/time dalam bentuk string menjadi tipe data datetime.
* Function strftime digunakan untuk mengubah format suatu data bertipe datetime, dalam hal ini diubah menjadi '%Y-%m', yang berarti output-nya adalah waktu dengan bentuk YYYY-MM atau tahun dan bulan saja, tanggalnya sudah tidak ada. 
 
Jika berhasil dijalankan maka akan diperoleh tampilan 5 data teratas sebagai berikut:

![DQ-09-01-04](https://user-images.githubusercontent.com/111625355/185819578-b4c4217c-9d9e-4bff-af18-e78338617de2.png)

## Penambahan Kolom GMV pada Dataset
Selanjutnya, bagaimana dengan GMV? Definisikan GMV adalah perkalian setiap entri di kolom item_price dan kolom quantity. Bisa saja menggunakan fungsi apply & lambda seperti tadi, tetapi ada cara yang lebih mudah yaitu dengan mengalikan kedua kolom yang disebutkan secara langsung.

Code:

![DQ-09-01-05](https://user-images.githubusercontent.com/111625355/185819859-f170b0a7-1dd9-4492-926d-9f72c0f410b3.png)

[DQ-09-01-03](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-09-01-03)

Jalankan kode di atas melalui tombol maka akan diperoleh hasil berikut di console:

![DQ-09-01-06](https://user-images.githubusercontent.com/111625355/185819872-6ee1db49-1ba6-4d18-a884-6b11a9cdad58.png)

Sekarang isi dataframe menjadi seperti ini, sudah ada kolom order_month dan gmv.

## Quiz
Jika code berikut dijalankan,
`dataset['new_column'] = dataset['item_price'].apply(lambda x: x*2)`
maka akan muncul kolom baru bernama ‘new_column’ yang isinya adalah ...
* Sama dengan nilai item_price
* **Dua kali nilai item_price**
* ‘x*2’
* 0

# 2. Plot Pertama dengan Matplotlib

## Membuat Data Agregat
Hasil rapat tadi mendorong divisiku untuk menampilkan plot grafik data agar lebih nyaman dilihat secara visual. Aku ingin mencoba untuk mengeksekusinya.

“Aksara, seperti yang kamu dengar juga tadi, kita perlu menampilkan datanya dalam bentuk grafik,” ujar Andra seakan tahu isi hatiku.

“Serahkan saja padaku, Ndra! Aku akan coba bikin plot grafiknya,” aku mengajukan diri.

“Baik. Kamu bisa minta tolong Senja dulu untuk menjelaskan jika ada kendala, karena hari ini saya tidak sepenuhnya di kantor.”

“Oke.” Dalam hati aku bersorak girang, sudah kangen sekali dengan Senja! Tapi sebelum itu, aku mencoba untuk mengerjakan sendiri dulu beberapa susunan kode grafiknya menggunakan matplotlib:

`monthly_amount = dataset.groupby('order_month')['gmv'].sum().reset_index()`

`print(monthly_amount)`

[DQ-09-02-01](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-09-02-01)

Dengan menekan tombol run diperoleh output di console sebagai berikut:

![image](https://user-images.githubusercontent.com/111625355/185820618-071510d0-57f5-4aec-b412-a8da183e5746.png)


## Plot Pertama: Membuat Line Chart Trend Pertumbuhan GMV
Selanjutnya mari menggunakan matplotlib. Untuk menggunakan matplotlib, bisa memanggil library-nya seperti ini:

`import matplotlib.pyplot as plt`

Cara standar untuk menggunakan matplotlib yaitu dengan memanggil function plt.plot lalu definisikan nilai di sumbu-x dan sumbu-y. Dalam hal ini, definisikan kolom order_month di sumbu-x (parameter pertama), dan kolom gmv di sumbu-y (parameter kedua). Setelah selesai mendefinisikan komponen chart-nya, lalu panggil plt.show() untuk menampilkan grafiknya.

`plt.plot(monthly_amount['order_month'], monthly_amount['gmv'])`

`plt.show()`

[DQ-09-02-02](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-09-02-02)

Jika berhasil dijalankan dengan menekan  diperoleh tampilan line chart-nya seperti berikut ini:

![DQ-09-01-07](https://user-images.githubusercontent.com/111625355/185822872-f6532f42-d589-4ee5-9c42-a6ff81b00053.png)


## Cara Alternatif: Fungsi .plot() pada pandas Dataframe
Dengan pendekatan lain, dimungkinkan juga melakukan visualisasi dengan matplotlib tanpa membuat variabel baru.

Misalnya dengan code seperti ini:

`import matplotlib.pyplot as plt`


`dataset.groupby(['order_month'])['gmv'].sum().plot()`

`plt.show()`
 
[DQ-09-02-03](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-09-02-03)

Jika dijalankan dengan menekan  akan diperoleh grafik berupa:

![DQ-09-01-08](https://user-images.githubusercontent.com/111625355/185823027-303231fd-543a-44e0-be34-65fcc48dce63.png)

Grafik yang dihasilkan pun serupa kan?

Dengan begini, sudah bisa lihat GMV dari bulan ke bulan. Selesai deh line chart nya :)


## Quiz
Manakah function yang digunakan untuk menampilkan grafik yang dibuat?
* **plt.show()**
* plt.display()
* plt.plot()
* plt.scatter()


## Kesimpulan
Di tengah pengerjaanku, aku mendengar suara celetukan dari Senja. Tampaknya Andra sudah menyampaikan pada Senja kalau hari ini aku ‘dikembalikan’ padanya.

"Sejauh ini lancar, Aksara?” tanya Senja melihatku yang masih asik menulis kode.
“Iya, nyusun kode untuk bisa jadi grafik, seru juga, Nja. Aku ada bikin catatan sih supaya enggak lupa, mau lihat?” Aku menunjukkan catatan singkatku seputar dua cara untuk membuat plot menggunakan matplotlib:

1. Kita dapat menggunakan fungsi plt.plot() dari library matplotlib.pyplot as plt
1. atau dengan menggunakan fungsi .plot() langsung dari variabel dataframe, yaitu dataset pada kasus kita sebelumnya. 
Dengan grafik yang sudah aku buat ini saja, sudah bisa melihat trend dan insight-nya. Untuk analisis cepat, grafik seperti ini terkadang sudah cukup.

Tapi untuk presentasi ke atasan, tentu kita harus membuat grafik yang lebih ‘cantik’.
Aku ingin memodifikasi komponen-komponen di grafik ini.

# 3. Kustomisasi Grafik - Part 1

## Anatomi dari Figure
“Karena saya lihat kamu cukup antusias belajar visualisasi data, saya mau share insight baru, Aksara. Ini tentang kustomisasi grafik. Saya pikir ini akan membantumu mengerjakan grafik dari data hasil rapat tadi.”
Aku menggeser bangku untuk mendekatkan diri ke sebelah Senja agar bisa mendengar lebih jelas.

“Sebelum mulai kustomisasi, ada baiknya kita pahami dulu anatomi dari sebuah Figure di maplotlib. Bisa dilihat sesuai di gambar berikut,” jelas Senja sambil menampilkan layar berisi contoh gambar:

![DQ-09-03-01](https://user-images.githubusercontent.com/111625355/185826118-bc518297-8b00-4130-9038-cbc66b4c46b9.png)

Ada beberapa istilah dan komponen di sebuah plot, nanti akan mempermudah mengingat function apa yang digunakan untuk memodifikasinya.
* Figure adalah keseluruhan visualisasi yang kita plot dalam 1 kali menjalankan code.
* Sedangkan satu plot (yang dibuat saat memanggil .plot() atau .scatter()) disebut Axes. Sebuah Figure bisa terdiri dari beberapa Axes. 
* Setiap Axes biasanya memiliki sumbu-X (X-axis) dan sumbu-Y (Y-axis). Masing-masing sumbu memiliki komponen sebagai berikut:
* Axis Label: Nama dari sumbu yang ditampilkan.
* Tick: Penanda berupa titik/garis kecil yang berjajar di sumbu, sebagai referensi skala nilai.
* Tick Label: Tulisan di tiap tick yang menyatakan nilainya.
* Untuk isi grafiknya sendiri, bisa berupa line (untuk line plot), atau marker (untuk scatter plot), bisa juga bentuk lain seperti bar (untuk bar plot/histogram).
* Aksesoris lain yang bisa ditambahkan, di antaranya Grid untuk mempermudah melihat tick yang sejajar, dan Text untuk memberikan informasi tambahan berbentuk teks di grafik.
 
Memahami komponen-komponen di atas sudah cukup untuk melakukan berbagai visualisasi dengan matplotlib. Untuk anatomi yang lebih lengkap, bisa dilihat di link berikut: https://matplotlib.org/3.1.3/gallery/showcase/anatomy.html.


## Mengubah Figure Size
“Aku sudah cukup paham. Mari kita mulai kustomisasinya. Enaknya mulai dari mana dulu ya, Nja?”
“Saya suka semangat kamu. Bagaimana kalau kita ubah ukuran grafiknya dulu? Soalnya kalau ukuran grafiknya yang diubah belakangan, biasanya banyak komponen lain yang berubah bentuknya,” saran Senja.

Aku sudah bersiap mengetik kode ketika Senja menyela, “Jangan lupa untuk mengubah ukuran grafiknya.  Kamu coba dengan mengubah ukuran figure-nya, Aksara. Caranya, sebelum mulai membuat plot, kita tambahkan kode berikut sebelum melakukan plotting grafik.”

`plt.figure(figsize=(15,5))`

[DQ-09-03-01](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-09-03-01)

Jika keseluruhan kode pada code editor dengan benar ditulis dan dieksekusi, maka diperoleh hasil berupa:

![DQ-09-03-02](https://user-images.githubusercontent.com/111625355/185826790-25354ec0-7755-4316-92ea-1c215998ab20.png)

Dalam contoh ini, ukuran Figure telah diubah agar memiliki panjang 15 inch, dan lebar 5 inch. Sehingga line chart-nya bisa memanjang ke kanan dan lebih mudah dilihat trend-nya.

## Quiz
Untuk mengubah ukuran figure diperlukan keyword argument?
`plt.figure(____________=(15, 5))`
* size
* **figsize**
* fig_size
* enlarge


## Menambahkan Title and Axis Labels
“Kamu juga bisa menambahkan title dan axis labels, Aksara,” tambah Senja sembari menjelaskan bahasa kodenya.
Beberapa hal yang lazim dimodifikasi pada sebuah grafik adalah judul (title) dan label di sumbu-x & sumbu-y (axis labels).

Untuk menambahkannya, tinggal menambah plt.title, plt.xlabel, dan plt.ylabel di code sebelum plt.show(), misalnya seperti ini:

`plt.title('Monthly GMV Year 2019')`

`plt.xlabel('Order Month')`

`plt.ylabel('Total GMV')`

[DQ-09-03-02](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-09-03-02)

Jika dengan benar dituliskan dan dieksekusi melalui  diperoleh output grafik seperti berikut:

![DQ-09-03-03](https://user-images.githubusercontent.com/111625355/185827783-efb6cf35-21f9-413b-8345-e3aa2049d673.png)

Sekarang terlihat bahwa chart ini sudah memiliki judul, dan label teks di kedua sumbunya.


## Kustomisasi Title and Axis Labels
“Itu kan untuk menambahkan, lalu bagaimana caranya untuk kustomisasi, Nja?” tanyaku antusias.
“Kita bisa melakukan berbagai modifikasi dengan menambahkan parameter ke dalam function-nya. Begini yah, saya kasih contoh,” aku paling suka kalau Senja sudah mulai memberi contoh-contoh. Jadi semakin jelas dan mudah dimengerti.

Misalnya, untuk judul/title, parameter yang bisa ditambahkan:
* loc: digunakan untuk menentukan posisi title, misalnya ‘left’ untuk membuat rata kiri, ‘right’ untuk rata kanan, dan ‘center’ untuk meletakkannya di tengah. Jika tidak didefinisikan, maka default-nya title ada di tengah.
* pad: digunakan untuk menambahkan jarak antara judul ke grafik (dalam satuan px), misalnya kita tidak ingin judulnya terlalu menempel dengan grafiknya, jadi kita beri jarak.
* fontsize: digunakan untuk mengganti ukuran font/huruf (dalam satuan px).
* color: digunakan untuk mengganti warna huruf judul. Kita bisa menggunakan warna dasar dengan kata seperti ‘blue’, ‘red’, ‘orange’, dsb. Bisa juga dengan hex string, misalnya '#42DDF5' untuk warna biru muda.

Untuk xlabel dan ylabel, kita bisa mengganti fontsize dan color, tetapi tidak bisa mengganti loc. 

Mari modifikasi judul, xlabel, dan ylabel dengan parameter-parameter di atas, misalnya seperti ini:

`plt.title('Monthly GMV Year 2019', loc='center', pad=20, fontsize=20, color='blue')`

`plt.xlabel('Order Month', fontsize=15)`

`plt.ylabel('Total Amount', fontsize=15)`



Jika dieksekusi kode yang telah selesai dituliskan pada code editor dengan , maka diperoleh output grafik berupa:



 

Bisa dilihat bahwa judulnya sekarang menjadi lebih besar, agak berjarak ke atas, dan berwarna biru. Label di sumbu x maupun y juga menjadi lebih besar dari sebelumnya.


# 4. Kustomisasi Grafik - Part 2

# 5. Mini Project
