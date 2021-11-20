# Technical Design Document
# [Incremental Game]
link tdd lengkap: [TDD Incremental Game](https://docs.google.com/document/d/1ULnFWFwO1wqBzqKDm1EpkAWKE6OD6CcMyCYcMZX3IqQ/edit?usp=sharing)
## Introduction
Incremental game merupakan game casual idle clicker dimana player mengklik agar mendapat poin. Player sendiri memiliki tugas untuk mengumpulkan poin sebanyak-banyaknya. Poin-poin ini akan digambarkan sebagai gold di game ini. Game ini sendiri sudah diimplementasikan konsep firebase sederhana, dimana score pemain akan tersimpan ketika pemain menghubungkan perangkat ke jaringan seluler.
1.1 Purpose & Objective
Incremental game ditargetkan untuk para pemain casual, terutama bagi pemain yang menyukai game idle yang bisa dimainkan di sela-sela aktivitas luang pemain.
Target utama dari permainan ini adalah mengumpulkan koin sebanyak banyaknya dan membuka serta update level job. Job ini sendiri adalah salah satu cara untuk mempercepat pengumpulan koin
1.2 Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut : .
Menambahan koin ketika koin di click oleh pemain.
Membuka dan mengupgrade job tertentu 
Dapat mengumpulkan koin secara otomatis setiap detik berdasarkan jumlah koin persecond yang dimiliki pemain.
Meningkatkan jumlah koin yang didapatkan ketika koin diclick pemain sesuai level job.

## Technical Feature
### 2.1 Button click pada coin
Pada game, setiap kali sekitar koin ditekan maka akan ada pop up jumlah koin yang didapatkan koin pemain akan ditambahkan berdasarkan jumlah koin yang didapat.
#### 2.1.1 Implementation 1 – Button UI Unity
Setiap daerah sekitar coin di tekan maka akan ada pop up jumlah coin yang didapatkan oleh pemain berdasarkan besar koin yang didapatkan oleh pemain.
#### 2.1.2 Implementation 2 – Script untuk tombol UI
Setiap daerah sekitar coin di tekan maka akan ada pop up jumlah coin yang didapatkan oleh pemain berdasarkan besar koin yang didapatkan oleh pemain.
#### 2.1.3 Selected Implementation
Fitur button UI dari unity yang diletakan disekitar koin dan dibuat transparan agar pemain dapat melihat coin dan dapat menekan daerah sekitar koin untuk menambahkan jumlah coin pemain

### 2.2 Button upgrade/unlock job
Pada game, setiap kali sekitar koin ditekan maka akan ada pop up jumlah koin yang didapatkan koin pemain akan ditambahkan berdasarkan jumlah koin yang didapat.
#### 2.2.1 Implementation 1-Create prefab UI Button
Button upgrade/unlock job di buat menjadi prefabs agar ketika ingin menambahkan job tidak perlu membuat button baru.
#### 2.2.2 Implementation 2 – Script untuk membuka job tertentu
Membuat script agar setiap kali coin mencapai jumlah tertentu maka button upgrade atau unlock job akan terbuka dan ketika pemain mengupgrade atau membuka job tertentu jumlah koin akan berkurang serta jumlah coin persecond pemain akan bertambah dan even upgrade akan terkunci jika jumlah koin tidak mencukupi. Serta memunculkan job baru ketika job lama terbuka
#### 2.2.3 Selected Implementation
Mengubah button upgrade/unlock event menjadi sebuah prefabs bertujuan agar game objek yang fungsinya sama tidak terlalu menghabiskan ruang pada workspace, karena menduplikat fungsi yang sama. Dan juga untuk membuat event yang banyak tidak repot mengganti setiap button jika ada kesalahan, cukup mengganti text pada game manager

### 2.3 Save and load history local dan could dengan firebase
Pada game, setiap kali sekitar koin ditekan maka akan ada pop up jumlah koin yang didapatkan koin pemain akan ditambahkan berdasarkan jumlah koin yang didapat.
#### 2.3.1 Implementation 1 - save and load history local
Pemain dapat menyimpan data permainan terakhirnya ke dalam memori dengan file khusus untuk menyimpan data permainan, serta dapat melanjutkan permainan terakhir jika data permainan ditemukan pada memori pemain
#### 2.3.2 Implementation 2 – save and load firebase
Setiap kali dalam waktu tertentu jika pemain terhubung ke jaringan seluler maka pemain data pemain akan tersimpan secara otomatis kedalam file could google
#### 2.3.3 Selected Implementation
Menggunakan firebase agar data pemain dapat disimpan melalui could dan tersimpan ke cloud google. Agar lebih aman ,terjamin, dan terhindar dari data corrupt.
