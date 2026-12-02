# Sealion 7 ve DiLink 5'e uygulama kurma (APK)

Kurulum yolu araç modeline, satıldığı ülkeye ve multimedyanın tam derleme numarasına bağlıdır. Aynı modelde bir kullanıcının kurabilmesi, bütün sürümlerde aynı yöntemin açık olduğunu göstermez. Sistem bilgilerindeki uzun numarayı, yalnız OTA sürümünü değil, araştırdığınız anlatımla karşılaştırın.

Son güncelleme: 2 Aralık 2026

## Aracınız DiLink 5 mi?

Araç ayarlarının sistem bilgisi bölümündeki multimedya yazılım sürümüne bakın:

- **51 ile başlıyorsa** (örneğin 51.1.2.2411280.1): DiLink 5. Sealion 7 ve Tang 2025 bu gruptadır.
- **23 ile başlıyorsa:** bazı 2025 üretimi Seal ve Seal U'larda görülen DiLink 5 grubu.
- **13 ile başlıyorsa:** DiLink 3; [APK yüklenmiyor rehberine](https://yoldas.io/rehber/byd-apk-yuklenmiyor) bakın.

DiLink 5 araçlar modele göre Android 11 ya da 12 kullanır. Yoldaş iki grupta da çalışır; DiLink 5 yolunu sürüm numarasından kendisi seçer ([DiLink 3, 4 ve 5 rehberi](https://yoldas.io/rehber/byd-dilink-3-4-5)).

## Sealion 7 / 3.3.0 örneği

21 Eylül 2026 tarihli kullanıcı anlatımında Sealion 7'nin 3.3.0 yazılımında kablosuz ADB ile uygulama kurulmuş. MacBook, iPhone erişim noktası ve Buddy-Load kullanılmış; Buddy-Load'un Windows sürümü de var. Anlatım tam derleme numarasını göstermiyor. Bu nedenle 51.1.4.2606030.1 için birebir araç testi veya doğrulanmış USB yöntemi olarak sunmuyoruz.

## USB: dosyayı açmak ve özel klasör farklı yollar

Dosya yöneticisinde APK'yı açmak ile USB takılınca çalışan özel klasör yükleyicisi ayrı yöntemlerdir. İkincisinde klasör belleğin kökünde olmalı; adı yalnız ülke numarası değil, boşluklarıyla birlikte örneğin `Third Party Apps 90` olmalıdır. Bu Türkiye için adlandırma örneğidir; sizin yazılımınızda çalışacağına dair garanti değildir. Pencere açılmıyorsa veya izin listesi hatası çıkıyorsa bu yol o sürümde kullanılamıyor olabilir.

## Sealion 7'de kablosuz ADB

Kaynaklardaki Sealion 7 örneğinde Ayarlar → Sürüm ekranında fabrika ayarlarına dönüş **yazısına** art arda dokunuluyor, ekran dik konuma alınıyor ve geliştirici sayfasından ADB açılıyor. **Gerçek sıfırlama düğmesine basmayın; sıfırlama onaylamayın.** Araç ve bilgisayar aynı Wi-Fi'ye bağlanıyor; ardından bilgisayardan APK kuruluyor. Menü adları değişebilir; bu giriş yolunu diğer BYD modellerine genellemeyin. ADB uyku veya yeniden başlatma sonrasında kapanırsa yeniden açılması gerekebilir.

1. **Bilgisayardan araca bağlanın**

Aracın ağdaki adresini öğrenin ve bilgisayarda `adb connect ARAÇ-ADRESİ:5555` yazın. Araç ekranında "Hata ayıklamaya izin verilsin mi?" sorusu çıkarsa onaylayın.
2. **APK'yı kurun**

`adb install -r indirdiğiniz-dosya.apk` komutunu çalıştırın. "Success" yazısını görünce kurulum bitmiştir.

[Yoldaş'ı indir](https://yoldas.io/indir) · [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)

## QR kodu ne için isteniyor?

BYD'nin APK kurulumu veya servis erişimi için gösterdiği QR, Yoldaş'ın telefon eşleme kodundan farklıdır. IMEI'den hesaplanan servis şifresi de QR onayıyla aynı şey değildir. Sürüm düşürmek istemeyenler için Çin merkezli bağımsız sağlayıcıların ücretli QR onayı / ADB açma hizmetleri de topluluklarda paylaşılıyor. Modelinizi ve tam sürümünüzü ekleyerek `BYD QR unlock` veya `BYD ADB QR` ifadelerini internette ve Telegram'da arayabilirsiniz. Yoldaş bu hizmeti sunmaz, ücret tahsil etmez ve sağlayıcılarla ortaklığı yoktur. Uygunluk, işlem kapsamı ve ücret sağlayıcıyla netleştirilmelidir; sonucu garanti etmiyoruz. Bu hizmet, topluluktaki ücretsiz sürüm düşürme anlatımından ayrıdır.

## Sürüm düşürme anlatımı ve kurulum desteği

Sürüm düşürerek kurulum, Telegram topluluğumuzdaki Türkçe PDF'de anlatılıyor. Belge 13.1.32 / 13.1.33 yazılım grubuna yöneliktir; Sealion 7 ve DiLink 5 için kullanılmaz. Dosya seçmeden önce modelinizi, bölgenizi ve tam yazılım sürümünüzü Kurulum başlığındaki güncel bilgilerle karşılaştırın. Eski belgelerdeki sürüm ve güncelleme bilgileri bugün değişmiş olabilir.

[Kurulum rehberi (Türkçe PDF, Telegram)](https://t.me/yoldas_io_community/3/145)

Kurulumda takılırsanız Telegram topluluğumuzun Kurulum başlığına yazabilirsiniz. [Telegram'da kurulum desteği](https://t.me/yoldas_io_community/3)

## Yoldaş kurulduktan sonra

Yoldaş yardımcısı, uygulama kurulduktan sonra hazırlanır. İlk APK kurulum engelini kaldırmaz ve BYD'nin QR onayını vermez. Kadran aktarımı veya tema çalışmıyorsa önce yardımcı bağlantısını kontrol edin; sorun sürerse Yoldaş ekranındaki durumu bize yazın.

Yoldaş yeni sürümü indirir; kurulumu aracın izinleri belirler. Araç güncellemeyi engellerse çalışan USB veya ADB yolunuzla güncel APK'yı kurmanız gerekebilir.

Araç kapalıyken kayıt ve telefon bağlantısı, multimedyanın uyanık kalmasına ve ağ bağlantısına bağlıdır. Bütün DiLink 5 araçlar için tek bir uyku süresi geçerli değildir.

[Yoldaş](https://yoldas.io/byd-uygulama-yukleme#yardimci) · [Yoldaş'ı indir](https://yoldas.io/indir)

## Kaynaklar ve resimli anlatımlar

- [BYD Forum — Sealion 7](https://byd.forum/topic/8-sealion-7-installing-apps/)
- [BYD Club Italia — Sealion 7](https://byd-club-italia.github.io/byd-club-italia-guides/sealion7.html)
- [SmartHomeAssistent — Sealion 7 / 3.3.0 (21.09.2026)](https://www.smarthomeassistent.de/apps-auf-dem-byd-sealion-7-installieren-so-gehts/)
- [Buddy-Load 0.1.0 — Windows / macOS](https://github.com/charleschowsg/buddy-load/releases/tag/v0.1.0)
- [Sealion 7 — jasoisjaso](https://github.com/jasoisjaso/byd-sealion7)

## Sık sorulan sorular

### Sealion 7'ye uygulama kurulabilir mi?

Kurulum yolu araç modeline, satıldığı ülkeye ve multimedyanın tam derleme numarasına bağlıdır. Aynı modelde bir kullanıcının kurabilmesi, bütün sürümlerde aynı yöntemin açık olduğunu göstermez. Sistem bilgilerindeki uzun numarayı, yalnız OTA sürümünü değil, araştırdığınız anlatımla karşılaştırın.

### DiLink 5'te ADB gerekir mi?

Dosya yöneticisinde APK'yı açmak ile USB takılınca çalışan özel klasör yükleyicisi ayrı yöntemlerdir. İkincisinde klasör belleğin kökünde olmalı; adı yalnız ülke numarası değil, boşluklarıyla birlikte örneğin `Third Party Apps 90` olmalıdır. Bu Türkiye için adlandırma örneğidir; sizin yazılımınızda çalışacağına dair garanti değildir. Pencere açılmıyorsa veya izin listesi hatası çıkıyorsa bu yol o sürümde kullanılamıyor olabilir.

### Yoldaş DiLink 5'te güncellemeleri nasıl alır?

Yoldaş yeni sürümü indirir; kurulumu aracın izinleri belirler. Araç güncellemeyi engellerse çalışan USB veya ADB yolunuzla güncel APK'yı kurmanız gerekebilir.

### Avrupa yazılımlı Sealion 7'ye kurulum yapılabiliyor mu?

21 Eylül 2026 tarihli kullanıcı anlatımında Sealion 7'nin 3.3.0 yazılımında kablosuz ADB ile uygulama kurulmuş. MacBook, iPhone erişim noktası ve Buddy-Load kullanılmış; Buddy-Load'un Windows sürümü de var. Anlatım tam derleme numarasını göstermiyor. Bu nedenle 51.1.4.2606030.1 için birebir araç testi veya doğrulanmış USB yöntemi olarak sunmuyoruz.

## Diğer rehberler

### [BYD kameraları kayıt yapıyor mu?](https://yoldas.io/rehber/byd-kamera-kayit-yapiyor-mu)

BYD'nin kendi kayıt cihazı hangi modelde var, 360° kameralar neden kaydetmiyor ve ek dashcam almadan dört kamerayla kayıt.

### [BYD için en iyi uygulamalar](https://yoldas.io/rehber/byd-icin-en-iyi-uygulamalar)

Harita, müzik, video, dashcam ve telefondan kontrol için BYD ekranında işe yarayan uygulamalar.

### [BYD'de YouTube, Netflix, Google Maps](https://yoldas.io/rehber/byd-youtube-netflix-google-maps)

BYD ekranında hangi uygulamalar yerleşik, hangileri kurulur; Google Maps'i göstergeye almak, şarjda YouTube izlemek.

### [BYD CarPlay ve Android Auto](https://yoldas.io/rehber/byd-carplay-android-auto)

Hangi BYD'de kablolu ya da kablosuz, nasıl bağlanır ve CarPlay haritasını direksiyonun arkasındaki göstergeye almak.

### [BYD'de nöbetçi modu var mı?](https://yoldas.io/rehber/byd-nobetci-modu-var-mi)

BYD'nin kendi nöbetçi modu hangi pazarda var, hangisinde yok; park hâlindeki aracı Yoldaş'la izlemek.

### [BYD'ye APK yüklenmiyor](https://yoldas.io/rehber/byd-apk-yuklenmiyor)

USB: dosyayı açmak ve özel klasör farklı yollar. QR kodu ne için isteniyor?

### [BYD güncellemesinden önce ve sonra](https://yoldas.io/rehber/byd-yazilim-guncellemesi)

BYD güncellemesi gelince yüklü uygulamalara ne olabilir, kurmadan önce neyi kaydetmelisiniz, sonra Yoldaş'ı nasıl geri getirirsiniz.

### [BYD 360 kamera](https://yoldas.io/rehber/byd-360-kamera)

360° kamerayı açmanın yolları, şeffaf şasi görünümü ve dört kamerayı telefondan canlı izlemek, kaydetmek.

### [BYD 12 V akü bitti](https://yoldas.io/rehber/byd-12v-aku)

12 V akü bitince ne olur, nasıl açılır, BYD aküyü ne zaman kendisi şarj eder ve voltajı her an izlemek.

### [BYD lastik basıncı](https://yoldas.io/rehber/byd-lastik-basinci)

Model model önerilen soğuk lastik basınçları (bar, kPa, psi) ve basıncı ekranda ya da telefonda görmenin yolu.

### [BYD uygulaması bağlanmıyor](https://yoldas.io/rehber/byd-uygulamasi-baglanmiyor)

Resmî BYD uygulamasında araç ekleme, bağlantı ve servis hatalarına karşı denenecekler; BYD'den bağımsız telefon uygulaması.

### [BYD DiLink 3, 4 ve 5 nedir?](https://yoldas.io/rehber/byd-dilink-3-4-5)

DiLink neslini ve yazılım sürümünüzü nasıl öğrenirsiniz; sürümün ilk basamakları Yoldaş'ta neyi belirler.

### [BYD ekran döndürme](https://yoldas.io/rehber/byd-ekran-dondurme)

Döner ekranı yatay ve dikeye almanın yolları, hangi modellerde ekran döner ve direksiyonda tuşu olmayan araçlar için kısayol.

### [BYD'ye USB bellekle APK yükleme](https://yoldas.io/rehber/byd-usb-ile-apk-yukleme)

APK'yı bilgisayarda USB belleğe kopyalayıp araç ekranında açın. Adım adım, izin sorusu ve sık sorunlarla.

### [APK dosyasının SHA-256 özeti nasıl doğrulanır?](https://yoldas.io/rehber/apk-sha256-dogrulama)

İndirdiğiniz APK'nın özetini bilgisayarda hesaplayıp indirme sayfasındaki değerle karşılaştırın.

### [BYD için araç uygulaması nasıl seçilir?](https://yoldas.io/rehber/byd-icin-arac-uygulamasi-secimi)

Kayıt güvenilirliği, verinin nerede durduğu, dil, kurulum ve güncelleme imzası için kontrol listesi.

### [Otomasyonlar: ne işe yarar, nasıl kullanılır](https://yoldas.io/rehber/otomasyonlar-nasil-kullanilir)

Tetik, koşul ve adımların ne demek olduğunu, ilk otomasyonun nasıl kurulacağını ve dosyadan nasıl alınacağını öğrenin.

### [Şarj fiyatı ve yolculuk maliyeti](https://yoldas.io/rehber/sarj-fiyati-ve-yolculuk-maliyeti)

Her şarja kendi fiyatını girin, yolculuk maliyetini şarj fiyatlarınıza göre görün.
