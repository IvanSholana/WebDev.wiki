# Form
Form merupakan element yang digunakan untuk menerima inputan dari user. Element-element untuk menerima inputan ini sangat beragam jenisnya. Untuk melakukan proses input oleh user digunakan tag `<form></form>` yang menandakan bahwa area di dalam tag tersebut merupakan area element-element yang akan melakukan kegiatan input oleh user. 

Untuk melakukan kegiatan input digunakan tag element `<input type="text">` tanpa tag penutup. Dapat dilihat pada tag input tardapat atribut `type`, atribut tersebut yang menentukkan jenis input yang kita ingin pakai. Pada HTML terdapat banyak sekali jenis dari input yang dapat dibedakan berdasarkan value dari atribut `type`. 

Tipe-tipe value atribut type pada element input antara lain : 

|Value Type|Deskripsi|
|----------|---------|
|teks|input berupa teks seperti nama|
|password|input berupa teks tetapi ketika melakukan inputan maka teks akan disensor|
|checkbox|input berupa tanda centang|
|submit|menampilkan button/tombol yang menginputkan perintah mengirimkan data input sebelumnya|
|color|input berupa warna|
|range|input akan berupa sebuah value yang dipilih dengan cara mengklik suatu nilai dari range value yang disediakan|
|date|input berupa tanggal yang jika ditekan maka akan menampilkan kalender untuk memilih tanggal|
|radio|input merupakan sebuah pilihan dari beberapa pilihan, contoh jenis kelamin|

Berikut contoh kode HTML penggunaan beberapa jenis input : 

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
    <form>
      <table>
        <tr>
          <td><label for="inputNama">Masukkan Nama </label></td>
          <td>:</td>
          <td><input type="text" id="inputNama" /></td>
        </tr>
        <td> <label for="inputPasword">Masukkan Password </label></td>
          <td> : </td>
          <td><input type="password" id="inputPasword" /></td>
        </tr>
        <tr>
            <td>
                <label for="laki-laki">Laki Laki</label>
                <input type="radio" name="jenis kelamin" id="laki-laki">
                <label for="perempuan">Perempuan</label>
                <input type="radio" name="jenis kelamin" id="perempuan">
                </td>
        </tr>
        <td> <label for="inputSignIn">Tetap Masuk?</label><input type="checkbox" id="inputSignIn" /></td>
        </tr>
        <tr>
            <td><input type="submit" value="masuk pak eko"></td>
        </tr>
      </table>
      
    </form>
  </body>
</html>
``````

Hasil : 

![image](https://user-images.githubusercontent.com/94579033/209420787-9a660bac-89b1-4aed-ae30-6e1d78de15b0.png)
