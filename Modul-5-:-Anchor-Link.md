# Anchor Link pada HTML
Anchor link adalah teks yang berisi sebuah link yang merujuk kepada suatu halaman lain. Secara default anchor link akan ditampilkan dengan teks berwarna biru dengan underline di bawahnya dan ketika diklik maka akan membuka suatu website lain. 

Untuk menggunakan `anchor link` pada HTML, digunakan tag element `<a href=""></a>`. Dapat dilihat terdapat atribut `href` yang digunakan untuk mengisikan tautan yang dirujuk dan diantara tag pembuka dan penutup dituliskan teks anchor link yang akan ditampilkan dalam website. 

Berikut merupakan kode HTML dari Anchor Link : 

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
    <p>Klik tautan ini bosqueee : <a href="#">www.linkbagus.com</a></p>
    
  </body>
</html>
`````` 

Hasil : 

![image](https://user-images.githubusercontent.com/94579033/209414913-9f30c1ac-48a8-4004-9142-7fa93b0dfa12.png)

Selain pada teks, anchor link dapat diselipkan di dalam gambar : 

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
    <p>Klik tautan ini bosqueee : <a href="#">www.linkbagus.com</a></p>
    <p>
      gambar ini bisa diklik loh bosqueee :
      <a href="www.google.com"
        ><img src="./PngItem_1842460.png" alt="link gambar"
      /></a>
    </p>
  </body>
</html>
``````

Hasil : 

![image](https://user-images.githubusercontent.com/94579033/209414975-e522eeb0-301f-4f05-acb3-ebd57755c947.png)

