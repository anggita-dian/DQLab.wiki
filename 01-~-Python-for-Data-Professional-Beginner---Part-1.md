# 1. Mari Mengenal Python

## Apa dan Kenapa Python – Part 1?

Python adalah bahasa pemrograman yang ditujukan untuk **_general-purpose programming_** dan termasuk dalam kategori **_high-level programming language_**.

Sebagai _general-purpose programming language_, Python digunakan untuk berbagai macam permasalahan seperti: pengembangan aplikasi web ataupun _mobile, data science,_ dll.

Python masuk ke dalam kategori _high-level programming language_ dikarenakan bahasa pemrograman Python yang mudah untuk dibaca dan dituliskan oleh manusia.

Bahasa pemrograman Python diciptakan oleh Guido van Rossum dan pertama kali diperkenalkan pada tahun 1991 sebagai sebuah proyek open-source.

Sifat **open-source** dari Python mengartikan bahwa setiap orang dapat mengembangkan program komputer dengan menggunakan bahasa pemrograman Python baik untuk **tujuan komersil/non-komersil**.

## Apa dan Kenapa Python – Part 2?

Bahasa pemrograman Python bersifat _**dynamically typed**_ (Python akan secara otomatis mengubah masukan dari pengguna) dan mendukung berbagai paradigma pemrograman baik pemrograman secara **prosedural**, berbasis objek _**(Object-Oriented),**_ ataupun **fungsional**.

Selain alasan di atas terdapat beberapa alasan lain untuk menggunakan bahasa pemrograman Python:
1. Python dikembangkan untuk bersifat extendible yang mengartikan bahwa Python dapat dikembangkan untuk berbagai macam tugas baik untuk pembuatan aplikasi web ataupun desktop, proses analisis data, dll.
2. Python memiliki komunitas yang besar yang secara aktif berkontribusi untuk menyediakan berbagai macam fungsionalitas (third-party libraries). Third-party libraries yang tersedia dalam bahasa pemrograman Python memungkinkan para pengembang untuk dapat fokus menyelesaikan permasalahan yang ada. Per Januari 2020, terdapat 214,922 modul third-party yang dapat kita gunakan secara cuma-cuma.
3. Python terintegrasi dengan baik dengan berbagai macam bahasa pemrograman dan layanan enterprise. Untuk bagian-bagian yang melibatkan sumber daya komputasi yang besar, pengembang dapat menggunakan fungsionalitas dalam bahasa pemrograman lainnya yang bersifat low-level yang telah dikemas ke dalam fungsionalitas Python.

## Quiz
Bahasa pemrograman Python, termasuk salah satu bahasa pemrograman yang mudah dimengerti dan dibaca oleh manusia, hal ini membuat Python dapat disebut sebagai:
* User-centric programming language
* **High-level programming language**
* Medium-level programming language
* Advance programming language
* Functional programming language

## Quiz
Python diciptakan oleh … pada tahun …
* Robert Kowalski, 1972
* Dennis Ritchie, 1993
* Rasmus Lerdof, 1994
* **Guido van Rossum, 1991**
* James Gosling, 1995

## Program Pertama "Hello Word"
Setelah memahami teori-teori fundamental terkait dengan "Apa dan Mengapa Python?" aku diminta membuat sebuah program sederhana dengan Python. Fungsi Python yang akan pertama kali aku pelajari adalah fungsi print(). Dengan fungsi print(), aku dapat menampilkan pesan ke layar pengguna.

### Tugas
menampilkan pesan “Hello World!” pada layar menggunakan fungsi print()

`print ("Hello World!")`

## Program Pertamaku
Keren! Aku baru tahu kalau Python memiliki fungsi print() yang berguna untuk menampilkan pesan ke layar pengguna.

### Tugas
Sekarang aku diberikan tugas dari Senja untuk menampilkan kalimat “Halo Dunia” dan “Riset Bahasa Python” menggunakan fungsi print().

`print("Halo Dunia")`

`print("Riset Bahasa Python")`

## Struktur Program Python - Part1
Setelah berhasil membuat program sederhana menggunakan Python, aku diminta Senja untuk belajar struktur dari sebuah program Python. Dari situ aku paham sebuah program Python pada umumnya terdiri dari:

1. Statements: Instruksi yang diberikan secara baris per baris untuk dijalankan oleh mesin. Contoh: 

`print("Belajar Python menyenangkan")`

`print("Halo Dunia")`

`print("Hello World!")`

2. Variables: Lokasi penyimpanan yang dapat digunakan untuk menampung sebuah data atau informasi. Contoh: aku mempunyai variabel yang bernama bilangan1, bilangan2, dan kalimat1

`bilangan1 = 5`

`bilangan2 = 10`

3. Literals: Simbol-simbol yang dapat kita gunakan untuk mengisi suatu variabel. Pada kode yang telah dicontohkan di atas, angka 5 dan 10 serta 'Belajar Bahasa Python' disebut sebagai literal.

4. Operators: Simbol-simbol yang dapat digunakan untuk mengubah nilai dari satu variabel dengan melibatkan satu atau lebih variabel dan literal. Contoh: Tanda + merupakan salah satu contoh operator. Dengan menggunakan tanda +, aku berhasil menambahkan isi dari bilangan1 dan bilangan2!.

`print(bilangan1 + bilangan2)`

Adapun operator yang lain selain operator + adalah sebagai berikut.
1. Operator - yang berfungsi sebagai operator pengurangan,
2. Operator * yang berfungsi sebagai operator perkalian, dan
3. Operator ** untuk pemangkatan

## Tugas Peraktek
Aku diminta untuk mencoba mempraktekkan tutorial yang diajarkan untuk memahami struktur bahasa pemrograman Python. Ketik Syntax berikut pada Live Code Editor:

`# Statement`

`print("Belajar Python menyenangkan")`

`print("Halo Dunia")`

`print("Hello World!")`

`# Variables & Literals`

`bilangan1 = 5`

`bilangan2 = 10`

`kalimat1 = "Belajar Bahasa Python"`

`# Operators`

`print(bilangan1 + bilangan2)`

## Tugas Peraktek
Tantangan belum berakhir. Aku diminta untuk membuat program pengurangan sederhana dengan Python. Deklarasi variable bilangan1 dengan 20, dan bilangan2 dengan 10 dan tampilkan hasil pengurangan bilangan1 & bilangan 2

`bilangan1 = 20`

`bilangan2 = 10`

`print(bilangan1 - bilangan2)`

## Tugas Peraktek
Aku diminta menghitung harga_setelah_potongan dan harga_final. harga_final diperoleh dengan mengalikan harga_setelah_potongan dengan angka 1.1 karena PPN sebesar 10% (100% + 10% = 110% atau 1.1)
Aku menggunakan variabel harga_asli dengan nilai 20000 dan variabel potongan dengan nilai 2000.

`harga_asli = 20000`

`potongan = 2000`

`harga_setelah_potongan = harga_asli - potongan`

`harga_final = harga_setelah_potongan *1.1`

`print(harga_final)`

## Struktur Program Python - Part2
Setelah mengerjakan tugas yang diberikan Senja, aku kembali lanjut belajar. Berikut adalah hal-hal baru yang aku pelajari mengenai Python:

1. Reserved Words: Kumpulan kata-kata yang memiliki makna khusus dalam bahasa pemrograman Python. Kata False, return, dan for merupakan contoh dari reserved words. Catatan: Ternyata, aku tidak dapat mendeklarasikan variabel dengan menggunakan sebuah reserved word!
2. Whitespace: Pada bahasa Python, spasi dan **tab **memiliki makna khusus untuk menandai serangkaian blok dalam kode Python. Hal ini akan dijelaskan secara lebih lanjut pada bagian struktur pemilihan dan struktur pengulangan pada bahasa Python.
3. Comments: Comments merupakan sekumpulan teks yang dituliskan di dalam sebuah program yang tidak akan mempengaruhi hasil dari sebuah program. Walaupun tidak mempengaruhi hasil program, comments merupakan salah satu komponen yang penting dalam pengembangan program. Hal tersebut dikarenakan comments dapat diselipkan di antara sekumpulan statements yang telah dituliskan, untuk berkomunikasi dengan rekan programmer lainnya dalam satu tim.

Terdapat dua jenis comments di dalam Python, yaitu:

a. single line comment (comments dalam satu baris) seperti pada contoh berikut:

![](https://user-images.githubusercontent.com/36031213/162882211-1fc882d2-b2c9-49d0-9425-0579209bc455.png)

b. multi line comment (comments dalam beberapa baris) yang dapat dituliskan seperti pada contoh berikut:

![](https://user-images.githubusercontent.com/36031213/162882242-78d1cb49-99ac-4a9c-be4b-7ec3f598459e.png)

## Quiz
Dari pilihan-pilihan di bawah ini, manakah yang bukan merupakan struktur dari sebuah program Python:
* Reserved Words
* Whitespace
* Variables
* Operators
* **Pointers**

## Quiz
Dalam bahasa pemrograman Python, … berfungsi untuk memberikan nilai dari sebuah variabel.
* Whitespace
* Operators
* **Literals**
* Pointers
* Assignment


# 2. Python Variables & Data Types
## Python Variabel
Setelah mengetahui konsep sederhana dari sebuah variabel, aku diminta mencoba mendeklarasikan beberapa variabel dalam bentuk teks ataupun bilangan dan melakukan operasi yang melibatkan sekumpulan variabel.

Pada bagian ini, aku akan mengkaji variabel dan tipe data secara lebih detail. Pada pertemuan sebelumnya aku berhasil mendeklarasikan variabel dengan menggunakan ekspresi seperti:

![](https://user-images.githubusercontent.com/36031213/162882939-7bb17375-7842-4dfa-ac57-a8c2af824578.png)

Tips: Dalam mendeklarasikan sebuah variabel, berilah nama yang mewakili isi dari variabel tersebut. Sebagai contoh :

![](https://user-images.githubusercontent.com/36031213/162882993-10c650be-d0e0-4e1c-9c51-9774430b873b.png)

## Aturan Penamaan Python Variabel
Penamaan suatu variabel pada python dapat dikatakan valid selama memenuhi aturan-aturan berikut:

1. Nama dari sebuah variabel harus dimulai dengan huruf (a-z, A-Z) atau karakter garis bawah underscore (_) dan tidak dapat dimulai dengan angka (0-9).
2. Variabel hanya boleh mengandung karakter alfabet, bilangan dan underscore (a-z, A-Z, 0-9, _)
3. Variabel bersifat case-sensitive yang mengartikan bahwa variabel TINGGI, tinggi, dan Tinggi merujuk pada tiga variabel berbeda.

Selain dapat mendeklarasikan nilai dari suatu variabel secara baris per baris, aku juga dapat mendeklarasikan beberapa variabel dalam satu baris dengan menggunakan ekspresi seperti:

![](https://user-images.githubusercontent.com/36031213/162883310-400e8848-644b-4280-9eab-acb29f6db177.png)

## Quiz
Temukan satu contoh pendeklarasian variabel yang tidak valid dari lima pilihan berikut. 
* x = 10
* x, y, z = True, 1, 4.0
* x, y, z = 3, 3.0, True
* **2x = 80**
* x, y, z = False, True, True

## Quiz
Temukan salah satu nama variabel yang tidak valid dari lima pilihan berikut :
* _TinggiBadan
* 1unit
* tinggi_badan
* tinggi__badan
* **Tinggi-badan**

## Tipe Data Dasar : Null, Boolean, Numeric dan Text
1. Null Type: Tipe data null dalam Python digunakan untuk menyimpan nilai kosong atau tidak ada yang dinyatakan dengan None.
2. Boolean Type: Tipe data boolean atau bool digunakan untuk menyimpan nilai kebenaran (True, False) dari suatu ekspresi logika.
3. Numeric Type: Tipe data yang digunakan untuk menyimpan data berupa angka. Terdapat dua macam tipe data numeric, yaitu int untuk menyimpan bilangan bulat (e.g.: 0, 1, 2, 404, -500, -1000) dan float untuk menyimpan bilangan riil (e.g.: 0.5, 1.01, 2.05, 4.04)
4. Text Type: Pada Python, tipe data string (str) digunakan untuk menyimpan data teks. Tipe data string dimulai dengan tanda kutip (baik kutip satu/ dua) dan diakhir dengan tanda kutip. Contoh: "Teks", "Contoh teks menggunakan Python", dan 'Teks pada Python'

## Quiz
… merupakan sebuah tipe data yang hanya berisikan dua nilai kebenaran. 
* Numeric
* Float
* Integer
* **Boolean**
* Text

## Quiz
Tipe data … merupakan tipe data yang dapat digunakan untuk menampung bilangan berkoma atau bilangan riil. 
* **Float**
* Integer
* Boolean
* Text
* String

## Sequence Type - Part 1
Tipe data ini digunakan untuk menampung sekumpulan data secara terorganisir. Bentuk dari tipe data sequence ini adalah List dan Tuple. Pada part 1 ini, aku akan mempelajari tipe data list terlebih dahulu.

Tipe data list diawali dengan tanda kurung siku buka ( [ ), memisahkan setiap elemen di dalamnya dengan tanda koma ( , ) dan ditutup dengan kurung siku tutup ( ] ). Sebagai contoh:

![](https://user-images.githubusercontent.com/36031213/162884198-01281a99-90ec-42d8-bfcc-dbfcf2658509.png)

Setiap elemen dari list memiliki indeks yang dimulai dari angka 0 dan terus bertambah satu nilainya hingga elemen terakhir dari list. Sebagai contoh:

![](https://user-images.githubusercontent.com/36031213/162884265-621b2b86-f599-4c29-a6d1-74022d220049.png)

Tipe data list bersifat mutable yang berarti setiap elemen di dalam list dapat dirubah nilainya setelah proses pendeklarasian list. Sebagai contoh:

![](https://user-images.githubusercontent.com/36031213/162884314-51470ea7-427e-4b2a-928e-24fccbf77fc6.png)

### Tugas:
Aku diberikan tugas untuk menerapkan variasi tipe data list dengan mengikuti petunjuk yang diberikan Senja. Berikut petunjuknya:

* Petunjuk 1: Input data 1, 'dua', 3, 4.0, 5 ke dalam contoh_list
* Petunjuk 2: Ambil Elemen pertama dari contoh_list untuk menampilkan output 1 menggunakan print statement
* Petunjuk 3: Ambil Elemen ke empat dari contoh_list untuk menampilkan output 4.0 menggunakan print statement
* Petunjuk 4: Input data 1, 'dua', 3, 4.0, 5 ke dalam contoh_list
* Petunjuk 5: Rubah Elemen keempat dalam contoh_list menjadi 'empat'
* Petunjuk 6: Tampilkan output elemen keempat yang telah dirubah tersebut menggunakan print statement

`contoh_list = [1, 'dua', 3, 4.0, 5]`

`print(contoh_list[0])`

`print(contoh_list[3])`

`contoh_list = [1, 'dua', 3, 4.0, 5]`

`contoh_list[3] = 'empat'`

`print(contoh_list[3])`

## Sequence Type - Part 2
Setelah mempelajari tipe data list, aku mempelajari tipe data tuple. Tipe data tuple juga berfungsi untuk menampung sekumpulan data. Tipe data ini diawali dengan tanda kurung buka ( ( ), memisahkan setiap elemen di dalamnya dengan tanda koma ( , ) dan ditutup dengan tanda kurung tutup ( ) ). Sebagai contoh:

![](https://user-images.githubusercontent.com/36031213/162884916-ff10d346-3bda-4456-88ac-56dcef1fec29.png)

Aturan indeks dan cara mengakses elemen pada sebuah tuple serupa dengan list. Sebagai contoh:

![](https://user-images.githubusercontent.com/36031213/162884954-765baefe-dea1-4190-a1ae-0df426377662.png)

Berbeda dengan tipe data list, tipe data tuple bersifat immutable yang berarti elemen pada tipe data tuple tidak dapat diubah setelah proses pendeklarasiannya.

Pada saat aku mengubah elemen pada tuple seperti pada kode berikut,
![](https://user-images.githubusercontent.com/36031213/162885051-58d0f8a9-552d-4cd5-9358-79bd3f0b98a8.png)

akan menghasilkan error di console, yaitu TypeError

![](https://user-images.githubusercontent.com/36031213/162885124-9ed708dc-eda6-4ac6-a43b-c9f555d219fe.png)

### Tugas:
Sekarang aku diberikan tugas untuk menerapkan variasi tipe data tuple dengan mengikuti petunjuk yang diberikan Senja:

* Petunjuk 1: Input data Januari sampai dengan April ke dalam contoh_tuple
* Petunjuk 2: Ambil Elemen pertama dari contoh_tuple untuk menampilkan output 1 menggunakan print statement
* Petunjuk 3: Input kembali data Januari sampai dengan April ke dalam contoh_tuple
* Petunjuk 4: Rubah Elemen pertama dalam contoh_tuple menjadi 'Desember'

`contoh_tuple = ('Januari','Februari','Maret','April')`

`print(contoh_tuple[0])`

`contoh_tuple = ('Januari','Februari','Maret','April')`

`contoh_tuple[0] = 'Desember'`

![](https://user-images.githubusercontent.com/36031213/162885454-c9a340da-c272-4fd6-b3ac-3180ebda5d3d.png)

## Set Type
Serupa dengan tipe data sequence, tipe data set digunakan untuk menampung sekumpulan data dengan tipe lainnya. Terdapat dua jenis dari tipe data set yaitu, set dan frozenset.

Tipe data set diawali dengan tanda kurung buka kurawal ( { ), memisahkan setiap elemen di dalamnya dengan tanda koma ( , ) dan ditutup dengan tanda kurung tutup ( } ). Namun berbeda dengan tipe data sequence, seperti list, tipe data objek tidak mengizinkan adanya elemen dengan nilai yang sama dan tidak memperdulikan urutan dari elemen. Sebagai contoh:

![](https://user-images.githubusercontent.com/36031213/162885634-3237b74f-2786-4116-bc4e-3278706a85ce.png)

Akan menghasilkan output:

![](https://user-images.githubusercontent.com/36031213/162885691-6c31124e-b667-4cf0-9b30-fbc4b4f748bd.png)

sedangkan pada tipe data set:

![](https://user-images.githubusercontent.com/36031213/162885747-311f3838-1b40-4b15-93c7-a3fec015374b.png)

Akan menghasilkan output :

![](https://user-images.githubusercontent.com/36031213/162885798-c0dcbcc0-b01e-457a-9c92-300b75f4383c.png)

Dari kedua contoh output pada program, dapat terlihat:

1. Berbeda dengan tipe data set, tipe data list memperdulikan urutan dari setiap elemen saat list dideklarasikan.
2. Berbeda dengan list yang mengizinkan adanya duplikasi elemen, tipe data set tidak mengizinkan adanya elemen dengan nilai yang sama di dalamnya.

Keunikan dari kedua tipe data ini tentunya menjadi pengetahuan yang berguna. Dan aku akan mempelajarinya kembali pada bagian struktur kontrol pengulangan!

Bagaimana dengan tipe data frozenset? Tipe data frozenset sebenarnya hanya merupakan set yang bersifat immutable, yang artinya setiap elemen di dalam frozenset tidak dapat diubah setelah proses deklarasinya. Untuk membuat tipe data frozenset, aku dapat merujuk potongan kode di bawah ini:

![](https://user-images.githubusercontent.com/36031213/162886435-8724b49d-3617-42fc-931b-a9101b850f99.png)

### Tugas:
Sekarang aku diberikan tugas untuk menerapkan variasi set dan frozenset oleh Senja:

* Tugas 1:Input data Dewi, Budi, Cici, Linda, Cici kedalam tipe data list dan tampilkan hasilnya
* Tugas 2: Input data Dewi, Budi, Cici, Linda, Cici kedalam tipe data set dan tampilkan hasilnya
* Tugas 3: Input data Dewi, Budi, Cici, Linda, Cici kedalam tipe data frozenset dan tampilkan hasilnya

`contoh_list = ['Dewi','Budi','Cici','Linda','Cici']`

`print(contoh_list)`

`contoh_set = {'Dewi','Budi','Cici','Linda','Cici'}`

`print(contoh_set)`

`contoh_frozen_set = ({'Dewi','Budi','Cici','Linda','Cici'})`

`print(contoh_frozen_set)`

![](https://user-images.githubusercontent.com/36031213/162886548-92e6fa64-3e95-4203-ba58-5dbe1d807add.png)

## Mapping Type
Tipe data mapping dapat digunakan untuk memetakan sebuah nilai ke nilai lainnya. Dalam Python, tipe data mapping disebut dengan istilah dictionary. Tipe data dictionary dapat dideklarasikan dengan diawali oleh tanda kurung buka kurawal ( { ), memisahkan setiap elemen di dalamnya dengan tanda koma ( , ) dan ditutup dengan tanda kurung tutup ( } ). Setiap elemen pada tipe data _dictionary_dideklarasikan dengan format:

`"kunci" : "nilai"`

Hal inilah yang membedakan tipe data mapping dengan tipe data set. Untuk lebih memperjelas tipe data mapping, aku mempelajari potongan kode berikut:

![](https://user-images.githubusercontent.com/36031213/162886820-e2b2ad6b-e9bb-46f8-befb-63330c47ef4e.png)

Potongan kode di atas adalah contoh pendeklarasian dari tipe data dictionary. Kemudian, bagaimana dengan cara mengakses informasi dari tipe data ini?

![](https://user-images.githubusercontent.com/36031213/162886889-559f930c-04b0-4936-af85-67bc6942e983.png)

Dengan mencoba potongan code ini pada live code editor, maka aku akan mendapatkan output:

![](https://user-images.githubusercontent.com/36031213/162886940-c78aedbf-dd08-43a7-9c09-0ccc96b3890e.png)

Untuk mengakses elemen dari sebuah dictionary, aku hanya perlu menspesifikasikan kata kunci yang terdapat dalam dictionary tersebut. 

### Tugas: 
Menggunakan tipe data mapping, aku diminta Senja untuk menampilkan nama & pekerjaan John Doe, seorang Programmer.

> `person = {'nama':'John Doe','pekerjaan':'Programmer'}`
> 
> `print(person['nama'])`
> 
> `print(person['pekerjaan'])`

![](https://user-images.githubusercontent.com/36031213/162887062-1c4f8314-22ae-4643-aff3-9ba43050094a.png)





