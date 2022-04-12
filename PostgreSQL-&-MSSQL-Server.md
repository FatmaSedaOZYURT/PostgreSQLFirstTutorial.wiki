Microsoft SQL Server, iş ve farklı veri depolama çözümlerinin akışı, esasen e-ticaret için kullanılan analiz sistemi ve veri tabanı yönetimidir. PostgreSQL, diğer bir değişle, fonksiyonlar, farklı kullanıcı tabanlı tipler, triggerlar, subquery ler foreign keyler ve farklı transaction içeren SQL standartlarının genişletilmiş bir altyapısına destek sağlayacak gelişmiş bir nesne-ilişkisel veritabanı yönetim sistemidir. (ORM)


# SQL Server ve PostreSQL Arasındaki Key Farkı

### CSV desteği: Virgülle ayrılmış değerler dosyasıdır. 
CSV desteği konuşulduğunda Postgres başrolü alır. Verilerin hızlı işlenmesine yardımcı olan copy to ve copy from gibi farklı komutlar sağlar. Ayrıca yardımcı hata mesajları sağlar. İçe aktarmayla ilgili küçük bir sorun varsa, bir hata verir ve içe aktarmayı o anda ve orada durdurur. SQL sunucusu ise verilerin içe aktarılmasını veya dışa aktarılmasını desteklemez.


### Cross-platform: Bir dil için veya herhangi bir dil için bugünün dünyasında, cross-platform gerçekten çok önemlidir. IT endüstrisiyle ve teknolojinin gelişimiyle, open source sistemleri oldukları için Linux ve UNIX üzerinden erişilebilir olması oldukça önemli hale gelmiştir. 

SQL Server, Red Hat Enterprise Linux (RHEL), SUSE Linux Enterprise Server (SLES) ve Ubuntu'da desteklenir. Ayrıca Linux üzerinde Docker Engine veya Windows/Mac için Docker üzerinde çalışabilen bir Docker görüntüsü olarak da desteklenir. (Yeni güncellemelerle birlikte)

Postgres Linux, BSD, Solaris ve ayrıca Windows'ta kullanılabilir.

### Prosedürel Dil Özellikleri:  PL/PGSQL, farklı modern özelliklere sahip Postgres tarafından sağlanan yerel bir prosedür dilidir. JSON veri türünü destekler ve bu nedenle tek bir pakette bulunan nihai güce ve çok sayıda esnekliğe sahiptir. Buna ek olarak, bir kullanıcı Postgres'te prosedürel diller olarak desteklendiğinden Python, Perl, R, Java, PHP'yi SQL ile kolayca kullanabilir. MS SQL Server ayrıca yerleşik bir özellik olarak yordamsal dil desteği sağlar. Fakat bu özellik biraz dağınık, yavaş ve zayıf özelliklere sahip. Ayrıca, her zaman meydana gelen farklı hatalarla küçük hatalara sahiptir.

### Regular İfadeler: Postgres, analitik çalışma için temel olarak çok sayıda normal ifade sağlar. SQL sunucusu ise Postgres tarafından sağlanan ifadelerle karşılaştırıldığında o kadar iyi olmayan like, substring, patindex'e sahiptir.

### Komut Dosyası Yeteneği: PostgreSQL komut satırında yürütlebilir fakat MS SAL Server GUI aracılığıyla yürütülür.

# Temel Farklar
SQL Server, iş ve farklı veri depolama çözümlerinin akışı, esasen e-ticaret için kullanılan analiz sistemi ve veri tabanı yönetimidir.

PostgreSQL, diğer bir değişle, fonksiyonlar, farklı kullanıcı tabanlı tipler, triggerlar, subquery ler foreign keyler ve farklı transaction içeren SQL standartlarının genişletilmiş bir altyapısına destek sağlayacak gelişmiş bir nesne-ilişkisel veritabanı yönetim sistemidir.

# Güncellenebilir Views
Sql Server:
Eğer, 2 tablo view günceleniyorsa bile, Views güncellenebilir. Tablolar farklı anahtarlara sahipse ve update ifadesi birden fazla tablo içermiyorsa, otomatik olarak güncellenecektir. Kullanıcı, karmaşık görünümleri güncellemek için tetikleyicileri de kullanabilir.

PostgreSQL:
PostgreSQL de View’ler güncellenebilir ama SQL Server’daki gibi otomatik olmaz. Kullanıcı, güncelleme için farklı view’lere karşı kurallar yazmalıdır. Ayrıca, karmaşık görünümler kolayca oluşturulabilir.

# Hesaplanan Sütunlar
Sql Server:
SQL sunucusu hesaplanmış sütunlar sağlar ama hesaplanmış sütunlar yerine views’ler tercih edilir. Hesaplanmış sütunlar, farklı toplamaları tutamadıkları için çok sınırlı bir kullanıma sahiptir.

PostgreSQL:
PostgreSQL hesaplanmış sütunları sağlamazlar. Sadece, View olarak çalışan fonksiyonel indekslere mevcuttur.

# Çoğaltma
SQL Server:
SQL server verinin tüm çeşitlerini çoğaltabilir. Bu, günlük gönderimi, yansıtma, anlık görüntü ve işlemsel ve birleştirme vb. olabilir ve hatta SQL Server olmayan Windows tabanlı abonelere sahip olabilir.

PostgreSQL:
Replication in Postgres is in the form of reports and is supposed to be least polished of the bunch.
PostgreSQL, master-slave replikasyonu kullanır (Ana-bağımlı çoğaltma). MS SQL Server, anlık görüntü çoğaltmayı, işlem çoğaltmayı, birleştirme çoğaltmayı destekler.

# Farklı Dillerde Store Procedure ve Kaydedilmiş Fonksiyonların Desteği
SQL Server: 
SQL Server bu özelliği destekler.VB, C#, Python vb. gibi CLR’la derlenebilen herhangi bir dil ile yapılabilir.

PostgreSQL:
Sunucu, ortamın kullandığı dili barındırmalıdır.

# SQL de Dinamik Aksiyonlar
SQL Server:
SQL Server bu özelliği desteklemiyor. Ama bunun yerine, store procedure kullanılabilir ve belirli ifadelerden bunları çağırabilir. Bu sebeple, PostgreSQL den daha sınırlıdır.

PostgreSQL:
PostgreSQL bu özelliği sağlar ve sadece belirli ifadeleri kullanarak bir kullanıcı gerçekten tüm işlemleri gerçekleştirebilir ve diğer tüm işleri kolayca alabilir ve yapabilir.


# Materialized Views
SQL Server:
SQL Server bunu sağlar. İşlev, sorgunun çalıştırıldığı yere bağlı olarak değişir.

PostgreSQL:
Postgres materialized  viewleri çalıştırmak için kolaylık sağlamaz. Bunun yerine, herhangi bir  materialized view’in yeniden kurulmasında yardımcı olan mat view ler olarak adlandırılan modüllere sahiptir.


# Harf Uyumluluğu
SQL Server:
Varsayılan olarak SQL sunucusunun büyük/küçük harfe duyarsız olduğu kabul edilir, ancak bir kullanıcı aynısını değiştirmek isterse bunu sütun düzeyine inerek yapabilir.

PostgreSQL: 
Default olarak, PostgreSQL harfe duyarlıdır ve duyarsız hale getirmek zordur. Değişiklikler yapılabilir ama ANSI uyumlu değildir, bu nedenle SQL'in büyük/küçük harfe duyarlı olmadığı kabul edilen MS Access, PHP Gallery, vb. üzerinde kullanmayı zor bir iş haline getirir.


# Sonuç Olarak:
İki yapıda veritabanı yönetim aracıdır. Tüm verilerin düzgün ve verimli bir şekilde yönetilmesine yardımcı olurlar. Ama farklı özelli,kler göz önüne alındığında, PostgreSQL her zaman üstündür. SQL’in gelişmiş bir sürümüdür bu nedenle ek özellik sağlar.

Tüm bu özellikler, SQL sunucusundan farklı olarak ücretsizdir. Ayrıca, cross platformdur ve herhangi bir işletim sistemi ile kullanılabilir.
