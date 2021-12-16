Technical Design Document
 [Incremental Game]





















 
Content version history

Time	Ver	Author	Changes/improvement
16-12-2021	0.0	Firman	Initial Document
			
			


 
Table of Content
Template Version history1
Content version history2
Table of Content3
1Introduction4
2Technical Overview4
2.1Target System Requirements4
2.2Tools Used4
2.3Engines & Middleware5
2.4File Format5
2.5Technical Code5
3Technical Feature5
3.1Feature A5
3.2Feature B6
4Technical Design6
4.1System Architecture6
4.2Class Diagram7
4.3Database Diagram8
5Administrative Data8
5.1Server8
5.2Database8
5.3Other8
6Reusable Codes8
6.1FB Module8
6.2Blablabla Module9
7Other Notes9
￼
 
1	Introduction
Incremental Game merupakan sebuah game incremental yang dimana player mendapatkan poin dari menekan/click sebuah objek tertentu. Poin ini dapat digunakan player untuk melakukan upgrade yang berguna untuk menaikkan poin yang didapatkan di setiap click.

1.1	Purpose & Objective
Incremental game ditargetkan untuk pemain casual dengan gameplay yang simple dan mudah untuk dimainkan. Target utama dalam game ini adalah membuka semua upgrade dan mendapatkan poin sebanyak banyaknya.


1.2	Project Scope

Pada game ini akan diimplementasikan fitur-fitur berikut:
•	Bertambahnya poin saat player menekan
•	UI yang berubah ketika poin tertentu berhasil tercapai
•	Mengubah poin per tap setelah melakukan upgrade
•	Auto collect system
•	Menampilkan UI/teks saat menekan objek/mendapatkan pencapaian

2	Technical Overview
2.1	Target System Requirements
Platform/OS: : Android 4.1 API level 16
RAM:512MB
2.2	Tools Used
Users	Tool	Use
Programmer	Java SDK	Jdk_v1.8.0 and jre_v1.8.0
Programmer	Unity	Ver 2020.3.6f1
2.3	Engines & Middleware
Game ini akan dibuat menggunakan Unity2D game engine.

2.4	File Format
File type	Extension	Description
Assets	.png	Image used in game
Code script	.cs	Program scripts

2.5	Technical Code
2.5.1	Technical specification
Type	Description
Platform:	Android Mobile
Programming language	C#

 

3	Technical Feature
3.1	Bertambahnya poin saat pemain menekan

Pada game ini poin (gold) player akan bertambah saat player menekan objek

3.1.1	Solution 1 
Membuat tap area yang di assign pada objek yang sudah ditentukan agar saat player menekan area tersebut akan menambah poin player.

3.1.2	Solution 2
Membuat game objek baru yang tak terlihat sebagai area yang dapat ditekan player
3.1.3	Selected Implementation

Tap area akan digunakan untuk menerima input dari player karena kita dapat mencover seluruh area objek dan menyatu dengan objek kita

3.2	Upgrade

Pada game ini pemain dapat melakukan upgrade untuk menambah poin yang didapatkan per/tap setelah poin player cukup untuk melakukan upgrade
3.2.1	Solution 1  
Membuat UI upgrade dengan keterangan poin yang dibutuhkan yang dimana UI akan berubah ketika item menjadi upgradeable
3.2.2	Solution 2
Membuat UI dengan tampilan sama
3.2.3	Selected Implementation
Membuat tampilan UI yang berbeda akan lebih user friendly karena player dapat mengetahui dengan jelas jika dapat melakukan upgrade tanpa harus melihat keterangan poin yang diperlukan



4	Technical Design
4.1	Class Diagram
https://drive.google.com/file/d/1uaF1rBPaTwwTYdPd10BnRv71HeR8K4Ub/view
 
4.2	Activity Diagram
 
[ACtivityDiagram](https://drive.google.com/file/d/1Ncltrih5LERSTgszdWv--3_duwQ151SA/view)



5	Administrative Data
5.1	Server
Item	Value	Note
Host IP		
Domain name		
Username		
Password		
5.2	Database
Item	Value	Note
Host IP		
Domain name		
Server username		
Sserver password		
DB username		
DB password		
5.3	Other
Item	Value	Note
Google store account		
Apple developer id		
Username		
Password		




* 