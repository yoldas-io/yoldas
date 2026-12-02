# BYD'ye APK yüklenmiyor: nedenleri ve çözümleri

BYD ekranına uygulama kurarken "yükleme engellendi" türünden bir mesaj mı aldınız? Bu rehber mesajların ne anlama geldiğini, hangi yazılım sürümünde neyin değiştiğini ve BYD sahiplerinin kilitli ekrana uygulamayı hangi yollarla kurduğunu anlatır.

Son güncelleme: 2 Aralık 2026

## Önce hangi ekranın engellendiğine bakın

Kurulum yolu araç modeline, satıldığı ülkeye ve multimedyanın tam derleme numarasına bağlıdır. Aynı modelde bir kullanıcının kurabilmesi, bütün sürümlerde aynı yöntemin açık olduğunu göstermez. Sistem bilgilerindeki uzun numarayı, yalnız OTA sürümünü değil, araştırdığınız anlatımla karşılaştırın.

## Gördüğünüz mesaja göre

### "For your driving safety and system stability, please do not install third party apps"

BYD yükleyicisi kurulumu engelliyor olabilir. Aşağıdaki USB, ADB ve QR bölümlerinden gördüğünüz ekrana uygun olanını inceleyin.

### "Uygulama yüklenmedi"

Dosya yarım inmiş olabilir ya da aynı adlı ama farklı imzalı bir uygulama zaten kuruludur. APK'yı [indirme sayfasından](https://yoldas.io/indir) yeniden indirin, [SHA-256 özetini doğrulayın](https://yoldas.io/rehber/apk-sha256-dogrulama), başka bir kaynaktan kurulmuş eski kopya varsa önce onu kaldırın.

### USB klasörüyle denerken "izin listesinde uygulama yok"

Şifre kabul edildi ama ülkenizin izin listesi bu uygulamayı içermiyor. BYD sahiplerinin bildirdiğine göre yeni DiLink 3 sürümlerinde USB klasörü yolu çoğunlukla buna takılıyor. Bu durumda servis menüsü yoluna geçin.

### Araç tarayıcısında indirme başlamıyor

Bazı sürümlerde (bildirilen örnek: 2507 grubu) araç tarayıcısından indirilen dosyalar sessizce engelleniyor. APK'yı bilgisayarda bir USB belleğe kopyalayın.

### "Yükle" düğmesi yok ya da soluk

BYD yükleyicisi kurulumu engelliyor olabilir. Aşağıdaki USB, ADB ve QR bölümlerinden gördüğünüz ekrana uygun olanını inceleyin.

## USB: dosyayı açmak ve özel klasör farklı yollar

Dosya yöneticisinde APK'yı açmak ile USB takılınca çalışan özel klasör yükleyicisi ayrı yöntemlerdir. İkincisinde klasör belleğin kökünde olmalı; adı yalnız ülke numarası değil, boşluklarıyla birlikte örneğin `Third Party Apps 90` olmalıdır. Bu Türkiye için adlandırma örneğidir; sizin yazılımınızda çalışacağına dair garanti değildir. Pencere açılmıyorsa veya izin listesi hatası çıkıyorsa bu yol o sürümde kullanılamıyor olabilir.

## Servis menüsünden kablosuz hata ayıklama (ADB)

Önce araçta hata ayıklama erişimini açmanız gerekir. Servis menüsüne giriş ve istenen onay sürüme göre değişir; bütün BYD'ler için tek bir servis kodu yoktur.

Yazılımı düşürmeden kullanılan USB ve ADB yolları bulunuyor; hangisinin açık olduğu araç yazılımına bağlı.

[BYD'ye uygulama yükleme](https://yoldas.io/byd-uygulama-yukleme) · [Sealion 7 ve DiLink 5 rehberi](https://yoldas.io/rehber/sealion-7-dilink-5-uygulama-kurma)

## QR kodu ne için isteniyor?

BYD'nin APK kurulumu veya servis erişimi için gösterdiği QR, Yoldaş'ın telefon eşleme kodundan farklıdır. IMEI'den hesaplanan servis şifresi de QR onayıyla aynı şey değildir. Sürüm düşürmek istemeyenler için Çin merkezli bağımsız sağlayıcıların ücretli QR onayı / ADB açma hizmetleri de topluluklarda paylaşılıyor. Modelinizi ve tam sürümünüzü ekleyerek `BYD QR unlock` veya `BYD ADB QR` ifadelerini internette ve Telegram'da arayabilirsiniz. Yoldaş bu hizmeti sunmaz, ücret tahsil etmez ve sağlayıcılarla ortaklığı yoktur. Uygunluk, işlem kapsamı ve ücret sağlayıcıyla netleştirilmelidir; sonucu garanti etmiyoruz. Bu hizmet, topluluktaki ücretsiz sürüm düşürme anlatımından ayrıdır.

## Sürüm düşürme anlatımı ve kurulum desteği

Sürüm düşürerek kurulum, Telegram topluluğumuzdaki Türkçe PDF'de anlatılıyor. Belge 13.1.32 / 13.1.33 yazılım grubuna yöneliktir; Sealion 7 ve DiLink 5 için kullanılmaz. Dosya seçmeden önce modelinizi, bölgenizi ve tam yazılım sürümünüzü Kurulum başlığındaki güncel bilgilerle karşılaştırın. Eski belgelerdeki sürüm ve güncelleme bilgileri bugün değişmiş olabilir.

[Kurulum rehberi (Türkçe PDF, Telegram)](https://t.me/yoldas_io_community/3/145)

Kurulumda takılırsanız Telegram topluluğumuzun Kurulum başlığına yazabilirsiniz. [Telegram'da kurulum desteği](https://t.me/yoldas_io_community/3)

## Yoldaş kurulduktan sonra

Yoldaş yardımcısı, uygulama kurulduktan sonra hazırlanır. İlk APK kurulum engelini kaldırmaz ve BYD'nin QR onayını vermez. Kadran aktarımı veya tema çalışmıyorsa önce yardımcı bağlantısını kontrol edin; sorun sürerse Yoldaş ekranındaki durumu bize yazın.

Yoldaş yeni sürümü indirir; kurulumu aracın izinleri belirler. Araç güncellemeyi engellerse çalışan USB veya ADB yolunuzla güncel APK'yı kurmanız gerekebilir.

[Yoldaş](https://yoldas.io/byd-uygulama-yukleme#yardimci) · [Yoldaş'ı indir](https://yoldas.io/indir)

## Kaynaklar ve resimli anlatımlar

- [BYD Forum — Sealion 7](https://byd.forum/topic/8-sealion-7-installing-apps/)
- [BYD Club Italia — Sealion 7](https://byd-club-italia.github.io/byd-club-italia-guides/sealion7.html)
- [SmartHomeAssistent — Sealion 7 / 3.3.0 (21.09.2026)](https://www.smarthomeassistent.de/apps-auf-dem-byd-sealion-7-installieren-so-gehts/)
- [Buddy-Load 0.1.0 — Windows / macOS](https://github.com/charleschowsg/buddy-load/releases/tag/v0.1.0)
- [BYD Club Italia — DiLink](https://byd-club-italia.github.io/byd-club-italia-guides/generale.html)
- [BYD Dolphin — wheregoes](https://github.com/wheregoes/byd-dolphin-hacking)

## Sık sorulan sorular

### BYD'ye neden APK yüklenmiyor?

Kurulum yolu araç modeline, satıldığı ülkeye ve multimedyanın tam derleme numarasına bağlıdır. Aynı modelde bir kullanıcının kurabilmesi, bütün sürümlerde aynı yöntemin açık olduğunu göstermez. Sistem bilgilerindeki uzun numarayı, yalnız OTA sürümünü değil, araştırdığınız anlatımla karşılaştırın.

### "sha256 is invalid" bir BYD hatası mı?

BYD'nin yükleyicisinde böyle bir mesaj bildirilmedi; bu ifade internette başka cihazların yükleme araçlarında geçiyor. İndirdiğiniz Yoldaş dosyasının bozuk olmadığından emin olmak için SHA-256 rehberindeki gibi özetini doğrulayın.

### Kurulum için aracın yazılımını eski sürüme düşürmem gerekir mi?

Yazılımı düşürmeden kullanılan USB ve ADB yolları bulunuyor; hangisinin açık olduğu araç yazılımına bağlı. [Kurulum rehberi (Türkçe PDF, Telegram)](https://t.me/yoldas_io_community/3/145)

### BYD güncellemesinden sonra kurduğum uygulamalar kalır mı?

BYD sahiplerinin bildirdiğine göre olağan güncellemelerde kurulu uygulamalar çoğunlukla kalır; büyük sürüm geçişlerinde ve bayide yapılan yüklemelerde silinebilir. Kurulum yolu da kapanabilir. Ayrıntı BYD güncellemesi rehberinde.

### QR kodu ne için isteniyor?

BYD'nin APK kurulumu veya servis erişimi için gösterdiği QR, Yoldaş'ın telefon eşleme kodundan farklıdır. IMEI'den hesaplanan servis şifresi de QR onayıyla aynı şey değildir. Sürüm düşürmek istemeyenler için Çin merkezli bağımsız sağlayıcıların ücretli QR onayı / ADB açma hizmetleri de topluluklarda paylaşılıyor. Modelinizi ve tam sürümünüzü ekleyerek `BYD QR unlock` veya `BYD ADB QR` ifadelerini internette ve Telegram'da arayabilirsiniz. Yoldaş bu hizmeti sunmaz, ücret tahsil etmez ve sağlayıcılarla ortaklığı yoktur. Uygunluk, işlem kapsamı ve ücret sağlayıcıyla netleştirilmelidir; sonucu garanti etmiyoruz. Bu hizmet, topluluktaki ücretsiz sürüm düşürme anlatımından ayrıdır.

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

### [Sealion 7 ve DiLink 5'e kurulum](https://yoldas.io/rehber/sealion-7-dilink-5-uygulama-kurma)

DiLink 5'i nasıl tanırsınız, BYD sahiplerinin kullandığı iki kurulum yolu ve kurulumdan sonra açılması gereken ayarlar.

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
