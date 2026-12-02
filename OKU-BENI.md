# Kaşif Tilki - sadece iPhone ile APK ve AAB alma

1) Files uygulamasında zip'e dokun, klasör açılır.
2) Safari'de github.com'a gir, hesap aç / giriş yap.
3) New repository > ad: kasif-tilki > Public > Create.
4) "uploading an existing file" bağlantısına dokun, Files'tan klasördeki
   6 dosyanın hepsini seç (index.html, manifest.webmanifest, sw.js,
   icon-192.png, icon-512.png, OKU-BENI.md) > Commit changes.
5) Settings > Pages > Source: Deploy from a branch > main / (root) > Save.
   1-2 dakika sonra adres hazır: https://KULLANICIADIN.github.io/kasif-tilki/
6) O adresi Safari'de aç, oyun çalışıyor mu bak. (İstersen Ana Ekrana Ekle.)
7) pwabuilder.com'a gir (gerekirse Safari'de "Masaüstü Sitesini İste"),
   adresi yapıştır > Start. Sonuçta manifest ve service worker yeşil olmalı.
8) Package for stores > Android > package ID: com.adsoyad.kasiftilki
   (kendi adına göre benzersiz yap) > Generate. Zip iner.
9) Zip'i aç: içinde .apk ve .aab dosyaları ve signing key çıkar. Keystore'u sakla.
10) APK ve AAB'yi Teams'e yükle.

Not: APK sadece Android telefonda kurulur. iPhone'da oyunu 6. adımdaki
adresten Ana Ekrana ekleyerek göster.
