
# Content version history
<table>
<tr>
<th>Time</th>
<th>Ver</th>
<th>Author</th>
<th>Changes/improvement</th>
</tr>
<tr>
<td>10-09-2021</td>
<td>0.0</td>
<td>Alifian Putra Sugiharto</td>
<td> Incremental Game</td>
</tr>
<tr>
<td> 30-10-2021</td>
<td>0.1</td>
<td>Alifian Putra Sugiharto</td>
<td>Incremental game with firebase sederhana</td>
</tr>
</table> <br>

# Table of Content

<a href = "">Table of Content <br>
<a href = "">Template Version history1 <br>
<a href = "">Content version history2 <br>
<a href = "">Table of Content3 <br>
<a href = "">1Introduction <br>
<a href = "">2Technical Overview <br>
<a href = "">2.1Target System Requirements <br>
<a href = "">2.2Tools Used <br>
<a href = "">2.3Engines & Middleware <br>
<a href = "">2.4File Format <br>
<a href = "">2.5Technical Code <br>
<a href = "">3Technical Feature <br>
<a href = "">3.1 Unlock Resource <br>
<a href = "">3.1.1 Selected Implementation <br>
<a href = "">3.2 Upgrade Level Resource <br>
<a href = "">3.2.1 Selected Implementation <br>
<a href = "">3.3 Auto Collect Coin <br>
<a href = "">3.3.1 Selected Implementation <br>
<a href = "">3.4 Tap to Collect Coin <br>
<a href = "">3.4.1 Selected Implementation <br>
<a href = "">3.5 Achievment <br>
<a href = "">3.5.1 Selected Implementation<br>
<a href = "">3.6 Local Save Game <br>
<a href = "">3.6.1 Selected Implementation<br>
<a href = "">3.7 Cloud Save Game<br>
<a href = "">3.7.1 Selected Implementation<br>
<a href = "">4 Technical Design<br>
<a href = "">4.1 Diagram Class<br>
<a href = "">4.2 Diagram Activity<br>
<a href = "">4.3 Database Diagram8<br>
<a href = "">5. Administrative Data<br>
<a href = "">6. Other Note<br>

<br>

## 1. Introduction
Incremental Game merupakan game yang bergenre casual yang dimana player harus men-tap tap layar agar bisa mendapatkan uang guna untuk unlock level selanjutnya. Jika sudah unlock semua player bisa mengupgrade setiap resources nya. Game ini mengimplementasikan konsep inheritance dalam Object-Oriented Programing

## 1.1 Purpose & Objective
Incremental Game merupakan game casual yang dimana di targetkan untuk user yang tidak terlalu bermain game atau hanya untuk menghabiskan waktu. Incremental merukan game yang kategori Idle, Game ini hanya mengumpulkan uang untuk bisa mengupgrade resources selanjutnya. Cara mengumpulkan uang nya dengan cara tap tap pada koin yang berputar. 
## 1.2 Project Scope
Pada game ini diimplementasikan fitur-fitur berikut : <br>
•	Upgrade Resources atau level<br>
•	Unlock Resources<br>
•	Auto Collect<br>
•	Tap Gold<br>
•	Achievment<br>
•	Save Game Local<br>
•	Save Game Cloud<br>

## 2. Tecnical Overview <br>
## 2.1 Target System Requirements <br>
Platform/OS: Android 4.1 Jelly Bean API Level 16 <br>
RAM: 512
## 2.2 Tools Used <br>
<table>
<tr>
<th>Users</th>
<th>Tool</th>
<th>Use</th>
</tr>
<tr>
<td>Prog</td>
<td>SDK</td>
<td>Android API Level 18</td>
</tr>
<tr>
<td>Prog</td>
<td>Unity</td>
<td>2018.4.36.f1</td>
</tr>
<tr>
<td>Prog</td>
<td>Firebase SDK/</td>
<td>Firebase Unity SDK</td>
</tr>
</table>
<br>

## 2.3 Engines & Middleware
Deskripsi mengenai engine yang digunakan dan middleware bila perlu
Game ini akan dibuat dengan menggunakan Unity2D game engine. Firebase digunakan untuk menyimpan data ke banyak user

## 2.4 File Format
<table>
<tr>
<th>File Type</th>
<th>Extension</th>
<th>Description</th>
</tr>
<tr>
<td>Asset</td>
<td>.png</td>
<td>Image used in game</td>
</tr>
<tr>
<td> Code Script</td>
<td>.cs</td>
<td>Game Script</td>
</tr>
</table>
<br>

## Technical Feature 
## 3.1. Unlock Resource
Resource dalam Incremental game ini terdiri dari : <br>
•	Click<br>
•	Intern<br>
•	Developer<br>
•	Manager<br>

Dari keempat resources yang sudah unlock yaitu click. Jika ingin unlock resources maka harus mengumpulkan uang.

## 3.1.1. Selected Implementation 
Setiap resources unlock cost Ketika game objeck tersebut aktif maka resource akan mewakili game object resource unlock cost tersebut akan unlock atau terbuka

## 3.2	Upgrade Level Resource
Setiap Resources dapat di tambahkan levelnya atau di upgrade dengan coin. Sehingga coin yang akan didapatkan dari resource akan lebih banyak.

## 3.2.1. Selected Implementation
Tingkat level disimpan di dalam property pada kelas masing-masing resource dengan access private. Setiap button "Upgrade" diklik maka level dinaikkan satu.

## 3.3. Auto-Collect Coin
Player akan mendapatkan coin secara otomatis tanpa perlu tap ikon koin setiap detik. Jumlah coin yang didapatkan per detik adalah 1 dari output gold normal atau tap coin

## 3.3.1. Selected Implementation
Game manager akan mengeksekusi fungsi auto-collect atau auto mengambil coin setiap detik. Dalam fungsi tersebut berisi menghitung jumlah coin yang didapat lalu tambahkan ke total coin di game manager.

## 3.4. Tap to Collect Coin
Player dapat tap-tap pada coin yang berputar di layer untuk mendapatkan coin yang lebih banyak. Banyaknya coin uang didapatkan setiap tap adalah output dari gold resources yang sudah terunlock.

## 3.4.1 Selected Implementation 1 - Tap Area
Dengan membuat game object Tap Area yang mencakup semua area yang dapat di tap oleh player akan mendapatkan coin tambahan.

## 3.5. Achievement
Player akan mendapatkan achievement atau penghargaan di setiap unlock resource baru.

## 3.5.1. Selected Implementation 
Buat singleton guna untuk meng-handle ketika player unlock resource baru. Karena hanya diperlukan satu instance

## 3.6. Local Save Game
Keseluruhan progress pada player akan disimpan di sebuah file save game, sehingga tidak akan kereset progressnya ketika game dikeluarkan.

## 3.6.1. Selected Implementation 
PlayerPrefs dapat digunakan untuk menyimpan save game. Lalu membuat juga file save game secara manual agar dapat di enkripsi dengan metode apapun. Saves game menggunakan playpref dapat lebih cepat dan sudah di dukung Unity

## 3.7. Cloud Save Game
Menyimpan game lokal yang akan dikirim di server cloud atau awan dengan menggunakan firebase.

## 3.7.1. Selected Implementation 
File penyimpanan game akan dikirim ke Storage Firebase. Implementasi ini memerlukan Firebase Unity SDK. Alasannya file penyimpanan game disimpan di storage firebase, dikarenakan lebih mudah di-implementasikan dan di firebase sudah di desain untuk aplikasi mobile.

<br>


## 4. Technical Design
## 4.1 Diagram Class<br>
![](https://github.com/alifianputrasugiharto/Implementasi_Firebase_Sederhana/blob/main/Digram%20Active.jpg)

## 4.2 Activity Diagram<br>
![](https://github.com/alifianputrasugiharto/Implementasi_Firebase_Sederhana/blob/main/Flowchart%20Incremental.png)

<br>

## 5. Administrative Data<br>
## 5.1 Firebase<br>
<table>
<tr>
<th>Email</th>
</tr>
<tr>
<td>Kirim pesan ke alifianputra376@gmail.com untuk mengetahui informasi lebih lanjut</td>
</tr>
</table>

<br>

## 6. Other Notes
TDD (Technical Document Design) guna untuk menyelesaikan tugas DILo game academy

		
			


			
