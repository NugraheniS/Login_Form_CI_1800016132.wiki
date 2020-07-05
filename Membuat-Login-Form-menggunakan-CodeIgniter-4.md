CodeIgniter (CI) adalah framework untuk membangun aplikasi web menggunakan PHP. Tujuan
framework CI yaitu agar pengembangan proyek aplikasi lebih cepat daripada menulis kode dari
awal, dengan cara menyediakan serangkaian pustaka (library) biasa dibutuhkan, serta antarmuka
yang sederhana dan struktur logis untuk mengakses pustaka. 

## Berikut langkah-langkah membuat login form menggunakan CodeIgniter 4
# 1. Instalasi CodeIgniter
Sebelum memulai membuat form lakukan instalasi CI terlebih dahulu, dapat diinstal dengan beberapa cara yaitu: secara manual, menggunakan Composer , atau
menggunakan Git. 
Source CodeIgniter dapat didownload melalui https://codeigniter.com/download. 
Kemudian extract file hasil download, letakkan di document root web yang akan dibuat (misal:htdocs di XAMPP).

//image 1

Setelah itu untuk menjalankan gunakan command line console dengan masuk ke folder aplikasi, misalnya (C:\xampp\htdocs\codeigniter) lalu tuliskan perintah:
```
php spark serve
```
Untuk memeriksa hasil instalasi gunakan browser lalu buka alamat: http://localhost:8080. Hasilnya seperti berikut :   

//image 2

# 2. Membuat tabel user

Pertama buka aplikasi xampp terlebih dahulu kemudian nyalakan modul apache dan mysql. Lalu buat Database MySQL baru, Isi struktur tabel `user` seperti berikut :

//image 3

# 3. Membuat Login Form

Setelah tabel dan database MySQL dibuat, langkah selanjutnya yaitu membuat form login yaitu dengan membuka folder `App` pada CodeIgniter dengan text editor.

## Membuat file model
Buat file php baru pada folder `Models`, seperti berikut : 

//image 4

Kemudian tulis codenya seperti berikut : 

//image 5

## Membuat file form login
Setelah itu buat file php baru untuk formnya pada folder `Views`. lalu buat codenya seperti ini : 

//image 6

Dimana jika username password ada di tabel user maka akan diredirect ke halaman Home nantinya dan jika melakukan login salah akan tetap di halaman login dan akan muncul peringatan (warning).

## Membuat file koneksi form

Kemudian buat file php baru pada folder `Controllers`. Setelah itu tulis codenya seperti berikut : 

```
<?php namespace App\Controllers;
use App\Models\Mdl_user;

class Login extends BaseController
{
	public function index()
	{
		return view('form');
    }

    public function login_action()
    {
        $mduser = new Mdl_user();

        $username = $this->request->getPost('username'); 
        $password = $this->request->getPost('password');

        $cek = $mduser->get_data($username, $password);

        if (($cek['username'] == $username) && ($cek['password'] == $password))
        {
            session()->set('username', $cek['username']);
            session()->set('nama', $cek['nama']);
            session()->set('id', $cek['id']);
            return redirect()->to(base_url('user'));
        } else {
            session()->setFlashdata('gagal', 'Incorrect username or password');
            return redirect()->to(base_url('login'));
        }
    }
     
    public function logout()
    {
        session()->destroy();
        return redirect()->to(base_url('login'));
    }
	//--------------------------------------------------------------------

}
```

## Membuat file halaman home
Kemudian buat file php untuk halaman home ketika berhasil login pada folder `Views`. lalu tulis codenya seperti berikut : 
```
<!doctype html>
<html lang="en">
  <head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

    <!-- Bootstrap CSS -->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">

    <title>User</title>
  </head>
  <body>
  <div class="jumbotron">
  <h1 class="display-4">Hello, <?= session()->get('nama'); ?>!</h1>
  <p class="lead">Selamat Datang</p>
  <hr class="my-4">
  <p>Have a nice day!</p>
  <a class="btn btn-primary btn-lg" href="<?= base_url('login/logout'); ?>" role="button">Log Out</a>
</div>
    <!-- Optional JavaScript -->
    <!-- jQuery first, then Popper.js, then Bootstrap JS -->
    <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
  </body>
</html>
```

## Membuat file koneksi halaman home
Buat file php untuk halaman baru pada folder `Controllers`. Kemudian buat codenya seperti berikut :

//image 7

Setelah itu jalankan dengan mengakses http://localhost/login pada browser. Sehingga hasilnya seperti berikut : 

//image 8

Jika melakukan login salah akan tetap di halaman login dan akan muncul peringatan (warning). 

//image 9

Jika username password benar atau ada di tabel user maka akan diredirect ke halaman Home. 

//image 10






  