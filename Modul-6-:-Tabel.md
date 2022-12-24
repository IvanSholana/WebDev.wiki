# Tabel
Tabel merupakan cara merepresetasikan konten dengan cara menempatkan tiap-konten ke dalam sebuah cell atau kotak. Di dalam HTML tabel biasanya digunakan untuk mengatur layout dari website agar terlihat lebih rapi. 

Untuk menggunakan tabel di dalam HTML maka digunakan element `<table></table>` di dalam element tersebut perlu dituliskan element `<tr></tr>` untuk membuat baris tabel, dan `<td></td>` untuk menentukkan jumlah dari cell dalam satu buah baris.

Berikut contoh kode HTML penggunaan tabel : 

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
    <table>
      <tr>
        <td>NAMA LENGKAP</td>
        <td>:</td>
        <td>IVAN SHOLANA</td>
      </tr>
      <tr>
        <td>PEKERJAAN</td>
        <td>:</td>
        <td>PROGRAMMER ZAMAN NOW</td>
      </tr>
      <tr>
        <td>HOBI</td>
        <td>:</td>
        <td>MEMBANTU SESAMA</td>
      </tr>
    </table>
  </body>
</html>
``````

Hasil : 

![image](https://user-images.githubusercontent.com/94579033/209417111-a82be9a8-6a49-427f-af54-5776434367a3.png)

Dapat dilihat penulisan di atas terlihat rapi.

Selain itu di dalam tabel sebenarnya dapat dijabarkan lebih kompleks dengan menggunakan beberapa element untuk memisahkan tiap-tiap bagian tabel. Bagian-bagian tabel itu terdiri dari header, body, dan footer. Untuk menggunakan itu digunakan element `<thead></thead>` untuk header tabel, `<tbody></tbody>` untuk body tabel, dan `<tfoot></tfoot>` untuk footer. Pada header dapat ditambahkan element `<th></th>` untuk mencetak tabal tulisan yang berguna untuk menunjukkan bahwa bagian tersebut merupakan header dari tabel. 

Berikut merupakan contoh kode HTML dari tabel yang lebih kompleks.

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
    <table>
      <thead>
        <tr>
          <th>NAMA LENGKAP</th>
          <th>PROGRAM STUDI</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>IVAN SHOLANA</td>
          <td>INFORMATIKA</td>
        </tr>
        <tr>
          <td>BOCHI GOTOU</td>
          <td>MUSIK</td>
        </tr>
        <tr>
          <td>IVANKA APRLIANTI</td>
          <td>ILMU KEHUTANAN</td>
        </tr>
      </tbody>
      <tfoot></tfoot>
    </table>
  </body>
</html>
``````

Hasil : 

![image](https://user-images.githubusercontent.com/94579033/209417287-4166b629-12d0-44b6-8ee6-6733feddbdb4.png)

##Tabel Sebagai Layout