# VERİTABANI MANTIĞI (SQL TEMELLERİ)

## Relational Database (İlişkisel Veritabanı)

Verilerin tablolar hâlinde saklandığı ve bu tabloların birbirleriyle ilişkiler kurabildiği bir veritabanı türüdür. Temel amacı, verileri düzenli bir şekilde saklamak, yönetmek ve ihtiyaç duyulduğunda birbirleriyle bağlantılı olarak sorgulamaktır. 
İlişkisel veritabanlarında veriler tablolar içerisinde tutulur. Her tablo satır ve sütunlardan oluşur. İlişkisel veritabanlarında her kaydı benzersiz olarak tanımlamak için Primary Key (Birincil Anahtar), tablolar arasında bağlantı kurmak için ise Foreign Key (Yabancı Anahtar) kullanılır. Örneğin bir öğrenci otomasyon sisteminde öğrencilerin bilgileri, aldıkları dersler ve ders kayıtları farklı tablolarda tutulabilir. Bu tablolar arasındaki ilişkiler sayesinde hangi öğrencinin hangi dersi aldığı kolayca bulunabilir. İlişkisel veritabanları verilerin tutarlı, düzenli ve güvenilir bir şekilde saklanmasını sağlar. Bu veritabanlarını oluşturmak, yönetmek ve sorgulamak için SQL (Structured Query Language) dili kullanılır. Microsoft SQL Server, MySQL, PostgreSQL ve SQLite ilişkisel veritabanı yönetim sistemlerine örnek olarak verilebilir.

## Primary Key (Birincil Anahtar)

Primary Key, bir tablodaki her kaydı benzersiz şekilde tanımlamak için kullanılan sütundur. Aynı tabloda iki kaydın Primary Key değeri aynı olamaz ve bu alan NULL (boş) değer alamaz. Örneğin bir öğrenci tablosunda her öğrenciye farklı bir öğrenci numarası verilmesi Primary Key kullanımına örnektir. Bu sayede öğrenciler birbirinden ayırt edilebilir ve istenilen kayda kolayca ulaşılabilir.

## Foreign Key (Yabancı Anahtar)

Foreign Key, bir tablodaki başka bir tablonun Primary Key alanına referans veren sütundur. Temel amacı farklı tablolar arasında ilişki kurmak ve verilerin tutarlılığını sağlamaktır. Örneğin öğrencilerin bulunduğu bir tabloda OgrenciID Primary Key olarak tanımlanırken, öğrencilerin ders kayıtlarının tutulduğu başka bir tabloda OgrenciID Foreign Key olarak kullanılabilir. Böylece ders kayıtlarının hangi öğrenciye ait olduğu belirlenebilir.

- Primary Key bir kaydın kimliğini belirlerken Foreign Key bu kaydın başka tablolarla bağlantısını sağlar.

## SELECT (Veri Seçme)

SELECT, SQL dilinde veritabanındaki tablolardan veri almak ve görüntülemek için kullanılan komuttur. Kullanıcı, SELECT komutu sayesinde tablodaki bütün sütunları veya yalnızca ihtiyaç duyduğu belirli sütunları seçerek görüntüleyebilir. Örneğin bir öğrenci tablosundan sadece öğrencilerin adlarını veya tüm öğrenci bilgilerini getirmek için kullanılabilir.

## JOIN (Tabloları Birleştirme)

JOIN, ilişkisel veritabanlarında iki veya daha fazla tabloyu aralarındaki ortak alanlar üzerinden birleştirmek için kullanılır. Bu sayede farklı tablolarda saklanan ilişkili veriler birlikte görüntülenebilir. Örneğin öğrencilerin bulunduğu bir tablo ile derslerin bulunduğu bir tablo birleştirilerek hangi öğrencinin hangi dersi aldığı öğrenilebilir. INNER JOIN, LEFT JOIN, RIGHT JOIN ve FULL OUTER JOIN gibi farklı JOIN türleri bulunmaktadır.

## GROUP BY (Verileri Gruplandırma)

GROUP BY, veritabanındaki kayıtları belirli bir sütuna veya sütunlara göre gruplandırmak için kullanılan SQL yapısıdır. Genellikle COUNT, SUM ve AVG gibi fonksiyonlarla birlikte kullanılır. Bu sayede veriler üzerinde sayma, toplama ve ortalama hesaplama gibi işlemler gerçekleştirilebilir. Örneğin bir satış tablosundaki kayıtlar müşteri adına göre gruplandırılarak her müşterinin toplam alışveriş tutarı hesaplanabilir.

## INDEX (Dizin)

INDEX, ilişkisel veritabanlarında tablolardaki verilere daha hızlı ulaşmayı sağlamak için kullanılan bir yapıdır. Büyük miktarda veri içeren tablolarda arama ve sorgulama işlemlerinin daha hızlı gerçekleştirilmesine yardımcı olur. Index, veritabanının istenilen kaydı bulmak için tablodaki bütün satırları tek tek tarama ihtiyacını azaltır. Örneğin binlerce öğrencinin bulunduğu bir tabloda belirli bir öğrenciyi numarasına göre ararken OgrenciID sütununa index oluşturulması, arama işlemini hızlandırabilir. Ancak index oluşturmak ek depolama alanı gerektirir ve veri ekleme, silme veya güncelleme işlemlerinde index'in de güncellenmesi gerektiğinden bu işlemlerin maliyetini artırabilir. Bu nedenle index'ler, özellikle sık sorgulanan sütunlarda dikkatli bir şekilde kullanılmalıdır.