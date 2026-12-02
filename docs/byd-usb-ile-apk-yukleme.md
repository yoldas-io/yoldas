# BYD'ye USB bellekle uygulama (APK) yükleme

BYD'nin multimedya ekranı Android ile çalışır ve uygulamalar APK dosyasıyla kurulur. En kolay yol APK'yı bilgisayarda bir USB belleğe kopyalayıp araç ekranında açmaktır. Bu rehber o yolu adım adım anlatır.

Son güncelleme: 2 Aralık 2026

Kurulum yolu araç modeline, satıldığı ülkeye ve multimedyanın tam derleme numarasına bağlıdır. Aynı modelde bir kullanıcının kurabilmesi, bütün sürümlerde aynı yöntemin açık olduğunu göstermez. Sistem bilgilerindeki uzun numarayı, yalnız OTA sürümünü değil, araştırdığınız anlatımla karşılaştırın.

## Başlamadan önce

- **Bir bilgisayar ve bir USB bellek.** APK'yı bilgisayarda belleğe kopyalarsınız.
- **Güncel APK.** Dosya her zaman [yoldas.io/indir](https://yoldas.io/indir) adresindedir. Başka bir kaynaktan aldığınız dosyayı kurmayın.
- **Aracınızın yazılım sürümü.** Hangi özelliklerin açılacağını sürümün ilk basamakları belirler. Nasıl öğrenileceği için [DiLink rehberine](https://yoldas.io/rehber/byd-dilink-3-4-5) bakın.
- **Araç P'de.** Kurulum sırasında ekrana dokunmanız gerekir.

## Adım adım

1. **APK'yı bilgisayarınıza indirin**

[İndirme sayfasından](https://yoldas.io/indir) Yoldaş araç APK'sının güncel sürümünü bilgisayarınıza indirin. Dilerseniz [SHA-256 özetini doğrulayın](https://yoldas.io/rehber/apk-sha256-dogrulama).
2. **Dosyayı USB belleğe kopyalayın**

APK dosyasını bir USB belleğe kopyalayın. Kopyalama bitince belleği bilgisayardan güvenli biçimde çıkarın.
3. **Aracı P'ye alın ve belleği takın**

Aracı park konumunda (P) tutun ve belleği aracın USB girişine takın. Kurulum sırasında ekrana dokunmanız gerekir.
4. **Dosyalar uygulamasında APK'yı açın**

Araç ekranındaki dosya yöneticisinde (Dosyalar) USB belleği bulun ve APK dosyasına dokunun.
5. **Kuruluma izin verin**

"Bilinmeyen kaynaklardan yüklemeye izin ver" sorusu çıkarsa izin verin, sonra "Yükle"ye dokunun.
6. **Yoldaş'ı açıp izinleri verin**

Yoldaş ilk açılışta kamera ve ses izinlerini ayrı ayrı sorar. Kullanacağınız özelliklerin izinlerini verin.
7. **Telefonu eşleyin**

Telefonda app.yoldas.io adresini açın, ana ekrana ekleyin ve araç ekranındaki karekodu okutun.

## "Yükle" düğmesi çıkmıyorsa

Dosya yöneticisinde APK'yı açmak ile USB takılınca çalışan özel klasör yükleyicisi ayrı yöntemlerdir. İkincisinde klasör belleğin kökünde olmalı; adı yalnız ülke numarası değil, boşluklarıyla birlikte örneğin `Third Party Apps 90` olmalıdır. Bu Türkiye için adlandırma örneğidir; sizin yazılımınızda çalışacağına dair garanti değildir. Pencere açılmıyorsa veya izin listesi hatası çıkıyorsa bu yol o sürümde kullanılamıyor olabilir. [APK yüklenmiyor](https://yoldas.io/rehber/byd-apk-yuklenmiyor) · [Sealion 7 ve DiLink 5 rehberi](https://yoldas.io/rehber/sealion-7-dilink-5-uygulama-kurma)

## Kurulumdan sonra

Yoldaş yardımcısı, uygulama kurulduktan sonra hazırlanır. İlk APK kurulum engelini kaldırmaz ve BYD'nin QR onayını vermez. Kadran aktarımı veya tema çalışmıyorsa önce yardımcı bağlantısını kontrol edin; sorun sürerse Yoldaş ekranındaki durumu bize yazın.

- **Arka planda çalışma:** Yoldaş'ta **Sistem › Arka planda çalışma** kartından "Pil kısıtlaması dışında" ve "Otomatik başlatma desteği" ayarlarını açın. Böylece veriler kesintisiz gelir.
- **Yoldaş yardımcısı:** kadrana aktarım, özel alt çubuk ve nöbet ekran uyarısı için araç ekranından, bilgisayarsız kurulur. [Ayrıntılar](https://yoldas.io/byd-uygulama-yukleme#yardimci)
- **Hangi özellikler açık?** Modelinizin sayfasında yazar: [Seal](https://yoldas.io/byd-seal), [Atto 3](https://yoldas.io/byd-atto-3), [Dolphin](https://yoldas.io/byd-dolphin), [Seal U DM-i](https://yoldas.io/byd-seal-u-dm-i) ve diğerleri.

## Sürüm düşürme anlatımı ve kurulum desteği

Sürüm düşürerek kurulum, Telegram topluluğumuzdaki Türkçe PDF'de anlatılıyor. Belge 13.1.32 / 13.1.33 yazılım grubuna yöneliktir; Sealion 7 ve DiLink 5 için kullanılmaz. Dosya seçmeden önce modelinizi, bölgenizi ve tam yazılım sürümünüzü Kurulum başlığındaki güncel bilgilerle karşılaştırın. Eski belgelerdeki sürüm ve güncelleme bilgileri bugün değişmiş olabilir.

[Kurulum rehberi (Türkçe PDF, Telegram)](https://t.me/yoldas_io_community/3/145)

Kurulumda takılırsanız Telegram topluluğumuzun Kurulum başlığına yazabilirsiniz. [Telegram'da kurulum desteği](https://t.me/yoldas_io_community/3)

## Sık karşılaşılan sorunlar

### "Uygulama yüklenmedi" hatası

Dosya yarım kopyalanmış ya da yarım inmiş olabilir. APK'yı indirme sayfasından yeniden indirip belleğe yeniden kopyalayın. Aynı adlı bir uygulama başka bir kaynaktan kurulmuşsa önce onu kaldırın.

### Araç belleği görmüyor

Belleği çıkarıp yeniden takın ya da başka bir USB bellek deneyin. Yine olmazsa ADB yolunu kullanın.

### BYD güncellemesinden sonra uygulama kayboldu

Bazı BYD güncellemeleri sonradan kurulan uygulamaları kaldırır. Yoldaş'ı yeniden kurup telefonunuzla yeniden eşleyin. Sunucuya yedeklenen geçmişiniz ve tercihleriniz yerinde durur.

## Sık sorulan sorular

### USB bellekle yükleme her BYD'de çalışır mı?

Dosya yöneticisinde APK'yı açmak ile USB takılınca çalışan özel klasör yükleyicisi ayrı yöntemlerdir. İkincisinde klasör belleğin kökünde olmalı; adı yalnız ülke numarası değil, boşluklarıyla birlikte örneğin `Third Party Apps 90` olmalıdır. Bu Türkiye için adlandırma örneğidir; sizin yazılımınızda çalışacağına dair garanti değildir. Pencere açılmıyorsa veya izin listesi hatası çıkıyorsa bu yol o sürümde kullanılamıyor olabilir. [APK yüklenmiyor](https://yoldas.io/rehber/byd-apk-yuklenmiyor) · [Sealion 7 ve DiLink 5 rehberi](https://yoldas.io/rehber/sealion-7-dilink-5-uygulama-kurma)

### BYD'de neden Google Play yok?

Türkiye'de satılan BYD'lerin multimedya ekranında Google Play yoktur. Uygulamalar APK dosyası olarak kurulur.

### Kurulum ne kadar sürer?

İzinler hazırsa APK kurulumu birkaç dakika sürebilir. İlk servis erişimi veya QR onayı gereken araçlarda toplam süre değişir.

### USB ile kurduktan sonra güncellemeler nasıl gelir?

Yoldaş yeni sürümü indirir; kurulumu aracın izinleri belirler. Araç güncellemeyi engellerse çalışan USB veya ADB yolunuzla güncel APK'yı kurmanız gerekebilir.

### Telegram'da kurulum desteği?

Kurulumda takılırsanız Telegram topluluğumuzun Kurulum başlığına yazabilirsiniz. [Telegram'da kurulum desteği](https://t.me/yoldas_io_community/3)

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

### [Sealion 7 ve DiLink 5'e kurulum](https://yoldas.io/rehber/sealion-7-dilink-5-uygulama-kurma)

DiLink 5'i nasıl tanırsınız, BYD sahiplerinin kullandığı iki kurulum yolu ve kurulumdan sonra açılması gereken ayarlar.

### [BYD DiLink 3, 4 ve 5 nedir?](https://yoldas.io/rehber/byd-dilink-3-4-5)

DiLink neslini ve yazılım sürümünüzü nasıl öğrenirsiniz; sürümün ilk basamakları Yoldaş'ta neyi belirler.

### [BYD ekran döndürme](https://yoldas.io/rehber/byd-ekran-dondurme)

Döner ekranı yatay ve dikeye almanın yolları, hangi modellerde ekran döner ve direksiyonda tuşu olmayan araçlar için kısayol.

### [APK dosyasının SHA-256 özeti nasıl doğrulanır?](https://yoldas.io/rehber/apk-sha256-dogrulama)

İndirdiğiniz APK'nın özetini bilgisayarda hesaplayıp indirme sayfasındaki değerle karşılaştırın.

### [BYD için araç uygulaması nasıl seçilir?](https://yoldas.io/rehber/byd-icin-arac-uygulamasi-secimi)

Kayıt güvenilirliği, verinin nerede durduğu, dil, kurulum ve güncelleme imzası için kontrol listesi.

### [Otomasyonlar: ne işe yarar, nasıl kullanılır](https://yoldas.io/rehber/otomasyonlar-nasil-kullanilir)

Tetik, koşul ve adımların ne demek olduğunu, ilk otomasyonun nasıl kurulacağını ve dosyadan nasıl alınacağını öğrenin.

### [Şarj fiyatı ve yolculuk maliyeti](https://yoldas.io/rehber/sarj-fiyati-ve-yolculuk-maliyeti)

Her şarja kendi fiyatını girin, yolculuk maliyetini şarj fiyatlarınıza göre görün.

[Debug modu ve Yoldaş yardımcısı](https://yoldas.io/byd-uygulama-yukleme#debug-kurulumu)
