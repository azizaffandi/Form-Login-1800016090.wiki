Langkah-langkah membuat form login dengan menggunakan CodeIgniter.

1. Langkah yang pertama yaitu mendownload CodeIgniter 4

![1](https://user-images.githubusercontent.com/62317116/87036046-6a7e0680-c214-11ea-83ad-82b52f7c99af.JPG)

Selanjutnya yaitu diekstrak hasil download tadi lalu dipindahkan ke xampp pada folder htdocs. Setelah itu buka cmd untuk menjalankan dengan mengetikan perintah php spark serve

![2](https://user-images.githubusercontent.com/62317116/87036422-fd1ea580-c214-11ea-92ed-8c0ec5d4007a.JPG)

selanjutnya masuk ke browser untuk melihatnya

![3](https://user-images.githubusercontent.com/62317116/87036768-83d38280-c215-11ea-94de-8b83d2bcd744.JPG)

2. Sebelum membuat form login dengan CI 4, yang harus dilakukan yaitu membuat database terlebih dahulu

![4](https://user-images.githubusercontent.com/62317116/87103536-84a0fe80-c27f-11ea-850e-249dcb832381.JPG)

![5](https://user-images.githubusercontent.com/62317116/87103591-aef2bc00-c27f-11ea-9b7a-ab790a0479ef.JPG)

3. Selanjutnya, menghubungkan project CI dengan database yang telah dibuat dengan menulis kode seperti gambar dibawah

![6](https://user-images.githubusercontent.com/62317116/87103845-5b34a280-c280-11ea-9981-4701779f10f3.JPG)

4. Selanjutnya membuat file php didalam models dan menuliskan kodingan didalam file tersebut.

![7](https://user-images.githubusercontent.com/62317116/87103970-bebed000-c280-11ea-925c-0e1ff477377c.JPG)

5. Selanjutnya, membuat file baru didalam controllers dan menuliskan kodingan seperti gambar dibawah serta membuat file baru didalam folder views

![8](https://user-images.githubusercontent.com/62317116/87104352-d64a8880-c281-11ea-977c-ac09a9829bec.JPG)

![9](https://user-images.githubusercontent.com/62317116/87104577-8a4c1380-c282-11ea-8c10-bbc6d2cd9956.JPG)

6. Selanjutnya mencoba membuka didalam browser.

![10](https://user-images.githubusercontent.com/62317116/87104691-e0b95200-c282-11ea-84f9-edd7d8abfc76.JPG)

7. Selanjutnya, yaitu membuat function didalam login dengan menambahkan kode seperti dibawah ini.

![11](https://user-images.githubusercontent.com/62317116/87105022-f1b69300-c283-11ea-9226-19b5c6fa5d70.JPG)

Setelah itu membuat file baru didalam views dan menuliskan kodingan seperti gambar dibawah.

![12](https://user-images.githubusercontent.com/62317116/87105139-4e19b280-c284-11ea-8c13-45719964fa6e.JPG)

8. Selanjutnya, membuat controllers untuk menampilkan views tersebut.

![13](https://user-images.githubusercontent.com/62317116/87105321-caac9100-c284-11ea-9109-f625759332d3.JPG)

9. Selanjutnya membuka di browser untuk melihat tampilan ketika user berhasil login

![14](https://user-images.githubusercontent.com/62317116/87105436-3131af00-c285-11ea-8dd3-8dfc9857893d.JPG)

10. Selanjutnya, memberikan keterangan ketika user tersebut gagal login dengan masuk ke bagian login.php dan user_form.php dengan menambahkan kodingan seperti dibawh ini.

![15](https://user-images.githubusercontent.com/62317116/87105771-14e24200-c286-11ea-99d1-a63b0e3541cc.JPG)

dan untuk bagian user form menambahkan kodingan seperti dibawah ini.

![16](https://user-images.githubusercontent.com/62317116/87105898-5ecb2800-c286-11ea-9316-f6f75a469032.JPG)

11. Selanjutnya kembali ke browser untuk mencoba memasukan data yang salah.

![177](https://user-images.githubusercontent.com/62317116/87106028-aa7dd180-c286-11ea-9208-29bc656d8e64.JPG)

12. Dan selanjutnya yaitu mencoba memasukan dengan data yang benar.

![18](https://user-images.githubusercontent.com/62317116/87106249-32fc7200-c287-11ea-9348-93d281abcc10.JPG)

ketika berhasil masuk hasilnya yaitu seperti gambar dibawah ini.

![19](https://user-images.githubusercontent.com/62317116/87106251-35f76280-c287-11ea-91b6-dfb5c473e058.JPG)

13. Selanjutnya yaitu membuat logout dengan membuat function didalam login dengan menambahkan kode seperti dibawah ini.

![20](https://user-images.githubusercontent.com/62317116/87106425-9ededa80-c287-11ea-87f6-5439662b48fe.JPG)

Kemudian di dalam user_view.php menambahkan kodingan seperti gambar dibawah.

![21](https://user-images.githubusercontent.com/62317116/87106530-e2d1df80-c287-11ea-81c0-88a57602d29a.JPG)

14. Selanjutnya masuk ke browser dan mencoba untuk logout

![22](https://user-images.githubusercontent.com/62317116/87106622-10b72400-c288-11ea-9c14-db4d81709946.JPG)

dan ketika logout akan kembali ke halaman form login seperti gambar dibawah

![23](https://user-images.githubusercontent.com/62317116/87106723-41975900-c288-11ea-816e-c8c8957f70f9.JPG)








