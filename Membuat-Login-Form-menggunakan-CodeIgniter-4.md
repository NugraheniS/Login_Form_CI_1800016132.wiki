CodeIgniter (CI) adalah framework untuk membangun aplikasi web menggunakan PHP. Tujuan
framework CI yaitu agar pengembangan proyek aplikasi lebih cepat daripada menulis kode dari
awal, dengan cara menyediakan serangkaian pustaka (library) biasa dibutuhkan, serta antarmuka
yang sederhana dan struktur logis untuk mengakses pustaka. 

## Berikut langkah-langkah membuat login form menggunakan CodeIgniter 4
# 1. Instalasi CodeIgniter
Sebelum memulai membuat form lakukan instalasi CI terlebih dahulu, dapat diinstal dengan beberapa cara yaitu: secara manual, menggunakan Composer , atau
menggunakan Git. 
Source CodeIgniter dapat didownload melalui https://codeigniter.com/download. 
Kemudian extract file hasil download, letakkan di document root web yang akan dibuat (misalnya: c/xampp/htdocs). Setelah dipindahkan, ubah nama folder bawaan.

![](https://github.com/NugraheniS/Login_Form_CI_1800016132/blob/master/Codeigniter4/Pictures/0.1.jpg)

Setelah itu untuk menjalankan gunakan command line console dengan masuk ke folder aplikasi, misalnya (C:\xampp\htdocs\codeigniter4) lalu tuliskan perintah:
```
php spark serve
```
![](https://github.com/NugraheniS/Login_Form_CI_1800016132/blob/master/Codeigniter4/Pictures/1.1.jpg)

Untuk memeriksa hasil instalasi gunakan browser lalu buka alamat: http://localhost:8080. Hasilnya seperti berikut :   

![](https://github.com/NugraheniS/Login_Form_CI_1800016132/blob/master/Codeigniter4/Pictures/0.2.jpg)

# 2. Membuat Database Login

Langkah pertama buka aplikasi xampp terlebih dahulu kemudian nyalakan modul apache dan mysql.

![](https://github.com/NugraheniS/Login_Form_CI_1800016132/blob/master/Codeigniter4/Pictures/1.3.jpg)

Lalu buat Database MySQL baru beri nama tabel `user`, Isi struktur tabel `user` seperti berikut :

![](https://github.com/NugraheniS/Login_Form_CI_1800016132/blob/master/Codeigniter4/Pictures/0.3.jpg)

# 3. Membuat Login Form

Setelah tabel dan database MySQL dibuat, langkah selanjutnya yaitu membuat form login yaitu dengan membuka folder `App` pada CodeIgniter dengan text editor.
## Edit Config
Langkah pertama mengedit `Database.php` yang berlokasi di Codeigniter4/app/config. Ubah data menjadi seperti dibawah ini:
```
public $default = [
		'DSN'      => '',
		'hostname' => 'localhost',
		'username' => 'root',
		'password' => '',
		'database' => 'tekweblanjut',
		'DBDriver' => 'MySQLi',
		'DBPrefix' => '',
		'pConnect' => false,
		'DBDebug'  => (ENVIRONMENT !== 'production'),
		'cacheOn'  => false,
		'cacheDir' => '',
		'charset'  => 'utf8',
		'DBCollat' => 'utf8_general_ci',
		'swapPre'  => '',
		'encrypt'  => false,
		'compress' => false,
		'strictOn' => false,
		'failover' => [],
		'port'     => 3306,
	];
```

## Membuat file model
Buat file php baru dengan nama `Mdl_user.php` yang berada di `/app/model` yang mana fungsinya adalah untuk menampung data, seperti berikut : 

![](https://github.com/NugraheniS/Login_Form_CI_1800016132/blob/master/Codeigniter4/Pictures/0.4.jpg)

Kemudian tulis codenya seperti ini: 

![](https://github.com/NugraheniS/Login_Form_CI_1800016132/blob/master/Codeigniter4/Pictures/0.5.jpg)

## Membuat tampilan form login
Setelah itu buat file php baru kemudian beri nama `form.php` yang berada di `/app/views`, dimana nantinya akan menampilkan hasil form. Lalu buat codenya seperti ini : 

![](https://github.com/NugraheniS/Login_Form_CI_1800016132/blob/master/Codeigniter4/Pictures/0.6.jpg)

Yang mana jika username password ada di tabel user/database maka akan diredirect ke halaman Home nantinya dan jika melakukan login salah akan tetap di halaman login dan akan muncul peringatan (warning).

## Membuat controller login

Kemudian buat file php lalu beri nama `Login.php` yang berada di `/app/controllers`, yang mana fungsinya untuk mengambil data dari form dan kemudian akan diolah. Lalu tulis codenya seperti berikut : 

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

## Membuat view halaman home
Kemudian buat file php untuk tampilan halaman home ketika berhasil login. Beri nama file `user_view.php` yang berada di `/app/views`. Setelah itu tulis codenya seperti berikut : 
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
    <style rel="stylesheet" type="text/css">
	  .jumbotron{
	  background: linear-gradient(to bottom, rgba(115, 151, 210, 2), rgba(0, 0, 0, 0));
    }
    </style>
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

## Membuat controller halaman home
Selanjutnya buat file php beri nama `User.php` untuk halaman home yang berada di `/app/controllers`. Kemudian buat codenya seperti berikut :

![](https://github.com/NugraheniS/Login_Form_CI_1800016132/blob/master/Codeigniter4/Pictures/0.7.jpg)

Setelah itu jalankan dengan mengakses http://localhost:8080/login pada browser. Sehingga hasilnya seperti berikut : 

![](https://github.com/NugraheniS/Login_Form_CI_1800016132/blob/master/Codeigniter4/Pictures/0.8.jpg)

Jika melakukan login salah akan tetap di halaman login dan akan muncul peringatan. 

![](https://github.com/NugraheniS/Login_Form_CI_1800016132/blob/master/Codeigniter4/Pictures/0.9.jpg)

Jika username password benar atau ada di tabel user maka akan diredirect ke halaman Home. 

![](https://github.com/NugraheniS/Login_Form_CI_1800016132/blob/master/Codeigniter4/Pictures/1.jpg)






  