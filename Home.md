Technical Design Document - Incremental Game



**# Content version history**

Time	Ver	Author	Changes/improvement
9-14-2021	0.0	Ari	Penambahan BGX dan SFX
10-01-2021	0.1	Ari	Penambahan fitur save & load dan menggunakan firebase untuk mangambil data dari cloud.
			

**# 1	Introduction**

Incremental Game adalah sebuah game dimana player akan mendapatkan gold dengan cara klik area sebanyak-banyaknya dan mendapat achievement dengan ketentuan gold yang dimiliki.

1.1	Purpose & Objective

Target incremental game ini adalah membuat player memiliki gold sebanyak-banyaknya dan telah unlock semua resource yang ada beserta dengan achievementnya.

1.2	Project Scope

Pada game ini akan diimplementasikan fitur-fitur, :
-	Auto collect.
-	Unlock resource yang didapat akan menambah banyaknya gold per klik.
-	Upgrade level resource akan mendapat lebih banyak gold per klik dari sebelumnya.
-	Achievement saat unlock resource.
-	Save & load, dari local storage dan cloud storage dengan implementasi firebase.

**# 2	Technical Overview**

2.1	Target System Requirements
Platform/OS: Android 4.1 API Level 16
RAM: 512MB

2.2	Tools Used
Users	Tool	Use
Programmer	Unity	Ver 2018.3.3f1
		
2.3	Engines & Middleware
Game ini dibuat dengan menggunakan Unity 2D Game Engine.

2.4	File Format
File type	Extension	Description
Asset	.png	Image used in game
Code script	.cs	Script


2.5	Technical Code
2.5.1	Technical specification
Type	Description
Platform :	PC/Android Mobile
Programming Language :	C#

**# 3	Technical Feature**
3.1	Auto Collect System
Nantinya, fitur ini akan dibuat dengan auto collect gold yang akan gold bertambah otomatis secara berkala setiap 2 detik.
3.1.1	Solution 1  
Membuat script yang akan mensimulasikan percentage auto collect dan setting tiap berapa detik sistem auto collect ini dipanggil.
3.1.2	Solution 2
3.1.3	Selected Implementation

Solusi yang dipilih dan alasannya

3.2	Unlock Resource
Di game ini, akan dibuat beberapa resource dan pada gold yang ditentukan player dapat unlock resource tersebut untuk menambah jumlah gold perklik.
3.2.1	Solution 1  
Membuat script dengan logika apabila gold mencapai angka tertentu maka resource dapat di unlock
3.2.2	Solution 2
3.2.3	Selected Implementation

Solusi yang dipilih dan alasannya

**# 4	Technical Design**
4.1	Class Diagram
![](https://github.com/azzahri/Tugas-Programming-9/blob/main/class%20diagram.png)

**# 4.2	Activity Diagram**

![](https://raw.githubusercontent.com/azzahri/Tugas-Programming-9/main/activity%20diagram.png)