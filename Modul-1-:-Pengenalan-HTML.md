# Pengertian HTML
HTML atau _Hypertext Markup Languange_ merupakan bahasa markup yang digunakan untuk membangun struktur dari sebuah website. HTML bekerja dengan cara memberitahu web browser bagaimana menyusun dan menampilkan sebuah website. Cara HTML memberitahu web browser adalah melalui element-element yang dimiliki oleh HTML tersebut. Penulisan atau struktur elemen dari HTML dapat dilihat pada gambar di bawah ini : 

![](https://www.petanikode.com/img/html/tag/element.png)

Dapat dilihat dari gambar di atas, sebuah element HTML terdiri dari : 
* Tag, merupakan tanda yang menunjukkan awal dan akhir sebuah element. Tag element dituliskan dalam bentuk tanda `<>` untuk awal element dan `</>` untuk akhir element. 
* Atribut, merupakan properti tambahan yang dimiliki oleh tag. Atribut-atribut tersebut memberikan sifat tambahan dari element dan setiap elemen memiliki 
  atribut yang berbeda-beda.
* Isi Tag / Content, isi tag atau content merupakan konten yang akan ditampilkan di dalam website. Tampilan dari isi konten ditentukan oleh tag name dan 
  atribut dari elemennya. 

Dalam HTML terdapat sebuah template default yang atau struktur template yang harus dituliskan ketika hendak melakukan web programming menggunakan html. Template tersebut disebut dengan `boilerplate`, struktur dari `boilerplate` dapat dilihat pada gamabr di bawah ini : 
``````HTML
<!DOCTYPE html> <!-- Mengingformasikan bahwa HTML yang digunakan adalah HTML versi 5 -->
<html lang="en"> <!-- Mengingformasikan bahwa bahasa dari konten element menggunakan bahasa inggris -->
	<head> <!-- Merupakan bagian yang menyimpan informasi dari website namun tidak ditampilkan di web browser -->
    	<meta charset="UTF-8"> <!-- Menginformasikan versi character yang digunakan -->
        <meta name="viewport" content="width=device-width, initial-scale=1.0"> <!-- Mengatur ukuran dari tampilan awal website pada web browser -->
        <meta http-equiv="X-UA-Compatible" content="ie=edge"> <!-- Memastikan bahwa website compatible dengan internet explore -->
        <title>HTML 5 Boilerplate</title> <!-- Memberikan judul dari website pada tab browser -->
        <link rel="stylesheet" href="style.css"> <!-- Menghubungkan file html dengan file lain -->
	</head>
    <body> <!-- Merupakan awal area dari seluruh content element yang akan ditampilkan di dalam website melalui browser -->
    	<script src="index.js"></script> <!-- Menghubungkan file html dengan file javascript -->
    </body>
</html>
``````