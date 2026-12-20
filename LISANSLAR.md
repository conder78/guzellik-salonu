# Kullanılan bileşenler ve lisansları

Programın kodu, metinleri, şablon tasarımları, simgesi ve görünümü bu proje için sıfırdan yazıldı. Başka bir programdan kopyalanmış kod, görsel ya da yazı tipi dosyası yoktur. Şablonlardaki süsler (daire, yay, nokta, yıldız) kodla çizilir.

| Bileşen | Sürüm | Ne için | Lisans | Ticari kullanım |
|---|---|---|---|---|
| qrcode-generator (Kazuhiko Arase) | 2.0.4 | Randevu QR kodu | MIT (lib/LISANS-qrcode-generator-MIT.txt) | Serbest, telif satırı korunmalı |

Notlar:
- "QR Code" DENSO WAVE'in tescilli markasıdır; QR kod kullanmak ücretsizdir.
- Ekranlar ve şablonlar cihazın kendi yazı tipini kullanır; yazı tipi dosyası dağıtılmaz. Google Fonts kullanılmaz (ziyaretçi IP'si yurt dışına gitmesin).
- Testte kullanılan araçlar (jsdom, fake-indexeddb, @napi-rs/canvas, jsQR) programla dağıtılmaz.
- Instagram, WhatsApp ve Google Drive adları yalnızca hizmetin adını anmak için geçer; logoları kullanılmaz.
