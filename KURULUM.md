# Güzellik Salonu Yönetim Sistemi 0.2.1 — kurulum ve kullanım

## Ne yapar
- **Bugün:** günün randevuları, Geldi / Gelmedi, ödeme, yarının WhatsApp hatırlatmaları, bugünkü boş saatler.
- **Takvim:** personel bazlı gün ve hafta görünümü, çakışma uyarısı, boş saat önerileri.
- **Müşteriler:** müşteri kartı, KVKK aydınlatma ve izin kaydı (imza isteğe bağlı), paket ve seans takibi, geçmiş, KVKK silme.
- **Kasa:** nakit ve kart tahsilatı, gün sonu raporu.
- **Instagram:** 12 özgün şablon (gönderi 4:5 ve hikâye 9:16), öncesi-sonrası kolajı (yüz gizleme), 4 dilde hazır metin ve etiket, randevu QR kodu, paylaş menüsüyle Instagram'a gönderim.
- **Ayarlar:** salon adı, logo, renkler, hizmet ve fiyat listesi (hepsi sonradan girilebilir), personel, dil, KVKK metni, sistem testi, hata günlüğü.
- **Yönetici bölümü** (yönetici parolası yeniden sorulur): güvenlik, Google Drive yedeği, tehlikeli işlemler.
- **Diller:** Türkçe, İngilizce, Almanca, Arapça (sağdan sola).

## Kurulum (telefon, tablet, bilgisayar)
Program bir web uygulamasıdır (PWA); Android, iPhone ve bilgisayarda aynı dosyalar çalışır.
1. Klasör HTTPS ile yayınlanır (ör. GitHub Pages ya da Türkiye'de barındırılan bir sunucu). Şifreleme HTTPS ister.
2. Salonun telefonunda adres açılır; tarayıcı menüsünden **Ana ekrana ekle** seçilir. Bundan sonra internet olmadan da açılır.
3. İlk açılışta: dil, **yönetici parolası** (salon sahibi; en az 8 karakter, harf ve rakam) ve isteğe bağlı **personel PIN'i** girilir.
4. **Kurtarma anahtarı** ekranda bir kez gösterilir. Kâğıda yazılır ya da yazdırılır, salonda kilitli bir yerde saklanır. Drive'a, WhatsApp'a, e-postaya konmaz.
5. Ayarlar > Salon bilgileri: salonun adı, telefonu (WhatsApp), Instagram adı, logo, renkler. Ayarlar > Hizmetler ve fiyatlar: fiyat listesi.

## Google Drive yedeği
- Ayarlar > Yönetici bölümü > **Veri ve Google Drive** (yönetici parolası sorulur).
- Drive'da "Salon yedek" gibi bir klasör açılır, bağlantısı yapıştırılır. Yalnızca `https://drive.google.com/drive/folders/…` kabul edilir.
- **Telefonda:** "Şifreli yedeği Drive'a gönder" → paylaş menüsünde Drive → klasör seçilir.
- **Bilgisayarda (Chrome/Edge):** Google Drive masaüstü uygulaması kurulur, "Klasör seç" ile Drive klasörü bir kez seçilir. Program her değişiklikten en geç 30 saniye sonra `salon-yedek.gsys` dosyasını ve günlük bir kopyasını oraya yazar.
- Yedek dosyası baştan sona şifrelidir; Google onu okuyamaz. Açmak için kurtarma anahtarı gerekir.
- **Otomatik bulut yedeği (0.3.2):** kayıtlar internet yokken cihazda şifreli bekler; internet gelir gelmez salon sahibinin Google Drive'ındaki "Salon Yedek" klasörüne kendiliğinden şifreli gider (telefon, tablet, bilgisayar). Alıcı, sahibinin kendi Google hesabında çalışan küçük bir Google Apps Script betiğidir; betik ve kurulum adımları yazılım sağlayıcısından alınır. Programda sağ üstteki bulut rozeti > Kurulum: betik adresi (`https://script.google.com/macros/s/…/exec`) ve erişim anahtarı girilir (yönetici parolası sorulur), her cihazda bir kez. Rozet son yedek zamanını, bekleyen değişikliği ve hatayı gösterir. Drive'da her cihaz için `salon-yedek-<cihaz>.gsys` ve günlük kopyalar oluşur; 30 günden eski günlük kopyalar Drive çöp kutusuna gider.
- **Yeni telefona kurulum:** ilk ekranda "Yedekten kur (yeni telefon)" → Drive'dan indirilen `.gsys` dosyası + kurtarma anahtarı + yeni yönetici parolası.

## Güvenlik katmanı
- Veri cihazda AES-GCM (256 bit) ile şifreli. Rastgele veri anahtarı, yönetici parolası ve personel PIN'i ile ayrı ayrı kilitlenir (PBKDF2-SHA256, 310.000 tur).
- Drive'daki yedekte parola kilidi yok; yalnızca kurtarma anahtarı açar. Bu yüzden kısa PIN'i deneyerek kırılamaz.
- **Roller:** yönetici her şeyi yapar. Personel randevu, müşteri, izin, paket satışı, tahsilat ve Instagram'ı kullanır; ayarları, silmeyi, yedeği ve Drive'ı göremez.
- Hassas bölümler için yönetici parolası yeniden sorulur, 5 dakika sonra kendiliğinden kilitlenir. Program 15 dakika (ayarlanabilir) dokunulmazsa kilitlenir.
- **Denetim günlüğü:** her işlem kim (rol) ve ne zamanla yazılır; kayıtlar SHA-256 ile zincirlenir, sonradan değiştirilen ya da silinen kayıt "Zincir sağlam değil" olarak görünür.
- **Uyarılar:** yanlış giriş denemeleri, personelin yetkisiz işlem denemesi, toplu silme, yedekten geri yükleme, Drive ya da parola değişikliği yöneticiye Bugün ekranında uyarı olarak çıkar.
- Yanlış girişte bekleme: 5 yanlışta 30 saniye, 10'da 5 dakika, 15'te 30 dakika.
- Sayfa dışarıya bağlanamaz (güvenlik politikası: yalnızca kendi dosyaları). Kullanıcı verisi ekrana yalnızca düz metin olarak basılır.
- Bağımlılık: tek kütüphane qrcode-generator 2.0.4; npm kayıt kopyasıyla birebir aynı (SHA-256 79ec86f8…), `npm audit` 0 açık (20 Aralık 2026).
- Not: personel PIN'i 4 haneli olabilir; telefonu eline geçiren birine karşı korur, cihazı ele geçirip uzun süre deneyene karşı tam koruma değildir. Telefonun kendi ekran kilidi de açık olmalı.

## KVKK notları (avukatla teyit edilecek)
- Müşteri verisi salonun cihazında; yurt dışına yalnızca şifreli yedek gider.
- Aydınlatma metni Ayarlar > KVKK'dan düzenlenir; kullanmadan önce avukata okutulmalı.
- Fotoğraf paylaşımı ve kampanya mesajı için ayrı izin alınır. İzni olmayan müşterinin fotoğrafı paylaşılamaz.
- Öncesi-sonrası fotoğrafları kaydedilmez; yalnızca o ekranda kullanılır. Yüz, önizlemede dokunularak pikselleştirilir.
- Not alanında sağlık bilgisi (alerji, hastalık, hamilelik, ilaç) yazılınca uyarı çıkar.
- Kampanya mesajı için müşteri onayı ve İYS kaydı gerekir; randevu hatırlatması hizmet mesajıdır.

## 0.2.0 ile gelenler
- **Yardım:** sağ üstteki **?** düğmesi bulunulan ekranın "Nasıl kullanılır" anlatımını en üstte açar. 13 bölüm, 16 sık sorulan soru, arama kutusu. Giriş ve kurulum ekranında da Yardım düğmesi var. Türkçe, İngilizce, Almanca, Arapça.
- **İlk açılış turu:** 5 adım; her cihazda bir kez çıkar, Yardım ekranından yeniden açılır.
- **Yönetici parolamı unuttum:** giriş ekranında. Kurtarma anahtarıyla yeni yönetici parolası belirlenir; veri ve personel PIN'i değişmez. Yanlış anahtar, yanlış PIN sayacına eklenir. Olay günlüğe ve uyarılara yazılır.
- **Güncelleme:** yeni sürüm arka planda iner; altta "Yeni sürüm hazır", sürüm numarası, yenilikler ve **Güncelle / Sonra** çıkar. Güncelle: bekleyen kayıt yazılır, şifreli kaydın birebir kopyası alınır (son 3 kopya, Ayarlar > Yönetici bölümü > Veri ve Google Drive > Güncelleme öncesi kopyalar), sonra yeni sürüm devreye girer. Kurulu sürüm giriş ekranında, Ayarlar'da ve Yardım'da yazar. Yenilikler `surum.json` dosyasından okunur; her sürümde bu dosya güncellenir.
- **0.1.0'dan geçiş:** 0.1.0'da Güncelle düğmesi yoktu; o cihazlarda yeni sürüm bir sonraki açılışta kendiliğinden devreye girer ve "güncellendi" bildirimi çıkar. Veri yapısı değişmedi; kayıtlar aynen okunur.
- **Bakım ve destek erişimi (yazılım sağlayıcısı):** sağlayıcı kendi bakım parolasıyla cihazdaki kaydı açabilir; salon sahibi yönetici parolasını değiştirse de çalışır.
  - Bakım parolası kodda yoktur, özeti de yoktur. Kodda yalnızca sağlayıcının açık anahtarı ve bakım parolasıyla şifrelenmiş (PBKDF2-SHA256 600.000 tur + AES-GCM) özel anahtarı durur. Kurulumda veri anahtarı açık anahtarla (RSA-OAEP 3072) şifrelenip kayda "bakım kilidi" olarak eklenir.
  - Her bakım girişi denetim günlüğüne yazılır, salon sahibine uyarı olarak gösterilir, bakım sürerken ekranda kırmızı şerit durur.
  - Kurulum ekranında ve Ayarlar'da müşteriye açıkça yazılır.
  - **Etkinleştirme:** sağlayıcı `bakim-araci.html` sayfasını açar, bakım parolasını (en az 12 karakter, harf ve rakam) iki kez yazar, çıkan metni `bakim.js` içindeki `KIMLIK` değerine koyar ve yeni sürümü yayınlar. Kilit, salon sahibinin bir sonraki yönetici girişinde kendiliğinden eklenir. Bakım parolası unutulursa yeni kimlik üretilir; eski kimlikle bakım açılmaz.
  - KVKK: sağlayıcı müşteri verisine erişebildiği için salon ile sağlayıcı arasında veri işleyen sözleşmesi ve aydınlatma metninde bu erişimin belirtilmesi gerekir (avukata danışın).

## Sistem testi
Programın içinde Ayarlar > Sistem testi vardır (gerçek cihazda şifreleme, kayıt, çizim, paylaşım, çeviri, denetim zinciri).
