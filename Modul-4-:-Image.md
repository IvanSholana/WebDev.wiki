# Image dalam HTML
Image atau gambar merupakan salah satu element yang penting dalam sebuah konten website. Hal tersebut dikarenakan gambar dapat menjadi representasi visual dari konten teks yang terdapat di dalam website. Selain itu keberadaan gambar di dalam sebuah website dapat membuat konten di dalam website lebih jelas dan lebih menarik dan menjadi hiasan bagi web. 

Untuk menggunakan gambar atau image di dalam HTML maka digunakan element ` <img src="" alt="">`. Dapat dilihat terdapat 2 atribut di dalam element image yaitu `src` dan `alt`. Atribut `src` atau _source_ digunakan untuk menunjukkan dimana gambar tersebut berada, dapat diisikan link gambar jika gambar tersebut online dan diisikan path dari file gambar. Untuk `alt` atau `alternative text` merupakan atribut untuk menampilkan teks jika gambar tersebut gagal dimuat. 

Berikut merupakan kode program untuk image : 

``````HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>
  <body>
    <h1>Berikut Merupakan Flappy Bird :</h1>
    <img src="./PngItem_1842460.png" alt="flappy bird" />
  </body>
</html>

``````

Hasil : 

![image](https://user-images.githubusercontent.com/94579033/209414264-2747e3ed-c77d-4c24-9885-cc8d4f078435.png)
