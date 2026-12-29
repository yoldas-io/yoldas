# Sürüm notları

Aynı notlar güncellemeden sonra uygulamada ve [yoldas.io](https://yoldas.io/surum-notlari) adresinde de görünür.


## 0.15.50 (2026-12-29)

- Kendi kadranınızı, sürerken görünen yolu ve ana ekran stüdyosunu yapay zekâyla tasarlayabilirsiniz. Kiti yoldas.io’daki atölye sayfalarından indirip kullandığınız yapay zekâya verin, sonucu önizleyin ve telefondan araca gönderin: Hesap › Kadran tasarımları, Yolda manzaraları ya da Stüdyolar. Tasarımınızı toplulukla da paylaşabilirsiniz; resimli tasarımlar herkese açılmadan önce incelenir.
- Kadran tasarımları artık kendi resimlerinizi, ibrelerinizi, yazı tipinizi ve hareketli öğeleri kullanabilir. Kadranın ortasına yeni “Sonraki adım” seçeneği geldi: CarPlay’deki yol tarifi kartını gösterir.
- Ana ekrana üç yeni stüdyo eklendi: Podyum, Galeri ve Kervansaray. Araç, kendi resminiz dahil her arka planda parmakla 360° döner. Dolphin Surf artık kendi görseliyle görünür. Her widget’ın yazı rengini ayrı seçebilirsiniz.
- Ekran bölmesinde canlı kamera açabilirsiniz: dört kamera, yan kameralar ya da tek yön. Kayıtta 360° görüntünün üstünde BYD yol kamerasını ayrı bir pencerede tutabilirsiniz. Sürüş kaydı isterseniz araç açıkken P’de de sürer, sinyal kamerası isterseniz kör noktada araç varken de açılır.
- DiLink 3 araçlarda Telefon widget’ına “Hızlı arama” geldi: en çok dört kişiyi sabitleyip dokunarak arayın. Otomasyonlara “Kişiyi ara” ve “Önceki ekrana dön” adımları eklendi. Yeni “Görev yöneticisi” sayfası, ekranı hangi uygulamaların yorduğunu gösterir.
- Kilit otomasyonlarında iki hata düzeltildi: aracı durdurduktan sonra kilitlenmemesi ve kablosuz şarj pedi hep dolu okunan araçlarda anahtarla uzaklaşınca kilitlenmemesi.
- Kadran geçici bir hatadan sonra artık kapalı kalmaz. Kavisli 12,3 inç kadranda BYD çerçevesi dururken de Yoldaş tasarımı görünür. İlk kurulumda boş sürüş desteği kutusu çıkmaz, kadrandaki uygulamanın kenar boşluğu doğru uygulanır.
- Sealion 7’de Android Auto widget’ta ve ekran bölmesinde açılır. Dört kameralı kayıtlarda tek kameraya geçmek artık Sealion 7’de ve araç ekranında da mümkün.
- Telefonda birden fazla aracınız varsa sol üstten aralarında geçersiniz. Şarj fiyatını yazarken toplam tutarı görürsünüz. Araç kapatılmadan şarja takılırsa yolculuk biter, böylece şarj tüketime karışmaz. Tarayıcı çevirisi açıkken sayfanın hata vermesi düzeltildi.

## 0.15.49 (2026-12-24)

- Kamera kayıtlarının saklanma düzeni yenilendi. Hafıza kartı hazırsa nöbetçi videosu doğrudan karta yazılır. Alan dolunca korumadığınız en eski kayıt silinir; yeri doldurup kaydı durdurabilen takılı dosyalar da buna dahildir. İlk açılışta eski kayıtlarınız yeni düzene alınır, koruduklarınız aynen kalır.
- Nöbetçi videoları artık günü dolunca silinmez, alan dolana kadar telefonda kalır. Bir olay kaydedilemediyse nedeni telefonda yazar. Karttaki videolar kart takılı değilken de listede görünür. “Ani frende” kaydında yalnız olayın kendi videosu saklanır. Hafıza kartı yavaş yanıt verirse bunu söyleyen ayrı bir uyarı görürsünüz.
- Fiziksel anahtarı denetleyip aracı kapatan otomasyonlar düzeltildi. 0.15.48’de ön koltukların boş okunmasını bekleyen denetim, aracın kapanmasını gereksiz yere engelleyebiliyordu.
- Ana ekrana “Kadran tasarımı” widget’ı eklendi: favori kadranlarınız arasında dokunarak geçersiniz. Hız widget’ında yeni “Yalnız rakam” görünümü var.
- Kavisli 12,3 inç kadranda tasarımlar camın içine sığar. “BYD çerçevesini koru” açıkken göstergeler BYD’nin kalır, Yoldaş ortada harita, uygulama, rota ya da müzik gösterir. Kadrana aktarılan uygulama yeniden bütün ekranı kullanır.
- Topluluk kadranlarında ortada harita ya da uygulama açıkken de tasarımın verileri görünür. Şarkının kapağı ve 13 ülkede radyo istasyonunun logosu gösterilir. Hibritlerde HEV ve EV kilometresi eklendi. Yeni “Küçük güç ve hızı gizle” seçeneği BYD’nin küçük rakamlarını kaldırır.
- Sealion 7’de araç açılınca gelen kadran, görüntünün yerleşmesi için bir kez kapanıp yeniden açılır; bu sırada kısa süre BYD göstergesini görürsünüz. DiLink 5’te park hâlindeyken bağlantı düşük pil yüzünden kesildiyse nedeni telefonda yazar. 49.x yazılımlı araçlarda kadran yeni bir yoldan açılır.
- Telefonda tam ekran kayıtta kamera seçimi ve araçta Algılama sayfasında üst üste binen düğmeler düzeltildi. “Home Assistant · MQTT” artık Telefon ve uzaktan erişim › Bağlantı altında. Yolculuk başındaki rakım araç dururken doğrulanır. CarPlay müzik kartı parça değişince eski süreyi göstermez.

## 0.15.48 (2026-12-22)

- DiLink 3 araçlarda ana ekrana “AC şarj sınırı” widget’ı eklendi. %50 ile %95 arasında bir sınır seçin: bir kez, her zaman ya da ev ve dışarısı için ayrı ayrı. Sınır telefondan ve otomasyonlardan da seçilir. Kapalı gelir. BYD’de etkin bir şarj planınız varsa Yoldaş onu değiştirmez.
- Ayarlara “Home Assistant · MQTT” eklendi. Evinizdeki sisteme gönderilecek araç verilerini kendiniz seçersiniz: şarj, menzil, tüketim, lastikler ve daha fazlası. Paylaşım kapalı gelir.
- Fiziksel anahtarı denetleyen otomasyonlar aracı kapatmadan hemen önce anahtarı yeniden arar. Anahtar içerideyse ya da iki ön koltuğun boş olduğu okunamazsa araç kapatılmaz.
- Yolculuk biterken Yoldaş yeniden başlasa da yolculuk raporu bildirimindeki değerler boş gelmez.
- DiLink 3’te telefonla yaklaşınca kilit açma: ilk denemelerden sonra araç kilitli kalırsa Yoldaş, telefonunuzdan yeni bir sinyal aldığında bir kez daha dener.
- Kadran: DiLink 3’te otomatik açılış başarısız olursa bir kez daha denenir. Göstergenin sağı boş kalıyorsa yeni “Sağdaki boş alanı kullan” seçeneğini açabilirsiniz. Seal’de arka sinyaller LED çizgisi boyunca akar. Seal 7 DM-i’de kadran seçtiğiniz gövdeyi gösterir.
- Sealion 7’de daha çok topluluk kadranı göstergenin iki yanına yayılır ve yerleşik kadranlar daha rahat okunur. Kadran Atölyesi, ortada kalan tasarımlar için düzenleme önerileri verir.
- Geri vitese geçince Yoldaş arka kamerayı BYD’ye bırakır: DiLink 3’te sürüş kaydı kamerayı geri vites bitince açar, Sealion 7’de park kaydı ve nöbetçi kameradan çekilir. Geri viteste duraklayan kayıt için gereksiz uyarı çıkmaz.
- Telefon bildirimlerindeki olay saati telefonunuzun saatine göre yazılır. Eski bir mobil veri uyarısı ölçüldüğü saatle birlikte gösterilir. Araçta tam ekran video daha güvenilir algılanır.

## 0.15.47 (2026-12-21)

- Sealion 7’de araç açılınca kendiliğinden açılan Yoldaş kadranı bazen göstergeye gelmiyordu; Yoldaş artık açılıştan birkaç saniye sonra kadranı bir kez daha ister.
- Ünite parkta yeniden başladıktan sonra Yoldaş kadranının ilk açılışta gelmemesi düzeltildi. Açılışta sağdaki ADAS kutusu artık gizlenir. İlk kurulumdan sonra BYD çerçevesi hemen kalkmazsa sürücü göstergesi sayfası aracı bir kez kapatıp açmanızı söyler.
- Kadranda radyo: DAB’da bozuk istasyon adı görünmez, FM’de istasyon adı ya da frekansı görünür. “BYD çerçevesini koru” açıkken kadrana aktarılan uygulama BYD alanlarının dışında açılır. Fren lambaları kadranda modelinizin LED çizgisinde yanar. Sealion 7’de Ufuk kadranının küçük yazıları büyüdü.
- Otomasyonlarda değer içeren telefon bildirimleri (ör. yolculuk raporu, akü ya da lastik uyarısı) telefona ulaşmıyordu; düzeltildi. “Yolculuk bitince” bildirimlerinde mesafe, süre ve enerji dolu gelir. Art arda gelen otomasyon bildirimleri telefonda birbirinin yerine geçmez.
- Otomasyonlara koltuk hafızasını çağırma eylemi eklendi: 1. ya da 2. konum; araç açıkken, P’de ve dururken çalışır.
- Son kapı kapanınca anahtarla otomatik kilitlemede son anahtar kontrolü artık kendi sonucunu bekler. Araç kilitlenemezse ve akışta telefon bildirimi varsa uyarı telefonunuza ulaşır.
- DiLink 3 araçlarda sinyal ve dörtlü lambaları Işıklar sekmesinde, araç görünümünde ve otomasyonlarda doğru okunur.
- Ana ekranda durum rozetlerini sürükleyip istediğiniz yere taşıyabilirsiniz; yerleri ayarlardan sıfırlanır. Telefon bağlantısı uyarısı üst şeritte turuncu simge olarak görünür, saati kapatmaz. Menzil widget’ının yalın görünümü her boyutta korunur. DiLink 3 elektrikli araçlarda Motorlar widget’ı ön ve arka motor sıcaklığını gösterir. Tam ekran videoda alt çubuğun görünür kalması düzeltildi.
- Kart ve USB kayıtlarında 64 GB sınırı kalktı; kartta 3 GB boş kalacak kadar büyük bir kayıt alanı seçebilirsiniz. Videolar başka bir yoldan silindiğinde kullanılan alan yeniden hesaplanır.
- DiLink 5’te DC şarj telefonda AC görünmez, şarj hedefi “%7” yazmaz. Yoldaş’ı silip yeniden kurduğunuzda şarj geçmişiniz ve fiyatları sunucudan geri gelir. Sealion 7’de CarPlay widget’a ve bölünmüş ekrana yerleşir. Telefon arayüzünde Geleneksel Çince ve Hong Kong doları var. Yandex Navigasyon yönleri daha güvenilir okunur.

## 0.15.46 (2026-12-18)

- Sürüşte kilitlenen araçta, son kapı kapanınca anahtarla otomatik kilitleme 0.15.45’te bazen çalışmıyordu; düzeltildi.
- DiLink 5 araçlarda kilitleme ve kilit açma, Yoldaş kurulduktan ya da yeniden kurulduktan hemen sonra çalışır; önce sağ ön kapının açılması gerekmez.
- “BYD çerçevesini koru” açıkken Atölye ve topluluk kadranları da iki BYD çubuğunun arasındaki bütün genişliği kullanır.
- Kadrana aktarımı kapatınca BYD’nin hız ve güç göstergesi geri gelir. Gelen aramada kadranda kişi adı yerine numara görünmesi düzeltildi. Bu güncellemeden sonra kadranda “Multi language” ekranı bir kez görünebilir.
- Elektronik menfezli DiLink 3 araçlarda, yüz çıkışı açıkken klima penceresinde “Menfezler” düğmesi görünür. Sürücü ve yolcu menfezlerinin kipini ve yönünü buradan ayarlayabilirsiniz.
- Sealion 7’de tavan perdesi widget’tan ve otomasyondan açılıp kapanır, ön yolcu koltuk ısıtması düzeltildi. Radyo çalarken müzik kartı artık Bluetooth’a geçip geri dönmez.
- Kayıt alanı dolunca önce sıradan kayıtlar, sonra eski ani fren kayıtları silinir. Ani fren kayıtları yüzünden kaydın durması düzeltildi; yalnız sizin koruduğunuz kayıtlar hiç silinmez.
- Güvenli yerde vitesi D’ye alıp araç hareket etmeden P’ye dönerseniz nöbetçi o yeri unutmaz. Yoldaş’ı silip yeniden kurduğunuzda ana ekran düzeniniz yedekten geri gelir.
- Telefonda topluluk kadranlarını silme, topluluktan çekme ve bildirme düzeltildi; soru basılan kartın içinde açılır. Anahtarla yaklaşma ve uzaklaşma şablonları DiLink 5 araçlarda gösterilmez.

## 0.15.45 (2026-12-16)

- Ana ekrana sol ve sağ kamera widget’ları ekleyebilirsiniz; sinyal vermeden yan kamerayı 20 saniyeliğine açar. Kadranda hem BYD’nin hem Yoldaş’ın sinyal okunu görüyorsanız “Yoldaş sinyal oklarını göster” seçeneğini kapatabilirsiniz.
- Telefonda her şarjın kaybı, verimi ve tutarı ayrı gösterilir. Sayaç veya fatura değerini o şarja girebilirsiniz. Hesap değiştiği için geçmiş şarjların tahmini tutarları değişebilir; girdiğiniz sayaç bilgileri korunur. AC şarjda görülen gerçek dışı güç tepeleri ve tam saatlerde yanlış kalan süre düzeltildi.
- Son kapı kapanınca anahtarla otomatik kilitleme, artık yalnız anahtar o kullanımda algılandıysa çalışır. Anahtar hiç algılanmadıysa araç otomatik kilitlenmez ve bildirim gönderilmez; kilidi kendiniz kontrol edin.
- Telefona “Kilitleyince aracı kapat” seçeneği eklendi. Varsayılan olarak kapalıdır ve yalnız DiLink 3 araçlarda çalışır. Koşullar doğrulanamazsa araç yalnız kilitlenir. Arka koltuktaki yolcular algılanamaz; kullanmadan önce içeride kimse olmadığından emin olun.
- Sealion 7’de bütün hazır kadranlar ve Atölye tasarımları ekranın tam genişliğine yerleşir. Ön yolcu havalandırması ve sinyal kamerasının açılışı düzeltildi. BYD radyosunda istasyon adı ve frekans müzik kartında görünebilir.
- Sealion 7 park hâlindeyken arka plandaki işler azaltıldı. Telefondan araç ekranını açtığınızda kapalı orta ekranın ışığı da açılır; ekran dokunuşları engelliyorsa telefon bunu açıkça söyler.
- Üst şeritte karşılama yazısını gizleyebilir ve bilgilerin boyutunu seçebilirsiniz. Duvar kâğıdı 5 veya 10 dakikada bir değişebilir. Bölünmüş ekranda widget’lar üst şeride kadar yerleştirilebilir.
- Karne, bazı yolculukların verisi eksik olsa da bilinen enerji ve tutarı, hesaba giren yolculuk sayısıyla gösterir.
- USB müziğinde ileri ve geri sarma ile kadrandaki bozuk radyo adı düzeltildi. Korunmayan geçici kamera parçaları kayıt listesinde görünmez. Android kurulumu engellerse güncellemeyi Yoldaş yardımcısıyla kurabilirsiniz.

## 0.15.44 (2026-12-16)

- Araç ekranı yeniden başlatılınca kadran seçiminiz artık silinmez. “Kadranda görünmüyor” dediğiniz içerik, yeniden seçtiğinizde tekrar denenir. Alt çubuğa isteğe bağlı “Kadrana aktar” düğmesi ekleyebilirsiniz; açık uygulamayı kadrana gönderir ve geri alır.
- Kayıt alanı dolduğunda en eski korumasız kayıtlar sırayla silinir. Araç belleği ile hafıza kartının sınırı ayrı seçilir. Nöbetçi klipleri, eskiler dahil, artık kendiliğinden korunmaz; saklamak istediklerinizi kilit simgesiyle koruyun.
- Sealion 7’de hız uyarısı, sürücü izleme, şerit yardımı, acil şerit koruma ve tabela tanıma ayarları araca BYD’nin kendi düğmeleriyle aynı yoldan gönderilir. Bu ayarları kapatan bir otomasyonunuz varsa artık gerçekten kapatabilir; güncellemeden sonra otomasyonlarınızı gözden geçirin.
- Sealion 7’de CarPlay açıkken Yoldaş kadranı gizlenmez ve sinyal kamerası kadranda da görünür. Bagaj kapatma ve ön yolcu havalandırması güncellendi. Müzik kartından BYD radyosunu seçebilirsiniz.
- Telefonla otomatik kilitlenen araç, telefon uzaklaşmadan kendiliğinden yeniden açılmaz. Araç kapanırken anahtarla otomatik kilitleme, anahtarın durumu okunana kadar kısa süre bekler. Bagaj ilk komutla açılmazsa bazı araçlarda ikinci bir yol denenir.
- Otomasyonlara, geri viteste yan aynaların eğilmesini açıp kapatan bir eylem eklendi. “Ses çal” adımında Medya veya Yayın kanalını seçebilirsiniz. Hiçbir eylemi çalışmayan otomasyon geçmişte “Atlandı” olarak görünür ve bir sonraki tetiği engellemez.
- Karne ve tüketim hesapları araçta ve telefonda aynı kurallarla yapılır, kısa sürüşler de sayılır. Şarj gücü grafiği saat ve kW eksenleriyle çizilir, şarj kesintileri grafikte görünür.
- Telefondan 1 GB’a kadar kayıt indirebilirsiniz. Araçta seçtiğiniz 3B model ve renk telefonda da görünür. Telefondan silinen nöbetçi klibinin yedek kopyası da silinir. “Aracımı bul” seçtiğiniz dilde açılır.
- “Nereye” widget’ına adını sizin verdiğiniz iki özel hedef ekleyebilirsiniz. Bölünmüş ekranın kontrolleri ayıraca taşındı, ayıraca dokununca görünür. Telefondan ekran yönetilirken çıkan kırmızı bant sürüklenebilir.

## 0.15.43 (2026-12-14)

- “BYD çerçevesini koru” açıkken Yoldaş kadranı üst bant ile alt şerit arasındaki alanın tam genişliğini kullanır, göstergeler daha büyük görünür. BYD’nin ADAS kutusu da gizlenir.
- Kadranda açık bıraktığınız uygulama ya da ayna, araç kapatılıp açıldığında yeniden açılır. Kadranda açılan uygulamalar varsayılan olarak kenar boşluğu olmadan tam ekran görünür.
- Arama sırasında kadranda, orta ekrandaki gibi arayanın adı görünür. Bunun için Yoldaş küçük “Yoldaş Rehber” ekini kendisi kurar. Rehber iznini başka bir uygulama kullanıyorsa ek kurulmaz ve kadranda numara görünmeye devam eder.
- Telefondan araç ekranı, araç kilitli ve kapalıyken de görüntü verir. Yoldaş oturum süresince ekranı uyandırır ve kendi açtığı ekranı oturum bitince kapatır. Art arda bağlanırken çıkan bağlantı sınırı hatası giderildi.
- Kadran 3 açıkken sinyal kamerası kadrandaki içeriğin üstünde görünür. BYD yol kamerası kayıt sınırına 128 GB seçeneği eklendi.
- Anahtarla otomatik kilitleme, son kapanan kapıyı ve anahtarın araçtan uzaklaşmasını birlikte izler; kilitlemeden önce anahtar ve ön koltuklar yeniden denetlenir. Değer göstermeyen 1×1 widget’ların adı büyük yazılır.
- Nöbetçi klibi süre ya da yer nedeniyle silindiğinde telefon bunu bildirir; klibin yedek kopyası varsa oradan oynatılır. Uzun bir yolculuktan sonra rota hazırlanırken uygulamanın takılması giderildi.
- Telefonda enerji dağılımı sürüşü, araç açıkken P’de beklemeyi ve kapalı parkı ayrı gösterir. Karma kamera kaynağında kayıt ayarları artık kaydedilir.

## 0.15.42 (2026-12-12)

- Kadran 3, Yoldaş kadranı, ekran yansıtma ve navigasyon uygulamaları arasındaki geçişleri yönetir. Son seçimi hatırlama ve hızlı geçişler güncellendi.
- Ana ekrandan BYD ayarlarını açabilir, 12 V akü gerilimini bir widget ile görebilir ve Ev veya İş adresini kısayola basılı tutarak düzenleyebilirsiniz.
- Desteklenen USB parçalarında müzik kartından sarma, klima düğmesinde yalnız ön cama üfleme ve uyumlu araçlarda otomasyonla yokuş iniş desteği eklendi.
- Sealion 7’de sinyal kamerası, araç kapalıyken kilit komutları ve çevredeki araçların algılanması güncellendi. Seal U ve DM-i sürümünde ekrandaki arka sinyaller daha belirgin.
- Duvar kâğıdını yeni widget ile değiştirebilir ve hazır 3B araç modellerinden birini seçebilirsiniz.
- Telenav’da Ev ve İş için haritadan seçtiğiniz nokta araçta saklanır. Topluluk otomasyonlarında akışın özeti gösterilir.
- Telefonda “Konumum” hatasının açıklaması düğmenin altında görünür. Canlı kamera ekranındaki eski park uyarısı kaldırıldı.
- Atto 2’de yan şeritteki araçların gösterimi ve Seal U DM-i’de araç kapalıyken kilit açma için tanı kayıtları eklendi.

## 0.15.41 (2026-12-10)

- Dört cam tek dokunuşla tam açılır: cam widget'ında “Tam aç”, tek tek camlar panelinde “Hepsini tam aç” ve alt çubuk kısayolu; telefondan ve otomasyonla da. DiLink 3 ve DiLink 5'te.
- Klima penceresinde ve alt çubukta AUTO düğmesi. Otomasyona “A/C kompresörü” adımı eklendi: fan çalışırken kompresörü kapalı tutabilirsiniz.
- Ana ekran: duvar kağıdına 12 resme kadar ekleyip her açılışta ya da belirli aralıklarla değiştirebilirsiniz; widget yazıları Büyük ya da Çok büyük yapılabilir; otomasyonla gösterilen widget'lar artık kendi yerinde ve boyutunda açılır; hibritlerde benzin motorunun ve elektrik motorunun çalıştığını gösteren “Motorlar” widget'ı.
- Telefon: kadran tasarımı için “Kolay düzenle” (tasarım aracı gerekmeden düzen, bilgi ve renk seçimi, canlı önizleme); nöbetçi alanı çizilirken kamera görüntüsü her görünümde gelir; BYD veri paketi aşıldığında SIM kartı gizlenmez.
- Sinyal kamerasında eğim ve bakış yönü ayarı, sağ kamera için ayrı ayar. Yakındaki istasyona dokununca seçili navigasyon uygulamasında doğrudan rota başlar. Müzik kartındaki kaynak düğmesi büyüdü.
- Sealion 7: araç kapalıyken telefondan kilitleme (park bağlantısı sürerken); bagajı kapatma daha güvenilir; nöbetçi araç kapalıyken ekranda uyarı gösterebilir; kadran tasarımları ekranı daha geniş kullanır, Tam kip kapalıysa nasıl açılacağı anlatılır; mil kullanan araçlarda hız ve menzil doğru; koltuk hafızası olmayan araçta widget pasif.
- Kadran: Han'da yansıtmanın kapanması ve hazır tasarımların açılmaması; navigasyonun küçük pencerede kalması; kadrandaki CarPlay haritasının donması; araç açılırken kadranın gelip gitmesi ve radyo adındaki “RDSRDS” yazısı düzeltildi.
- Ayrıca: bazı araçlarda kaydın dakikada bir kopması düzeltildi; telefon görüşmesi sırasında kayıtta ses sürer; Seal U DM-i'de yüz + ön cam hava yönü seçilebilir; tüketim widget'ında anlık değer gerçekçi, düşük hızda kW gösterir; boş son uygulamalar paneli kendiliğinden kapanır; otomasyonların zaman zaman “Başka akışlar çalışıyordu” diyerek başlamaması ve nadir bir uygulama çökmesi düzeltildi.

## 0.15.40 (2026-12-08)

- 0.15.39'dan sonra Yoldaş yardımcısının (araç bağlantısı) sürekli kopması ve “Araç bağlantısı kapalı” uyarısı düzeltildi; kadran aktarımı, bölmedeki CarPlay/Android Auto ve park bağlantısı yeniden çalışır.

## 0.15.39 (2026-12-08)

- Yoldaş artık Çekçe; cihaz dili Slovakça olan araçta da Çekçe açılır.
- Kayıt kalitesinde yeni “En yüksek” basamağı: tam çözünürlük, daha yüksek bit hızı ve aracın izin verdiği yerde 30 kare/sn'ye kadar.
- Pil yüzdesinin yanında BMS'nin ondalıklı değeri parantez içinde görünür, ör. %74 (%73,9); araçta ve telefonda.
- Nöbetçi algılama alanı telefondan ya da bilgisayardan, aracın kamera görüntüsü üzerine çizilebilir. “Son algılamalar”da aynı videoya ait algılamalar tek satırda toplanır.
- Telefon arayüzü tablet ve bilgisayarda geniş ekrana yayılır (Yoldaş görünümü). Bildirim simgesi artık beyaz kare görünmez; video oynatıcıda bilgi etiketi Kapalı, Şerit ya da Tam seçilebilir.
- Sealion 7: koltuk hafızası widget'ı aracın sürücü koltuğu hafızasını çağırır ve kaydeder; telefonun Bluetooth yakınlığıyla kilit aç/kilitle otomasyonları kullanılabilir; kadran tam ekrana daha güvenilir geçer; ana ekrandaki araçta gece farlar yanar.
- Telefondan araca rota gönderirken Google kısa bağlantıları ve Yandex Haritalar desteklenir; telefonda seçtiğiniz uygulama araçta açılır. Müzik kaynağı seçicisinden Bluetooth müziğe geçilebilir. Seal 5 DM-i araç listesinde.
- Ayrıca: araç açılışında Yoldaş kadranının geç gelmesi düzeltildi; kadranda uygulamalar arası geçişteki kısa kesilmeler azaldı, BYD radyosunun adı kadranda düzgün görünür; Seal U DM-i'de hava yönündeki “geçersiz değer” hatası düzeltildi; depolama izni sonradan verilince nöbetçi kliplerinin çıkmaması düzeltildi; Atto 3 ve benzeri araçlarda şarj gücü daha doğru; Yolda'da yol yalnız direksiyonla kıvrılır; koltuk hafızasında boş yuvaya dokununca kaydetme önerilir; telefonda yolculuk grafiğinde imleç yalnız grafiğe dokununca kayar.

## 0.15.38 (2026-12-05)

- Görünüm › Gece ve gündüz'de yeni “Güneş” seçeneği: BYD ekranı sürekli gece modunda kalsa da Yoldaş gün doğumu ve batımına göre gece ile gündüz arasında geçer; saatler aracın konumundan hesaplanır.
- Enerji özeti widget'ında gidilen yol öne çıktı, yazılar büyüdü; gece temasında ana ekran kartları daha şeffaf. Gece ile gündüz arasında geçince kartların eski zeminde kalması düzeltildi.
- Yıllık plan aylık karşılığıyla gösterilir (ayda 2,50 USD, yılda tek ödeme 29,99 USD); fiyatlar değişmedi.
- Ana ekrandaki araçta sinyal lambaları Seal U, Seal U DM-i, Sealion 7 ve Han'da gerçek yerinde yanar.
- Ayrıca: Yolda'da gece araç büyüyüp widget'ların üstüne inmez; Sealion 7'de yolculuk tüketimi yeniden doğru hesaplanır; Yoldaş yardımcısında okunamayan otomatik başlatma izni engelli gibi gösterilmez.

## 0.15.37 (2026-12-05)

- Telefonda Hesap › Yoldaş aboneliği'nde kullanım hakkının ne zamana kadar sürdüğü, kalan gün ve geçmiş hakların (deneme, hediye, satın almalar) tarihleri görünür.
- Ekran bölmede Yoldaş bölmesine ayrı widget düzeni kurulabilir; dar bölmede widget'lar kesilmeden küçülür. Geri vitesten sonra bölmedeki CarPlay ve Android Auto geri gelir.
- Sealion 7'de kadran aktarımı yeni yolla açılır. Aramada kadranda arayanın adı yeniden görünür; isteyen kadran ayarlarından BYD çerçevesini koruyabilir; kadran tasarımları bu sürüşteki en yüksek hızı gösterebilir.
- Otomasyonda yeni tetik ve koşullar: gündüz/gece ve sürücü koltuğunda biri var mı. Duvar kağıdına ayrı bir gece resmi seçilebilir. Pil sıcaklığı widget'ı pil sağlığını da gösterir.
- Araç listesine Seal 7 DM-i, Dolphin Surf ve M6 eklendi. Navigasyon uygulaması olarak AMAP seçilebilir; yeni dil: Geleneksel Çince.
- DiLink 5'te arka kapı çocuk kilidi ve Wi-Fi aç/kapat otomasyonda kullanılabilir. Kar modu ve hız sınırı levhası daha doğru okunur.
- Ayrıca: sağdan direksiyonlu araçlarda ön kapılar doğru tarafta görünür; Yoldaş öndeyken BYD üst çubuğu yeniden gizlenir; sürüş görünümündeki bir çökme giderildi; açılışta hız sınırı uyarısı otomasyonu tamamlanır; DiLink 5'te alt çubuğun üstündeki boş bant kalktı; saati ileri giden araçlarda nöbetçi bildirimleri gelir; “Yalnız karta kaydet” uyarısı kartın neden kullanılamadığını yazar; “Hesabımdan kaldır”dan sonra araç eşleşme ekranına dönüp durmaz.

## 0.15.36 (2026-12-03)

- Yoldaş ücretli döneme geçti: aylık 4,99 USD ya da yıllık 29,99 USD, ikisinde de bütün özellikler aynı. Daha önce ücretsiz kullananlar 10 günlük denemeyi kendileri başlatabilir.
- Hediye ve indirim kodları artık her zaman girilebilir: araçta lisans panelinden, telefonda Hesap ekranından. Kodun süresi mevcut sürenin sonuna eklenir.
- Ekran bölme sağ kenardaki düğmeyle tek dokunuşla açılır, ayıraçtaki × ile kapanır.
- AC şarj akımı (6, 8, 10, 16 A ya da en yüksek) ana ekrandaki widget'tan, telefondan ve otomasyonlardan seçilebilir.
- Nöbetçi ekran uyarısının birkaç saniyede bir kararması düzeltildi. Kullanım hakkı bitmiş araç sunucuya gereksiz istek göndermez.

## 0.15.35 (2026-12-03)

- Bu güncellemede ücretsiz kullanım devam ediyor. Ücretli geçiş ayrıca duyurulacak.
- Otomasyonlara yeni adımlar: arka kapı çocuk kilidi, bir widget yuvasında başka widget gösterme ve “Ses çal”da araçtaki ya da USB'deki kendi ses dosyan.
- Otomasyonlarda hava durumu: yağış, yağış olasılığı ve nem tetik ve koşul olarak kullanılabilir.
- Sağdan direksiyonlu araçlar için Direksiyon tarafı ayarı (Otomatik · Sol · Sağ). Ana ekrandaki Ara, Ayarlar ve Düzenle düğmeleri sola alınabilir.
- Hız widget'ında gösterge büyüklüğü seçilebilir: Küçük, Normal, Büyük.
- Tüketimde yolculuk ve park aynı sınırdan hesaplanır; telefonda sürüş ve park ayrı satırda, enerjinin kaynağıyla görünür.
- Nöbetçide P'de izleme kaydı, ekran uyarısı ve bildirimden videoya geçiş düzeltildi.
- Kadranda arayan kişinin adı ve numarası düzgün görünür; aktarım açıldıktan kısa süre sonra kapanmaz. Sürüş modu, fren ve direksiyon hissi widget'ları aracın o anki ayarını gösterir.
- Sealion 7 ve DiLink 5'te kadran aktarımının açılışı, dörtlü kameranın telefondan seçilmesi ve kurulumdaki ekran izni düzeltildi.
- Ayna ısıtması olan araçlarda arka buz çözme düğmesi “Arka cam ve ayna ısıtma” adıyla görünür. Atto 2'de standart kamera yönü, otomatik tema ve CarPlay görünümü düzeltildi.

## 0.15.34 (2026-12-01)

- Bu güncellemede ücretsiz kullanım devam ediyor. Ücretli geçiş ayrıca duyurulacak.
- Telefondan canlı izleme ve kayıt indirmede bağlantı koparsa aynı oturumda yeniden kurulur. Canlı izlemede kamera değiştirmek yayını kesmez.
- Sürekli kayıt parçaları da telefonda hızlı önizlemeyle hemen açılır.
- Ana ekrana hazır mekânlar geldi: Sahil, Tuz gölü, Şehir ve Dağ yolu; gündüz ve gece.
- Şarj bitince ana ekranda şarjın özeti ve tutarı görünür; fiyatı araçtan düzeltebilirsin.
- Batarya yüzdesi yeniden kadrandakiyle aynı tam sayı. Bataryanın kendi ölçümü telefonda Batarya raporunda.
- Kabin motor sesi yeni ses paketlerine geçti; Porsche 911 GT3 RS sesi eklendi.
- “Anahtar uzaklaşınca kilitle” yalnız araç kapalıyken kilitler. Sürüşte ve telefon kablosuz şarjdayken anahtar araması yapılmaz.
- Kadran tasarımlarını araç ekranından silebilirsin. “Harita ve göstergeler” düzeninin yerleşimi düzeltildi.
- Yolculuk dışa aktarmasında kilometre sayacı ve süzgeç var; otomasyonlar JSON olarak dışa aktarılır; CarPlay/Android Auto simgesinin yeri seçilebilir.
- Vietnamca eklendi. DiLink 5'te araç kapalıyken Wi-Fi'ı açık tutma seçeneği geldi; bazı araçlarda klima ve kilit komutlarındaki izin sorunları giderildi.

## 0.15.33 (2026-11-29)

- Bu güncellemede ücretsiz kullanım devam ediyor. Ücretli geçiş ayrıca duyurulacak.
- Şarj fiyatları yere ve tarihe göre belirlenir; yeni tarife eski şarjların fiyatını değiştirmez.
- Araç destekliyorsa batarya yüzdesi araçta, kadranda ve telefonda bir ondalıkla gösterilir.
- Sealion 7 / DiLink 5 için klima ve sürüş destek kontrolleri genişletildi; sinyal kamerası, nöbetçi ve kayıt aktarımı düzeltildi.
- Kadrandaki müzik yazıları iyileştirildi. Alt çubuğun bölme düğmesi BYD ekran bölmesini açar.
- Açılıştaki gereksiz kurulum ekranı düzeltildi; sunucudaki eksik yolculuklar araç geçmişine geri alınır.
- Klima çubuğunun yerleşimi ve fan düğmeleri, tavanı aralık açma ve yolcu algısı iyileştirildi. Hesap ve deneme kontrolleri güçlendirildi.

## 0.15.32 (2026-11-28)

- **Kadranın ortasında uygulama.** Yoldaş kadranının ortasına seçtiğin bir uygulamayı koyabilirsin. CarPlay, Android Auto ve uygulama haritası seçili tasarımın kendi harita penceresine oturabilir (“Tasarımın içinde”). CarPlay ve Android Auto açıkken kadranda EV/HEV ve yakıt da görünür.
- **Kadran daha sağlam.** Kadrana aktardığın uygulama orta ekrana düşerse geri taşınır; Yoldaş kadranı çizilmezse kendini yeniden açar. BYD kadranındaki şarkı adı parça geçişlerinde bozulmaz. Yolun görünümü’ne “Son hız levhasını tut” ayarı eklendi. Güncellemeden sonraki ilk açılışta kadran bir kez yeniden yüklenir.
- **A/C düğmesi.** Klima penceresinde ve alt çubukta BYD’nin A/C düğmesi: kapatınca yalnız kompresör durur, ısıtma ve fan çalışmaya devam eder.
- **PM2.5 penceresi.** Üst şeritteki PM2.5’e dokun: iç ve dış değer, hava kalitesi seviyesi ve BYD’nin önerisi görünür. İyon, hızlı arındırma ve otomatik arındırma buradan tek dokunuşla açılır.
- **Gündüz farı ve ekranı döndürme.** Gündüz farını P’deyken ve araç dururken kapatabilirsin; ana ekrana Gündüz farı widget’ı eklendi. Otomasyonlara “Ekranı döndür” adımı geldi; örneğin araç açılınca ekranı dikeye alabilirsin.
- **CarPlay ve Android Auto bölmesi.** Bölmede CarPlay ya da Android Auto’yu seç; bağlı telefona göre kendiliğinden de seçilir. Bölmeden kaçan uygulama geri alınır; üst üste bölmede Yoldaş ekranı kenardan kenara doldurur. Android Auto daha çok araçta açılır.
- **Ana ekran.** Cam filmi ön ve arka cama da uygulanır, hangi camlara uygulanacağını sen seçersin; direklere taşma giderildi. Duvar kağıdı ve kadran fotoğrafı yeniden kaydedilebiliyor. Müzik widget’ında sürüşte büyük düğmeler var; araç durum simgeleri üst şeridin altında kalır.
- **Kayıtlar.** Yeni kurulumda sürüşte kayıt, park kaydı ve nöbetçi kapalı gelir; mevcut ayarların değişmez. Kayıtlarda “Korunan” süzgeci var; Koru’ya bastığın kayıt listede kalır.
- **Üç yeni dil.** Malayca, Endonezce ve Azerbaycanca araçta, telefonda ve sitede. Yüzdeler her dilin kendi yazımıyla gösterilir.
- **DiLink 5.** Telefondan kontrol açıksa park bağlantısı kendiliğinden çalışır. Sinyal kamerası ve kamera desteği genişledi; kamera geçişindeki donma ve çift alt çubuk giderildi.
- **Diğer düzeltmeler.** Hibritte Eco artık Normal görünmez. Kilit komutu tutmazsa yeniden gönderilir; uzaklaşınca kilitle daha güvenilir çalışır. Nöbetçi ekran uyarısı ekranda görünür; tam ekran videoda alt çubuk gizlenir. GPS rakımı daha doğru hesaplanır; telefonda model adı ve bazı para birimleri düzeltildi.

## 0.15.30 (2026-11-24)

- **Yalnız karta kaydet.** Bu seçenek açıkken kart kullanılamıyorsa kayıt durur; araç belleğine geçmez. Kartın yazılabilirliği doğrudan denenir, kayıt yeri ve uyarıları araçta ve telefonda görünür.
- **Kadran kapanışı ve ön kamera.** Araç kapatılınca Yoldaş aktarımı biter ve BYD sürüş özeti görünür. Son ayarı hatırlama kapalıyken eski görüntü kalmaz; diğer uygulamaların kadran çerçevesine dokunulmaz. Ön kameranın düşük hız eşiğini 10, 20, 30 veya 40 km/sa seçebilirsin.
- **CarPlay ve Android Auto bölmesi.** Android Auto için ayrı Doldur seçeneği; Yoldaş öne geldiğinde bölmedeki CarPlay veya Android Auto görüntüsünü yeniden yerleştirme.
- **Yeni widget seçenekleri.** Dikey 3×4 müzik kartı ve birleşik Tavan ve perde widget’ı. Cam ve bagaj göstergeleri güncel araç verisini kullanır.
- **Yolda’da lambalar ve cam filmi.** Fren ve sinyal lambaları Yolda sahnesinde yanar. Ana ekrandaki dönen araç cam filmini gösterir; gece görüntülerindeki bazı beyaz yansımalar giderildi.
- **Her yerde aynı rakım.** GPS alıcısının deniz seviyesine göre rakımı araçta, telefonda, yolculuklarda ve ABRP’de kullanılır. Üst şeride Rakım eklenebilir; geçerli GPS rakımı yoksa değer gösterilmez.
- **Batarya koruma ve camlar.** Batarya korumayı kapatma komutu ve açık/kapalı göstergesi düzeltildi. Cam havalandırması yeniden aracın nefes komutunu kullanır.
- **Telefon aramasında süre sınırı kalktı.** Araç telefonunu ararken 12 saat dolunca aramayı bırakmaz; diğer arama ve dinlenme kuralları korunur.
- **Telefonda yolculuk ve otomasyon rehberi.** Yolculuk zaman çubuğu bırakılınca geri kaymaz. Yapay zekâ otomasyon rehberine 31 renkli ambiyans paleti eklendi.
- **DiLink 5 ve sorun incelemesi.** Araç verisi ve pil sağlığı okuma yolları geliştirildi. Deneysel park bağlantısı, kamera, sıcaklık, geri vites ve yolcu koltuğu sorunlarını incelemeye yardımcı tanılar eklendi.

## 0.15.29 (2026-11-22)

- **Kendi duvar kağıdın.** Düzenle › Sahne › Arka plan'dan stüdyo yerine kendi resmini seç. Araç resmin üstünde arkadan görünür ya da hiç görünmez; resim yalnız aracında saklanır.
- **Stüdyo ile Yolda arasında tek dokunuş.** Yeni Sahne widget'ıyla istediğin an Yolda'ya ya da stüdyoya geç; P'deyken de çalışır.
- **Benzer araçlar.** Telefonda Aracım'daki yeni kart, aracını aynı modeldeki araçlarla karşılaştırır: pil sağlığı, tüketim, şehir ve otoyol menzili, DC şarj ve bu ay neyin değiştiği.
- **Pil belgesi ve aylık karne.** Benzer araçlar › Pil'den yazdırılabilir pil belgesi oluştur. Ayın ilk haftasında aylık karnen, Aralık'ta yılın özeti gelir; dikkat isteyen bir değişimde erken uyarı görürsün.
- **Direksiyon hissi.** Konfor ya da Spor: ana ekranda widget, otomasyonda adım, telefonda Sürüş panelinde düğme.
- **Kayıt durursa haberin olur.** Kayıt açık ama kaydedemiyorsa araç ekranında uyarı, telefonda nedeni ve bildirim görürsün. Kart dolunca önce karttaki en eski Yoldaş kayıtları silinir.
- **Parkta internet.** Aracın mobil interneti parkta kesilirse telefon nedenini yazar. BYD'nin veri denetimi Yoldaş'ı kesiyorsa araçta Ayarlar › Telefon › Bağlantı'dan kapatabilirsin.
- **Otomasyonda ön yolcu koltuğu.** Ön yolcu koltuğunda biri olup olmadığı tetik ve koşul olarak kullanılabilir. Yarıda kalan bir akış kaldığı adımdan sürer.
- **Yolda'da araçlar, daha akıcı ekran.** Çevredeki araçları Gerçekçi ya da Sade göster. Sürüşte widget'lar yalnız değerleri değişince yeniden çizilir, orta ekran daha az yorulur.
- **DiLink 5.** Deneysel "Parkta çevrimiçi kal" ayarı; merkezi kilidin durumu daha güvenilir öğrenilir.
- Ayrıca: hız sınırı levhası daha doğru okunur; elektrikli araçta kadranda "HEV" yazmaz; kadran araç kapanınca kendiliğinden yeniden açılmaz; Dolphin'de havalandırmada camlar önce tam açılmaz; nöbetçi aracın hemen yanındaki kişiyi kaçırmaz; şarj gücü ondalıklı yazar; müzik kartında şarkı değişince kapak kaybolmaz; kadran tasarımları son şarjdan beri km ve tüketimi ve pusulayı gösterebilir; yeni dil: Portekizce (Portekiz).

## 0.15.28 (2026-11-21)

- **Farları kapatabilirsin.** Ayarlar › Görünüm › "Farlar yanık" kapalıyken ana ekrandaki araçta farlar her açıdan sönük durur. Atto 2 ve Seal'de gece farı bembeyaz değil, farın kendi dokusuyla parlar; beyaz araçların kaputundaki gri lekeler giderildi.
- **Daha akıcı orta ekran.** Yolda sahnesi, ekran bölmesi ve CarPlay görüntüsü orta ekranı daha az yorar. Bölmedeki uygulama P ile D arasında geçerken kapanmaz, yerinde bekler. Ana ekrandaki aracın sinyal lambaları ve nöbetçi uyarısı daha hafif çizilir.
- **360° kayıt tam kare hızında.** 360° kayıtta, canlı izlemede ve sinyal kamerasında görüntü her ikinci kareyi atlamıyor, kayıt akıcı. 360° kamera bazı araçlarda açılışta durmuyor.
- **Sürüş modu doğru görünür.** Normal'de kadranda ve Yolda'da "ECO" yazmıyor; aracın kendi düğmesiyle seçilen Eco da tanınır ve mod değişince kadran hemen güncellenir.
- **Kadranda kenar boşlukları ve EV/HEV.** Kadran ayarlarındaki kenar boşlukları Yoldaş kadranına da uygulanır, sürgüyü oynatınca hemen görünür. Hibrit araçlarda bütün yerleşik tasarımlarda EV/HEV görünür. Tasarımlar BYD'nin Trip A/B'sini ve kol tuşuyla seçilen km sayfasını gösterebilir.
- **Yolda'da bakış.** Düzenle › Sahne'de Yolda için Yakın, Orta ya da Uzak bakışı seç; araç ve yol birlikte küçülür. Uzaklaşan araçlar ve kamyonlar artık çizgi gibi görünmez.
- **Müzik kartında sarma.** Çubuğu parmağınla sürükleyerek şarkıda ileri ya da geri git (sarmaya izin veren müzik uygulamalarında).
- **Hibritte benzin tüketimi.** P'ye alınca yolculuk özetinde o yolculukta harcanan benzin de yazar.
- **Daha doğru menzil.** Menzil aracın kendi sınırlarıyla okunur: hibritte dolu depoda toplam menzil birden düşmüyor, sınırların dışındaki geçersiz değerler gösterilmez.
- **Telefonda birleşik yolculuğun rotası.** Birleştirdiğin yolculukların rotası haritada görünür; eski birleşimlerde "konum yok" yazmaz, zaman çubuğu kendiliğinden geri kaymaz. Telefon araca bağlanırken hemen "Araca bağlı değil" demez.
- Ayrıca: araç kapalıyken kadran kendi kendine yeniden açılmaz, araç açılınca gelir; navigasyon uygulamasının yön içermeyen bildirimi yön sayılmaz; sildiğin topluluk kadranı araçta kalmaz, yerine yerleşik tasarım gelir; Yoldaş güncellemeden sonra araç kapalıyken kendini hazırlar, ilk açılışlardaki takılma azalır; komut düğmelerindeki turuncu noktalar kalktı.

## 0.15.26 (2026-11-19)

- **Kadran artık kaybolmuyor.** Yoldaş kadranı yeni bir yöntemle, kadranın kendi penceresinde çizilir; bir şey takılırsa pencere birkaç saniyede kendini yeniden kurar, aktarım kesilmez. Kadran açıkken bildirimlerde ikinci bir "Yoldaş" satırı görünür, bu normaldir. Araç kapatılıp açılınca kadran kendiliğinden geri gelir.
- **Kadranda müzik satırı düzeldi.** Kadran boyutu Otomatik'teyken kadrandaki şarkı, radyo ve telefon satırı artık Çince harflere ya da "GolGol" gibi tekrarlı yazıya dönmüyor. Satır şu an bozuksa multimedyayı bir kez yeniden başlatman yeterli.
- **Daha akıcı ekran.** Yolda ve hareketli sahne kendi çizim hattında çizilir; araç verileri, 360° kameranın açılışı ve kayıt dosyaları ekranı bekletmez. Ekran zorlanınca sahne kendiliğinden hafifler. Kayıt sürerken ekran daha az takılır; sinyal kamerası daha akıcı açılır ve sürüşte kopmaz.
- **Müzik kartında şarkı kapağı.** Kapağı yalnız bağlantı olarak veren müzik uygulamalarında da şarkının kapağı görünür.
- **Alt çubuk pencereleri birbirini kapatır.** Klima, son uygulamalar ya da kısayol menüsü açıkken başka bir düğmeye basınca açık pencere kapanır; son uygulamalar düğmesi paneli açar ve kapatır.
- **Telefondan "Şimdi güncelle" düzeldi.** Düğme yeniden yayındaki sürümü kurar; bir süredir yanlışlıkla test sürümü istiyor ve "Test sürümleri kapalı" diyordu. Araçta "Test sürümlerini göster" açıksa telefon da artık bunu görür; yeni test sürümü yoksa bunu söyler.
- **Bağlantılar'da mobil veri anahtarı.** Mobil veri aracın SIM'ine göre okunur; anahtarla kapattığın veri bir süre sonra yeniden "açık" görünmez.
- **Otomasyonda Bluetooth aç/kapat.** Ör. "evdeyken Bluetooth'u kapat" akışıyla parkta enerji kaybını azalt. Telefonda Araç kapalıyken bağlı kal › Bluetooth'tan gece ve güvenli yer ayarları da değiştirilir.
- **Otomasyon neden durdu?** Yarıda kalan otomasyonun araçtaki ve telefondaki geçmişinde "Hata" yerine kısa nedeni yazar: koşul tutmadı, veri gelmedi, komut reddedildi, süre doldu. Anahtarla aç ve kilitle akışları kilidi açtıktan sonra yarıda kalmaz.
- **Nöbetçi araç ekranında uyarır.** Araç kapalıyken nöbetçinin araç ekranını açıp uyarı göstermesi artık bütün araçlarda açılabilir; önceden çoğu araçta sistem yazılımı tanınmadığı için atlanıyordu.
- **Selamda adın, sinyal kamerasında kör nokta.** Ana ekrandaki selam Ayarlar'daki adını kullanır ("Günaydın, Kadir"). Sinyal kamerasında o taraftaki kör nokta uyarısı yanınca görüntünün çevresi kırmızı yanar.
- **Kayıtlı ana ekran düzenleri.** Düzenle › Düzenler › Kayıtlı düzenlerim: o anki ana ekranını adıyla kaydet, sonra tek dokunuşla geri yükle (en çok 6).
- Kadran: Ufuk tepeden bakar, araç küçüldü, öndeki araçlar görünür; bakış açısını ve aracın boyutunu Kadran ayarları'ndan seç. Deposu olan araçta yakıt göstergesi; tasarımlar Ufuk sahnesini kullanabilir, tasarım seçmek için P'de olmak gerekmez. Kadrandaki CarPlay ve Android Auto takılınca kendini toparlar, enerji kutusu köşede kesilmez. Aktarımda BYD'nin ADAS 3B görünümü de gizlenir; Ufuk'un arkadan bakışı aracın kendi kamerasıyla çizilir.
- 49.1.2 yazılımlı Atto 3'te kamera desteği eklendi. "Ritim ışıklarını sabit yak" müzik çalarken de ışıkları sabit yakar; ambiyansın kısa kısa sönmesi giderildi. "Kabini dinle" radyoyu durdurmaz, basınca araçta çalan ses kesilmez. 360° kamerası olmayan araçta canlı izleme BYD yol kamerasıyla başlar.
- Telefon: açılan yapraklar Android geri tuşuyla kapanır; uzun yolculuk rotası haritaya sığar, tam ekran haritada zaman sürgüsü var; nöbetçi açıkken "kapalı" görünmez; araç çevrim içiyken "uykuda" denmez, bağlantı kurulamazsa nedeni yazılır.
- Sealion 7: kapı ve bagaj durumu doğru, "Bagajı kapat" çalışır, camlar tek tek, klima sıcaklığı; desteklenmeyen adımlı otomasyon şablonları gizlenir. Sealion 7'de kamera açılmazsa seyrek denenir; kör nokta ve çevredeki araçlar anahtarı neden çalışmadığını yazar.
- Ayrıca: Otomatik görünüm BYD ekranı geceye geçince hemen geceye geçer; ana ekrana dönüşte zıplama giderildi; ilk kurulumda QR kodu "Kod hazırlanıyor"da kalmaz; araç kapalıyken sinyal kamerası boşuna açık tutulmaz. Yolda sahnesi hep tepeden bakar (bakış seçimi kalktı); güvenli yerde uzun park sonrası nöbetçi orada yanlışlıkla çalışmaz.

## 0.15.24 (2026-11-15)

- **Kadranına araçtaki her veri.** Yapay zekâyla tasarladığın kadranda artık bu sürüşün tüketimi, süresi ve ortalama hızı, dört lastiğin basıncı ve sıcaklığı, kapı ve bagaj uyarısı, kemer, kör nokta, kabin ve klima sıcaklığı, 12 V akü ve batarya sağlığı da gösterilebilir. Atölyedeki "Neler eklenebilir?" bölümünde hepsi örnekleriyle duruyor.
- **Kadranda kendi fotoğrafın.** Tasarıma fotoğraf yeri koy, fotoğrafı araçta Sürücü göstergesi › Kadran tasarımı › Kadran fotoğrafı'ndan seç. Fotoğraf yalnız aracında kalır, tasarımla paylaşılmaz.
- **BYD'deki gibi lastik ekranı.** Aracının kendi modeli ve renginde üstten görünüşü, tekerlerin yanında basınçlar.
- **Yapay zekâ daha az takılır.** Atölye ve telefon yapay zekânın küçük yazım hatalarını kendisi düzeltir; kalan hatalarda neyin doğru olduğunu da söyler. Kiti yükleyip "Neler gösterebilirsin?" diye sorarsan önce bir özet verir.
- **Nöbetçi yalnız araç kapalıyken.** Nöbetçi ve park kaydı artık yalnız araç tamamen kapalıyken çalışır; araç açık ve P'deyken ekranı yavaşlatmaz.
- **Kadranda BYD çerçevesi her zaman kalkar.** Bir şey aktarıldığında BYD'nin şeridi, hız, güç ve kilometre yazıları, hız sınırı levhası ve müzik satırı gizlenir; aracı kapatıp açman gerekmez.
- **Yolculukları birleştir.** Kısa bir duraklamayla bölünen yolculukları araçta ya da telefonda tek yolculuk yap, istersen yeniden ayır. "Araç kapanınca biter" seçiliyken P'deki ara özet artık bitmiş gibi görünmez.
- **Telefonda yapay zekâyla otomasyon yaz.** Otomasyonlar › Yapay zekâyla yaz: rehberi kendi yapay zekâna ver, cevabı yapıştır; Yoldaş denetler, hata varsa düzeltme mesajını hazırlar.
- DiLink 5: Android 12'li Seal U ve Seal'de kilit ve camlar; Sealion 7'de daha çok araç verisi; kadran aktarımı daha sağlam.
- Yolda: düz şeritler, 30 kare/sn akış, varsayılan yüksek bakış, "Yol hareketli" anahtarı; kısa far açıkken aracın önünde ışık.
- Telefondaki 360° görünümde kapı, cam ve lamba durumu Seal U, Atto 2, Atto 3, Dolphin, Han ve Sealion 7'de de.
- Anahtarla aç ve kilitle daha güvenilir: yaklaşınca açar, kapı açılmazsa yeniden kilitler, uzaklaşınca kilitler. "Araç açılınca" otomasyonu açılışta kaçmaz; elle çalıştırmada koşul tutmazsa nedeni yazılır.
- Düzeltmeler: sinyal kamerası takılması, Atto 2'de açılış çökmesi, kadrana aktarım sırasında kopma, CarPlay bölmede Doldur; küçük enerji özeti widget'ı sekmeli; "Varsayılan yap" bandında "Bir daha gösterme"; SD kart sorunu nedeniyle yazılır.

## 0.15.22 (2026-11-14)

- **Kendi kadranını tasarla.** Yapay zekâ kitini indir (yoldas.io/kadran-atolyesi), istediğin görünümü sade bir dille anlat, çıkan dosyayı atölyede ya da telefonda Hesap › Kadran tasarımları'nda dene ve araca gönder. Araçta Sürücü göstergesi › Kadran tasarımı'ndan seç. İstersen toplulukla paylaş; başkalarının tasarımlarına oy ver, beğendiğini aracına ekle. Tasarım yalnız görünümdür, araca komut veremez.
- **Kadranda ön kamera.** Dönüşe yaklaşırken ve yavaşken önündeki yol kadranda: Panorama (tam kadran, göstergeler üstte) ya da Mercek. Geri viteste hiç açılmaz; ne zaman görüneceğini sen seçersin.
- **Trafikte çevredeki araçlar.** Aracının algıladığı öndeki ve yandaki araçlar, şerit çizgileri ve öndeki aracın mesafesi Yolda'da ve kadranda (Ufuk, Kanat). Yolda'da direksiyonla dönen yol ve yukarıdan bakış (alçak, orta, yüksek).
- **Kadranda CarPlay ve Android Auto.** Ortada, üç düzende; hız her zaman görünür. Büyük düzen, Yoldaş hız sınırı levhası; aktarımda BYD'nin alt bandı, ADAS kutusu ve istersen üst bilgisi kalkar.
- **Orta ekranda CarPlay.** Tam ekranda ve bölmede düzgün; dokunuş kaymıyor. Ekran üst üste de bölünür, bölmeye üç uygulama konabilir.
- **Araç devri.** Aracını satarken devir koduyla yeni sahibe ver ya da hesabından kaldır; ikinci el alan, araç ekranından devir isteyebilir.
- **Ekran çocuk kilidi.** Widget ya da alt çubuk kısayoluyla ekran dokunuşlara kapanır, görüntü sürer; açmak için kilide 2 saniye basılı tut.
- **Han ve Sealion 7.** 3B görünüm, 360°, renkler, Yolda ve kadran bu modellerde de.
- Bildirimler anlık gelir; sürüşte de. Şarj bitti bildirimi beklemeden gelir.
- Telefonda aracının SIM'indeki BYD veri paketinde kalan internet ve bu ay kullanılan.
- Otomasyonlar: mobil veri aç/kapat eylemi; "Ses çal" müziği kesmeden çalar; bildirim adımı ekranda da görünür.
- Sinyal kamerası daha akıcı (25 kare/sn). Yolculuk istersen araç kapanınca biter; menzili bugüne ya da bu sürüşe göre görebilirsin. Ayarlar › Aracım'da ritim ışıklarını sabit yakma (denemede).
- Düzeltmeler: nöbetçide gece hareket yokken "Hareket algılandı" gelmiyor; sert fren şablonu her fren basışında klip işaretlemiyor; nöbetçi telefonda kapalı görünmüyor; uzun sürüşte kadran ve Yolda ısınıp kasmıyor; araç kapalıyken klipler buluttan izlenir; pil sıcaklığı en sıcak hücreden; hava widget'ında ilçe ve il.

## 0.15.21 (2026-11-07)

- **Yeni kadran tasarımları.** Kanat: köşeli iki gösterge, sürüş kipinin renginde dolar. Akış: güç ışıkları, dev hız ve kayan hız şeridi. Yalın: yalnız gerekenler. Kronograf ve Ufuk yeniden yerleşti; BYD'nin kadranda gösterdiği saat, hız sınırı, uyarı lambaları ve OK lambasıyla artık çakışmaz.
- **BYD şeridi daha çok gizlenir.** "BYD alt şeridini gizle" açıkken aktarımda pil ve menzil şeridiyle birlikte BYD'nin güç, hız ve kilometre yazıları da kalkar; hız Yoldaş kadranında hep görünür. İlk açtığında aracı bir kez kapatıp aç.
- **Test sürümlerini sen seç.** Ayarlar › Güncelleme'de "Test sürümlerini göster"i açan herkes yenilikleri önce dener. Test sürümü hiçbir zaman kendiliğinden kurulmaz; araçtan ya da telefondan "Araca kur"la sen başlatırsın.
- **Yolda daha canlı.** Şeritler akar, yol kenarı açılıp kapanır, kör nokta uyarısında o taraftaki şerit kırmızı yanar (Düzenle › Sahne › Yolda). D'ye geçince araç beklemeden yola oturur.
- DiLink 5 (Sealion 7 ve benzerleri): kilit, camlar, bagaj, tavan ve perde, klimada sıcaklık, fan, hava yönü ve SYNC. Bu araçlarda çalışmayan düğmeler soluk görünür.
- Klima hava yönü yeni simgelerle; yedi yönlü araçlarda yüz, ayak ve cam bir arada seçilebilir.
- Telefonda canlı takip: GPS susunca ağ konumuyla sürer, konum eskiyse uyarır.
- Tayca ve Çince eklendi.
- Bölmedeki sürüş sahnesi kaldırıldı; sürüş görünümü ana ekranın Yolda sahnesinde. Eski düzende o bölmenin yerine Yoldaş gelir.
- Düzeltmeler: kırmızı ışıkta sahnenin yanlışlıkla P'ye dönmesi, Seal'de lamba ve far yerleri, Dolphin ve Atto 2'nin arka lambaları, gece far kapalıyken sahne, bazı araçlarda "BYD alt şeridini gizle"nin "desteklenmiyor" demesi.

## 0.15.20 (2026-11-06)

- **Ekranı böl.** Orta ekranı iki ya da üç bölmeye ayır: Yoldaş ana ekranı, sürüş sahnesi, medya kartı, CarPlay / Android Auto ya da seçtiğin bir uygulama yan yana. Park, sürüş ve şarj için ayrı düzen; ayıracı sürükleyerek oranı değiştir, alt çubuktaki Böl düğmesiyle aç ve kapat.
- **Sürüş sahnesi.** Yolda giden aracın, ayarlardaki renginde; altı yol tasarımı (Ufuk, Işık izi, Kontur, Şafak, Cam tünel, Nokta bulutu). Yol hava durumuna (yağmur, kar, sis) ve sürüş moduna (Eko, Normal, Spor, Kar) göre değişir; istersen kapatırsın. Sahneye istediğin widget'ı istediğin yere ve boyutta koyabilirsin.
- **D'ye geçince araç yola oturur.** Düzenle › Sahne › Yolda: ana ekrandaki araç arkasını dönüp ışıklı yola oturur; P'de stüdyoya döner ya da yolda bekler. Sürüşte bölme kullanıyorsan önce araç yola oturur, sonra bölmeler açılır.
- **Telefondan araç ekranı.** Araç ekranını telefondan canlı izle, araç P'deyken dokunarak yönet. Araçta Ayarlar › Telefon'dan açılır, yalnız araç sahibi kullanır; oturum boyunca araç ekranında bir işaret görünür.
- Yoldaş kadranı: gösterge paneline Yoldaş'ın kendi tasarımı (hız, güç, menzil, navigasyon, müzik). CarPlay ve Android Auto haritası kadrana da aktarılır; BYD'nin ADAS kutusu ve alt şeridi aktarımda gizlenebilir.
- CarPlay ve Android Auto ana ekranda: widget ya da bölme olarak, dokunarak kullanılır.
- Telefonda canlı takip: araç saniyede bir haritada; yön, iz, hız, vites ve batarya.
- Koltuk hafızası: Yoldaş'ın kendi 1·2·3'ü. Koltuk, direksiyon ve aynalar basılı tutunca kaydedilir, dokununca geri gelir (yalnız P'de).
- Kabin motor sesi (isteğe bağlı, yalnız araç içinde) ve hazır ortam ışığı otomasyonları: kapı açılınca kırmızı, klima sıcaklığına göre renk.
- Üst şerit: vites, pil ve menzil eklenebilir; dört görünüm; her bilgi solda ya da sağda.
- Otomasyonlar: "Eğer" ve "Koşula kadar bekle" adımlarında birden çok koşul; yeni "Düzeni değiştir" adımı ekranın bölmesini açar, kapatır ya da hazır bir düzene geçer.
- Kayıtlar: 360° kameralar ve BYD yol kamerası tek videoda; kart okunamayınca beklemeden uyarı; araç ekranında gün süzgeci; canlı izlemede yol kamerası da var.
- Yolculuk özeti kapatılabilir (Ayarlar › Görünüm › Park edince). İspanyolca, Fransızca ve Rusça eklendi.
- Düzeltmeler: evde park ederken nöbetçinin yanlışlıkla çalışması, yanlış "kapı açık kaldı" bildirimi, kadranın takılması, CarPlay'in ilk açılışta ana ekrana düşmesi, bozuk radyo adları.

## 0.15.14 (2026-11-04)

- **Ana ekrana otomasyon widget'ı.** Seçtiğin akışı tek dokunuşla çalıştırır, ilerlemeyi ve sonucu gösterir. Bir akışta "bölgedeyken alt çubukta göster"i açarsan o konuma girince düğmesi alt çubukta belirir.
- Otomasyonlarda kayıtlı konumlar (Ev, İş…). Konum kullanan akışlar konum paylaşımı açıkken çalışır; bölgenin dışındaysan akış hiç başlamaz ve nedenini yazar.
- İnternet isteği adımı yenilendi: ev ağındaki cihazlara (http://) da gönderir, sonucu ve hata nedenini yazar, zaman aşımında istek ikinci kez gitmez.
- Direksiyon tuşları otomasyona bağlanabilir (ses, mode, sesli komut ve uzun basışlar dahil); bağlı tuşta aracın kendi işlevi o basışta çalışmaz.
- Topluluk otomasyonları: akışını kişisel bilgileri silinerek paylaş, başkalarının akışlarını tek dokunuşla ekle.
- Yeni eylemler: Wi-Fi aç/kapat, yaya uyarı sesini duraklat, ekrandaki mesajı kapat. Ortam ışığı rengi renk dairesinden seçilir.
- Klima: SYNC aracın kendi ayarını değiştirir; ONLY (klimasız havalandırma) ve hava yönü alt çubuğa eklenebilir; klima aç/kapat düğmesinde BYD'nin kendi simgesi var.
- Nöbetçi "algılayınca" kipinde olay öncesi görüntü bellekte tutulur, olay yokken diske yazılmaz; olay klibi araçtaki Yoldas/Sentry klasörüne de yazılır. Park hâlinde pil daha az harcanır.
- Kayıtlar: bilgi etiketli kopya düzeldi ve sürekli kayıtta da var; yavaş bağlantıda kayıtlar telefonda daha hızlı açılır; araç belleği dolmaz; iki kart ya da USB takılıyken kayıtlar listeden kaybolmaz.
- Sonradan takılan BYD yol kamerası desteklenir: kayıtları araç ekranında ve telefonda izlenir; BYD'nin kendi kaydı Ayarlar'dan kapatılabilir.
- Son uygulamalar paneli: alt çubuktan son açtığın uygulamaları öne getir ya da kapat. Ekranı bölme araç kapanıp açıldıktan sonra da çalışır.
- BYD görünümünü onar: başka bir uygulama BYD'nin alt çubuğunu gizli bıraktıysa Ayarlar › Görünüm › Başlatıcı'dan tek dokunuşla düzelir.
- Koltuk hafızası widget'ı BYD hesabında kayıtlı sürücü pozisyonlarını (Sürüş, Dinlenme, Bekleme) da çağırır. Üst şeritteki dış sıcaklık, Hava widget'ı ekrandayken de görünür.
- Telefonda şarj geçmişi dönem, AC/DC ve yere göre (Ev, İş); Türkiye'de şarj istasyonları EPDK listesinden; aracın Wi-Fi durumu ve sinyali.

## 0.15.10 (2026-10-31)

- **Telefonla kilit yenilendi.** Telefonunu otomasyonun içinde seçersin; araç bağlantı kopmadan da uzaklaşınca kilitler, yaklaşınca açar. Anlık Bluetooth kopmalarında ve araç çalışırken (biri içindeyken) kilitlemez.
- **Otomasyonlar bu sürümde bir kez sıfırlanır.** Kullandıklarını Hazır şablonlar'dan ya da kendin yeniden ekle; şablonlar açık gelir. Eskiler yedeklendi.
- Şablondan eklediğin ve değiştirmediğin otomasyonlar, şablon güncellendikçe kendiliğinden yenilenir; aynı şablonun kopyaları teke iner.
- Yeni: Yedek kilit şablonu, emniyet kemeri takıldı/çıkarıldı tetikleri, Aracı durdur eylemi ve kabin sıcaklığıyla otomasyon.
- Araç kapalıyken Bluetooth açık kalır ve araç telefonunu kendisi arar; telefonla kilit çok daha hızlı.
- Park hâlinde nöbetçi daha uzun uyanık kalır; parkta takılan mobil bağlantı kendiliğinden toparlanır.
- Uzun parktan sonra orta ekranın karanlık kalması düzeldi.
- Yenilikler: güncellemeden sonra yenilikler bir kez gösterilir; her zaman Ayarlar › Güncelleme › Sürüm notları'nda.
- ABRP bağlantısı: sürüş modu, aralık, rakım ve widget; jeton telefondan girilir.
- Hazır ana ekran düzenleri yenilendi; Hava widget'ında rakım, müzik kartı son kaynağı hatırlar.
- Alt çubuk uygulama seçicisi kaç yer kaldığını gösterir; kısayollar Düzenle'den kaldırılabilir.
- Nöbetçinin algılama alanı (Elle çiz) ekranı yenilendi; klimada SYNC düğmesi; kayıtlar araç dosya yöneticisindeki Yoldas klasöründe.
- Sürüş modu (Eco, Normal, Spor) ve EV/HEV düğmeleri daha çok araçta çalışır.

## 0.15.5 (2026-10-29)

- Yeni tanı kaydı: Yoldaş bir sorun yaşandığında neler olduğunu araçta güvenle saklar; bildirdiğin sorunları çok daha hızlı bulup çözebiliriz.
- Destek gerektiğinde yalnız sorunlu zaman aralığının kayıtları, sıkıştırılmış ve gizlilik süzgecinden geçirilmiş olarak istenir.
- Tanı artık çok daha az mobil veri kullanır: saatte bir kısa bir özet gönderilir, ayrıntılar yalnız gerektiğinde istenir.
- Beklenmedik bir kapanmada son kayıtlar da kaybolmaz.

## 0.15.4 (2026-10-29)

- Yeni widget: Enerji özeti. Kilometre sayacı, bu sürüş ve şarjdan bu yana tüketim, km, kWh, süre ve tutar tek bakışta; kaydırınca bugün ve bu ay.
- Frenle geri kazanılan enerji widget'ta görünür; sürerken rejenerasyon başlayınca “Doluyor” yazar.
- Dokununca ayrıntı: benzinliyle karşılaştırma ve km başına maliyet, enerjinin yolda ve parkta nereye gittiği, pil, BYD'nin son 50 km ve toplam ortalamasıyla karşılaştırma, sürüş listesi ve aylık grafik.
- Tutar telefondaki şarj fiyatlarınla aynı hesaplanır; şarja telefondan girdiğin fiyatlar artık araçta da kullanılır.
- Eklemek için: ana ekranda Düzenle › Widget ekle › Enerji özeti.

## 0.15.3 (2026-10-28)

- Telefonla kilit yenilendi: en çok 3 telefon seçilebilir. Seçili telefonlardan biri araçtayken araç kilitlenmez; yaklaşınca herhangi biri açar. Uzaklaşınca kilitleme, telefonun bağlantısı kopunca da çalışır.
- Bluetooth otomasyonları sayfasındaki “Telefon şablonlarını ekle ve aç” düğmesi iki şablonu hemen etkin ve sayfadaki eşiklerle ekler. Eski telefon otomasyonun çalışmıyorsa bu düğmeye dokun ya da eşikleri aracına göre ayarla.
- Alt çubuktaki geri tuşu BYD ayarlarında, navigasyonda ve diğer uygulamalarda yeniden çalışır. Yoldaş içinde önce açık pencereyi (kayıt oynatıcı, onay pencereleri), sonra bir önceki sayfayı kapatır.
- Araç ile sunucu arasındaki bağlantı tek bir yavaş istek yüzünden artık kopmuyor; telefondan araca erişim daha kararlı.
- Otomasyonlar: dışa aktarılmış otomasyon dosyaları içe aktarılabilir. Sürüş modu, EV/HEV, emniyet kemeri, kör nokta, tavan ve perde konumu tetik ve koşul olarak; ses dosyası çalma ve aracı çalıştırma eylem olarak eklendi. Bekleme süresi ondalıklı girilebilir, bölge koordinatla tanımlanabilir.
- Park: “Araç kapalıyken Wi-Fi açık kalsın” tercihi eklendi. Parkta çevrimiçi kalmada yalnız senin park ayarındaki pil ve akü sınırı uygulanır.
- Kayıtlar: bilgi etiketi (hız, vites, pedallar, sinyal) videoya yazılmış olarak indirilebilir. Sürüş kaydında ses yavaş kartlarda kapanmaz.
- Ana ekran: kadrana yansıtma widget’ı (tek dokunuşla aç/kapat). İç ve dış hava simgesi aracın kendi klima ekranındakiyle aynı. Cam hapları ve Bağlantılar penceresinde anahtarlar.
- Müzik: medya bilgisi vermeyen kaynaklarda oynat, duraklat, sonraki ve önceki tuşları aracın multimedyası üzerinden çalışır.
- 3B modeller yeni sürüm çıkınca kendiliğinden güncellenir; Seal U EV kendi modeli ve dört rengiyle. Ana ekran düzeni, alt çubuk ve 3B renk ayar yedeğine dahil.

## 0.15.2 (2026-10-27)

- Alt çubuk sadeleşti: Yoldaş varsayılan ana ekransa Yoldaş çubuğu her ekranda görünür; başka bir ana ekran seçilirse hiç görünmez ve BYD çubuğu geri gelir. Yalnız tam ekran videoda çekilir.
- Ana sayfada gezinme çubuğunu gizleyen YouTube sürümlerinde çubuk artık kaybolmaz; uygulama çubuğun üstüne itilir.
- Araçta yüklü gelen müzik akışı uygulaması artık müzik kaynağı seçicide görünür ve seçilince açılır.
- Seal U DM-i Comfort’un 26,6 kWh bataryası kendiliğinden tanınır; kalan enerji ve şarj hesapları buna göre yapılır.
- Kayıtlarda bilgi etiketi (hız, vites, pedallar, sinyal) yeniden çizilir; oynatıcının üstünde aç/kapa düğmesi var.
- Eski görünümde her sayfanın sağ üstünde “Yeni ana ekran” düğmesi: tek dokunuşla yeni ana ekrana dönülür.
- Güncelleme araca kurulamazsa neden ve çözüm adımları ekranda yazılır. Silip yeniden kurunca aynı hesapla girildiğinde ayarlar yedekten geri yüklenir.
- Düzeltmeler: PM2.5 göstergesi gidip gelmiyor, son değer kalıyor; Ayarlar’ın ve ana ekran widget’larının altında boşluk kalmıyor; 3B renk seçimi sürüş görünümündeki aracı da değiştiriyor.

## 0.15.1 (2026-10-27)

- 3B araç artık kendi renginde: Seal, Seal U DM-i, Atto 2, Atto 3 ve Dolphin için dörder resmî BYD rengi. Ayarlar › Aracım › Gövde rengi’nden seçilir, seçilen renk indirilir.
- Açılır tavan ve tavan perdesi widget’ı: Aç, Yarım, Kapat ve her an Dur. Tavanı olmayan araçta düğme pasiftir.
- Alt çubukta düğme boyutu: Küçük, Normal (BYD çubuğunun ölçüsü) ve Büyük. Düzenle’de “Aa” ile değişir; çubuğun yüksekliği değişmez, haritanın üstüne binmez.
- Menzil widget’ı büyük rakamda aracın kendi menzilini gösterir; altında Yoldaş’ın “senin sürüşünle” hesabı. Hibritte elektrik ve yakıt menzili ayrı yazılır.
- Şerit yardımı ve hız sınırı uyarısı otomasyonları araç açılınca da tutar: BYD ayarı geri açarsa Yoldaş birkaç dakika içinde yeniden uygular.
- Düzeltmeler: güncellemede “Şimdi kur” tepkisiz kalmıyor; bazı araçlarda uygulamaların alt kısmı çubuğun altında kalmıyor; gündüz temasında BYD çubuğu arkadan görünmüyor; sürüşte kapılar kilitlenince 3B modelde aynalar katlanmıyor; Enerji sayfasının alt satırı ve dar dillerde Ev/İş düğmeleri kesilmiyor.

## 0.15.0 (2026-10-26)

- Yeni ana ekran: Yoldaş artık aracın ana ekranı olabilir. Parmakla döndürülen 3B araç sahnesi (Seal, Seal U DM-i, Atto 2, Atto 3 ve Dolphin modelleri isteğe bağlı indirilir; diğer modellerde sade çizim), cam görünümlü yeni tema, gündüz ve gece görünümü, dikey ekran desteği.
- Widget’lar: Düzenle’de sürükle ve boyutlandır, kartsız ya da başlıksız göster. Hız, tüketim, güç, menzil, şarj, lastik, klima, camlar (ön 2 ya da 4 cam havalandırma), kilit, bagaj, koltuk hafızası, ekranı döndür, sürüş modu, müzik, uygulama kısayolu ve daha fazlası.
- Yoldaş alt çubuğu BYD çubuğunun üstünde: geri, ana ekran, son uygulamalar, ekranı böl ve döndür, klima ve favori uygulamalar. Her düğme taşınabilir ya da kaldırılabilir. BYD çubuğu gizlenmediği için uygulamaların altında boşluk kalmaz; tam ekran videoda çubuk çekilir.
- Klima penceresi: sıcaklık, fan, hava yönü (yüz, ayak, cam), iç ve dış hava, buz çözme, koltuk ve direksiyon ısıtma.
- Yeni Ayarlar (arama ve kategoriler) ve yenilenen otomasyon düzenleyicisi (kategorili kütüphane, şablonlar). Ayarlar’daki tek anahtarla Yoldaş ana ekranı ve çubuğu kapatılıp BYD ekranına dönülebilir.
- Canlı izlemede kabini dinleme ve araca konuşma yeniden çalışıyor; araç kapalıyken bu düğmeler kapalıdır.
- Yolculuk özeti P’ye alınınca açılır. Müzik kartında kaynak seçimi; seçilen uygulama çalmazsa uygulama açılır.
- Telefon yakınlığı ve fiziksel anahtarla aç / kilitle otomasyonları. Bluetooth kullanan otomasyon yoksa araç parktayken Bluetooth kapanır, telefon araca kendiliğinden bağlanmaz.
- Bagajın açık olduğunu bildirmeyen araçlarda (ör. Atto 3) Aç ve Kapat ayrı seçilir.

## 0.13.72 (2026-10-18)

- Park oturumu ölçümü: araç kapalıyken ve açık ama P’de dururken bataryadan giden enerji, güç durumunun değiştiği iki anda okunan yüzde ve kWh farkıyla ölçülür. Oturum başına tek küçük kayıt gönderilir; ek pil ya da internet harcaması yok denecek kadar azdır. Veriler yalnızca yönetici özetinde toplu görünür.

## 0.13.71 (2026-10-18)

- Kabin sıcaklığı: araç açıkken bu bilgiyi gönderen araçlarda araçtaki ve telefondaki Hava bölümünde görünür. Araç bilgi göndermiyorsa hiçbir şey gösterilmez. Değer, araç veri aygıtına eklenen tek bir izleme kaydıyla alınır; araç kapanınca kayıt kaldırılır, kilit ya da başka araç komutu gönderilmez.
- Araçta Kayıtlar: Tümünü seç artık Nöbetçi, Ani fren ve Elle gibi tamamı korunan listelerde de çalışır. Korunan ve korunmayan klipler bir arada ise ayrı bir “Korunanlar dahil tümünü seç” düğmesi var; silme onayı korunan klip sayısını yazar.
- Telefon: Enerji sekmesine Günlük dönemi, sıralamalara en yüksek ve en düşük pil sıcaklığı ölçütleri eklendi. Araçtaki uygulama güncellenmezse telefon, araç ekranında izin penceresi beklenebileceğini söyler.

## 0.13.70 (2026-10-18)

- Telefon anahtarı: aracın kilit denetleyicisi o an hazır değilse aynı yaklaşmada en çok iki kez daha dener. Kısa süreli okuma boşlukları yaklaşma hakkını silmez. Araç kapalıyken verilen kararların kısa kaydı yalnız araçta tutulur, ağa gönderilmez.

## 0.13.69 (2026-10-18)

- Yeni: Telefon anahtarı (DiLink 3). Araç kapalıyken telefonla yaklaşınca kapılar açılır, uzaklaşınca kilitlenir. Sistem › Telefon anahtarı sayfasından telefonunu seçer, açma ve kilitleme mesafesini ile tepki hızını (Hızlı, Dengeli, Güvenli) belirlersin. Varsayılan kapalıdır, açarken onay istenir. Klasik Bluetooth sinyali metre ölçmez; mesafeler yaklaşıktır ve en iyi sonuç 2–3 m’de alınır. Araç kapanınca Bluetooth’u açık tutmak için yeni bir Android izni (Bluetooth) kullanılır.
- Araçta klip oynatıcısı tam ekran açılabilir.
- Nöbetçi “yalnız araç tamamen kapalıyken” seçeneğine uyar. Güvenli yerde nöbetçi çalışmasın seçiliyse park kaydı da başlamaz.
- Telefon: Nöbetçi açık ama park kaydı kapalıyken Güvenlik özetinde uyarı ve tek dokunuşla düzeltme çıkar. Otomasyon kaydedilemediğinde sebep artık pencerenin içinde görünür.

## 0.13.68 (2026-10-17)

- Nöbetçi klibinde algılanan nesneleri artık sen seçersin: kutular ve zaman çizelgesi işaretleri için Kapalı, Alarm sebebi, Algılananlar veya Tümü. Eski klipler yalnızca alarm sebebini gösterir.
- DiLink 3 kadranı: Seal’de “Kart düzeni” artık seçilemez; kadranı başka bir modelin düzeninde bırakabiliyordu. Elle boyut seçildiyse oturum bitince kadran aracın kendi boyutuna döner.
- Ana sahnede “Döndür”e basınca araç yerine bir an görünen genel fotoğraf giderildi.
- Atto 2 için araç görseli eklendi.
- Güç modu ve batarya koruma, araç zaten istenen değerdeyse yeniden yazılmaz.
- SL7 kamera tanıları ve USB’den model yükleme yönergesi iyileştirildi.

## 0.13.67 (2026-10-17)

- SL7 kamera görüntüsü için OEM kamera üreticisini kullanan yeni yol eklendi; gerçek araç doğrulaması sürüyor. Eski SL7 dahili kamera seçimi otomatik taşınır. Kamera açılmadığında kayıt rozeti yanıp sönmez. Doğrulanmamış SL7 kaput bilgisi açık sayılmaz; kamera ve kaput tanıları genişletildi. DiLink 3 ve harici USB kamera seçimleri korunur.
- SL7 kamera denemesinde diğer kamera uygulamalarını tamamen kapatın. Yoldaş başka uygulamanın kamera üreticisini zorla kapatmaz. Nöbetçi algılama modeli bir kez indirilir veya USB’den yüklenir; rehber indirme sayfasındadır.

## 0.13.66 (2026-10-16)

- Nöbetçi modeli APK’yı büyütmeden bir kez indirilir veya USB’den dosya seçilerek yüklenir. Uygulamadaki Model yükleme rehberi bağlantısı sitedeki adım adım açıklamayı açar.
- Model indirme, dosya seçme, doğrulama ve hata aşamaları destek kaydına bağlandı. SL7 kamera penceresi eski kamera yolundan ayrıldı; doğrulanmamış bagaj kodu Açık diye gösterilmez. SL7 gerçek kamera ve kadran sorunlarının fiziksel doğrulaması sürüyor.

## 0.13.65 (2026-10-16)

- Sealion 7 (DiLink 5): ilk kurulumda ve Yoldaş yardımcısında adım adım bağlantı rehberi eklendi. Android onayı ve firmware’e göre değişen servis menüsü ayrı anlatılır; genel ayar ekranının açılması bağlantı başarısı sayılmaz.
- Çalışan yetkili ADB bağlantısı korunur. OEM hazırlığı tamamlandı; normal deneme başarısızsa kullanıcı klasik ADB kurtarmasını seçebilir. Bu işlem TLS kablosuz hata ayıklamayı kapatıp diğer ADB uygulamalarını kısa süreli ayırabilir; Android onayı yine gerekir.
- Hazırlık, TLS/klasik mod, sistem ayarları, Android yetkilendirmesi ve yardımcı başlatma aşamaları destek koduyla kaydedilir. SL7’de fiziksel doğrulama sürüyor.

## 0.13.64 (2026-10-16)

- Sealion 7 (DiLink 5): araç bağlantısı hazırlanırken Android hata ayıklama ayarını açan eksik adım eklendi. Açılma sonucu geri okunur ve destek kaydında görünür. Kamera, nöbetçi ve kadran için araç doğrulaması sürüyor.

## 0.13.63 (2026-10-16)

- Sealion 7 (DiLink 5): kurulumdaki araç bağlantısı düzeltildi. Android onayı artık tek seferde istenir, bekleme süresi kısaldı ve “Bağlantıyı hazırla” düğmesi aracın doğru ayar ekranını açar. Bağlantı takılırsa hangi aşamada kaldığı destek için kaydedilir.

## 0.13.61 (2026-10-15)

- Hafıza kartına kayıt: kayıt yeri olarak araç belleği ya da hafıza kartı / USB seçilebiliyor. Araç kapanınca düşen kart kendiliğinden yeniden bağlanır; kart yoksa kayıt araç belleğine yazılır ve bu ekranda söylenir.
- Kayıt güvencesi: nöbetçi, ani fren ve elle işaretlenen kayıtlar kart arızasında da kaybolmaz; olay klibi her zaman araç belleğinde de üretilir. Yavaş kartlarda görülen kısa kayıt kopmaları giderildi. Araç belleğindeki ve karttaki kayıtlar tek listede görünür.
- Kayıtlarda seçip silme: araçta Kayıtlar ekranında, telefonda ise Sürekli kayıtlarda (telefonda seçim için araç uygulamasının güncel olması gerekir).
- Hollandaca dil desteği eklendi (uygulama ve web sitesi).
- Uygulama beklenmedik şekilde kapanırsa nedeni destek için tanı kaydına yazılır.
- DiLink 5 (Sealion 7) için kamera, nöbetçi ve kadran altyapısı ile saha tanısı eklendi; araçta doğrulama sürüyor.

## 0.13.49 (2026-10-15)

- Nöbetçi: park etmiş bir araç artık yağmur damlası gibi küçük hareketlerle “araç geçti” alarmı vermiyor. Araç ancak gerçekten yerinden oynarsa ya da yeni bir araç gelirse bildirilir. Kişi ve hayvan algılaması değişmedi.
- Nöbetçi: çok yakındaki bir arabanın arkası gibi kareyi dolduran sahte “kişi” kutuları artık kişi sayılmıyor.
- Klip oynatırken alarmı tetikleyen nesne kutu ve “Kişi / Hayvan / Araç” etiketiyle gösteriliyor (dört kameralı kayıtlarda, yeni kliplerde). Etiket yalnız gösterim içindir, alarmı etkilemez; kutu videoya işlenmez.
- Kayıt ve koruma: kayıt parçasının uzunluğu seçilebiliyor (15 sn, 1 dk, 5 dk). Uzun parça daha az dosya ve kesintisiz izleme demektir; ama klip geç hazır olur ve kayıt yarıda kesilirse o parça kaybolur. Varsayılan 15 sn.
- Aracımı bul: yalnız ışık ve korna + ışık seçenekleri, aracını kontrol etme yetkisi olan tüm kullanıcılara açıldı.
- Sürüş modu ve rejenerasyon seçimleri kokpitin solunda tek dokunuşla ve telefonda; eski kokpit düğmeleri geri getirildi.
- Kadran kurtarma ve ağ toparlanması iyileştirildi.

## 0.13.40 (2026-10-15)

- BYD hesabı bağlama ve BYD bulut kontrolü kaldırıldı. Kilit açma/kilitleme, aracın Yoldaş bağlantısından yerel olarak çalışır.
- Araç kapalıyken klima, genel araç gücünü açmadan çalışır. Telefonda 17–33 °C ve 10/15/20/25/30 dakika seçilebilir; durum yenilemeden sonra da araçtan okunur.
- İlk kurulumda ve mevcut kullanıcılarda ayrı güvenli kullanım onayı istenir; kabul edilen metnin sürümü ve tarihi kaydedilir. Telefon veya araçtan verilen kabul aynı hesaptaki araca eşitlenir. Onay beklemek arka plan bağlantısını ve güncelleme takibini durdurmaz.
- Otomasyonlar: adım adım düzenleyici, iç içe koşullar, direksiyon tuşları, imzalı HTTP çağrıları ve yeniden deneme. Kablosuz şarj, direksiyon ve koltuk ısıtma/havalandırma, ortam parlaklığı/rengi, gündüz farı açma, bagaj açılma yüksekliği ve HUD eylemleri genel kullanıma açıldı. Kullanılabilirlik araç donanımına bağlıdır; komut sonucu araçtan okunur.
- Cam kontrolleri araç açıkken yerel yolu kullanır. Kapalı araçta güvenli uzaktan cam yolu bulunmadığı için genel gücü açarak cam hareketi başlatılmaz. BYD hesabı gerektiren korna/dörtlü ve nöbetçi ışık caydırması kaldırıldı.
- Güncel APK siteden ve otomatik güncelleme kanalından sunulur. Kurulum uygulamayı yeniden başlattığı için kısa bağlantı kesintisi olabilir; yeni kullanım onayı bağlantının yeniden kurulmasını engellemez.

## 0.13.29 (2026-10-14)

- Otomasyonlar yeniden tasarlandı: kategoriler, adım adım kurulum, direksiyon tuşu tetikleri ve yeni araç komutları eklendi.
- Anahtar yakınlığını yalnızca okuyan yeni bir tanılama aracı eklendi.

## 0.13.26 (2026-10-14)

- Araç kapalıyken bağlantıyı koruma güçlendirildi: araç internetsiz kalırsa ilk 10 dakika 30 saniyede bir, sonra 2 dakikada bir (en çok 6 saat) uyandırılır ve ekran ışığı kapalı tutulur. Sonuç kısa kodlarla Yoldaş ekibine iletilir.
- BYD’nin otomatik başlatma ayarı artık uygulama listesi uzun olsa da bulunuyor: Yoldaş satırı ekranda görünmüyorsa liste kaydırılır.

## 0.13.25 (2026-10-13)

- Nöbetçi: far ya da lamba parlaması artık “nesne olmayan hareket” bildirimi üretmiyor (Işık filtresi açıkken). Kişi, hayvan ve araç algılaması bundan etkilenmez.

## 0.13.24 (2026-10-13)

- Güncellemeden sonra BYD, “Otomatik başlatmayı devre dışı bırak” listesinde Yoldaş’ı yeniden engelliyordu ve her seferinde elle açmak gerekiyordu. Artık Yoldaş bunu kendisi düzeltiyor: araç ekranında BYD’nin ayar penceresi birkaç saniye açılıp kapanır, yalnız Yoldaş’ın satırı değişir.
- Yardımcının otomatik başlatma izni sonucu tanı kaydına da yazılır; sorun yaşayan araçlar daha kolay incelenir.

## 0.13.23 (2026-10-13)

- Güncelleme sırasında bir sorun olursa (örneğin kurulum reddedilirse) nedeni artık açık yazılır ve kısa bir kodla Yoldaş ekibine iletilir. Güncellemeden sonra Yoldaş’ın yeniden açılmasını sağlayan koruma kurulamazsa güncelleme o an yapılmaz, sonra yeniden denenir; böylece uygulama güncelleme sonrası sessiz kalmaz.

## 0.13.22 (2026-10-13)

- Bağlantı sorununu bulmak için: araç internetsiz kalırsa süreyi ve durumu (ekran, ağ, sinyal) kısa kodlarla kaydeder; bağlantı gelince Yoldaş ekibine iletir. Kişisel veri içermez.
- “Kapı açık kaldı” ve “kilit açık” bildirimleri, güncelleme gibi anlarda kapanış haberi kaçtığında artık aracın son ölçümüne de bakar; kapalı kapı için yanlış uyarı gelmez.

## 0.13.21 (2026-10-13)

- Otomasyonlar çok daha güçlü: yaklaşık 60 araç durumu (kapı, kilit, vites, cam, pil, lastik gibi) tetikleyici ya da koşul olabilir. Koşulları “hepsi” ya da “biri yeter” diye birleştirebilirsiniz; vites için P, R, N ve D geçişleri hazır seçenek olarak gelir.
- Bir otomasyon çalışmadıysa nedenini geçmişte okursunuz (örneğin “Pil %5’in altında olmalıydı, şu an %60”). Yeni akışı kaydetmeden önce “Geçmişte dene” ile son günlerde kaç kez çalışacağını görürsünüz.
- Ters iş yapan iki otomasyon kaydedilirken uyarılırsınız. Gölge kip, otomasyonu çalıştırmadan yalnızca ne yapacağını geçmişe yazar. Yeni adımlar: internet adresi çağırma, medya ve ses, ekran mesajı. Hazır şablonlar eklendi.
- Kapı, kilit ve vites değişikliği artık aracın kendi bildirimiyle anında yakalanır; bu değişikliklere bağlı otomasyonlar daha hızlı çalışır.
- Hibrit (DM-i): elektrikle ve hibritle gidilen toplam km telefonda görünür. Önceden araçtan gönderilmediği için kart boş kalıyordu.

## 0.13.16 (2026-10-12)

- “Araç bağlantısı kapalı” uyarısı ve yardımcının hiç bağlanamaması düzeltildi: güncelleme sırasında yarım kalan bir kalıntı kaydı yardımcıyı her açılışta sessizce kapatabiliyordu. Artık bozuk kayıt silinir ve yardımcı açılır.

## 0.13.15 (2026-10-12)

- Güncelleme bittiğinde “Araç güncellendi” bildirimi ve telefondaki sürüm bilgisi artık hemen geliyor; araç yeniden başlar başlamaz haber verir (sürekli sorgulama yok, güncelleme başına birkaç yüz bayt).
- Telefonda canlı kamera tam ekranda görüntü aşağı kayıp altı kırpılıyordu; düzeltildi.

## 0.13.14 (2026-10-12)

- Güncelleme ayarlarını artık telefondan da değiştirebilirsin: araç sürüm ekranında “Güncelleme ayarları” (kendiliğinden ya da yalnız ben, Wi-Fi/mobil veri ve araç durumu seçimleri, elle başlatınca sürüşte kurma). Araç, ayarını telefona bildirir.

## 0.13.13 (2026-10-12)

- Güncelleme sonrası Yoldaş kendiliğinden yeniden başlar. Araç kapalı ve park hâlindeyken güncelleme gelince uygulama yeniden başlamıyor, telefonla bağlantı bir sonraki sürüşe kadar kopuyordu; giderildi.
- Güncelleme ayarları: kendiliğinden ya da yalnız sen başlatırsın. Kendiliğinden ise Wi-Fi veya mobil veride, araç kapalıyken, açık ve duruyorken ya da sürüşteyken güncellensin diye tek tek seçersin. Elle başlatınca sürüşte de kurmayı açabilirsin. “Sessiz güncelleme” adı “Onay sormadan kur” oldu.
- Telefondan araç sürüm ekranında “Şimdi güncelle” düğmesi ve “Araç güncellendi” bildirimi eklendi. Aracın uygulaması eskiyse telefondaki uyarı simgesi artık gerçekten görünüyor.
- Ana ekranın başlığına küçük bir “Araca rota gönder” kısayolu eklendi.

## 0.13.10 (2026-10-12)

- Nöbetçi: algılama modeli (4,6 MB) artık Wi-Fi’ye ek olarak aracın kendi mobil verisinde de iner (dolaşımda inmez). Aracı hep mobil veriye ya da telefon hotspot’una bağlı olanlarda nöbetçi “model indirilmemiş” diyerek açılmıyordu.
- Telefondan nöbetçiyi açmayı denediğinde model yoksa indirme kendiliğinden başlar; birkaç dakika sonra yeniden denemen yeterli, araç ekranına gitmen gerekmez.

## 0.13.9 (2026-10-12)

- Nöbetçi: algılama alanı (mesafe ve çizdiğin “Yok say” bölgeleri) artık kişinin ya da aracın yere bastığı noktaya göre uygulanır. “Yakın” mesafede ve alanı daraltınca yakındaki kişiler kaçmıyor, yola çizilen bölge geçen araçları daha iyi yok sayıyor.
- Güncelleme: Android kurulum onayı gelmezse ekran “kuruluyor…” diye takılı kalmaz; kısa süre sonra açılır ve ne yapılacağı yazılır.
- Araç bağlantısı (yardımcı) başlamazsa nedeni destek için daha ayrıntılı kaydedilir.

## 0.13.8 (2026-10-12)

- Yeni: Araç açılınca ya da ekran uyanınca Yoldaş kendiliğinden ekrana gelir. Sistem › “Açılışta ekranda aç” ile kapatılabilir; en çok 3 dakikada bir açılır.
- Araç bağlantısı (yardımcı) başlatma sorunu giderildi: 0.13.5 sürümünde bazı araçlarda bağlantı kurulamıyordu.
- Yardımcı başlamazsa nedeni destek için daha ayrıntılı kaydedilir.

## 0.13.4 (2026-10-12)

- Direksiyon arkası ekranda uygulama aktarılırken büyüyen aracın sürüş destek kartı için iki yerleşim: Sistem › Gösterge’de “Standart” ve “Kart düzeni”. Kart düzeni deneyseldir; sonucu “Düzgün” ya da “Hâlâ büyük” diye işaretleyebilirsiniz.
- Yeni “Kadranı kontrol et” penceresi: aktarılan uygulama kesilmeden orta ekrandan küçük, sürüklenebilir bir pencerede görülür ve kullanılır; dokunma, iki parmakla yakınlaştırma, adres arama alanı ve klavyeyi kapatma düğmesi vardır.
- Sinyal kamerası: sol ve sağ arasındaki hızlı geçişler düzeldi; uygulama aktarımı kapalıyken de kamera hazır bekler. “Aracın göstergesine dön” yalnız gerçekten bir aktarım varken etkindir.
- Aktarım açıkken başka bir uygulamaya geçince kadran artık aracın kendi ekranına dönmez, yeni uygulama aynı oturumda gelir.
- Aktarım kopmalarında toparlanma güçlendi: kısa kopmalarda kendiliğinden yeniden kurulur, üst üste hızlı kopmalarda durur.
- Araç bağlantısı (yardımcı) başlatılırken araçta takılı kalmış eski yardımcı temizlenir; başlatılamazsa nedeni destek için kaydedilir.

## 0.12.97 (2026-10-11)

- Yoldaş artık araçtaki “son uygulamalar” listesinde görünmez: “tümünü temizle” Yoldaş’ı, park bağlantısını ve aktarmayı kapatmaz. Yoldaş’ı ana ekrandan ya da dock’tan açın.
- Şarj edilebilir hibritlerde Araç sekmesinde “Elektrikle / hibritle gidilen” kilometre ve elektrikle gidilen yüzde görünür.

## 0.12.96 (2026-10-11)

- Direksiyon arkası ekranda yalnız aktardığınız uygulama, orta ekran ve sinyal kamerası görünür; hız, vites ve uyarıları aracın kendisi gösterir. Yoldaş’ın kendi hız ve vites çizimi kaldırıldı, tablet daha az yüklenir.
- Sinyal kamerası: sol ve sağ kamera ayrı ayrı yerleştirilir, sinyalde hemen gelir (saniyede 15 kare) ve sinyal bitince seçtiğiniz süre kadar kalır.
- Telefondan araca rota gönderme: adres, yer adı, koordinat ya da harita uygulamasının “Rotayı paylaş” bağlantısı yazılır; “Yol tarifi al” ya da “Başla” seçilir. Panodan yapıştır düğmesi var; Android’de paylaş menüsünden de gönderilir.
- Kadrandaki uygulamayı rota girmek için orta ekrana getirme düğmesi. “Aracın göstergesine dön” deyince Yoldaş ekranı önde kalır.
- Kenar boşlukları ve kadran boyutu kaydırıcıyı bırakınca hemen uygulanır. Geçici bir hatada (gözcü gecikmesi gibi) aktarma kendiliğinden yeniden kurulur; konum izni gibi pencereler aktarmayı kapatmaz.
- Araçta boş yer yoksa güncelleme ne yapılacağını açıkça söyler. Atto 3, Dolphin ve benzeri modellerde kadran deneysel olarak denenebilir.

## 0.12.85 (2026-10-11)

- Araçta Kayıtlar › Sürekli sekmesi: sürekli kayıt parçaları sürüş gruplarına toplanır, grup grup izlenir ve silinir (korunanlar silinmez). Aynı gruplama telefonda da var.
- Klip oynatıcıda “Bilgi etiketini göster” kutusu (varsayılan kapalı), araçta ve telefonda. Araçta hız, vites, pedallar, sinyal, direksiyon ve batarya telefondaki ayara göre çizilir; yeni kaydedilen parçalarda çalışır.
- Araç kapanıp açılınca kadrana aktarma kaldığı yerden kendiliğinden sürer (Sistem › Gösterge’de “Araç açılınca son ayarı hatırla” anahtarı, varsayılan açık).
- Düzeltmeler: sürekli kayıtta başka parçaya geçince videonun oynamaması, telefonda tam ekrandan çıkınca görüntünün kayması ve bazı ekranlarda görülen “Bir sorun oluştu” hatası.

## 0.12.82 (2026-10-11)

- Bagaj düğmesi araç giderken pasif: yanlışlıkla basılmasın diye hem araç ekranında hem telefonda “Sürüşte kapalı” yazar.
- Araçta Seal U, Seal U DM-i, Atto 3 ve Dolphin için de 360° görsel çizilir (telefondakiyle aynı).
- Bildirimler: “Kablo takıldı” ile “Şarj başladı” artık ayrı bildirimlerdir ve ikisi de varsayılan açıktır. “Şarj başladı”, istasyonda onaylayıp şarj gerçekten akmaya başlayınca gelir.
- Telefon: yolculuk grafiklerinde büyük kaydırıcı, ince ayar okları ve yakınlaştırma; açık kalan eski sayfa yeni sürümü fark edip kendini yeniler.

## 0.12.81 (2026-10-11)

- Klip bilgi etiketi artık görsel bir sürüş göstergesi: hız ve vitesin yanında gaz ve fren pedalı, sinyal ve dörtlü, direksiyon, far (ve isteğe bağlı emniyet kemeri) videonun altında çizilir. Telefonda Güvenlik › Kayıtlar › Bilgi etiketi’nden öğeler açılıp kapatılır; “Metin” stiline dönülebilir. Yeni kayıtlarda çalışır; eski kliplerde yalnız hız, vites ve batarya görünür.
- Şarj kayıtları: hızlı şarj artık doğru olarak DC gösterilir (araç hızlı şarjda da “AC” bildirebiliyordu). Her şarj için istasyonun faturasındaki kWh girilebilir; girilmezse bataryaya giren enerjiye kayıp payı (DC %4, AC %10) eklenmiş tahmin kullanılır. Girdikçe kendi oranınız öğrenilir. Ayrıntı: şarj fiyatı rehberi.
- Bilgi göstergesi için direksiyon açısı sürüşte saniyede 4 kez okunur.

## 0.12.80 (2026-10-11)

- Güvenli yer: araç kapalıyken ya da garajda GPS konum vermese bile, park ettiğiniz anda alınan kesin konum o park boyunca kullanılır; nöbetçi güvenli yerinizde gereksiz yere devreye girmez. Park konumu sürüşe geçince silinir.
- Konum yeterince kesin değilse (yarıçapın yarısından kötü) nöbetçi güvenli tarafta kalıp çalışır. Bölgeden çıkışta 20 m pay vardır, böylece GPS titremesi nöbetçiyi açıp kapatmaz. Güvenli yer yarıçapını en az 100 m yapmanızı öneririz.
- Güvenli yer konumu artık araç sürerken en çok 5 saniye aralıkla izlenir (önceden dakikada bir).

## 0.12.79 (2026-10-11)

- Park halindeyken kayıt kendiliğinden en yüksek netliğe geçer; sürerken seçtiğiniz kalite kullanılır. Kayıt ve koruma ekranındaki “Parkta en yüksek netlik” ile kapatabilirsiniz (varsayılan açık).
- Araç ısınırsa sürüşteki kayıt bir basamak hafifler, ısı düşünce geri döner. “Isınırsa sürerken netliği düşür” ile kapatılır. Bu iki ayarı telefondan da değiştirebilirsiniz.
- Kayıt kaliteleri yeniden ayarlandı: Normal daha az işlemci kullanır (960×720), Yüksek daha yüksek bit hızıyla 1280×960 kaydeder. Amaç, ana ekranın takılmasını azaltmaktır; her araçta aynı sonucu vermeyebilir.
- Kaydedilmiş bir videonun araçtaki dosya konumu, araçta ve telefonda videonun altında görünür.
- Sesli kayıt açıkken telefon görüşmesi başlarsa mikrofon hemen bırakılır, görüşme bitince geri alınır; görüşme sesiniz kayıttan etkilenmez.
- Telefon uygulamasında bir ekran hata verirse artık siyah kalmaz: “Bir sorun oluştu” ekranı çıkar; yeniden deneyebilir, klasik görünüme dönebilir ya da önbelleği temizleyebilirsiniz.

## 0.12.72 (2026-10-10)

- Sealion 7 (DiLink 5): BYD kütüphanesinin kendi arka planında oluşan izin hataları artık uygulamayı kapatmıyor; olursa nedeni kısa bir kodla kayda geçiyor. Tanı raporu bu araçlarda daha güvenli çalışıyor ve yalnız okuma yolunun zaten kullandığı aygıtları dener.

## 0.12.71 (2026-10-10)

- Sealion 7 (DiLink 5): araç ölçümlerini BYD’nin kendi paketi üzerinden okumayı deneyen ilk sürüm. Hız, kapı ve lastik gibi değerler okunabiliyorsa telefonda görünür; batarya ve menzil henüz garanti değildir. Okunamayan değer 0 gibi gösterilmez.

## 0.12.70 (2026-10-10)

- Araç bilgisini Yoldaş ekibine gönderebilirsiniz: Sistem › Tanılama › Uyumluluk raporu ekranındaki “Sunucuya gönder” düğmesiyle ya da telefonda Hesap › Tanı raporunu gönder ile. Rapor kendiliğinden gitmez; şasi numarası, konum ve hesap bilgisi içermez.
- Sealion 7 (DiLink 5) için hazırlık: uyumluluk raporu araçta kurulu BYD paketlerinin sınıf listesini, izinleri ve bağlantı durumunu da toplar. Bu araçlarda Kamera ve Nöbetçi telefonda pasif görünür, nedeni yazılır.

## 0.12.69 (2026-10-10)

- Yeni bir Yoldaş sürümü yayınlanınca telefona bildirim gelir; dokununca bu sayfa açılır. Varsayılan olarak açıktır, Hesap › Bildirimler’den kapatılır.
- Nöbetçiye gelen kamera görüntüsü 2 dakika hiç değişmezse sorun incelemesi için tek bir kısa kayıt yazılır. Kişisel veri içermez.

## 0.12.68 (2026-10-10)

- Kapı, bagaj, kaput ve kilit değişikliği telefona daha hızlı yansır. Telefonda bu olaylar için “açıldı” ve “kapandı” bildirimleri eklendi; varsayılan olarak açık, Hesap › Bildirimler’den kapatılır.
- Sorun incelemesi için nöbetçi, kayıt ve telefon bağlantısı durum geçişleri kısa kodlarla kaydedilir. Yalnız durum değiştiği anda küçük bir kayıt gider; kişisel veri içermez.
- Telefondaki “Yeni sürüm hazır” bildirimine dokununca bu sayfa açılır.

## 0.12.67 (2026-10-10)

- Yeni: debug kurulumunda şifre araç içinde üretilebilir ve desteklenen BYD ekranına otomatik girilebilir. Kurulum izni ayrı tutulur; BYD izin ekranı açılırken oluşan kapanma düzeltildi.
- Debug modu ve Yoldaş yardımcısı

## 0.12.66 (2026-10-09)

- Lastik basıncı önerileri araç modeline göre gösterilir. Tang için tam yükte arka basınç bilgisi ayrıca yer alır.
- Önerilen değerlerden üretilen lastik uyarıları kaldırıldı. Araçtan okunan basınç ve sıcaklık değerleri korunur.
- Araç ve telefonda basınç bilgisi sadeleştirildi. Model bilinmiyorsa başka modelin önerisi gösterilmez.
- Modele özgü yanlış yan kamera açıklaması kaldırıldı.

## 0.12.65 (2026-10-09)

- **Telefondan yapılan ayarlar araca yarım dakikada gelir:** Telefonda kaydettiğiniz otomasyon, ekran uyarısı ve diğer ayarlar, telefon uygulaması açıkken araçta en geç yarım dakika içinde görünür. Önceden bu birkaç saat sürebiliyordu.
- **Nöbetçi durumu telefonda düzenli görünür:** Araç nöbetçi durumunu daha sık bildirir; telefonda “Nöbetçi bilgisi yok” yazısı seyrek çıkar.
- **“Son 24 saat” ve “Dün gece” özeti doğru sayar:** Yoğun algılama olan günlerde gece algılamaları artık 0 görünmez.
- **Araçta Kayıtlar penceresi:** “Neden korundu” kartı ile Koru ve Sil düğmeleri ekrana sığar.
- **Telefonda araç görseli:** Seal U, Seal U DM-i, Atto 3 ve Dolphin görselleri kutuya tam oturur; pil yüzdesi başlığın üstüne binmez.

## 0.12.53 (2026-10-07)

- **Eğim artık yönüyle gösterilir:** Yokuş yukarı + , yokuş aşağı − yazar; çizgi de yöne göre eğilir.
- **Tek kamera görünümü tüm BYD modellerinde açıldı:** Canlı izlemede ön, arka, sol ve sağ kamerayı tek tek seçebilirsiniz (DiLink 5 hariç). Yön eşlemesi Seal'de doğrulandı, diğer modellerde aynı düzen varsayılır.
- **Canlı kamerada siyah ekran kendiliğinden düzelir** ve peş peşe yön seçimleri artık atlanmaz.
- **Sıralama yenilendi:** Bugün, 7 gün, 30 gün ve tümü; ilk üçün değerleri isimsiz görünür, kendi sıranızı her ölçütte görürsünüz. Katılım otomatiktir.
- **Yolculuk ve Kayıtlar:** Yolculuk listesi ve grafikleri düzeltildi, Kayıtlar'da Hareket süzgeci eklendi.
- **Şarj bildirimleri:** Fiş takılınca “şarj başladı”, bitince başlangıç/bitiş yüzdesi, çekilen enerji ve süreyle “şarj bitti” bildirimi gelir.
- **Şarj özeti:** Şarj bittikten sonra uygulamayı ilk açtığınızda süre, saatler, çekilen enerji, güç ve maliyet tek kartta görünür.
- **Şarj sahnesi:** Araç şarj olurken Aracım ekranı yeşile döner; doluluk halkası, akan enerji ve anlık güç eğrisi görünür.
- **Sıralamada model filtresi:** Yalnızca kendi modelinizle karşılaştırın; yüksek ve düşük tüketim ayrı sıralanır.

## 0.12.51 (2026-10-07)

- **Nöbetçi kısa geçişleri daha iyi yakalar:** Araç ya da kişi kameranın önünden hızla geçse bile, iki karede görülmesi yeterli olur.
- **Yolculuk ekranı yenilendi:** Liste Bugün ile açılır, bir güne dokununca o günün yolculukları gelir. Ayrıntıda hareket süresi, hareket hâlinde ortalama hız, tırmanış/iniş, fren kullanımı ve en sert yavaşlama da görünür; grafikler düzgün genişlikte çizilir.
- **Kayıtlar'da Hareket süzgeci:** Tanınmayan hareketleri tek dokunuşla süzersiniz.
- **iPhone'da video hemen başlar:** Oynat'a basınca klibin tamamı beklenmeden oynamaya başlar.

## 0.12.50 (2026-10-07)

- **Nöbetçi yaklaşan kişi ve araçları daha erken yakalar:** Hassasiyet düzeyleri gerçek park kayıtlarında denenerek yeniden ayarlandı; hareket olan karelerde saniyede iki kez bakılır.
- **Tanınmayan hareket de bildirilir:** Kamerada kişi, hayvan ya da araç olarak tanınmayan bir hareket olursa anında “hareket var” bildirimi gelir; aynı olay için tekrar tekrar bildirim gelmez.
- **Olay klipleri kısaldı:** Klip artık 15 saniyelik kayıt parçalarının tamamı yerine, ayarladığınız süreye (olaydan önce ve sonra) yakın kesilir.
- **Eğim göstergesi:** Yol eğimi kokpit sekmesinde hızın yanında ve telefondaki sürüş ekranında görünür.

## 0.12.26 (2026-10-06)

- **Araç ekranında uyarı çalışıyor:** Biri araca yaklaşınca araç ekranı uyanır ve ayarladığınız mesajı gösterir; telefondaki Güvenlik özetinden açılıp kapatılır.
- Durum rozetleri (araç kaydı, park gözlemi, klip aktarımı) ekranın üstünde tek şeritte durur; düğmelerin üstüne binmez. Yoldaş alt çubuğu açıkken düğmeler çubuğun arkasında kalmaz.
- **Kadran:** Son kullandığınız aktarım araç yeniden açılınca aynen sürer; hız ve vites ayrı ayrı kapatılabilir; kenar boşlukları açılışta yüklenir. Sinyal kamerası ilk kez ayarlanırken ekranın ortasına konur.
- Telefon bildirimleri sadeleşti, olay anında gönderilir ve hangi kamerada görüldüğünü söyler.
- **Kayıt dayanıklılığı:** Mikrofon koparsa kayıt sessiz sürer ve ses yeniden açılır; bir parça kapanamazsa kayıt durmaz. Kayıt sağlığı araçta günlüğe yazılır.
- Araç ekran ölçüsü, küçük ekranlı modellere uyum için kişisel veri içermeden bildirilir.

## 0.12.17 (2026-10-06)

- **Araç kapanınca bağlantı sürer:** Telefondan kontrol ve Yoldaş yardımcısı açıkken, kontak kapandıktan sonra da telefonla bağlantı kesilmez. Pil ya da 12 V akü çok düşerse bağlantı kendiliğinden bırakılır. Ayrıntılar
- **Kayıtlarda olay işaretleri:** Klip içinde kişi, hayvan ya da aracın göründüğü anlar zaman çizgisinde işaretlenir; birden çok olay olan klipte hepsi görünür.
- Ani fren algılaması daha doğru; gereksiz klipler azaldı.
- Kayıt sırasında bir parça kapanamazsa kayıt hemen toparlanır.
- Telefondaki "senin sürüşünle menzil" araçtaki hesapla aynı sonucu verir.
- **Kayıtlar araçta kalır:** Kayıtlar kendiliğinden sunucuya yüklenmez; yalnız telefonda "Telefona hazırla" dediğinizde araçtan alınır. Eski "Kayıtları telefona hazırla" ayarı kaldırıldı.

## 0.12.7 (2026-10-05)

- Güncellemeler dolaşımda değilken mobil veriyle de inebilir.
- Nöbetçi: hareket eden kameranın yakınlaştırılmış görüntüsüyle kişi, hayvan ve araç ayrımı daha doğru; hareket etmeyen duran nesneler olay üretmez.
- Telefondaki radar olayların hangi kameradan geldiğini daha doğru gösterir.
- Kayıtlar araçtan isteyince yüklenir; veri kullanımı azaldı.

## 0.11.12 (2026-10-05)

- **Kayıt ve koruma:** Sürüşte ve Parkta kayıt kipleri, ani fren koruması, klip rozetleri ve süzgeçleri, elle işaretleme.
- **Güvenli yerler:** Evde ya da işyerinde nöbetçi çalışmasın ya da sessiz çalışsın; saat aralıkları; telefonda harita ve adres arama.
- Algılama alanı: kamera, uzaklık ve ızgarayla izlenecek bölgeyi seçin; park yerini araç öğrenir.
- Kayıt kesilirse nedeni araçta ve telefonda görünür; donanım kodlayıcı açılmazsa kayıt yazılım kodlayıcıyla sürer.
- Kurulum daha sade: araç bağlantısı isteğe bağlı.

## 0.10.14 (2026-10-05)

- Telefondan QR ya da kodla hesap bağlama; araçta tek ekranlı ilk kurulum.
- Nöbetçi kişi, hayvan ve araç ayrımı; hassasiyet ayarı ve ışık/gölge süzgeci; olaydan önce ve sonra klip koruma.
- Araç kapalıyken bağlantı sınırları telefondan ayarlanır; kayıtlar 15 saniyelik parçalarla alınır.

## 0.10.5 (2026-10-04)

- Telefondan dört camı ayrı ayrı %0–100 hedefle açıp kapatın; ortak Durdur hareketi keser. Telefondan kontrol
- Klima ayrıntısında ön buğu çözme ve arka cam ısıtması. Telefonda 11 tema ve klasik görünüm.
- Sinyal kamerasında Orta ekran, Kadran ya da İkisi seçimi. Sinyal kamerası
- Kadrana aktarımda ekran ve alan denetimleri, kenar boşlukları iyileştirildi. Kadrana aktarım
- Eksik ışık bilgisi artık "kapalı" diye gösterilmez.

## 0.10.4 (2026-10-04)

- **Park hâlinde bağlantı:** Yoldaş yardımcısı açıkken CPU ve Wi-Fi desteği kendiliğinden sağlanır; güncel araç durumu, pil, 12 V ve sıcaklık sınırlarıyla çalışır. Ayrıntılar
- Uygulama beklenmedik biçimde kapanırsa uygun park koşullarında yeniden başlatılır.

## 0.10.3 (2026-10-04)

- Otomasyonlara konuma giriş/çıkış tetikleri ve konum koşulu eklendi.
- Otomasyonlarda araç eylemleri: klima, ön ve arka buz çözme, hava dolaşımı, camlar, bagaj, sürüş modu. Düzenlenebilir sabah hazırlığı şablonu. Otomasyonlar
- Adımlara telefon bildirimi eklenebilir; araçta ve telefonda çalışma geçmişi görünür. Telefonda otomasyon bildirimleri açık olmalıdır.

## 0.10.2 (2026-10-04)

- Nöbetçi olayları, görüntünün geldiği kamerayı (ön, arka, sol, sağ) da kaydeder.
- Sinyal kamerası penceresini önizlemede sürükleyerek istediğiniz yere yerleştirirsiniz.
- **Özel alt çubuk:** kendi kısayollarınızla Yoldaş çubuğu; isteğe bağlı ana ekran seçimi. Alt çubuk
- Nöbet ekran uyarısı ayrı bir tercih olarak yardımcıya bağlandı.

## 0.10.1 (2026-10-04)

- Koyu temada ikincil ekranların yazıları daha okunaklı.
- Arka plandaki bağlantı daha kararlı.

## 0.10.0 (2026-10-04)

- **Otomasyonlar:** araç açılınca, belirli saatte, pil %100 olunca ya da düğmeye basınca çalışan kendi akışlarınız. Ayrıntılar
- **Kayıt tercihleri:** ne zaman kaydedileceği (P'de, araç kapalıyken, sürüşte, 7/24), kalite, kayıt alanı ve kabin sesi. Dashcam
- **Sinyal kamerası:** sinyal verince o taraftaki kamera orta ekranda açılır. Ayrıntılar
- Hibrit araçlarda hava kartının hesabı düzeltildi.

## 0.9.1 (2026-10-04)

- **Seal U DM-i desteği:** toplam menzil, yakıt yüzdesi ve tüketimi, SAVE durumu.
- **Uyumluluk raporu:** tek dokunuşla model ve yazılım bilgisi; şasi numarası ve konum içermez.
- **Daha hafif ve akıcı çalışma:** araç verisi okuma sıklığı ve ekran çizimi iyileştirildi.
- **Bagaj:** araç dururken açılır; her komuttan önce hız araçtan okunur.

## 0.9.0 (2026-10-03)

- **Yeni Yoldaş tasarımı:** yedi sekme (Kokpit, Araç, Sürüş, Güvenlik, Enerji, Yolculuk, Sistem), on kokpit stili ve her ekranda verinin ne kadar taze olduğu.

## 0.8.6 (2026-10-03)

- **Nöbetçiyi telefondan açma ve kapatma.** Sonuç araçtan okunur.

## 0.8.5 (2026-10-03)

- **Canlı kamera:** daha hızlı başlangıç; izlerken kamera ve kalite değiştirme, tam ekran ve 90° döndürme.
- İlk açılışta kamera ve ses izinleri için ayrı adım.

## 0.8.1 (2026-10-02)

- Pilot dönemi için otomatik ücretsiz lisans; kod girmeniz gerekmez.
- Sürüş boyunca kayıt, kayıtları telefona indirme, parkta kişi algılama, kabin sesi ve araca konuşma.

## 0.7.0 (2026-10-01)

- Kalıcı sunucuya (api.yoldas.io) geçiş.

## 0.6.7 (2026-09-30)

- **Uygulama kilidi:** PIN ile.
- **Birimler:** km/mil, °C/°F, kW/PS/hp, bar/kPa/psi.
- **Araç görünümü:** renk, jant rengi, cam koyuluğu, plaka.
- **Bağlantı testi:** Wi-Fi ve mobil veriyi ayrı ayrı sınar.
- **Karşılama:** açılışta saate göre selam, batarya ve menzil.
- Telefondan araç ekranına mesaj, V2L durumu, şarj eğrisi ve telefon bildirimleri.
- Yakındaki şarj istasyonları (OpenStreetMap).

## 0.6.0 (2026-09-30)

- **Kameralar:** dört kamera birlikte veya tek tek, canlı.
- **30 saniyelik kayıt:** dört kamera tek dosyada, kayıt sağlığı, oynatma ve koruma.
- **Kalan enerji (kWh):** aracın kendi ölçümünden.
- Olay akışı, şarj oturumları ve araçta Şarjlar, Olaylar sekmeleri.

## 0.5.3 (2026-09-30)

- **Kendiliğinden güncelleme:** yeni sürümü indirir; bütünlüğünü, paket adını, sürümü ve imzayı denetler; tek dokunuşla kurulur.

## 0.4.9 (2026-09-30)

- **Telefondan kontrol:** camlar, bagaj, kilit ve klima.
- **360° Seal ve altı resmî boya** , lastik basıncı kartı.
- **Evcil hayvan ekranı** ve sürücü profilleri; tercihler araç ve telefon arasında eşitlenir.
- Yedi dil, kullanımınıza göre menzil, benzinli araçla karşılaştırma, sürüş puanı ve mola hatırlatması.
