# Pengertian List 
List dalam HTML merupakan sekumpulan data atau konten yang berbentuk sekumpulan data. Terdapat 3 jenis list yaitu `ordered list` yang dituliskan dengan element `<ol></ol>` dan `unordered list` yang dituliskan dengan `<ul></ul>` dan `description list` yang dituliskan dengan `<dl></dl>`.

## Unordored List
Pada `unordered list` data akan ditampilkan dengan simbol yang tidak menggambarkan urutan seperti bulatan hitam dan kotak. Untuk menuliskan data atau item dalam unordored list digunakan element `<li></li>`.

Berikut merupakan kode HTML untuk Unordored List : 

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
    <ul> <!--Simbol Default-->  
      <li>SATE</li>
      <li>AYAM GOYENG</li>
      <li>TAHU TEK</li>
    </ul>
    <ul type="square"> <!--Simbol Kotak-->
      <!--Default-->
      <li>SATE</li>
      <li>AYAM GOYENG</li>
      <li>TAHU TEK</li>
    </ul>
    <ul type="circle"> <!--Simbol Lingkaran-->
      <!--Default-->
      <li>SATE</li>
      <li>AYAM GOYENG</li>
      <li>TAHU TEK</li>
    </ul>
  </body>
</html>
``````
Hasil : 

![image](https://user-images.githubusercontent.com/94579033/209413410-e10bc090-7fa9-417c-8ec8-bb6dc4d1225a.png)

Terdapat 3 buat tipe simbol yang dapat digunakan dengan menggunakan atribut `type`.

## Ordered List
Pada `ordered list` data akan ditampilkan dengan simbol terurut seperti `1,a,A,I`. Untuk menuliskan data atau item dalam unordored list digunakan element `<li></li>`. 

Berikut merupakan kode program untuk `ordered list` :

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
    <ol>
      <li>SATU</li>
      <li>DUA</li>
      <li>TIGA</li>
      <li>EMPAT</li>
    </ol>
    <ol type="A">
      <li>SATU</li>
      <li>DUA</li>
      <li>TIGA</li>
      <li>EMPAT</li>
    </ol>
    <ol type="I">
      <li>SATU</li>
      <li>DUA</li>
      <li>TIGA</li>
      <li>EMPAT</li>
    </ol>
    <ol type="i">
      <li>SATU</li>
      <li>DUA</li>
      <li>TIGA</li>
      <li>EMPAT</li>
    </ol>
    <ol type="a">
      <li>SATU</li>
      <li>DUA</li>
      <li>TIGA</li>
      <li>EMPAT</li>
    </ol>
  </body>
</html>
``````

Hasil : 

![image](https://user-images.githubusercontent.com/94579033/209413641-128d528d-01f0-4370-ad69-1b02684fdde0.png)

Juga terdapat beberapa jenis simbol pada ordered list yang dapat diatur menggunaan atribut `type`.

##Description List
Pada `Description List` seperti namanya list ini akan mendetailkan sesuatu menjadi beberapa item. untuk description list menggunakan `<dt></dt>` untuk header dan `<dl><dl>` untuk item.

Berikut merupakan kode HTML untuk `description list`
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
    <dl>
      <dt>Makanan Terenak Didunia :</dt>
      <dd>1. SATE</dd>
      <dd>2. SATE LAGI</dd>
      <dd>3. YA SATE LAGI</dd>
    </dl>
  </body>
</html>
``````

Hasil : 

![image](https://user-images.githubusercontent.com/94579033/209414033-5f1e85e1-30c8-4a08-8892-49c8ba1ebecb.png)

## Nested List
Kita dapat menambahkan list lain di dalam suatu list. List lain yang dapat ditambahkan tidak terbatas pada jenis yang sama. Contoh kode HTML dari `Nested List` adalah sebagai berikut : 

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
    <ul>
      <li>
        MAKANAN TERENAK DI DUNIA :
        <ol>
          <li>SATE AYAM</li>
          <li>SATE KAMBING</li>
          <li>AYAM GORENG</li>
        </ol>
      </li>
    </ul>
    <ol>
      <li>
        WAIFU TERBAIK ABAD INI :
        <ul>
          <li>RYO</li>
          <li>KATO MEGUMI</li>
          <li>BOCHI</li>
        </ul>
      </li>
      <li>
        WAIFU AMPAS ABAD INI :
        <ul>
          <li>IZUMI SAGIRI</li>
          <li>SAKURA BEBAN</li>
          <li>GATAU SAPA LAGI</li>
        </ul>
      </li>
    </ol>
  </body>
</html>
``````

Hasil : 

![image](https://user-images.githubusercontent.com/94579033/209416875-eed42610-592f-40d3-b9e7-05ad0d448274.png)

