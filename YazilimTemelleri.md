# YAZILIM TEMELLERİ MİMARISI

## Monolith (Monolitik Mimari)

Bir yazılım uygulamasının tüm bileşenlerinin tek bir uygulama içerisinde geliştirildiği mimari yaklaşımdır. Kullanıcı yönetimi, ürün yönetimi, sipariş işlemleri ve ödeme sistemi gibi farklı işlevler aynı proje içerisinde yer alır. Bu mimaride tüm bileşenler birlikte çalışır ve genellikle uygulama tek bir bütün olarak dağıtılır. Geliştirilmesi, test edilmesi ve yönetilmesi başlangıçta daha kolay olduğu için küçük ve orta ölçekli projelerde tercih edilebilir. Ancak proje büyüdükçe kod karmaşıklığı artabilir, bir bölümde yapılan değişiklik tüm uygulamanın yeniden dağıtılmasını gerektirebilir ve uygulamanın tamamını ölçeklendirmek zorunda kalınabilir.

## Microservices (Mikroservis Mimarisi)

Bir yazılım uygulamasının birbirinden bağımsız çalışan küçük servislere ayrılarak geliştirildiği mimari yaklaşımdır. Her servis belirli bir işlevden sorumludur. Örneğin bir e-ticaret uygulamasında kullanıcı, ürün, sipariş ve ödeme işlemleri ayrı servisler tarafından yönetilebilir. Bu servisler API veya mesajlaşma sistemleri aracılığıyla birbirleriyle iletişim kurar. Mikroservis mimarisinde her servis bağımsız olarak geliştirilebilir, güncellenebilir ve ölçeklendirilebilir. Ancak servisler arası iletişim, veri yönetimi, güvenlik ve hata takibi gibi konular sistemi daha karmaşık hâle getirebilir.

#### Monolith ve Microservices arasındaki temel fark, uygulamanın nasıl yapılandırıldığı ve yönetildiğidir. Monolitik mimaride tüm bileşenler tek bir uygulama içerisinde bulunurken mikroservis mimarisinde her işlev bağımsız servisler şeklinde geliştirilir. Monolitik mimari genellikle daha basit ve küçük projeler için uygunken mikroservis mimarisi büyük, karmaşık ve sürekli gelişen sistemlerde daha fazla esneklik sağlar. Ancak her proje için mikroservis kullanmak gerekli değildir; mimari seçimi projenin ihtiyaçlarına, büyüklüğüne ve yönetim gereksinimlerine göre yapılmalıdır.

## Mimari desenler (Architectural Patterns)

Yazılım uygulamalarının nasıl yapılandırılacağını, bileşenlerin hangi görevleri üstleneceğini ve birbirleriyle nasıl iletişim kuracağını belirleyen genel tasarım yaklaşımlarıdır. Amaç, yazılımın daha düzenli, anlaşılır, sürdürülebilir ve geliştirilebilir olmasını sağlamaktır. MVC ve MVVM, kullanıcı arayüzü ile uygulamanın iş mantığını birbirinden ayırmak için kullanılan yaygın mimari desenlerdir.

## MVC (Model-View-Controller) 

Bir uygulamayı Model, View ve Controller olmak üzere üç temel bileşene ayıran mimari desendir. Model, uygulamanın verilerini ve iş mantığını temsil eder. View, kullanıcıya gösterilen arayüzü oluşturur. Controller ise kullanıcıdan gelen istekleri karşılar, gerekli işlemleri gerçekleştirir ve Model ile View arasındaki iletişimi yönetir. Örneğin bir öğrenci kayıt sisteminde Model öğrenci bilgilerini tutarken View kayıt ekranını gösterir, Controller ise kullanıcının kayıt işlemini gerçekleştirir. MVC özellikle ASP.NET Core MVC gibi web uygulamalarında yaygın olarak kullanılır.

## MVVM (Model-View-ViewModel)

Model, View ve ViewModel olmak üzere üç temel bileşenden oluşan mimari desendir. Model uygulamanın verilerini ve iş mantığını temsil eder. View, kullanıcı arayüzünü oluşturur. ViewModel ise View ile Model arasında bağlantı kurarak arayüzde gösterilecek verileri ve kullanıcı etkileşimlerini yönetir. MVC'den farklı olarak MVVM'de Controller yerine ViewModel bulunur. Ayrıca Data Binding (Veri Bağlama) özelliği sayesinde ViewModel içerisindeki veriler ile kullanıcı arayüzü arasında otomatik veri senkronizasyonu sağlanabilir. MVVM özellikle WPF, .NET MAUI ve mobil uygulama geliştirme süreçlerinde kullanılır.

## State Management (Durum Yönetimi) Nedir?

Bir yazılım uygulamasının çalışma sırasında sahip olduğu verilerin ve mevcut durumunun yönetilmesi sürecidir. Kullanıcının yaptığı işlemler sonucunda değişen verilerin saklanmasını, güncellenmesini ve ihtiyaç duyulan bileşenlere aktarılmasını sağlar. Örneğin bir alışveriş uygulamasında kullanıcının sepete eklediği ürünler, toplam ürün sayısı ve toplam tutar uygulamanın durumunu (State) oluşturur. Kullanıcı sepete yeni bir ürün eklediğinde veya bir ürünü çıkardığında bu bilgiler güncellenir ve kullanıcı arayüzüne yansıtılır. State Management sayesinde uygulamanın farklı bölümleri arasında veri tutarlılığı sağlanabilir ve kullanıcı etkileşimleri daha düzenli yönetilebilir. Özellikle büyük ve karmaşık uygulamalarda durum yönetimi, verilerin kontrolsüz şekilde değişmesini önlemek ve uygulamanın sürdürülebilirliğini artırmak açısından önemlidir. C# ve .NET uygulamalarında kullanılan teknolojiye göre değişmekle birlikte, WPF uygulamalarında MVVM ve Data Binding, ASP.NET Core uygulamalarında Session ve TempData, web arayüzlerinde ise Redux ve Context API gibi yöntemler durum yönetimi için kullanılabilir.

## Katmanlı Mimari (Service–Repository–Controller) Nedir?

Bir yazılım uygulamasının sorumluluklarına göre farklı katmanlara ayrılarak geliştirildiği mimari yaklaşımdır. Bu yaklaşımın temel amacı, uygulamanın daha düzenli, yönetilebilir, test edilebilir ve sürdürülebilir olmasını sağlamaktır. Her katman belirli bir görevi üstlenir ve diğer katmanlarla belirli kurallar çerçevesinde iletişim kurar. Özellikle ASP.NET Core uygulamalarında Controller, Service ve Repository katmanları yaygın olarak kullanılır.

Controller Katmanı, kullanıcıdan veya istemciden gelen HTTP isteklerini karşılayan katmandır. Gelen isteğin ilgili işlemi gerçekleştirmesi için Service katmanına yönlendirilmesini sağlar. Ayrıca işlem sonucunda kullanıcıya uygun HTTP yanıtını döndürür. Örneğin bir öğrenci kayıt sisteminde yeni öğrenci ekleme isteğini karşılar.

Service Katmanı, uygulamanın iş mantığının (Business Logic) bulunduğu katmandır. Uygulamanın kurallarını ve işlemlerini yönetir. Gerekli durumlarda Repository katmanından veri alınmasını veya veritabanına yeni veri kaydedilmesini sağlar. Örneğin öğrenci kayıt işleminde öğrencinin daha önce kayıtlı olup olmadığını kontrol etmek Service katmanının sorumluluğundadır.

Repository Katmanı, veritabanı işlemlerini yönetir. Verilerin eklenmesi, silinmesi, güncellenmesi ve listelenmesi gibi işlemleri gerçekleştirir. Böylece veritabanı erişim kodları uygulamanın diğer bölümlerinden ayrılmış olur. Örneğin öğrenci bilgilerinin veritabanına kaydedilmesi veya mevcut öğrencilerin listelenmesi Repository katmanında gerçekleştirilir.

Bu mimaride katmanlar genel olarak Controller → Service → Repository → Database şeklinde bir iletişim sırası izler. Örneğin kullanıcı yeni bir öğrenci eklemek istediğinde istek önce Controller katmanına gelir, ardından Service katmanında gerekli kontroller yapılır ve Repository aracılığıyla veritabanına kaydedilir. Bu ayrım sayesinde her katmanın kendi sorumluluğuna odaklanması sağlanır, kod tekrarları azaltılır ve uygulamada değişiklik yapmak kolaylaşır. Ayrıca veritabanı işlemleri ile iş mantığının birbirinden ayrılması, test ve bakım süreçlerine katkı sağlar.