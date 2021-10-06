# **Technical Design Document**


# **INCREMENTAL GAME**

**Content version history**

| **Time** | **Ver** | **Author** | **Changes/improvement** |
| --- | --- | --- | --- |
| **9-14-2021** | 0.0 | Ari | Penambahan BGX dan SFX |
| **10-01-2021** | 0.1 | Ari | Penambahan fitur save &amp; load dan menggunakan firebase untuk mangambil data dari cloud. |



1. **Introduction**

Incremental Game adalah sebuah game dimana player akan mendapatkan gold dengan cara klik area sebanyak-banyaknya dan mendapat achievement dengan ketentuan gold yang dimiliki.

  1.1 _ **Purpose &amp; Objective** _

Target incremental game ini adalah membuat player memiliki gold sebanyak-banyaknya dan telah unlock semua resource yang ada beserta dengan achievementnya.

  1.2 _ **Project Scope** _

Pada game ini akan diimplementasikan fitur-fitur, :

- Auto collect.
- Unlock resource yang didapat akan menambah banyaknya gold per klik.
- Upgrade level resource akan mendapat lebih banyak gold per klik dari sebelumnya.
- Achievement saat unlock resource.
- Save &amp; load, dari local storage dan cloud storage dengan implementasi firebase.

2. **Technical Overview**
  2.1 _ **Target System Requirements** _

**Platform/OS** : Android 4.1 API Level 16

**RAM** : 512MB

  2.2 _ **Tools Used** _

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Programmer** | Unity | **Ver 2018.3.3f1** |


  2.3 _ **Engines &amp; Middleware** _

Game ini dibuat dengan menggunakan Unity 2D Game Engine.

  2.4 _ **File Format** _

| **File type** | **Extension** | **Description** |
| --- | --- | --- |
| **Asset** | .png | Image used in game |
| **Code script** | .cs | Script |

  2.5 _ **Technical Code** _
    2.5.1 **Technical specification**

| **Type** | **Description** |
| --- | --- |
| **Platform :** | PC/Android Mobile |
| **Programming Language :** | C# |

3. **Technical Feature**
  3.1 _ **Auto Collect System** _

_Nantinya, fitur ini akan dibuat dengan auto collect gold yang akan gold bertambah otomatis secara berkala setiap 2 detik._

    3.1.1 **Solution 1**

Membuat script yang akan mensimulasikan percentage auto collect dan setting tiap berapa detik sistem auto collect ini dipanggil.



  3.2 _ **Unlock Resource** _

_Di game ini, akan dibuat beberapa resource dan pada gold yang ditentukan player dapat unlock resource tersebut untuk menambah jumlah gold perklik._

    3.2.1 **Solution 1**

Membuat script dengan logika apabila gold mencapai angka tertentu maka resource dapat di unlock



_Solusi yang dipilih dan alasannya_

4. **Technical Design**
  4.1 _ **Class Diagram** _

![](https://github.com/azzahri/Tugas-Programming-9/blob/main/class%20diagram.png)

  4.2 _ **Activity Diagram** _

![](https://github.com/azzahri/Tugas-Programming-9/blob/main/activity%20diagram.png)

