1)Projede oluşturduğunuz kullanıcı kodunun hangi dosyaya yazılması gerektiğini 
açıklayınız
STM32CubeMX tarafından oluşturulan projelerde kullanıcı kodları Core/Src/main.c dosyalarına yazılmalıdır.
Bu dosyada CubeMX tarafından oluşturulmuş temel yapı bulunur.
CubeMX'in ayırdığı alanlar kullanıcı kodunu eklemek için kullanılmalıdır.

2).ioc dosyasının görevini ve CubeMX tarafından nasıl kullanıldığını açıklayınız 
Proje klasöründe bulunan MyProject.ioc dosyası, CubeMX tarafından kullanılan proje yapılandırma dosyasıdır.
.ioc dosyasında; seçili mikrodenetleyici, pin konfigürasyonları, clock ayarları, perifer ayarları, orijinal CubeMX proje ayarları bulunur.

CubeMX bu dosyayı şöyle kullanır:
CubeMX’i açıp .ioc dosyasını yüklediğinde, tüm ayarlar otomatik olarak ekranına yansır.  

Kod üretildiğinde CubeMX bu dosyadaki ayarlara göre:
Core/Src` ve `Core/Inc` dosyalarını oluşturur.
Perifer sürücülerini ekler.
main.c içindeki başlatma fonksiyonlarını oluşturur.

Yani kısaca .ioc projenin DNA'sıdır. CubeMX ise bu DNA'dan kod üretir.
