# Confidentiality (Kerahasiaan)

Kerahasiaan data adalah aspek penting dalam keamanan informasi yang memastikan bahwa data hanya dapat diakses oleh pihak yang berwenang. Dalam konteks database, kerahasiaan melibatkan penggunaan teknik enkripsi untuk melindungi data baik saat transit maupun saat tidak aktif. Berikut adalah bagaimana **Azure SQL** dan **MySQL** menangani kerahasiaan data.

## Azure SQL

### Enkripsi Data dalam Transit
Azure SQL menggunakan **Transport Layer Security (TLS)** untuk mengenkripsi data yang dikirim antara klien dan server. TLS melindungi data dari penyadapan dan serangan man-in-the-middle, sehingga memastikan bahwa informasi yang ditransfer tetap aman selama perjalanan.

### Enkripsi Data Tidak Aktif
Azure SQL menerapkan **Transparent Data Encryption (TDE)** untuk melindungi data yang disimpan di disk. TDE mengenkripsi seluruh database, termasuk file log dan file data, sehingga data tidak dapat dibaca tanpa kunci enkripsi yang tepat. Ini membantu melindungi data dari akses tidak sah, terutama jika media penyimpanan dicuri atau diakses oleh pihak yang tidak berwenang.

### Fitur Always Encrypted
Salah satu fitur unggulan Azure SQL adalah **Always Encrypted**, yang memungkinkan data sensitif, seperti nomor kartu kredit atau informasi identitas pribadi, tetap terenkripsi bahkan saat digunakan. Dengan Always Encrypted:
- Data hanya dapat didekripsi oleh aplikasi yang memiliki kunci enkripsi.
- Melindungi data dari pengguna dengan hak istimewa tinggi, termasuk administrator database.  
Ini memberikan lapisan perlindungan tambahan terhadap kebocoran data dan penyalahgunaan.

### Manajemen Kunci
Azure SQL menyediakan opsi untuk mengelola kunci enkripsi dengan aman, termasuk integrasi dengan **Azure Key Vault**. Ini memungkinkan organisasi untuk:
- Menyimpan dan mengelola kunci enkripsi secara terpusat.
- Mengontrol akses ke kunci tersebut dengan aman.

## MySQL

### Enkripsi Data dalam Transit
MySQL mendukung enkripsi data dalam transit menggunakan **SSL/TLS**, memastikan bahwa data yang dikirim antara klien dan server tetap aman dari penyadapan dan serangan man-in-the-middle, mirip dengan Azure SQL.

### Enkripsi Data Tidak Aktif
MySQL menyediakan dukungan untuk enkripsi data tidak aktif, memungkinkan pengguna untuk mengenkripsi tabel dan kolom tertentu. Namun:
- Implementasi enkripsi MySQL tidak sekomprehensif Azure SQL.
- MySQL menggunakan enkripsi berbasis plugin, yang dapat lebih rumit dan tidak seefisien TDE di Azure SQL.

### Keterbatasan dalam Perlindungan Data Sensitif
Meskipun mendukung enkripsi, fitur enkripsi MySQL memiliki beberapa keterbatasan:
- Tidak memiliki fitur setara dengan **Always Encrypted**.
- Data sensitif dapat didekripsi dan diakses oleh pengguna dengan hak istimewa tinggi, termasuk administrator database.  
Hal ini meningkatkan risiko kebocoran data jika pengguna tidak berwenang mendapatkan akses ke data sensitif.

### Manajemen Kunci
MySQL memiliki opsi untuk mengelola kunci enkripsi, tetapi:
- Tidak sekomprehensif **Azure Key Vault**.
- Pengguna harus mengelola kunci secara manual, yang dapat menambah kompleksitas dan risiko jika tidak dilakukan dengan benar.

## Kesimpulan

- **Azure SQL** menawarkan solusi kerahasiaan yang lebih komprehensif dan aman, dengan:
  - Dukungan untuk enkripsi data dalam transit dan tidak aktif melalui TDE.
  - Fitur **Always Encrypted** yang melindungi data sensitif bahkan saat digunakan.
  - Manajemen kunci yang aman melalui Azure Key Vault.  
  Ini menjadikannya pilihan yang lebih baik untuk organisasi yang memerlukan perlindungan data yang kuat dan manajemen kunci yang efisien.

- **MySQL**, meskipun mendukung enkripsi data dalam transit dan enkripsi data tidak aktif, tidak memiliki fitur sekuat Azure SQL dalam hal perlindungan data sensitif. Pengguna MySQL mungkin perlu mempertimbangkan solusi tambahan atau praktik terbaik untuk meningkatkan kerahasiaan data mereka, terutama dalam lingkungan yang memerlukan perlindungan data yang ketat.

# Integritas (Integrity)

**Integritas data** adalah konsep penting dalam manajemen database yang memastikan bahwa data tetap akurat, konsisten, dan dapat diandalkan sepanjang siklus hidupnya. Berikut ini adalah bagaimana **Azure SQL** dan **MySQL** menangani integritas data:

---

## **Azure SQL**

### 1. Dukungan untuk Transaksi ACID:
- **Atomicity (Atomisitas):**  
  Menjamin bahwa semua operasi dalam transaksi dieksekusi sepenuhnya atau tidak sama sekali. Jika salah satu bagian dari transaksi gagal, seluruh transaksi dibatalkan untuk mencegah inkonsistensi.
- **Consistency (Konsistensi):**  
  Memastikan bahwa database berpindah dari satu keadaan yang valid ke keadaan yang valid lainnya, dengan mematuhi aturan seperti kunci primer dan kunci asing. Jika aturan ini dilanggar, transaksi ditolak.
- **Isolation (Isolasi):**  
  Menjamin bahwa transaksi yang berjalan secara bersamaan tidak saling mempengaruhi. Transaksi lain tidak dapat melihat hasil dari transaksi yang sedang berlangsung sampai selesai, mencegah kondisi balapan.
- **Durability (Daya Tahan):**  
  Setelah transaksi berhasil, perubahan data akan tetap ada meskipun terjadi kegagalan sistem. Azure SQL menggunakan log transaksi untuk memastikan daya tahan ini.

### 2. Kontrol Akses Berbasis Peran:
Azure SQL menggunakan **Role-Based Access Control (RBAC)**, yang memungkinkan administrator memberikan izin sesuai peran pengguna.  
Contoh: Pengguna dengan peran *read-only* tidak dapat mengubah data, sehingga mengurangi risiko kesalahan atau penyalahgunaan.

### 3. Fitur Audit dan Pelacakan:
Azure SQL memiliki fitur audit yang memungkinkan pelacakan aktivitas di database, seperti perubahan data, akses pengguna, dan operasi lainnya.  
Fitur ini penting untuk kepatuhan terhadap regulasi dan deteksi aktivitas mencurigakan.

---

## **MySQL**

### 1. Dukungan untuk Transaksi ACID:
MySQL mendukung transaksi ACID tergantung pada **mesin penyimpanan** yang digunakan:
- **InnoDB:** Mendukung penuh ACID.
- **MyISAM:** Tidak mendukung ACID.

**Detail Dukungan ACID:**
- **Atomicity:** Menjamin bahwa semua operasi dalam transaksi dieksekusi sepenuhnya atau tidak sama sekali.
- **Consistency:** Menjaga konsistensi data dengan mematuhi batasan yang telah ditetapkan.
- **Isolation:** Menawarkan beberapa tingkat isolasi yang dapat dikonfigurasi, meskipun dapat memengaruhi kinerja.
- **Durability:** Menggunakan log binari untuk memastikan data yang disimpan tidak hilang.

### 2. Mekanisme untuk Menjaga Integritas Data:
- **Kunci Primer dan Kunci Asing:**  
  - **Kunci primer** memastikan setiap baris dalam tabel unik.
  - **Kunci asing** memastikan hubungan antar tabel tetap konsisten.
- **Batasan (Constraints):**  
  Mendukung fitur seperti NOT NULL, UNIQUE, dan CHECK untuk menjaga integritas data.

### 3. Audit dan Pelacakan:
MySQL memiliki fitur audit terbatas, seperti log binari dan log umum. Namun, fitur ini tidak sekomprehensif Azure SQL. Pengguna mungkin memerlukan alat pihak ketiga untuk kemampuan audit yang lebih baik.

---

## **Kesimpulan**
- **Azure SQL**:  
  Menawarkan mekanisme yang lebih kuat dan komprehensif untuk menjaga integritas data, dengan dukungan penuh untuk transaksi ACID, RBAC, dan fitur audit yang mendalam. Cocok untuk aplikasi yang memerlukan tingkat integritas tinggi dan kepatuhan terhadap regulasi.

- **MySQL**:  
  Meskipun mendukung transaksi ACID dan memiliki mekanisme integritas data, fitur audit dan pelacakannya lebih lemah dibandingkan Azure SQL. Pengguna mungkin perlu menggunakan alat tambahan untuk memenuhi kebutuhan audit dan pemantauan.

---

# Perbedaan Azure SQL dan MySQL Berdasarkan Karakteristik Informasi

| **Karakteristik**   | **Azure SQL**                                                                                                 | **MySQL**                                                                                           |
|----------------------|-------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| **Authenticity**     | - Mendukung autentikasi berbasis username-password.                                                         | - Mendukung autentikasi berbasis username-password.                                                 |
|                      | - Mendukung autentikasi Microsoft Entra (Azure Active Directory) untuk manajemen identitas terpusat.        | - Mendukung plugin autentikasi tambahan seperti LDAP dan Kerberos.                                  |
|                      | - Mendukung autentikasi multifaktor (MFA) untuk meningkatkan keamanan.                                      | - Tidak mendukung autentikasi multifaktor secara bawaan.                                            |
|                      | - Kontrol akses berbasis peran (RBAC) untuk pengaturan izin yang granular.                                  | - Pengaturan izin dilakukan secara lokal di tiap instance, sehingga lebih kompleks.                 |
| **Confidentiality**  | - Menggunakan Transport Layer Security (TLS) untuk mengenkripsi data dalam transit.                         | - Menggunakan SSL/TLS untuk mengenkripsi data dalam transit.                                        |
|                      | - Transparent Data Encryption (TDE) untuk mengenkripsi seluruh database secara otomatis.                    | - Mendukung enkripsi data tidak aktif, tetapi pengaturannya berbasis plugin dan kurang efisien.     |
|                      | - Always Encrypted melindungi data sensitif bahkan saat digunakan.                                          | - Tidak memiliki fitur setara dengan Always Encrypted untuk perlindungan data sensitif.             |
|                      | - Manajemen kunci terpusat melalui Azure Key Vault.                                                        | - Kunci enkripsi dikelola secara manual, dengan risiko lebih tinggi jika tidak dilakukan dengan benar.|
| **Integrity**        | - Mendukung fitur enkripsi dan hashing untuk memastikan integritas data selama penyimpanan dan transfer.     | - Mendukung fitur hashing dan checksum, tetapi bergantung pada implementasi manual pengguna.         |
|                      | - Integrasi dengan layanan Azure lain untuk audit log dan pemantauan.                                      | - Menyediakan log audit, tetapi fitur integrasi dan otomatisasi lebih terbatas dibandingkan Azure SQL.|
|                      | - Pemulihan data lebih terintegrasi melalui fitur bawaan Azure SQL.                                        | - Memerlukan konfigurasi tambahan untuk memastikan pemulihan data yang aman.                        |

---

## Referensi
1. [Maximizing Data Security with Azure SQL: Best Practices](https://www.qservicesit.com/maximizing-data-security-with-azure-sql-best-practices)  
2. [Azure SQL Database Security Overview](https://learn.microsoft.com/en-us/azure/azure-sql/database/security-overview?view=azuresql)  
3. [MySQL vs SQL Server: A Comprehensive Comparison of Two Leading Relational Database Management Systems](https://www.sprinkledata.com/blogs/mysql-vs-sql-server-a-comprehensive-comparison-of-two-leading-relational-database-management-systems)  
4. [Azure SQL Database Security Best Practice](https://learn.microsoft.com/id-id/azure/azure-sql/database/security-best-practice?view=azuresql)  
5. [MySQL vs Azure SQL Database: Cost, Security, and Compatibility Considerations](https://www.ifourtechnolab.com/blog/mysql-vs-azure-sql-database-cost-security-and-compatibility-considerations)  
6. [MySQL vs Azure SQL Database: Understanding Needs, Factors, and Performance Metrics](https://www.ifourtechnolab.com/blog/mysql-vs-azure-sql-database-understanding-needs-factors-and-performance-metrics)  






