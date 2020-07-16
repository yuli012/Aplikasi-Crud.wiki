Langkah-langkah melakukan operasi Create, Read , Update dan Delete ke database MySQL :
Sebelumnya kita sudah membuat login form menggunankan CodeIgneter 4 dan sekarang melanjutkan untuk membuat operasi Create, Read , Update dan Delete ke database MySQL. 
1. Membuat fungsi untuk menampilkan data pada M_user

 ![33](https://user-images.githubusercontent.com/62318770/87665515-e9df6e80-c71b-11ea-8007-293466366d07.JPG)

2. Membuat controller user

 ![34](https://user-images.githubusercontent.com/62318770/87665521-eba93200-c71b-11ea-9d75-22d76fff896f.JPG)

3. Membuat halaman user view pada folder views. tambahkan kode berikut

 ![35](https://user-images.githubusercontent.com/62318770/87665522-eba93200-c71b-11ea-9da9-4ddc0fe59e9d.JPG)
 ![38](https://user-images.githubusercontent.com/62318770/87665524-ecda5f00-c71b-11ea-9c2f-ac758ee3608e.JPG)

4. Membuat halamat tambah data pada folder views. tambahkan kode berikut

 ![39](https://user-images.githubusercontent.com/62318770/87665526-ed72f580-c71b-11ea-9571-1432515c398d.JPG)
 ![40](https://user-images.githubusercontent.com/62318770/87665528-ee0b8c00-c71b-11ea-9c07-8e18561534d0.JPG)

5. Membuat halaman edit data pada folder views. tambahkan kode berikut

 ![42](https://user-images.githubusercontent.com/62318770/87665534-eea42280-c71b-11ea-9f80-35810682e2c5.JPG)
 ![43](https://user-images.githubusercontent.com/62318770/87665536-ef3cb900-c71b-11ea-8729-1126f89836dd.JPG)
6. Membuat fungsi untuk menambah data pada model. tambahkan data pada M_user untuk membuat fungsi menyimpan data.

 ![44](https://user-images.githubusercontent.com/62318770/87665537-efd54f80-c71b-11ea-8f2c-5a1a0dd270c4.JPG)

7. Membuat fungsi menghapus data pada model tambahkan data pada M_user untuk membuat fungsi menghapus data.

 ![45](https://user-images.githubusercontent.com/62318770/87665538-f06de600-c71b-11ea-9fe8-620d4c642088.JPG)

8. Membuat fungsi untuk update data pada model tambahkan data pada M_user untuk membuat fungsi update data.

 ![46](https://user-images.githubusercontent.com/62318770/87665541-f1067c80-c71b-11ea-9f95-cc2275ce6ef9.JPG)

9. Tambahkan fungsi tambah data di controller user sebagai berikut.

 ![47](https://user-images.githubusercontent.com/62318770/87665542-f19f1300-c71b-11ea-8738-841088a61c83.JPG)

10. Membuat fungsi delete. pada user.php di folder controller tambahkan data sebagai berikut

 ![48](https://user-images.githubusercontent.com/62318770/87665545-f237a980-c71b-11ea-9b7c-5f5347f1ee16.JPG)

11. Membuat fungsi edit dan update data pada user.php di folder controller tambahkan data sebagai berikut

 ![49](https://user-images.githubusercontent.com/62318770/87665548-f237a980-c71b-11ea-9cbe-dc3ebfb6ed44.JPG)

12. Redirect dari login ke user. mengganti 'login' dengan 'user'

 ![50](https://user-images.githubusercontent.com/62318770/87665551-f2d04000-c71b-11ea-9876-b0685c976bf5.JPG)

Hasil
1. Tampilan login

![51](https://user-images.githubusercontent.com/62318770/87680040-c9221380-c731-11ea-83a4-45f21c964e27.JPG)

2. Halaman user

![52](https://user-images.githubusercontent.com/62318770/87681275-5a45ba00-c733-11ea-89de-f6b5a4679960.JPG)

3. Delete

![53](https://user-images.githubusercontent.com/62318770/87681280-5c0f7d80-c733-11ea-8ac3-29f012b0afdc.JPG)

![54](https://user-images.githubusercontent.com/62318770/87681282-5ca81400-c733-11ea-80d4-28eb6cd046f3.JPG)

![55](https://user-images.githubusercontent.com/62318770/87681284-5d40aa80-c733-11ea-82fd-e531a7ed7349.JPG)

4. Tambah data > save

![59](https://user-images.githubusercontent.com/62318770/87681292-5fa30480-c733-11ea-8313-80d8e2678bc0.JPG)

![60](https://user-images.githubusercontent.com/62318770/87681296-603b9b00-c733-11ea-8815-bac13c68a189.JPG)

![61](https://user-images.githubusercontent.com/62318770/87681298-603b9b00-c733-11ea-84ea-6329edcf8af4.JPG)

5. Edit data > save

![56](https://user-images.githubusercontent.com/62318770/87681286-5d40aa80-c733-11ea-8810-3de7e43c8aff.JPG)

![57](https://user-images.githubusercontent.com/62318770/87681287-5dd94100-c733-11ea-8ad3-b6b10d568c13.JPG)

![58](https://user-images.githubusercontent.com/62318770/87681288-5e71d780-c733-11ea-81aa-9e0407fa1f3f.JPG)

6. logout

![62](https://user-images.githubusercontent.com/62318770/87681301-60d43180-c733-11ea-93eb-a3008b33015d.JPG)

![63](https://user-images.githubusercontent.com/62318770/87681305-62055e80-c733-11ea-83e6-1261dfe09c6c.JPG)

![64](https://user-images.githubusercontent.com/62318770/87681314-63368b80-c733-11ea-93d2-b4b74acd17a7.JPG)

![65](https://user-images.githubusercontent.com/62318770/87681318-63cf2200-c733-11ea-9144-13bad899ac92.JPG)
