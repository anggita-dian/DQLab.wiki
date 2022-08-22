# 1. Pengenalan Library dalam Python
## Pendahuluan
Pagi penuh kejutan! Aku menemukan seseorang dengan rambut bergaya jamur dan bertubuh tambun menempel selembar memo berisi poin-poin materi seputar analisis data di dinding mejaku.

“Pelajari dalam waktu 3 hari” ujarnya singkat lalu pergi. Tantangan datang bertubi-tubi, inikah rasanya lika-liku meraih mimpi? Kutarik napas panjang, aku enggak akan nyerah!

Library pada Python merupakan kumpulan code yang bersifat open-source yang dapat dipanggil ke dalam Python dan digunakan untuk membantu komputasi. Library dasar pada Python yang digunakan untuk analisis data antara lain NumPy, SciPy, Pandas, dan Matplotlib dengan fungsional yang berbeda - beda. Modul ini akan menjabarkan kegunaan masing - masing library beserta contoh kasus penggunaan library tersebut dalam menyelesaikan real - case di dunia kerja.

## Library NumPy
Sejak hari pertama memasuki dunia data, aku sering kali menemukan istilah umum yang punya arti berbeda di bidang data. Contohnya nih, Python ternyata bukan nama jenis ular, tapi bahasa pemrograman. Lalu, sekarang aku menemukan modul pembelajaran seputar “Library dalam Python”! Kupikir sejenis perpustakaan, tapi tentunya bukan. Aku pernah menyampaikan hal ini pada Senja yang justru menertawaiku. 

“Hahaha, dasar Aksara! Tidak apa-apa, perlahan kamu akan terbiasa. Setidaknya kamu jadi belajar hal baru bukan?”

“Betul,” ujarku bersemangat. Aku pun sudah tidak sabar mencari tahu apa itu “Library” versi Python ini. Ah, jadi kangen Senja! Hari ini aku harus belajar sendiri dengan materi-materi baru dari Andra karena memang untuk pembelajaran ini, Andra ahlinya. 

Aku pun mulai membolak-balik halaman modul baru yang kudapat tadi.

Numpy berasal dari kata ‘Numerical Python’, sesuai namanya NumPy berfungsi sebagai library untuk melakukan proses komputasi numerik terutama dalam bentuk array multidimensional (1-Dimensi ataupun 2-Dimensi). Array merupakan kumpulan dari variabel yang memiliki tipe data yang sama. NumPy menyimpan data dalam bentuk arrays.

Bentuk 1D NumPy array dapat diilustrasikan sebagai berikut:

![image](https://user-images.githubusercontent.com/111625355/185853229-cd67ef0a-7095-40dd-ba01-e7afc6c44d48.png)

Bentuk 2D NumPy array dapat diilustrasikan sebagai berikut:

![image](https://user-images.githubusercontent.com/111625355/185853260-aa57246d-0262-4409-a112-901ec8849072.png)

## Library Pandas
Pandas merupakan library yang memudahkan dalam melakukan manipulasi, cleansing maupun analisis struktur data. Dengan menggunakan Pandas, dapat memanfaatkan lima fitur utama dalam pemrosesan dan analisis data, yaitu load, prepare, manipulate, modelling, dan analysis data.

Pandas menggunakan konsep array dari NumPy namun memberikan index kepada array tersebut, sehingga disebut series ataupun data frame. Sehingga bisa dikatakan Pandas menyimpan data dalam dictionary-based NumPy arrays. 1-Dimensi labelled array dinamakan sebagai Series. Sedangkan 2-Dimensi dinamakan sebagai Data Frame.

Bentuk dari series diilustrasikan sebagai berikut:

![image](https://user-images.githubusercontent.com/111625355/185853367-642f7a2e-3c7a-475a-a74f-2206b2a1e8c6.png)

Bentuk dari data frame diilustrasikan sebagai berikut:

![image](https://user-images.githubusercontent.com/111625355/185853400-fdf26a6c-acec-4ecb-8c04-9cb1f266b2cf.png)

## Library SciPy
Scipy dibangun untuk bekerja dengan array NumPy dan menyediakan banyak komputasi numerik yang ramah pengguna dan efisien seperti rutinitas untuk integrasi, diferensiasi dan optimasi numerik.

Baik NumPy maupun SciPy berjalan pada semua operating system, cepat untuk diinstall dan gratis. NumPy dan SciPy mudah digunakan, tetapi cukup kuat untuk diandalkan oleh beberapa data scientist dan researcher terkemuka dunia.

## Library Matplotlib
Matplotlib merupakan library dari Python yang umum digunakan untuk visualisasi data. Matplotlib memiliki kapabilitas untuk membuat visualisasi data 2-dimensional. Contoh visualisasi yang dapat dibuat dengan menggunakan matplotlib diantaranya adalah
1. Line chart
2. Bar chart
3. Pie chart
4. Box plot chart
5. Violin chart
6. Errorbar chart
7. Scatter chart
Jenis-jenis chart lainnya juga dapat dibuat melalui library ini.

##  Quiz
Karyawan A mendapatkan tugas dari karyawan B untuk membuat summary dari hasil dataset penjualan di e-commerce ABC, dimana order dataset tersebut disimpan di CSV file. Namun karyawan A memiliki kesulitan dalam melakukan proses loading dataset tersebut ke dalam Python.
Library dari Python manakah yang dapat direkomendasikan kepada karyawan A?
* NumPy
* **Pandas**
* SciPy
* Matplotlib

## Quiz
Setelah melakukan proses manipulasi data, untuk menyajikan data tersebut, karyawan A butuh membuat beberapa chart terkait distribusi data. Library manakah yang paling cocok digunakan oleh karyawan A?
* NumPy
* Pandas
* SciPy
* **Matplotlib**

## Memanggil library di Python
Sebelum dapat digunakan, library tersebut harus terlebih dahulu dipanggil ke dalam lingkungan Python. Command untuk memanggil library di Python menggunakan syntax (menggunakan huruf kecil):
 
![image](https://user-images.githubusercontent.com/111625355/185853808-691fd76a-9f7e-4b41-9b96-809363a5990a.png)

Alias berfungsi sebagai pengganti nama library, sehingga menghemat komputasi saat function dari library tersebut dipanggil.

Tugas Praktek
Cobalah untuk mengimport library numpy dan pandas menggunakan alias np dan pd masing-masingnya.

Jika dijalankan dengan menekan tombol Run maka akan diperoleh hasil berikut di bagian console:
![image](https://user-images.githubusercontent.com/111625355/185853863-a4e5286e-f816-44a7-944f-e9dea1211ca3.png)


# 2. Exploratory Data Analysis dengan Pandas - Part 1
## Membaca file dari Excel atau CSV sebagai data frame
“Aksara, sudah cukup paham soal Library dalam Python?” sahut Andra tiba-tiba mengagetkanku yang sedang fokus mengerjakan kuis-kuis soal. Sudah kedua kalinya Andra muncul tiba-tiba seperti ini. Berbeda sekali dengan Senja yang biasanya penuh sapaan hangat di awal. 

“Sudah, ini baru mau lanjut ke Exploratory Data Analysis. Ada apa?”

“Nah, pas sekali. Saya sebentar lagi mau pergi rapat dan sebelum itu saya hanya mau memastikan proses pembelajaran kamu ke depan. Jangan lupa kerjakan soal praktiknya karena pasti akan saya review.”

Sudah kuduga, Andra tidak akan duduk di sebelahku dan mengajariku langkah per langkah. Aku harus terbiasa dengan sistem belajar ini. Tetap semangat! Aku mengangguk dan mulai mencerna isi modul bab Exploratory Data Analysis.

Salah satu fungsi Pandas yaitu melakukan load data dari CSV atau Excel file. Syntax yang digunakan untuk melakukan operasi tersebut, yaitu:

![DQ-07-01-01](https://user-images.githubusercontent.com/111625355/185847171-96089fa6-7af6-4bc9-9af0-d331bc0637a9.png)

Nama variabel ([nama_variabel]) dari contoh diatas menunjukkan nama variabel dari dataframe untuk menampung data dari datasets tersebut!

## Tugas Praktek
Cobalah untuk mengimport dataset marketplace ABC dari order.csv dan disimpan ke dalam dataframe bernama order_df.

Notes : untuk dataset diinput dari link berikut "https://storage.googleapis.com/dqlab-dataset/order.csv".

`import pandas as pd`

`order_df = pd.read_csv("order.csv")`

## Inspeksi struktur data frame
Setelah melakukan proses loading dataframe ke dalam Python. Hal selanjutnya sebelum memulai analisis tentunya mengerti struktur dataset tersebut. Sehingga langkah selanjutnya dari pre - analisis biasanya dilakukan untuk:
1. melihat struktur data frame,
2. melihat preview data dari dataframe tersebut, dan
3. membuat summary data sederhana dari dataset.

## Melihat struktur kolom dan baris dari data frame
Hal pertama dalam mengerti struktur dari dataframe adalah informasi mengenai berapa size dari dataframe yang akan digunakan termasuk berapa jumlah kolom dan jumlah baris data frame tersebut.

Dalam kasus ini, aku dapat menggunakan attribute .shape pada suatu dataframe. Syntaxnya dinyatakan dengan:
![image](https://user-images.githubusercontent.com/111625355/185847366-dda0ba7a-f5c2-496c-981f-328a5541ae42.png)

## Tugas Praktek
Cobalah untuk order dataframe dengan menuliskan syntax Python untuk melihat struktur dari order_df dengan menggunakan fungsi shape!

`import pandas as pd`

`order_df = pd.read_csv("https://storage.googleapis.com/dqlab-dataset/order.csv")`

`print(order_df.shape)`

![image](https://user-images.githubusercontent.com/111625355/185847464-d90c4fff-2d79-48ca-9a44-3dbf6412a2a8.png)

## Melihat preview data dari data frame
Selanjutnya, untuk mendapatkan gambaran dari konten dataframe tersebut. Kita dapat menggunakan function head dan tail, dengan syntax:

![DQ-07-01-02](https://user-images.githubusercontent.com/111625355/185847618-1cd1b852-b269-45d6-9dbf-b448f11b5cdf.png)

Jika [jumlah_data] pada function head dan tail dikosongkan maka secara default akan ditampilkan sebanyak 5 (lima) baris saja. Sehingga bisa ditulis sebagai berikut: 

![DQ-07-01-03](https://user-images.githubusercontent.com/111625355/185847632-a089fa1a-002b-49ed-9ed3-762c24a5b28a.png)


## Tugas Praktek
Cobalah untuk check bagaimana contoh data dari dataframe tersebut dengan fungsi head dengan limit 10 baris!

`import pandas as pd`

`order_df = pd.read_csv("https://storage.googleapis.com/dqlab-dataset/order.csv")`

`print(order_df.head(10))`

![image](https://user-images.githubusercontent.com/111625355/185847757-bb6922e3-f999-4941-90b5-37303433d072.png)


## Statistik Deskriptif dari Data Frame - Part 1
Statistik deskriptif atau summary dalam Python - Pandas, dapat diperoleh dengan menggunakan fungsi describe(), yaitu:

![image](https://user-images.githubusercontent.com/111625355/185847932-37eaed8e-176f-49a4-8e00-9ebae8a2056c.png)

Function describe dapat memberikan informasi mengenai nilai rataan, standar deviasi dan IQR (interquartile range).

Ketentuan umum:
Secara umum function describe() akan secara otomatis mengabaikan kolom category dan hanya memberikan summary statistik untuk kolom berjenis numerik.
Kita perlu menambahkan argument bernama include = "all" untuk mendapatkan summary statistik atau statistik deskriptif dari kolom numerik dan karakter.
yaitu

![image](https://user-images.githubusercontent.com/111625355/185847970-7ec83348-79bf-4c7b-a41f-00da7ee34851.png)

**Contoh penggunaan describe() di Pandas!**
Terdapat dataframe Pandas dengan nama nilai_skor_df dengan informasi seperti gambar dibawah:

![image](https://user-images.githubusercontent.com/111625355/185848051-a68f14d1-95d6-4aa0-8304-bb76695352dc.png)

dengan menggunakan fungsi describe pada nilai_skor_df

![image](https://user-images.githubusercontent.com/111625355/185848081-c136cc1b-0e6d-4a01-a617-bccb6f9bc382.png)

menghasilkan

![image](https://user-images.githubusercontent.com/111625355/185848097-ccc827cf-992c-4204-bc5c-74997e974f68.png)


## Statistik Deskriptif dari Data Frame - Part 2
Jika ingin mendapatkan summary statistik dari kolom yang tidak bernilai angka, maka aku dapat menambahkan command include=["object"] pada syntax describe().

![image](https://user-images.githubusercontent.com/111625355/185852040-3528ea77-0048-4632-8bdb-e87d3c624510.png)

Hasil:

![image](https://user-images.githubusercontent.com/111625355/185852105-e0a8dcd7-087f-429a-8794-44769d6be975.png)

Function describe() dengan include="all" akan memberikan summary statistik dari semua kolom. Contoh penggunaannya:

![image](https://user-images.githubusercontent.com/111625355/185852146-dc08f179-0fbc-48aa-9f47-fec72538b8a9.png)

Hasil:

![image](https://user-images.githubusercontent.com/111625355/185852172-219a5f98-0550-4f23-975f-462b1581d456.png)

## Statistik Deskriptif dari Data Frame - Part 3
Selanjutnya, untuk mencari rataan dari suatu data dari dataframe. Aku dapat menggunakan syntax mean, median, dan mode dari Pandas.

![image](https://user-images.githubusercontent.com/111625355/185852258-238882ae-8881-4cac-8700-30d939f84819.png)

Contoh penggunaan:

![image](https://user-images.githubusercontent.com/111625355/185852302-62c41746-d82e-4438-969d-a0dfb3501a23.png)

Memberikan hasil:
> 21.4 # Mean
> 78   # Median

## Tugas Praktek
Waktu sebentar lagi menunjukkan pukul dua belas siang. Sebentar lagi jam makan. Latihan praktik tadi sudah cukup jelas buatku, aku pun mulai membereskan modul dan hendak menutup laptop. Tapi kegiatanku terhenti ketika Andra sudah kembali dari rapatnya dan segera menghampiriku, “Aksara, kamu sempat mengevaluasi performa cabang A bukan?”

“Iya, terakhir aku sedang cek dari sisi dataframe order_df. Sudah mau diminta hasilnya?” Aku melirik ke arah Andra yang sedang mencoret-coret buku catatannya sembari berdiri dari balik meja kerjaku. 

“Bukan, ini ada tambahan quick summary dari segi kuantitas, harga, freight value, dan weight yang dibeli konsumen. Ada juga nih median dari total pembelian konsumen per transaksi. Jadi, bisa sekalian kamu analisis,” ujar Andra sembari merobek halaman buku catatannya dan memberikannya padaku.

“Tolong yah, Aksara. Soalnya sehabis ini saya ada rapat lanjutan lagi di luar kantor, mungkin baru balik sore nanti untuk kita bahas bersama hasilnya.”

“Siap,” jawabku yakin. Ini waktunya aku menunjukkan pada Andra kalau aku bisa!

[DQ-07-02-01](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-07-02-01)

Aku mengambil selotip dan menempelkan catatan dari Andra tadi di samping layar laptop sembari mulai membuat syntaks Phyton di code editor.

![image](https://user-images.githubusercontent.com/111625355/185852676-cd92ac6b-1fe6-4ce0-a571-b4bdc46c75e7.png)


# 3. Exploratory Data Analysis dengan Pandas - Part 2
## Mengenal dan Membuat Distribusi Data dengan Histogram
Tugas tambahan dari Andra tadi sudah kuselesaikan, selagi menunggu Andra kembali. Aku coba lanjut untuk menyimak pembahasan lanjutan mengenai Exploratory Data Analysis terlebih dulu.

Histogram merupakan salah satu cara untuk mengidentifikasi sebaran distribusi dari data. Histogram adalah grafik yang berisi ringkasan dari sebaran (dispersi atau variasi) suatu data. Pada histogram, tidak ada jarak antar batang/bar dari grafik. Hal ini dikarenakan bahwa titik data kelas bisa muncul dimana saja di daerah cakupan grafik. Sedangkan ketinggian bar sesuai dengan frekuensi atau frekuensi relatif jumlah data di kelas. Semakin tinggi bar, semakin tinggi frekuensi data. Semakin rendah bar, semakin rendah frekuensi data.

Syntax umum:

![image](https://user-images.githubusercontent.com/111625355/185854240-19d83cad-adc2-468e-bd19-ccb09deb021e.png)

Beberapa atribut penting dalam histogram pandas:
* bins = jumlah_bins dalam histogram yang akan digunakan. Jika tidak didefinisikan jumlah_bins, maka function akan secara default menentukan jumlah_bins sebanyak 10.
* by = nama kolom di DataFrame untuk di group by. (valuenya berupa nama column di dataframe tersebut).
* alpha = nilai_alpha untuk menentukan opacity dari plot di histogram. (value berupa range 0.0 - 1.0, dimana semakin kecil akan semakin kecil opacity nya)
* figsize = tuple_ukuran_gambar yang digunakan untuk menentukan ukuran dari plot histogram. Contoh: figsize=(10,12)

![image](https://user-images.githubusercontent.com/111625355/185854329-27b08360-c29c-450e-b075-62aed320c655.png)

## Tugas Praktek
Baru saja aku menyimak beberapa halaman isi modul, Andra sudah kembali ke kantor dari rapat lanjutannya. Tampaknya Andra sosok yang begitu sibuk di kantor. Ketika tahu langkahnya berbelok menuju tempatku, aku dengan sigap menyiapkan laptop untuk menunjukkan hasil kerjaku padanya. 

“Pekerjaan tadi sudah selesai, Ndra. Bagaimana?” 

“Udah lebih rapi, ini nanti saya kasih ke kepala cabang untuk pertimbangan performa saat rapat,” ujar Andra cepat. Kulihat ia masih sibuk karena sesekali mengecek notifikasi ponselnya. 

Baru saja aku mau menutup program dan pergi ke pantry, Andra kembali memanggilku, “Satu lagi, Aksara.”

“Ada data tambahan lagi?” tebakku.

“Kamu buatkan price distributionnya juga ya dari pembelian produk di cabang tadi. Saya rasa itu penting untuk diberitahu ke mereka. Bikin saja dalam bentuk histogram price,” saran Andra. 

Aku pun kembali merebahkan diri di bangku dan mengutak-atik dataset order_df dengan jumlah bins=10:

[DQ-07-03-01](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-07-03-01)

![DQ-07-03-01](https://user-images.githubusercontent.com/111625355/185854574-eba28c98-d9e8-4ed7-bd69-b70876adc435.png)

## Standar Deviasi dan Varians pada Pandas
Varians dan standar deviasi juga merupakan suatu ukuran dispersi atau variasi. Standar deviasi merupakan ukuran dispersi yang paling banyak dipakai. Hal ini mungkin karena standar deviasi mempunyai satuan ukuran yang sama dengan satuan ukuran data asalnya. Sedangkan varians memiliki satuan kuadrat dari data asalnya (misalnya cm^2).

Syntax dari standar deviasi dan varians pada Pandas:

![image](https://user-images.githubusercontent.com/111625355/185854665-d5ba92d3-1933-4d9c-9e33-7a6074900169.png)

Contoh penggunaan pada dataframe nilai_skor_df:

![image](https://user-images.githubusercontent.com/111625355/185854717-51be7426-99c2-4c28-b913-7150ab830a35.png)

Hasil:
> 2.701851217
> 152.8

## Tugas Praktek
“Aksara, dapat kabar terbaru dari kepala cabang. Tolong tampilkan data persebaran dari product_weight_gram penjualan cabang tadi ya,” ujar Andra kembali.

Wah, sehari bersama Andra adalah hari penuh pekerjaan beruntun. “Siap, Bos!” candaku. 

“Enggak, hahaha. Sudah tahu bukan caranya bagaimana?” Baru pertama kali aku mendengar Andra tertawa! Kupikir ia tipe yang serius sekali. 

Aku pun menunjukkan layar laptopku yang sedang menggunakan standar deviasi dan variance untuk menganalisis lebar persebaran distribusi tersebut. Andra tersenyum puas melihat pilihanku yang ini.

[DQ-07-03-02](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-07-03-02)

## Menemukan Outliers Menggunakan Pandas
Sebelum menuju ke step by step dalam menemukan outliers, sedikit intermezo dahulu mengenai definisi dari outliers.

Outliers merupakan data observasi yang muncul dengan nilai-nilai ekstrim. Yang dimaksud dengan nilai-nilai ekstrim dalam observasi adalah nilai yang jauh atau beda sama sekali dengan sebagian besar nilai lain dalam kelompoknya.

![image](https://user-images.githubusercontent.com/111625355/185854994-d6fe55e9-a6c8-4378-bd34-3d8f4a4dd87a.png)

Pada umumnya, outliers dapat ditentukan dengan metric IQR (interquartile range).

Rumus dasar dari IQR: Q3 - Q1. Dan data suatu observasi dapat dikatakan outliers jika memenuhi kedua syarat dibawah ini:
* data < Q1 - 1.5 * IQR
* data > Q3 + 1.5 * IQR
 
Syntax di Python:

![image](https://user-images.githubusercontent.com/111625355/185855066-bd799b1d-3a3f-484d-a351-1dc382de0d0d.png)

Contoh case: mengidentifikasi IQR dari dataframe nilai_skor_df

![image](https://user-images.githubusercontent.com/111625355/185855113-7d995a2a-5167-4e13-91fa-590e5a0e92b9.png)

Hasil:

![image](https://user-images.githubusercontent.com/111625355/185855149-b9352db4-bca5-4e20-b5d4-293f4ab6cd7c.png)

Karena saat ini memiliki skor IQR, saatnya untuk menentukan Outliers. Kode di bawah ini akan memberikan output dengan beberapa nilai True atau False. Titik data di mana terdapat False yang berarti nilai-nilai ini valid sedangkan True menunjukkan adanya outliers.

![image](https://user-images.githubusercontent.com/111625355/185855205-db1c8e7f-93ee-4a0a-bcc7-2d2723d75151.png)

menghasilkan

![image](https://user-images.githubusercontent.com/111625355/185855253-45c4cb8d-0038-4564-820e-170c129ec63e.png)


## Tugas Praktek
Setelah mendapatkan persebaran dari dataset order_df ("https://storage.googleapis.com/dqlab-dataset/order.csv") dan siap memberikannya pada Andra, aku terhenti sesaat.

Sepertinya aku perlu  menemukan batas IQR agar bisa menentukan outliers bagi kolom product_weight_gram.

Kalau begitu, hasilnya jadi lebih lengkap. Aku pun kembali mengecek dan mengerjakan kode:

[DQ-07-03-03](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-07-03-03)

![image](https://user-images.githubusercontent.com/111625355/185855378-14e588bb-ac2e-4044-802c-db8e9c3f887a.png)


## Rename Kolom Data Frame
Pada bagian ini, aku belajar cara mengganti nama kolom dataframe menggunakan Pandas. Mengganti nama kolom pada Pandas dapat dilakukan dengan 2 cara:
* Menggunakan nama kolom.
* Menggunakan indeks kolom.
 
1. Rename menggunakan nama kolom
Syntax:

![image](https://user-images.githubusercontent.com/111625355/185855562-bebfe554-02cc-4f4e-88f5-bee9b58b61cd.png)

Contoh penggunaan:

![image](https://user-images.githubusercontent.com/111625355/185855635-5b88ee6d-ecaf-4869-a9d2-959ca32c0763.png)

2. Rename menggunakan indeks kolom
Syntax:

![image](https://user-images.githubusercontent.com/111625355/185855692-893e639b-dcb6-4a9d-84fd-e94a23d4a598.png)

Contoh penggunaan:

![image](https://user-images.githubusercontent.com/111625355/185855749-992ef0f6-109f-4501-94f2-04093793c8a0.png)


## Tugas Praktek
Cobalah untuk mengubah kolom freight_value menjadi shipping_cost dalam data frame order_df, dengan menggunakan fungsi rename().

[DQ-07-03-04](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-07-03-04)

![image](https://user-images.githubusercontent.com/111625355/185856008-d6d6fd3d-74f1-45f2-8f0d-9bb50e9013f3.png)


## .groupby menggunakan Pandas
Kegunaan .groupby adalah mencari summary dari data frame dengan menggunakan aggregate dari kolom tertentu.

Contoh penggunaan:
Diberikan dataset bernama df seperti pada gambar dibawah!

![image](https://user-images.githubusercontent.com/111625355/185856204-121a6b9f-58e9-4027-9068-44cb01bcd81f.png)

Penggunaan groupby:

![image](https://user-images.githubusercontent.com/111625355/185856265-09aaf609-2de5-4c44-8eec-d002749c10f6.png)

Hasil:

![image](https://user-images.githubusercontent.com/111625355/185856307-93445aed-215f-4af5-a697-bb0333a5d863.png)

Penjelasan: komputasi diatas menggunakan kolom ‘Name’ sebagai aggregate dan kemudian menggunakan menghitung mean dari kolom ‘Score’ pada tiap - tiap aggregate tersebut.

Contoh lainnya:

![image](https://user-images.githubusercontent.com/111625355/185856348-e1d181ed-ebab-452a-9771-6bfc602bf6f6.png)

Hasil:

![image](https://user-images.githubusercontent.com/111625355/185856388-72d7791b-ddec-43ff-8f1d-893acefe5420.png)

Penjelasan: komputasi diatas menggunakan kolom ‘Name’ dan ‘Exam’ sebagai aggregate dan kemudian menggunakan menghitung sum dari kolom ‘Score’ pada tiap - tiap aggregate tersebut.

## Tugas Praktek
Cobalah untuk mencari rata rata dari price per payment_type dari dataset order_df ("https://storage.googleapis.com/dqlab-dataset/order.csv")!

[DQ-07-03-05](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-07-03-05)

![image](https://user-images.githubusercontent.com/111625355/185856563-7a135801-ac30-4dd3-a79c-868d2292769d.png)

## Sorting Menggunakan Pandas
Sorting adalah sebuah metode mengurutkan data berdasarkan syarat kolom tertentu dan biasanya digunakan untuk melihat nilai maksimum dan minimum dari dataset. Library Pandas sendiri menyediakan fungsi sorting sebagai fundamental dari exploratory data analysis.

Syntax untuk operasi sorting pada Pandas:

![image](https://user-images.githubusercontent.com/111625355/185856710-c4f8e17a-1c6c-4576-bef0-82add2a213d5.png)

Contoh:
Sorting terhadap dataset nilai_skor_df berdasarkan age!

![image](https://user-images.githubusercontent.com/111625355/185856745-92fe61bf-60f6-40a3-8517-689b2ff1f764.png)

menghasilkan

![image](https://user-images.githubusercontent.com/111625355/185856787-5971a87b-0c04-4947-9df8-ec597645460b.png)

Function tersebut akan secara default mengurutkan secara ascending (dimulai dari nilai terkecil), untuk dapat mengurutkan secara descending (nilai terbesar lebih dahulu), dapat menggunakan properti tambahan:

![image](https://user-images.githubusercontent.com/111625355/185856904-51de854a-a37f-48c8-afa5-259e7648c341.png)

Contoh:
Sorting terhadap dataset nilai_skor_df berdasarkan age dimulai dari umur tertua!

![image](https://user-images.githubusercontent.com/111625355/185856944-e14f9e39-770f-4bb9-a9e1-9c8279e30bb0.png)

menghasilkan

![image](https://user-images.githubusercontent.com/111625355/185856969-1d30934b-87fe-41bb-bfed-c504d03f0cd5.png)

Fungsi sorting di Pandas juga dapat dilakukan menggunakan lebih dari satu kolom sebagai syarat. Contohnya pada skenario di bawah, akan mencoba mengaplikasikan fungsi sorting menggunakan Age dan Score sekaligus:

![image](https://user-images.githubusercontent.com/111625355/185857007-395dd8eb-285b-416c-bc39-6935f7ac0ae9.png)

## Tugas Praktek
Tepat ketika kukira sudah selesai, ternyata masih ada tambahan! Lagi-lagi dari Andra. Aku tampaknya harus lebih terbiasa dengan cara bekerja seperti ini. 
“Aksara, ini sudah menyeluruh dan lengkap. Tambahin satu lagi saja, tolong cari berapa harga maksimum pembelian customer di dataset order_df.”
“Oke.”

Aku mulai mengerjakan rikues dari Andra dengan cara ini:

[DQ-07-03-06](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-07-03-06)

![image](https://user-images.githubusercontent.com/111625355/185857196-fea74b21-d11a-4c31-9bb8-a30766a3ffa2.png)


# 4. Mini Project
## Pendahuluan
Aku sedang menunggu review pekerjaan kemarin sembari membaca artikel-artikel menarik di media online ketika notifikasi email muncul. Dari Andra, dengan kategori pesan “urgent”.

## Tugas dari Andra
Aksara, bisa tolong bantu mengurus beberapa data penjualan dari dataset order.csv? Saya sedang rapat dan bahan ini ditunggu dalam pembahasan cabang supermarket kita. Berikut ya detailnya:
1. Median price yang dibayar customer dari masing-masing metode pembayaran.
2. Tentukan metode pembayaran yang memiliki basket size (rataan median price) terbesar.
3. Ubah freight_value menjadi shipping_cost dan cari shipping_cost termahal dari data penjualan tersebut menggunakan sort.
4. Untuk setiap product_category_name, berapa rata-rata weight produk tersebut dan standar deviasi mana yang terkecil dari weight tersebut,
5. Buat histogram quantity penjualan dari dataset tersebut untuk melihat persebaran quantity penjualan tersebut dengan bins = 5 dan figsize= (4,5)
Khusus poin 4, tolong diperhatikan lebih ya, Aksara karena hasil analisisnya akan digunakan kepala cabang dalam menyusun strategi free ongkir.
Kubalas email itu segera, OK! Hasilnya akan selesai sebelum makan siang ya. You can count on me, hehehe.

Perhatian: Semua string dinyatakan dalam kutipan "...".

[DQ-07-04-01](https://github.com/anggita-dian/DQLab/blob/DQLab/DQ-07-04-01)

![DQ-07-04-01](https://user-images.githubusercontent.com/111625355/185857694-75d63ed5-a0ee-4f3f-a9b9-cae9eb96acaf.png)

## Hasil Belajarku :)
Walau harus lembur, aku cukup puas dengan hasil kerjaku hari ini. Aku memandangi kode final yang sudah selesai kukerjakan. Diam-diam ada perasaan bangga menyelip di benakku! YES!

Tidak terasa, aku telah menyelesaikan modul Exploratory Data Analysis with Python for Beginner. Dari materi-materi yang telah kupelajari dan praktekkan dalam modul ini aku telah mendapatkan pengetahuan (knowledge) dan praktek (skill) untuk:
* Memahami library Pandas, NumPy, dan Matplotlib dari Python
* Mengetahui jenis - jenis tipe data dalam data frame Python
* Mampu membaca datasets dari Excel dan CSV
* Membuat summary data sederhana, mencakup distribusi, varians, dan mendeteksi outliers dari dataset
* Latihan dalam membuat laporan bisnis sederhana menggunakan Python

Semangat!