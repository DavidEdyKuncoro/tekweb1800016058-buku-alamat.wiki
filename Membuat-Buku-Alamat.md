Nama : David Edy Kuncoro

NIM  : 1800016058

Kelas Praktikum : E

Tahapan Pembuatan Buku-Alamat menggunakan Angular dan Database!

* Pertama Buat project terlebih dahulu, sama seperti biasanya langkah membuat project seperti berikut ini : 
    
  1. Buka Cmd,kemudian jika belum menginstall angular. Silahkan menginstall angular dengan perintah " npm i -g @angular/cli"

  2. Jika selesai mengisntall angular, bisa di cek dengan menggunakan perintah " ng --version ".

  3. Kemudian create project, dengan perintah " ng new nama_project ".

  4. Jika berhasil silahkan cek di local disk c/d, sesuai penempatan kalian membuka cmd. Dan cari folder project yag telah kalian buat tadi. 
    
* Kedua, kita memasang material desain.  Material Desain (MD) merupakan framework UI yang dibangun oleh Google untuk memudahkan pengembang membuat desain UI. Pengembang tidak perlu lagi membuat CSS untuk membuat aspek-aspek dasar UI seperti Button, Card, Navbar, Dialog, dll. Perintah untuk memasang material desain adalah sebagai berikut "ng add @angular/material "

  Contoh gambarnya seperti berikut ini : 

![penting 1](https://user-images.githubusercontent.com/62317435/79001187-3a24be80-7b78-11ea-8642-ab2c65623c44.jpg)


Kemudian buka appmodule.ts. Fungsi “matToolbarmodule” ini untuk membuat navigasi toolbar. kemudian import “matToolbarmodule” seperti berikut ini : 

![penting2 ](https://user-images.githubusercontent.com/62317435/79001218-47da4400-7b78-11ea-9522-6f15ccd9d5b9.jpg)


Kemudian buka appcomponent.html lalu masukan code seperti berikut ini : 

![penting3 ](https://user-images.githubusercontent.com/62317435/79001223-490b7100-7b78-11ea-8c26-23a500282a80.jpg)


Lalu untuk tampilannya akan menjadi seperti berikut ini : 

![penting4](https://user-images.githubusercontent.com/62317435/79001234-4f015200-7b78-11ea-8442-f472b59aeed7.jpg)


Kemudian buka appcomponent.css, dan masukkan code seperti berikut ini : 

![pentingfive](https://user-images.githubusercontent.com/62317435/79001182-37c26480-7b78-11ea-9000-9bcc30b3d8ca.jpg)


Kemudian buka app.module.ts,lalu imporkan {MatButtonModule} menjadi seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/79093348-319dd500-7d7e-11ea-8fd4-8ed5c2294729.png)


Kemudian buka kembali appcomponent.html, dan tambahkan sedikit code tambahkan alamat seperti berikut ini : 

![penting6 ](https://user-images.githubusercontent.com/62317435/79001236-4f99e880-7b78-11ea-86bb-1bd701aaf377.jpg)


Lalu untuk tampilannya akan menjadi seperti berikut ini : 

![penting7 ](https://user-images.githubusercontent.com/62317435/79001246-545e9c80-7b78-11ea-8e4f-3495edccedc6.jpg)


Buka app.module.ts, lalu importkan {MatListModule} dan {MatIconModule} menjadi seperti berikut ini 

![image](https://user-images.githubusercontent.com/62317435/79093521-affa7700-7d7e-11ea-8e5a-1628b3eb5a22.png)


Kemudian buka lagi app component.html, tambahkanlah kode hingga menjadi seperti berikut ini : 

![penting8 ](https://user-images.githubusercontent.com/62317435/79001253-558fc980-7b78-11ea-824e-508ca90873a5.jpg)


Kemudian tambahkanlah code “container” pada appcomponent.css, fungsi container ini untuk mengatur padding pada halaman html. 

![penting9 ](https://user-images.githubusercontent.com/62317435/79001261-5a547d80-7b78-11ea-93b9-99cb1e451939.jpg)


Lalu untuk tampilannya akan menjadi seperti berikut ini : 

![penting10 ](https://user-images.githubusercontent.com/62317435/79001270-5e809b00-7b78-11ea-9a2e-af879caedf6e.jpg)


Buka app.module.ts, kemudian importkan lagi {MatMenuModule} sehingga kodenya menjadi seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/79093628-11224a80-7d7f-11ea-8a09-5ee6516c2c80.png)


Kemudian buka app component.html, dan tambahkanlah beberapa code seperti berikut ini : 

![penting 11](https://user-images.githubusercontent.com/62317435/79001199-3e50dc00-7b78-11ea-9703-d3748f02d675.jpg)


Lalu untuk tampilannya akan menjadi seperti berikut ini : 

![penting12](https://user-images.githubusercontent.com/62317435/79001274-5fb1c800-7b78-11ea-876b-502d520ed24a.jpg)


Buka lagi app.module.ts, lalu import {MatDialogModule},{MatFormfiledModule},dan {MatInputModule}. Sehingga untuk code di bagian app.module.ts menjadi seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/79093718-55ade600-7d7f-11ea-8c2b-cc1762fc0e21.png)


Lalu, buka app.module.ts dan import{TambahAlamatComponent} dan declarations{TambahAlamatComponent}. Sehingga untuk codenya menjadi seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/79093961-1a5fe700-7d80-11ea-80f8-2e3c79d45825.png)


Kemudian cari folder tambah-alamatcomponent.html, kemudian tambahkan code berikut ini di bagian tambah alamat. Code tambahan untuk menginput data Nama, Alamat, Kota, Provinsi, KodePos, dan Nomor hp. Seperti berikut ini : 

![penting13 ](https://user-images.githubusercontent.com/62317435/79001286-650f1280-7b78-11ea-83d3-d4c56f832d53.jpg)


Kemudian buka app.component.ts lalu import {MatDialog}, dan {TambahAlamatComponent}. Sesuaikan codenya hingga seperti digambar berikut ini :

![image](https://user-images.githubusercontent.com/62317435/79094157-cacdeb00-7d80-11ea-90fd-d748b9bcf29e.png)


Kemudian buka appcomponent.html, perbaruilah code hingga menjadi seperti berikut ini : 

![penting14 ](https://user-images.githubusercontent.com/62317435/79001303-6d674d80-7b78-11ea-92f2-c14a31f5d523.jpg)


Lalu untuk tampilannya akan menjadi seperti berikut ini : 

![penting15](https://user-images.githubusercontent.com/62317435/79001317-70623e00-7b78-11ea-9555-4b1fc2ead816.jpg)


Lalu perintah untuk menambahkan component detail-alamat. Isi dari component detail-alamat yaitu dalam bentuk .css, .ts, .html, .spec.ts. Untuk menambahkannya cukup dengan perintah “ ng generate component detail-alamat”. Gamabarannya seperti berikut ini : 

![penting16](https://user-images.githubusercontent.com/62317435/79000997-e7e39d80-7b77-11ea-9450-614138db31c6.jpg)


Setelah mendownload bagian detail-alamat, silahkan dibuka bagian detail-alamat.component.html dan masukkan code seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/79094157-cacdeb00-7d80-11ea-90fd-d748b9bcf29e.png)


Buka bagian app.component.ts, lalu tambahkan bagian buatAlamat() dan detailAlamat(). Contoh codenya seperti digambar berikut ini 

![image](https://user-images.githubusercontent.com/62317435/79103993-d7aa0900-7d97-11ea-9c1c-008b80f2b23b.png)


Buka bagian app.component.html, lalu tambahkan menu click dibagian detail. Untuk lebih jelasnya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/79104092-0fb14c00-7d98-11ea-85e5-3850e296fc90.png)


Lalu perintah untuk menambahkan component dialog-konfirmasi. Isi dari component dialog-konfirmasi yaitu dalam bentuk .css, .ts, .html, .spec.ts. Untuk menambahkannya cukup dengan perintah “ ng generate component dialog-konfirmasi”. Gamabarannya seperti berikut ini : 

![selip](https://user-images.githubusercontent.com/62317435/79046382-dfa06680-7c3a-11ea-8f4c-079bbbfb9f99.jpg)


Kemudian buka app.component.ts, lalu import "DialogKonfirmasiComponent" dan Export class Component "konfirmasi hapus" seperti berikut ini: 

![image](https://user-images.githubusercontent.com/62317435/79104274-70408900-7d98-11ea-8ad0-67e2576cb706.png)

![image](https://user-images.githubusercontent.com/62317435/79104279-746ca680-7d98-11ea-9652-d71f9bc28ff1.png)


Buka bagian dialog.konfirmasi.component.html. Lalu ketiklah code berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/79104427-cb727b80-7d98-11ea-90fd-9d6c358876cc.png)


Buka bagian dialog.konfirmasi.component.ts. Lalu updatelah codenya hingga menjadi berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/79104448-d4fbe380-7d98-11ea-8a30-8d2c1a092e3c.png)


Lalu untuk tampilannya yaitu untuk menampilkan dialog konfirmasi untuk menghapus data seperti berikut : 

![Capture](https://user-images.githubusercontent.com/62317435/79046325-7882b200-7c3a-11ea-85ff-e467bf89d5cf.JPG)


Setelah itu buka link : “github https://github.com/faridsurya/restapi_codeigniter3” untuk mendownload rest-api. Seperti berikut ini : 

![penting18](https://user-images.githubusercontent.com/62317435/79001064-034ea880-7b78-11ea-82ba-49e833311b54.jpg)

Note : “Setelah mendownload rest-api, pindahkan seluruh datanya ke dalam Folder Httdoc yang ada di Xampp, dan jangan lupa ubah namanya menjadi rest-api.”


Lalu buka app.module.ts lalu import "HttpClientModule". Seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/79104806-86027e00-7d99-11ea-9936-48947b9d736d.png)


Lanjut ke tahap selanjutnya yaitu membuat apiservice.ts, dengan perintah yang dituliskan di Cmd seperti berikut ini “ ng g service api”  

![api](https://user-images.githubusercontent.com/62317435/79047407-86d3cc80-7c40-11ea-8c0e-0ccc036c7a06.jpg)


Membuat fungsi status di api.service.ts seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/79104937-ccf07380-7d99-11ea-86ed-1c8d2bac884d.png)


Kemudian memanggil data pada server melalui komponen app.module.ts. Tambahkan code berikut ii pada app.module.ts seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/79105029-088b3d80-7d9a-11ea-8fb4-5ff11553a85f.png)


Kemudian kita mengecek status network dalam website. Dengan cara menekan tombol (Ctrl+Shift+i ). Maka akan muncul tampilan seperti berikut 

![penting19](https://user-images.githubusercontent.com/62317435/79001084-0f3a6a80-7b78-11ea-9f79-b1dbeb4a924a.jpg)

Note : "jangan lupa pastikan XAMPP pada laptop kita menyala terlebih dahulu dan Start bagian Apache dan MYSql"


Lanjut untuk membuat database melalui link “localhost/phpmyAdmin”. Untuk nama databasenya “buku-alamat”. Dan untuk tabelnya diberi nama “alamat”, lalu ada 8 kolom yaitu “ id, nama, hp, alamat ,kota ,propinsi ,email ,dan kodepos”. Untuk Primary key kolom “id”. Untuk lebih jelasnya seperti digamabr berikut ini : 

![penting20](https://user-images.githubusercontent.com/62317435/79001092-13668800-7b78-11ea-8246-8203ed46e065.jpg)


Mengeksekusi kode sql berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/79105290-923b0b00-7d9a-11ea-9ab1-161a79a3757f.png)

Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.

![image](https://user-images.githubusercontent.com/62317435/79105493-f52ca200-7d9a-11ea-8b55-0f174b6c537d.png)


Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

![image](https://user-images.githubusercontent.com/62317435/79105595-2c02b800-7d9b-11ea-9d08-417ebde02485.png)


Mengupdate file/data dalam api.service.ts menjadi seperti berikut ini : 

![update](https://user-images.githubusercontent.com/62317435/79047681-63aa1c80-7c42-11ea-9279-20a3c6ed324a.jpg)


Update file app.component.ts.

![image](https://user-images.githubusercontent.com/62317435/79105731-6d936300-7d9b-11ea-91bb-265cd965f516.png)


Kemudian mengecek lagi network  dalam html dengan cara (Ctrl+shift+i), jika hasilnya seperti Digambar silahkan lanjut ke tahap berikutnya : 

![data](https://user-images.githubusercontent.com/62317435/79047749-cd2a2b00-7c42-11ea-91a6-98b1e6ba6ee4.jpg)


Kemudian Update lagi data/file di dalam app.component.html menjadi seperti berikut ini : 

![nope](https://user-images.githubusercontent.com/62317435/79047880-9d2f5780-7c43-11ea-860c-529150ba3026.jpg)


Kemudian tampilan pada buku-alamat akan otomatis berubah ke data yang ada di dalam database yang sudah kita buat tadi. Seperti berikut ini : 

![tampilan](https://user-images.githubusercontent.com/62317435/79047964-0616cf80-7c44-11ea-830b-b5e9c0fbdac2.jpg)


Lalu kita melakukan update file di bagian api.service.ts. Disini kita menambah beberapa fungsi seperti baca dan simpan. Untuk code lebih lengkapnya seperti berikut ini : 

![Simpan ](https://user-images.githubusercontent.com/62317435/79048036-82a9ae00-7c44-11ea-9d70-c5d115508bc8.jpg)


Kemudian update file juga untuk bagian tambah-alamat.html nya menjadi seperti ini. Agar data bisa disimpan. Untuk lebih detailnya seperti berikut ini : 

![penting21](https://user-images.githubusercontent.com/62317435/79001102-19f4ff80-7b78-11ea-9595-0e7a3ac55fd4.jpg)


Kemudian kita coba untuk menambah data. Klik tambah alamat yang berada di pojok kanan atas, setelah itu isi datanya secara lengkap dan klik simpan. Contohnya seperti berikut ini : 

![penting 22](https://user-images.githubusercontent.com/62317435/79001202-401a9f80-7b78-11ea-8902-6efd7407a524.jpg)


Untuk hasilnya adalah sebagai berikut ini : 

![penting 23](https://user-images.githubusercontent.com/62317435/79001204-40b33600-7b78-11ea-827c-99ad6340b351.jpg)


Tambahkan data sehingga menjadi seperti berikut ini : 

![pol](https://user-images.githubusercontent.com/62317435/79048510-b803cb00-7c47-11ea-9e42-88072fa1e153.jpg)


Kemudian update file pada app.component.ts untuk dapat mengedit alamat. Contoh codenya seperti berikut ini :

![opop](https://user-images.githubusercontent.com/62317435/79048661-cbfbfc80-7c48-11ea-89a9-ce59f50c089b.jpg)


Kemudian update file pada app.component.ts untuk dapat menghapus alamat. Contoh codenya seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/79048720-3a40bf00-7c49-11ea-8598-0c4c30fd3238.png)


Kemudian cek juga di bagian api.service.ts apakah sudah lengkap semua seperti code berikut ini. 

![penting24](https://user-images.githubusercontent.com/62317435/79001121-21b4a400-7b78-11ea-8652-9d7181519eaf.jpg)


Untuk hasilnya kita mencoba melihat data yang ada pada David Edy Kuncoro, seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/79048806-d4086c00-7c49-11ea-8c3f-ee9c44ea61ce.png)


Tadi kita sudah melihat bahwa pada alamat di data David Edy Kuncoro belum memiliki Rt dan Rw. Disini kita akan menambahkan data Rt dan Rw, klik titik tiga di pojok itu dan pilih edit. Kemudian isi data seperti di contoh dan simpan. Contohnya akan seperti berikut ini : 

![penting 25](https://user-images.githubusercontent.com/62317435/79001209-427cf980-7b78-11ea-8dd4-b6ed7e6c61a6.jpg)

![penting26 ](https://user-images.githubusercontent.com/62317435/79001135-26795800-7b78-11ea-9a4c-5437bcdf9a2f.jpg)


Setelah data disimpan maka data akan otomatis kereset dan berubah menjadi data yang baru saja diinputkan. Mari kita lihat detail data terbaru pada data David Edy Kuncoro, seperti berikut ini : 

![penting27](https://user-images.githubusercontent.com/62317435/79001151-2e38fc80-7b78-11ea-9bd3-371055862d34.jpg)


Kemudian kita mencoba untuk menghapus data dipsy, caranya itu klik titik tiga. Lalu pilih menu Hapus, seperti berikut ini 

![image](https://user-images.githubusercontent.com/62317435/79048941-b2f44b00-7c4a-11ea-94ad-9d88bc7ac58c.png)


Kemudian akan muncul alert, dan pilih saja Ya hapus! Contoh Alertnya seperti berikut ini : 

![penting29 ](https://user-images.githubusercontent.com/62317435/79001175-35f8a100-7b78-11ea-96fd-ae8536473170.jpg)


Kemudian data akan secara otomatis terhapus. Seperti berikut ini : 

![tigapuluh](https://user-images.githubusercontent.com/62317435/79001185-38f39180-7b78-11ea-9dd1-cd4db09c98b7.jpg)


Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:

![penting 31](https://user-images.githubusercontent.com/62317435/79001210-43ae2680-7b78-11ea-8954-74ad6234dc16.jpg)


Kemudian data dipindahkan ke Folder Httdoc yang berada di Xampp, jangan lupa foldernya direname/diubah namanya menjadi buku-alamat. Seperti berikut ini 

![penting 32](https://user-images.githubusercontent.com/62317435/79001216-46108080-7b78-11ea-879d-2b423e5023af.jpg)


Lalu kita coba mengakses dengan mengetik "localhost/buku-alamat/. Jika berhasil kita akan secara otomatis mengakses ke halaman buku-alamat. Seperti berikut ini : 

![akses](https://user-images.githubusercontent.com/62317435/79049186-38c4c600-7c4c-11ea-8a82-632c3410663b.png)



* Tahapan Masalah yang ditemui : 

1.	Ketika membuat project baru dengan nama “buku-alamat”, masalahnya tidak bisa download data dengan selesai. Sehingga pada bagian node_modules tidak kedownload pada folder tersebut. 
Penyelesaiannya : 
Mengcopy node_module pada project sebelumnya karena, pada bagian node_module di project sebelumnya tidak ada yang diubah.

2.	Terdapat masalah sinyal ketika ingin menginstall angular/material. Karena sinyalnya jelek.


3.	Error terjadi di dalam app.module.ts. diline ke 21 MatCardModule cannot find. Setelah dicek lagi ad sedikit kesalahan dalam penulisan.


4.	Terjadi masalah ketika mau mengecek status network di localhost sudah oke atau belum. Masalahnya karena lupa mengaktifkan XAMPP.


5.	Terjadi error pada database, karena binggung menggunakan “localhost/phpMyAdmin”. Sempat mencoba menggunkanan SQLYog berhasil.


6.	Terjadi masalah ketika mau mengecek data network di localhost sudah ada atau belum. Masalahnya karena database yang dibuat itu error sehingga ketika mau memanggil data dari database pun tidak terdeteksi.


7.	Terjadi error juga ketika selesai melakukan pengeditan, dan penghapusan. Masalahnya ternyata pada bagian Api.service.ts belum dibuat fungsi program sehingga ketika hendak memanggil fungsi program di Api.service.ts tidak terdeteksi.



Langkah Ngepush : 

1. 

![push1](https://user-images.githubusercontent.com/62317435/79049969-1d0fee80-7c51-11ea-9ae2-79683baa8a37.jpg) 


2. 

![push2](https://user-images.githubusercontent.com/62317435/79049970-1da88500-7c51-11ea-96f7-5dcf423950de.jpg)


3. 

![push3](https://user-images.githubusercontent.com/62317435/79049972-1e411b80-7c51-11ea-9859-62b81be1d5fc.jpg)


4. 

![push4](https://user-images.githubusercontent.com/62317435/79049974-1f724880-7c51-11ea-86bc-21a9a8a7a2bf.jpg)



5.

![push5](https://user-images.githubusercontent.com/62317435/79049963-15e8e080-7c51-11ea-99d7-295c427092c6.jpg)


6.

![push6](https://user-images.githubusercontent.com/62317435/79049965-184b3a80-7c51-11ea-8f25-481504ba4eec.jpg)


7.

![push7](https://user-images.githubusercontent.com/62317435/79049966-18e3d100-7c51-11ea-9c14-3a6bd0c3c88b.jpg)

