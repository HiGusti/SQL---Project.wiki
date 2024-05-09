Judul: Contoh Perintah SQL dalam Slide PowerPoint

Slide 2 - Pengenalan 

SQL (Structured Query Language) adalah bahasa pemrograman yang digunakan untuk mengelola dan mengakses data dalam database.
SQL memungkinkan kita untuk melakukan berbagai operasi seperti membuat, membaca, memperbarui, dan menghapus data.
Perintah SQL Dasar
Berikut adalah beberapa perintah SQL dasar:

Dengan senang hati, saya akan memberikan penjelasan mengenai perintah SQL Server dan fungsi seluruh perintah SQL beserta contoh sintaksnya.

SELECT:
Fungsi: Digunakan untuk memilih data dari satu atau lebih tabel.
Contoh:

SELECT * FROM Customers;
SELECT CustomerName, City FROM Customers;
INSERT:
Fungsi: Digunakan untuk memasukkan data baru ke dalam tabel.
Contoh:

INSERT INTO Customers (CustomerName, Address, City, PostalCode, Country)
VALUES ('John Doe', '123 Main St', 'New York', '10001', 'USA');
UPDATE:
Fungsi: Digunakan untuk mengubah data yang sudah ada dalam tabel.
Contoh:

UPDATE Customers
SET Address = '456 Oak St'
WHERE CustomerName = 'John Doe';
DELETE:
Fungsi: Digunakan untuk menghapus data dari tabel.
Contoh:

DELETE FROM Customers
WHERE CustomerName = 'John Doe';
CREATE TABLE:
Fungsi: Digunakan untuk membuat tabel baru dalam database.
Contoh:

CREATE TABLE Customers (
    CustomerID int PRIMARY KEY,
    CustomerName varchar(255),
    Address varchar(255),
    City varchar(255),
    PostalCode varchar(255),
    Country varchar(255)
);
ALTER TABLE:
Fungsi: Digunakan untuk mengubah struktur tabel yang ada.
Contoh:

ALTER TABLE Customers
ADD Email varchar(255);
DROP TABLE:
Fungsi: Digunakan untuk menghapus tabel yang ada.
Contoh:

DROP TABLE Customers;
JOIN:
Fungsi: Digunakan untuk menggabungkan data dari dua atau lebih tabel berdasarkan kolom yang terkait.
Contoh:

SELECT Orders.OrderID, Customers.CustomerName, Orders.OrderDate
FROM Orders
INNER JOIN Customers
ON Orders.CustomerID = Customers.CustomerID;
WHERE:
Fungsi: Digunakan untuk memfilter data berdasarkan kondisi yang ditentukan.
Contoh:

SELECT * FROM Customers
WHERE Country = 'USA';
GROUP BY:
Fungsi: Digunakan untuk mengelompokkan baris yang memiliki nilai yang sama ke dalam baris ringkasan.
Contoh:

SELECT COUNT(CustomerID), Country
FROM Customers
GROUP BY Country;
Slide 3 - Subquery
Subquery adalah query yang berada di dalam query lain. Contoh:

SELECT *
FROM products
WHERE price > (
  SELECT AVG(price)
  FROM products
);
Slide 4 - JOIN
JOIN digunakan untuk menggabungkan data dari dua atau lebih tabel. Contoh:

SELECT orders.id, orders.order_date, customers.name
FROM orders
INNER JOIN customers
ON orders.customer_id = customers.id;
Slide 5 - Agregasi
Fungsi agregasi digunakan untuk menghitung nilai seperti SUM, AVG, COUNT, MIN, dan MAX. Contoh:

SELECT SUM(quantity) AS total_quantity, AVG(price) AS average_price
FROM products;
Slide 6 - Fungsi Lanjutan
SQL menyediakan berbagai fungsi lanjutan seperti STRING_CONCAT, DATEDIFF, COALESCE, dan CASE. Contoh:

SELECT 
  CONCAT(first_name, ' ', last_name) AS full_name,
  DATEDIFF(CURRENT_DATE, birth_date) AS age
FROM customers;
CREATE DATABASE:

Perintah ini digunakan untuk membuat database baru di SQL Server.
Sintaks:
CREATE DATABASE database_name;
USE:

Perintah ini digunakan untuk memilih database yang akan digunakan dalam sesi SQL.
Sintaks:
USE database_name;
CREATE TABLE:

Perintah ini digunakan untuk membuat tabel baru dalam database.
Sintaks:
CREATE TABLE table_name (
  column1 datatype,
  column2 datatype,
  ...
);
INSERT:

Perintah ini digunakan untuk memasukkan data baru ke dalam tabel.
Sintaks:
INSERT INTO table_name (column1, column2, ...)
VALUES (value1, value2, ...);
SELECT:

Perintah ini digunakan untuk mengambil data dari tabel.
Sintaks:
SELECT column1, column2, ...
FROM table_name
WHERE condition;
UPDATE:

Perintah ini digunakan untuk memperbarui data yang sudah ada dalam tabel.
Sintaks:
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
DELETE:

Perintah ini digunakan untuk menghapus data dari tabel.
Sintaks:
DELETE FROM table_name
WHERE condition;
JOIN:

Perintah ini digunakan untuk menggabungkan data dari dua atau lebih tabel berdasarkan kondisi tertentu.
Sintaks:
SELECT column1, column2, ...
FROM table1
JOIN table2
ON table1.column = table2.column;
CONCAT:

Fungsi ini digunakan untuk menggabungkan dua atau lebih string menjadi satu.
Sintaks:
SELECT CONCAT(column1, ' ', column2) AS combined_column
FROM table_name;
DATEPART:

Fungsi ini digunakan untuk mengambil bagian dari tanggal, seperti tahun, bulan, atau hari.
Sintaks:
SELECT DATEPART(YEAR, column_date) AS year_part
FROM table_name;
ISNULL:

Fungsi ini digunakan untuk menggantikan nilai NULL dengan nilai yang ditentukan.
Sintaks:
SELECT ISNULL(column_with_null, 'default_value') AS column_name
FROM table_name;
CASE:

Pernyataan CASE digunakan untuk membuat logika if-else dalam query SQL.
Sintaks:
SELECT name,
  CASE
    WHEN quantity < 10 THEN 'Low'
    WHEN quantity >= 10 AND quantity < 50 THEN 'Medium'
    ELSE 'High'
  END AS stock_level
FROM products;
Transactional Control:

BEGIN TRANSACTION: Memulai sebuah transaksi.
COMMIT: Menyimpan perubahan yang dilakukan dalam transaksi.
ROLLBACK: Membatalkan perubahan yang dilakukan dalam transaksi.
SAVEPOINT: Membuat titik penyimpanan (checkpoint) dalam transaksi.
Stored Procedures:

Prosedur tersimpan yang dapat menerima parameter input dan mengembalikan output.
Digunakan untuk mengenkapsulasi logika kompleks dan dapat dipanggil berulang kali.
Sintaks:
CREATE PROCEDURE procedure_name
[(@parameter datatype [= default_value])]
AS
BEGIN
  -- Logika prosedur
END
Functions:

Fungsi yang dapat menerima parameter input dan mengembalikan nilai.
Digunakan untuk melakukan komputasi kompleks atau mengembalikan nilai hasil perhitungan.
Terdapat dua jenis fungsi: Scalar Functions (mengembalikan satu nilai) dan Table-Valued Functions (mengembalikan tabel).
Sintaks:
CREATE FUNCTION function_name
([parameter datatype [, ...n]])
RETURNS datatype
AS
BEGIN
  -- Logika fungsi
  RETURN value
END
Views:

Objek virtual yang merepresentasikan hasil query SQL.
Dapat digunakan untuk menyembunyikan kompleksitas query atau membatasi akses ke data.
Sintaks:
CREATE VIEW view_name
AS
SELECT column1, column2, ...
FROM table_name
WHERE condition;
Triggers:

Skrip yang secara otomatis dieksekusi ketika terjadi suatu event (insert, update, atau delete) pada tabel.
Digunakan untuk memvalidasi data, merekam perubahan, atau melakukan aksi lain.
Terdapat tiga jenis trigger: DML Triggers, DDL Triggers, dan Logon Triggers.
Sintaks:
CREATE TRIGGER trigger_name
ON table_name
[FOR|AFTER|INSTEAD OF] [INSERT, UPDATE, DELETE]
AS
BEGIN
  -- Logika trigger
END
Errors and Exceptions Handling:

TRY-CATCH: Digunakan untuk menangani kesalahan (error) yang terjadi dalam blok kode.
THROW: Digunakan untuk membangkitkan kesalahan (error) secara manual.
@https://github.com/error: Menyimpan kode error terakhir yang terjadi.
Advanced Queries:

Subqueries: Query di dalam query lain.
Window Functions: Fungsi yang bekerja pada sekumpulan baris yang terkait.
Common Table Expressions (CTEs): Memungkinkan penggunaan query tersarang secara lebih terstruktur.
Pivoting dan Unpivoting: Mengubah format data dari baris ke kolom, atau sebaliknya.
Security:

Logins: Identitas pengguna yang dapat terhubung ke SQL Server.
Users: Identitas pengguna yang dapat mengakses database.
Permissions: Hak akses yang diberikan kepada pengguna untuk melakukan operasi tertentu.
Roles: Kumpulan perijinan yang dapat diberikan kepada pengguna.
Backup and Restore:

BACKUP DATABASE: Membuat backup database.
RESTORE DATABASE: Mengembalikan database dari backup.
Differential Backup: Backup data yang berubah sejak backup penuh terakhir.
Log Backup: Backup log transaksi.
Judul: Contoh Perintah SQL dalam Slide PowerPoint

Slide 2 - Pengenalan SQL

SQL (Structured Query Language) adalah bahasa pemrograman yang digunakan untuk mengelola dan mengakses data dalam database.
SQL memungkinkan kita untuk melakukan berbagai operasi seperti membuat, membaca, memperbarui, dan menghapus data.
Perintah SQL Dasar
Berikut adalah beberapa perintah SQL dasar:

Dengan senang hati, saya akan memberikan penjelasan mengenai perintah SQL Server dan fungsi seluruh perintah SQL beserta contoh sintaksnya.

SELECT:
Fungsi: Digunakan untuk memilih data dari satu atau lebih tabel.
Contoh:

SELECT * FROM Customers;
SELECT CustomerName, City FROM Customers;
INSERT:
Fungsi: Digunakan untuk memasukkan data baru ke dalam tabel.
Contoh:

INSERT INTO Customers (CustomerName, Address, City, PostalCode, Country)
VALUES ('John Doe', '123 Main St', 'New York', '10001', 'USA');
UPDATE:
Fungsi: Digunakan untuk mengubah data yang sudah ada dalam tabel.
Contoh:

UPDATE Customers
SET Address = '456 Oak St'
WHERE CustomerName = 'John Doe';
DELETE:
Fungsi: Digunakan untuk menghapus data dari tabel.
Contoh:

DELETE FROM Customers
WHERE CustomerName = 'John Doe';
CREATE TABLE:
Fungsi: Digunakan untuk membuat tabel baru dalam database.
Contoh:

CREATE TABLE Customers (
    CustomerID int PRIMARY KEY,
    CustomerName varchar(255),
    Address varchar(255),
    City varchar(255),
    PostalCode varchar(255),
    Country varchar(255)
);
ALTER TABLE:
Fungsi: Digunakan untuk mengubah struktur tabel yang ada.
Contoh:

ALTER TABLE Customers
ADD Email varchar(255);
DROP TABLE:
Fungsi: Digunakan untuk menghapus tabel yang ada.
Contoh:

DROP TABLE Customers;
JOIN:
Fungsi: Digunakan untuk menggabungkan data dari dua atau lebih tabel berdasarkan kolom yang terkait.
Contoh:

SELECT Orders.OrderID, Customers.CustomerName, Orders.OrderDate
FROM Orders
INNER JOIN Customers
ON Orders.CustomerID = Customers.CustomerID;
WHERE:
Fungsi: Digunakan untuk memfilter data berdasarkan kondisi yang ditentukan.
Contoh:

SELECT * FROM Customers
WHERE Country = 'USA';
GROUP BY:
Fungsi: Digunakan untuk mengelompokkan baris yang memiliki nilai yang sama ke dalam baris ringkasan.
Contoh:

SELECT COUNT(CustomerID), Country
FROM Customers
GROUP BY Country;
Slide 3 - Subquery
Subquery adalah query yang berada di dalam query lain. Contoh:

SELECT *
FROM products
WHERE price > (
  SELECT AVG(price)
  FROM products
);
Slide 4 - JOIN
JOIN digunakan untuk menggabungkan data dari dua atau lebih tabel. Contoh:

SELECT orders.id, orders.order_date, customers.name
FROM orders
INNER JOIN customers
ON orders.customer_id = customers.id;
Slide 5 - Agregasi
Fungsi agregasi digunakan untuk menghitung nilai seperti SUM, AVG, COUNT, MIN, dan MAX. Contoh:

SELECT SUM(quantity) AS total_quantity, AVG(price) AS average_price
FROM products;
Slide 6 - Fungsi Lanjutan
SQL menyediakan berbagai fungsi lanjutan seperti STRING_CONCAT, DATEDIFF, COALESCE, dan CASE. Contoh:

SELECT 
  CONCAT(first_name, ' ', last_name) AS full_name,
  DATEDIFF(CURRENT_DATE, birth_date) AS age
FROM customers;
CREATE DATABASE:

Perintah ini digunakan untuk membuat database baru di SQL Server.
Sintaks:
CREATE DATABASE database_name;
USE:

Perintah ini digunakan untuk memilih database yang akan digunakan dalam sesi SQL.
Sintaks:
USE database_name;
CREATE TABLE:

Perintah ini digunakan untuk membuat tabel baru dalam database.
Sintaks:
CREATE TABLE table_name (
  column1 datatype,
  column2 datatype,
  ...
);
INSERT:

Perintah ini digunakan untuk memasukkan data baru ke dalam tabel.
Sintaks:
INSERT INTO table_name (column1, column2, ...)
VALUES (value1, value2, ...);
SELECT:

Perintah ini digunakan untuk mengambil data dari tabel.
Sintaks:
SELECT column1, column2, ...
FROM table_name
WHERE condition;
UPDATE:

Perintah ini digunakan untuk memperbarui data yang sudah ada dalam tabel.
Sintaks:
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
DELETE:

Perintah ini digunakan untuk menghapus data dari tabel.
Sintaks:
DELETE FROM table_name
WHERE condition;
JOIN:

Perintah ini digunakan untuk menggabungkan data dari dua atau lebih tabel berdasarkan kondisi tertentu.
Sintaks:
SELECT column1, column2, ...
FROM table1
JOIN table2
ON table1.column = table2.column;
CONCAT:

Fungsi ini digunakan untuk menggabungkan dua atau lebih string menjadi satu.
Sintaks:
SELECT CONCAT(column1, ' ', column2) AS combined_column
FROM table_name;
DATEPART:

Fungsi ini digunakan untuk mengambil bagian dari tanggal, seperti tahun, bulan, atau hari.
Sintaks:
SELECT DATEPART(YEAR, column_date) AS year_part
FROM table_name;
ISNULL:

Fungsi ini digunakan untuk menggantikan nilai NULL dengan nilai yang ditentukan.
Sintaks:
SELECT ISNULL(column_with_null, 'default_value') AS column_name
FROM table_name;
CASE:

Pernyataan CASE digunakan untuk membuat logika if-else dalam query SQL.
Sintaks:
SELECT name,
  CASE
    WHEN quantity < 10 THEN 'Low'
    WHEN quantity >= 10 AND quantity < 50 THEN 'Medium'
    ELSE 'High'
  END AS stock_level
FROM products;
Transactional Control:

BEGIN TRANSACTION: Memulai sebuah transaksi.
COMMIT: Menyimpan perubahan yang dilakukan dalam transaksi.
ROLLBACK: Membatalkan perubahan yang dilakukan dalam transaksi.
SAVEPOINT: Membuat titik penyimpanan (checkpoint) dalam transaksi.
Stored Procedures:

Prosedur tersimpan yang dapat menerima parameter input dan mengembalikan output.
Digunakan untuk mengenkapsulasi logika kompleks dan dapat dipanggil berulang kali.
Sintaks:
CREATE PROCEDURE procedure_name
[(@parameter datatype [= default_value])]
AS
BEGIN
  -- Logika prosedur
END
Functions:

Fungsi yang dapat menerima parameter input dan mengembalikan nilai.
Digunakan untuk melakukan komputasi kompleks atau mengembalikan nilai hasil perhitungan.
Terdapat dua jenis fungsi: Scalar Functions (mengembalikan satu nilai) dan Table-Valued Functions (mengembalikan tabel).
Sintaks:
CREATE FUNCTION function_name
([parameter datatype [, ...n]])
RETURNS datatype
AS
BEGIN
  -- Logika fungsi
  RETURN value
END
Views:

Objek virtual yang merepresentasikan hasil query SQL.
Dapat digunakan untuk menyembunyikan kompleksitas query atau membatasi akses ke data.
Sintaks:
CREATE VIEW view_name
AS
SELECT column1, column2, ...
FROM table_name
WHERE condition;
Triggers:

Skrip yang secara otomatis dieksekusi ketika terjadi suatu event (insert, update, atau delete) pada tabel.
Digunakan untuk memvalidasi data, merekam perubahan, atau melakukan aksi lain.
Terdapat tiga jenis trigger: DML Triggers, DDL Triggers, dan Logon Triggers.
Sintaks:
CREATE TRIGGER trigger_name
ON table_name
[FOR|AFTER|INSTEAD OF] [INSERT, UPDATE, DELETE]
AS
BEGIN
  -- Logika trigger
END
Errors and Exceptions Handling:

TRY-CATCH: Digunakan untuk menangani kesalahan (error) yang terjadi dalam blok kode.
THROW: Digunakan untuk membangkitkan kesalahan (error) secara manual.
@https://github.com/error: Menyimpan kode error terakhir yang terjadi.
Advanced Queries:

Subqueries: Query di dalam query lain.
Window Functions: Fungsi yang bekerja pada sekumpulan baris yang terkait.
Common Table Expressions (CTEs): Memungkinkan penggunaan query tersarang secara lebih terstruktur.
Pivoting dan Unpivoting: Mengubah format data dari baris ke kolom, atau sebaliknya.
Security:

Logins: Identitas pengguna yang dapat terhubung ke SQL Server.
Users: Identitas pengguna yang dapat mengakses database.
Permissions: Hak akses yang diberikan kepada pengguna untuk melakukan operasi tertentu.
Roles: Kumpulan perijinan yang dapat diberikan kepada pengguna.
Backup and Restore:

BACKUP DATABASE: Membuat backup database.
RESTORE DATABASE: Mengembalikan database dari backup.
Differential Backup: Backup data yang berubah sejak backup penuh terakhir.
Log Backup: Backup log transaksi.