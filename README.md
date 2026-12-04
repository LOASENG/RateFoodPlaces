# Kız Arkadaşınızla Gittiğiniz Mekanları Takip Uygulaması💕

İkili mekan takip uygulaması. GitHub Pages + Firebase Firestore + Google Places.

## Kurulum

1. **Firebase**: https://console.firebase.google.com → yeni proje.
   - *Build > Authentication > Sign-in method*: **Google**'ı etkinleştir.
   - *Authentication > Settings > Authorized domains*: `KULLANICI_ADIN.github.io` ekle.
   - *Build > Firestore Database*: oluştur (production mode).
   - *Firestore > Rules*: `firestore.rules` içeriğini yapıştır, **iki Gmail adresini yaz**, Publish.
   - *Project settings > Your apps > Web*: yapılandırmayı `config.js` içine koy.
2. **Google Maps**: Google Cloud Console'da aynı projede **Maps JavaScript API** ve **Places API (New)** etkinleştir (faturalandırma hesabı gerekir; aylık ücretsiz kota bu kullanıma yeter). API anahtarı oluştur, *HTTP referrers* olarak `https://KULLANICI_ADIN.github.io/*` ile kısıtla, `config.js`'e koy.
3. **GitHub Pages**: dosyaları repoya yükle → *Settings > Pages > Deploy from branch (main, /root)*.
4. iPhone'da Safari'de aç → Paylaş → **Ana Ekrana Ekle**.

## Notlar
- Yalnızca kurallardaki iki e-posta okuyup yazabilir.
- Anahtarlar `config.js` içinde herkese açık görünür; güvenlik, referrer kısıtı ve Firestore kuralları ile sağlanır.
