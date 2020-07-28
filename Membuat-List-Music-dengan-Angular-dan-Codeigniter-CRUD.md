NAMA : SHOFIYAH SALAMAH

NIM : 1800016165

KELAS Praktikum/Teori: C



Langkah-Langkah Pengerjaan:

1. Pertama membuat aplikasi angular dengan mengetikkan ng music-list di cmd.

2. Setelah selesai pembuatan aplikasi jalankan perintah untuk masuk ke project aplikasi dengan mengetikkan cd ng music-list.

3. Lalu Untuk memastikan bahwa aplikasi Angular sudah berhasil dibuat, jalankan dengan mengetikkan ng s –open.

4. lalu membuat material design dengan mengetikkan perintah di cmd ng add @angular/material.

5. lalu masuk sublime untuk memulai mengcoding.

6. membuat codingan pada App.Component.html

   ![image](https://user-images.githubusercontent.com/62321226/88719521-9cb4c100-d14d-11ea-893f-4f8481d79f29.png)

7. membuat Codingan pada login.component.html

   ![image](https://user-images.githubusercontent.com/62321226/88719622-c79f1500-d14d-11ea-9608-f0e49aa6aa8c.png)

8. membuat Codingan pada login.component.ts

   ![image](https://user-images.githubusercontent.com/62321226/88719641-d1287d00-d14d-11ea-85d2-7987cffae83f.png)

9. membuat codingan pada login.component.css

   ![image](https://user-images.githubusercontent.com/62321226/88719676-de456c00-d14d-11ea-8d01-b7020d734213.png)

10. membuat codingan pada tambah.component.html

    ![image](https://user-images.githubusercontent.com/62321226/88719731-f321ff80-d14d-11ea-907d-aa3792a40823.png)
 
11. membuat codingan pada tambah.component.ts
   
    ![image](https://user-images.githubusercontent.com/62321226/88719781-0208b200-d14e-11ea-89e1-d27859684b15.png)

12. membuat codingan pada hapus.component.html

    ![image](https://user-images.githubusercontent.com/62321226/88719839-177ddc00-d14e-11ea-936e-fb62f2428906.png)

13. membuat codingan pada hapus component.ts

    ![image](https://user-images.githubusercontent.com/62321226/88719880-295f7f00-d14e-11ea-9386-8552b45f7933.png)

14. membuat codingan pada home.component.html

    ![image](https://user-images.githubusercontent.com/62321226/88719914-38463180-d14e-11ea-9861-4d880fd4f50a.png)

15. lalu membuat database di localhost/phpmyadmin. berikut tampilan database, beserta tablenya yang telah dibuat.

    ![image](https://user-images.githubusercontent.com/62321226/88719969-56139680-d14e-11ea-9369-8756008fe11f.png)
    ![image](https://user-images.githubusercontent.com/62321226/88720049-74799200-d14e-11ea-97a0-48bd6c287313.png)

16. lalu buka database.php untuk mengganti database dengan database yang telah dibuat, dibagian database isi dengan daftar_musik.

    ![image](https://user-images.githubusercontent.com/62321226/88720095-83f8db00-d14e-11ea-91f5-afb6721b0e7f.png)

17. membuat codingan pada Api.php agar nanti bisa tersambung pada database.

    ![image](https://user-images.githubusercontent.com/62321226/88720134-92df8d80-d14e-11ea-8e26-93cef3cbaa9a.png)

18. lalu membuat codingan di api.service.ts, untuk mpengkoneksian ke rest api.

    ![image](https://user-images.githubusercontent.com/62321226/88722341-45185480-d151-11ea-81fa-b4389ab811b9.png)

19. setelah itu ketikan di cmd dalam projek tersebut ng serve lalu akan muncul http://localhost:4200/. dan salin alamat tersebut pada browser

    ![image](https://user-images.githubusercontent.com/62321226/88720184-a5f25d80-d14e-11ea-8025-52d14077b6ac.png)

20. lalu masuk pada halaman login. berikut tampilan halaman login.

    ![image](https://user-images.githubusercontent.com/62321226/88722358-51041680-d151-11ea-81f8-6f3dee77c93c.png)

21. setelah itu masukan username dan password yang telah dibuat pada codingan.

    ![image](https://user-images.githubusercontent.com/62321226/88722380-58c3bb00-d151-11ea-9f72-ea199466d5f1.png)

22. lalu setelah mengklik login maka akan diarahkan pada halaman home.berikut tampilan halaman home yang dimana terdapat tambahdata, edit data, dan 
    delete data

    ![image](https://user-images.githubusercontent.com/62321226/88722397-61b48c80-d151-11ea-8945-ef9516ff4223.png)

23. untuk menambahkan data maka klik tambahkan musik, dan akan muncul seperti berikut.

    ![image](https://user-images.githubusercontent.com/62321226/88722452-72650280-d151-11ea-9c42-929daef744b4.png)

24. setelah menambahkan daftar musik lalu klik simpan setelah itu refresh terlebih dahulu, dan daftar playlist musik pun akan bertambah.

    ![image](https://user-images.githubusercontent.com/62321226/88722469-7c870100-d151-11ea-8693-badfeee041bf.png)

25. lalu untuk mengupdate data maka klik edit, setelah itu simpan, berikut tampilan edit.

    ![image](https://user-images.githubusercontent.com/62321226/88722494-86a8ff80-d151-11ea-945e-73f4f6bc5ef7.png)
    
26. berikut tampilan perubahan sebagai contoh akan mengedit pada daftar musik lagu let me down slowly dan diganti menjadi let me down baby, maka secara 
    otomatis akan terupdate sebagai berikut.

    ![image](https://user-images.githubusercontent.com/62321226/88722514-8e68a400-d151-11ea-8acf-89604110fbea.png)

27. untuk mendelete data maka klik hapus. contoh hapus pada lagu let me down baby. jika tidak jadi dihapus maka klik batal namun jika tetap ingin di 
    hapus klik lanjutkan hapus.

    ![image](https://user-images.githubusercontent.com/62321226/88722528-97597580-d151-11ea-95a9-17259a504f29.png)
    
28. berikut tampilan setelah data berhasil di delete.

    ![image](https://user-images.githubusercontent.com/62321226/88722540-9e808380-d151-11ea-8b16-3a85537fc746.png)