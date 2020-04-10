# **Langkah-Langkah Pengerjaan**

1. Pastikan PC/Komputer sudah terinstall **NodeJS** dan **Angular**.

2. Membuat project baru Angular, bukalah Command Prompt (CMD) lalu ketikkan ng new buku-alamat. Pada saat akan proses 
   pembuatan project akan muncul pertanyaan **Would you like to add Angular routing? (y/N)** maka ketik **y** lalu **enter** 
   untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.

3. Kemudian akan muncul pertanyaan **Which stylesheet format would you like to use?** maka pilihlah CSS untuk membuat 
   pengaturan style desain menggunakan CSS.

   ![1](https://user-images.githubusercontent.com/62317240/78989117-de990780-7b5c-11ea-9d5d-f0bca0005d95.PNG)

4. Setelah itu masuk kedalam folder aplikasi Angular dengan menuliskan perintah **cd buku-alamat** dan untuk menjalankan 
   project maka ketiklah perintah **ng serve** seperti pada gambar berikut.

   ![2](https://user-images.githubusercontent.com/62317240/78989326-81518600-7b5d-11ea-9d62-697d43863588.PNG)

   ![3](https://user-images.githubusercontent.com/62317240/78989324-7f87c280-7b5d-11ea-9230-28a3fb3da8c1.PNG)

5. Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita harus paham struktur file pada Angular. 
   Struktur file pada Angular adalah sebagai berikut.

   * **app-routing-module.ts** untuk mengatur navigasi.
   * **app.component.css** untuk membuat style desain user interface
   * **app.component.html** untuk membuat desain user interface.
   * **app.component.spec.ts**
   * **app.component.ts** untuk menuliskan perintah-perintah program termasuk algoritma.
   * **app.module.ts** adalah file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing 
     dan component yang digunakan.

6. Memasang Template
   * Menambahkan material desain ke dalam project Angular dengan perintah **ng add @angular/material**, untuk material 
     desain dapat diakses melalui _http://material.angular.io_. Jika server sebelumnya masih berjalan, tekan Ctrl+C untuk 
     menghentikan server Angular yang berjalan dan prosesnya seperti gambar berikut ini.

     ![8](https://user-images.githubusercontent.com/62317240/78990250-32592000-7b60-11ea-9f75-68215b048cef.PNG)

7. Sekarang kita akan memasang beberapa komponen UI framework kedalam aplikasi yang akan dibuat dengan langkah berikut.
   * Memasukkan modul suatu komponen material desain kedalam modul **app.module.ts** dengan cara membuka file 
     **app.module.ts** pada **Notepad++** lalu **import** komponen modul material desain seperti pada script program 
     berikut.

     ![10](https://user-images.githubusercontent.com/62317240/78990688-49e4d880-7b61-11ea-90d6-216b50a63bb3.PNG)

   * Modul komponen **Toolbar** telah di **import** pada tahap pertama. Selanjutnya adalah **men-import** komponen 
     material desain kedalam file **app.component.html** (buka melalui **Notepad++**). Hapus semua script pada file 
     tersebut dan ganti dengan komponen toolbar seperti pada script program berikut.

     ![12](https://user-images.githubusercontent.com/62317240/78992971-caf29e80-7b66-11ea-94ff-006dfdb30612.PNG)

8. Membuat Toolbar
   * Bukalah file **app.component.css** pada **Notepad++** lalu tambahkan script seperti berikut.

     ![17](https://user-images.githubusercontent.com/62317240/78991869-240d0300-7b64-11ea-97f0-9af9b1d787af.PNG)

   * Menambahkan didalam modul yaitu komponen **Button** pada file **app.module.ts** seperti gambar berikut.

     ![11](https://user-images.githubusercontent.com/62317240/78993328-b2cf4f00-7b67-11ea-937a-31825429ed8d.png)

   * Menambahkan komponen **Button** pada file **app.component.html** didalam **Toolbar** seperti gambar berikut.

     ![16](https://user-images.githubusercontent.com/62317240/78993494-fd50cb80-7b67-11ea-9aa2-d94083e59c02.PNG)

9. Membuat Card Daftar Alamat
   Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan 
   Button.
   * Memasukkan komponen **Card**, **List**, dan **Icon** kedalam file **app.module.ts** seperti gambar berikut.

     ![19](https://user-images.githubusercontent.com/62317240/78993643-59b3eb00-7b68-11ea-9b37-bdcecde93619.PNG)

   * Membuat desain card pada file **app.component.html**. Gambar pada **matListAvatar** mengarah pada folder 
     **src/assets**. Oleh sebab itu perlu menambahkan gambar dengan nama ava1.png agar gambar tersebut muncul sebagai 
     avatar pada list yang dibuat.

     ![23](https://user-images.githubusercontent.com/62317240/78993782-b2838380-7b68-11ea-968d-46088627fe96.PNG)

   * Menambahkan **CSS** pada file **app.component.css.** _CSS .container_ akan membuat tampilan card memiliki batas 100px 
     di kanan dan kiri serta batas 50px di atas dan bawah seperti gambar berikut.

     ![20](https://user-images.githubusercontent.com/62317240/78993889-ff675a00-7b68-11ea-8847-e66d6d749583.PNG)

10. Membuat List Menu
    * Menambahkan kode pada file **app.module.ts** seperti berikut.

      ![25](https://user-images.githubusercontent.com/62317240/78994575-a26ca380-7b6a-11ea-827e-31097ba44b0a.PNG)

    * Tambahkan kode pada file **app.component.html** seperti berikut.

      ![26](https://user-images.githubusercontent.com/62317240/78994670-d778f600-7b6a-11ea-8149-41f58eb166f1.PNG)

    * Tampilan pada **localhost:4200** seperti gambar berikut.
      
      ![27](https://user-images.githubusercontent.com/62317240/78994803-232b9f80-7b6b-11ea-8de2-9d42d57c36f1.PNG)

11. Dialog Penambahan Alamat
    * Tambahkan modul MatDialog, MatFormField, dan MatInput pada file **app.module.ts**.

      ![31](https://user-images.githubusercontent.com/62317240/78995031-afd65d80-7b6b-11ea-99e3-f1c7b4d87528.PNG)

    * Membuat component baru untuk membuat desain dialog. Melalui CMD, ketikkan perintah **ng generate component tambah- 
      alamat** seperti gambar berikut.

      ![32](https://user-images.githubusercontent.com/62317240/78995161-f2983580-7b6b-11ea-8003-4d4ede33b5b5.PNG)

    * Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada file 
      **app.module.ts**. Lalu tambahkan komponen pada atribut **EntryComponents** yang ada pada file **app.module.ts** 
      seperti gambar berikut.

      ![36](https://user-images.githubusercontent.com/62317240/78995383-6a666000-7b6c-11ea-96e2-a8aa52f8c85f.PNG)

    * Membuat desain HTML untuk menambahkan alamat baru. Pada file **tambah-alamat/tambah-alamat.component.html** buatlah 
      kode HTML berikut.

      ![21](https://user-images.githubusercontent.com/62317240/78995777-5707c480-7b6d-11ea-948f-74811fe31a43.PNG)

    * Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file **app.component.ts**.

      ![35](https://user-images.githubusercontent.com/62317240/78995878-90403480-7b6d-11ea-8a88-66c1caab8914.PNG)

    * Tambahkan perintah **(click)="tambahAlamat()"** pada file **app.component.html** untuk memanggil fungsi 
      **buatAlamat()** yang sudah dibuat pada langkah sebelumnya.
      
      ![37](https://user-images.githubusercontent.com/62317240/78996003-dc8b7480-7b6d-11ea-960e-4ac9f83ae47f.PNG)

    * Tampilan pada **localhost:4200** seperti gambar berikut.

      ![38](https://user-images.githubusercontent.com/62317240/78996043-fc229d00-7b6d-11ea-83a5-b23a9d19cc12.PNG)

12. Dialog Detail Alamat
    * Buatlah komponen baru dengan menuliskan perintah berikut ini pada CMD.
 
      ![39](https://user-images.githubusercontent.com/62317240/78996154-30965900-7b6e-11ea-83fc-33b7797c9799.PNG)

    * Tambahkan kode HTML berikut ini pada file d**etail-alamat.component.html** seperti gambar berikut.

      ![44](https://user-images.githubusercontent.com/62317240/78996256-69cec900-7b6e-11ea-9bd1-9e8a9587e108.PNG)

    * Tambahkan komponen **DetailAlamatComponent** pada **EntryComponents** dalam file **app.module.ts**. 

      ![46](https://user-images.githubusercontent.com/62317240/78996404-badebd00-7b6e-11ea-9521-dca299e2064c.PNG)

    * Tambahkan juga komponen **DetailAlamatComponent** pada file **app.component.ts** dan buat juga fungsi untuk membuka 
      dialog seperti gambar berikut.

      ![45](https://user-images.githubusercontent.com/62317240/78996484-e2ce2080-7b6e-11ea-927f-464be6992b9b.PNG)


    * Kemudian panggil fungsi **detailAlamat()** melalui tombol **DETAIL** pada list menu.
   
      ![43](https://user-images.githubusercontent.com/62317240/78996587-1a3ccd00-7b6f-11ea-9283-dbf42eaab23f.PNG)

13. Membuat Dialog Konfirmasi Hapus Data
    * Membuat komponen **dialog-konfirmasi** menggunakan perintah **ng g c dialog-konfirmasi**. Perintah ini adalah 
      shortcut untuk membuat komponen baru pada Angular.

      ![47](https://user-images.githubusercontent.com/62317240/78996713-62f48600-7b6f-11ea-95e8-61c9321232b9.PNG)

    * Menambahkan **DialogKonfirmasiComponent** pada atribut **entryComponents** pada file a**pp.module.ts**. Kemudian 
      import komponen **DialogKonfirmasiComponent** pada file a**pp.component.ts** dan tambahkan fungsi untuk menampilkan 
      dialog.

      ![51](https://user-images.githubusercontent.com/62317240/78996844-a6e78b00-7b6f-11ea-930c-36c864a6ec4e.PNG)

      ![52](https://user-images.githubusercontent.com/62317240/78996861-b23ab680-7b6f-11ea-893a-64df85f6668a.PNG)

    * Tambahkan kode HTML pada file **dialog-konfirmasi.html**.

      ![53](https://user-images.githubusercontent.com/62317240/78996975-ed3cea00-7b6f-11ea-8713-049cda0d1d02.PNG)

    * Menambahkan fungsi **konfirmasi()** pada file **dialog-konfirmasi.component.ts** untuk memberikan nilai _true_ saat 
      pengguna menekan tombol **Ya, Hapus!**.
      
      ![54](https://user-images.githubusercontent.com/62317240/78997155-32f9b280-7b70-11ea-898f-1dfbcfdedfe4.PNG)

    * Tampilan pada **localhost:4200** seperti gambar berikut.

      ![55](https://user-images.githubusercontent.com/62317240/78997226-54f33500-7b70-11ea-9ece-0ace1a9e5b56.PNG)

14. Membuat API menggunakan Codeigniter
    Pada tahap ini pastikan PC/Komputer memiliki Apache web service dengan menggunakan aplikasi **XAMPP** yang dapat 
    membantu membuat web service dengan mudah. 
    * Membuat API menggunakan Codeigniter dan disarankan menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat 
      digunakan untuk keperluan pembuatan API. Unduh file dari repositori github 
      https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder **htdocs** 
      pada **XAMPP**. Ubah nama folder menjadi **rest-api**. Pastikan isi folder **rest-api** adalah seperti berikut.

      ![58](https://user-images.githubusercontent.com/62317240/78997505-e793d400-7b70-11ea-9bed-a42dd3b51491.PNG)

15. Mengatur Koneksi HTTP Angular
    Sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar 
    terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.
    * Pertama, kita perlu untuk memasang modul HTTP pada file **app.module.ts** seperti tampak pada kode berikut.

      ![59](https://user-images.githubusercontent.com/62317240/78997869-9df7b900-7b71-11ea-9f47-aa20b84c5f0b.PNG)

    * Berikutnya adalah membuat **api.service.ts** dengan menjalankan perintah **ng g service api** melalui CMD.

      ![60](https://user-images.githubusercontent.com/62317240/78998015-ef07ad00-7b71-11ea-8edc-fa825b94029c.PNG)

    * Perintah **ng g service api** akan menciptakan dua file yaitu **api.service.spec.ts** dan **api.service.ts**. 
      Ketikkan kode berikut ini pada file **api.service.ts**.

      ![62](https://user-images.githubusercontent.com/62317240/78998100-1c545b00-7b72-11ea-804d-6e45d78cf4f4.PNG)

    * Membuat fungsi pada file **api.service.ts**. Perhatikan kode berikut.

      ![63](https://user-images.githubusercontent.com/62317240/78998190-43129180-7b72-11ea-9562-821b12202a29.PNG)

    * Setelah itu, memanggil data pada server melalui komponen file **app.component.ts**. Tambahkan kode berikut ini pada 
      file **app.component.ts**.

      ![64](https://user-images.githubusercontent.com/62317240/78998248-69d0c800-7b72-11ea-9a8b-d9dc87266cfc.PNG)

    * Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian **Network** lalu klik pada 
      bagian status jika sukses maka akan muncul tulisan **OK** dan perhatikan gambar berikut.

      ![65](https://user-images.githubusercontent.com/62317240/78998384-b1575400-7b72-11ea-9def-1f11a2f82155.PNG)

16. Menampilkan Data Server
    * Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi 
      **Phpmyadmin** melalui browser dengan alamat **localhost/phpmyadmin**. Buatlah database baru dengan nama 
      buku_alamat.

      ![67](https://user-images.githubusercontent.com/62317240/78998557-16ab4500-7b73-11ea-99e3-29f490449b83.PNG)

    * Buatlah data sample dengan mengeksekusi kode sql berikut.

      ![66](https://user-images.githubusercontent.com/62317240/78998633-30e52300-7b73-11ea-9400-d4a760593a9b.PNG)

    * Buka file pada **application/config/database.php** dan isikan buku_alamat pada atribut database sesuai dengan nama 
      database yang sudah kita buat pada langkah sebelumnya.

      ![4](https://user-images.githubusercontent.com/62317240/78998777-86b9cb00-7b73-11ea-9cac-6f4df4fc1f7c.PNG)

17. Menampilkan Data pada Aplikasi Angular
    * Update file **api.service.t**s sehingga menjadi seperti kode berikut.

      ![5](https://user-images.githubusercontent.com/62317240/78999400-b74e3480-7b74-11ea-847d-b39fd5b7dc87.PNG)

    * Update file **app.component.ts** seperti berikut.

      ![6](https://user-images.githubusercontent.com/62317240/78999537-114efa00-7b75-11ea-89de-f3fd57e6b969.png)

    * Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan 
      memeriksa Network pada Browser.

      ![71](https://user-images.githubusercontent.com/62317240/78999625-38a5c700-7b75-11ea-8aec-8ad8d7423cd2.PNG)

    * Update file **app.component.html** sehingga seperti pada kode berikut.

      ![72](https://user-images.githubusercontent.com/62317240/78999720-70ad0a00-7b75-11ea-85fd-55191850a118.PNG)

    * Tampilan pada **localhost:4200** seperti gambar berikut.

      ![7](https://user-images.githubusercontent.com/62317240/78999859-b1a51e80-7b75-11ea-950b-02a38e0bdf32.png)

18. Menambahkan Data Baru
    * Buka kembali file **api.service.ts** dan sesuaikan kode sehingga menjadi seperti dibawah ini.

      ![9](https://user-images.githubusercontent.com/62317240/78999973-f3ce6000-7b75-11ea-9afb-523a6e855762.PNG)

    * Buka file **tambah-alamat.component.ts**. Sesuaikan kode terhadap penambahan kode berikut.

      ![75](https://user-images.githubusercontent.com/62317240/79000065-26785880-7b76-11ea-8082-0808f6d52dc8.PNG)

    * Buka file **tambah-alamat.component.html** dan sesuaikan sehigga kode menjadi seperti berikut.

      ![76](https://user-images.githubusercontent.com/62317240/79000191-60495f00-7b76-11ea-8e6a-0f5dcc924d2c.PNG)

    * Tambahkan modul **Form** pada **app.module.ts**. Buka file tersebut dan sesuaikan kode dengan tambahan berikut.

      ![77](https://user-images.githubusercontent.com/62317240/79000287-88d15900-7b76-11ea-89c2-b8756e7cd516.PNG)

19. Membuat List Daftar Alamat Otomatis Diperbarui
    * Buka file **app.component.ts** dan sesuaikan kode menjadi seperti dibawah ini.
      
      ![79](https://user-images.githubusercontent.com/62317240/79000410-c33af600-7b76-11ea-9099-e07dfe906707.PNG)

20. Menampilkan Data
    * Sesuaiakan trigger pada tombol yang membuka dialog detail data pada file **app.component.html**.

      ![80](https://user-images.githubusercontent.com/62317240/79000527-fbdacf80-7b76-11ea-9921-d4e7489425e2.PNG)

    * Buka file **app.component.ts** dan sesuaikan kode dengan kode berikut.

      ![81](https://user-images.githubusercontent.com/62317240/79000589-1d3bbb80-7b77-11ea-9dcd-cb03bc2eb817.PNG)


    * Buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut.

      ![82](https://user-images.githubusercontent.com/62317240/79000651-36dd0300-7b77-11ea-951b-bf48cfc27033.PNG)


    * Buka file **detail-alamat.component.html** dan sesuaikan kode menjadi seperti berikut ini.

      ![83](https://user-images.githubusercontent.com/62317240/79000747-655ade00-7b77-11ea-84fa-7d3cb4555798.PNG)

21. Memperbarui Data
    * Buka file **app.component.html** dan pastikan tombol **Edit Data** sudah memuat perintah untuk membuka dialog, 
      dilengkapi dengan parameter item **(editAlamat(item))**.

      ![84](https://user-images.githubusercontent.com/62317240/79000862-a05d1180-7b77-11ea-8b16-e277989a1862.PNG)

    * Sesuaikan kode pada file **app.component.ts** sehingga fungsi untuk menampilkan dialog formulir menjadi seperti 
      berikut.  

      ![85](https://user-images.githubusercontent.com/62317240/79000951-ca163880-7b77-11ea-9c5a-ef3439aad493.PNG)

    * Sesuaikan file **tambah-alamat.component.ts** menjadi seperti di bawah ini.

      ![86](https://user-images.githubusercontent.com/62317240/79001017-f03bd880-7b77-11ea-9a11-4d6c00d02385.PNG)

    * Sesuaikan kode pada file **app.component.ts** menjadi seperti berikut ini.

      ![87](https://user-images.githubusercontent.com/62317240/79001123-224d3a80-7b78-11ea-831a-6cc2626bb95a.PNG)
    
22. Menghapus Data
    * Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada file **app.component.ts**. 
      Sesuaikan kode sehigga menjadi seperti berikut.

      ![88](https://user-images.githubusercontent.com/62317240/79001269-5de80480-7b78-11ea-8833-5cce907f5e3e.PNG)

    * Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data dengan kode berikut.

      <mat-menu #menu="matMenu">
            <button mat-menu-item (click)="detailAlamat(item)">Detail</button>
            <button mat-menu-item (click)="editAlamat(item)">Edit</button>
            <button mat-menu-item (click)="konfirmasiHapus(item.id)">Delete</button>
      </mat-menu>

23. Mendistribusikan Aplikasi ke Website
    * Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar 
      dapat dijalankan pada browser. Jalankan perintah **ng build --base-href ./**. Perintah tersebut akan menciptakan 
      folder **dist** pada proyek Angular.

      ![89](https://user-images.githubusercontent.com/62317240/79001548-d8b11f80-7b78-11ea-890c-ac1951b8c0ac.PNG)

    * File-file dibawah ini merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya 
      web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs 
      pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat.

      ![92](https://user-images.githubusercontent.com/62317240/79001736-33e31200-7b79-11ea-9a3d-5b3f09fee006.PNG)

    * Akses melalui browser dengan alamat **localhost/buku-alamat**. Itulah aplikasi Angular pertama yang berhasil 
      didistribusikan dalam web. File yang berada dalam folder **dist** tersebut dapat juga Anda taruh pada hosting web 
      sehingga dapat diakses melalui internet.

      ![94](https://user-images.githubusercontent.com/62317240/79002007-c08dd000-7b79-11ea-91fa-1ea28c630658.PNG)


      ![93](https://user-images.githubusercontent.com/62317240/79002099-f0d56e80-7b79-11ea-89a3-dd787d977c10.PNG)

   
      ![95](https://user-images.githubusercontent.com/62317240/79002157-13678780-7b7a-11ea-8cf0-51b0d9f78774.PNG)


      ![96](https://user-images.githubusercontent.com/62317240/79002239-3c881800-7b7a-11ea-925b-4634e20587b6.PNG)

      Sekian & Terimakasih :)




      

      
      

   
   












