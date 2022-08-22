# 1. Pengenalan Library dalam Python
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



Hasil:



 

Function describe() dengan include="all" akan memberikan summary statistik dari semua kolom. Contoh penggunaannya:



Hasil:




# 2. Exploratory Data Analysis dengan Pandas - Part 1

# 3. Exploratory Data Analysis dengan Pandas - Part 2

# 4. Mini Project