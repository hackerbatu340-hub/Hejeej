# Veltro Android

Mor-siyah temalı Kotlin + Jetpack Compose sesli sosyal uygulama arayüz prototipi.

## Gereksinimler
- Android Studio (JDK 17)
- Android SDK 35
- Gradle wrapper (Android Studio ile projeyi açınca wrapper oluşturulabilir)

## Çalıştırma
1. Projeyi Android Studio ile aç.
2. Gradle senkronizasyonunu tamamla.
3. Bir Android cihaz/emülatör seç.
4. Run ile çalıştır.

## GitHub üzerinden APK
Projeyi GitHub deposuna yükle. Actions sekmesinden **Build Veltro APK** workflow'unu çalıştır. Başarılı derlemeden sonra `Veltro-debug-apk` artifact'ini indir.

## Şu anki kapsam
Giriş/kayıt ekranı, keşfet, örnek odalar, oda arayüzü, profil ve mesaj ekranları yerel demo verileriyle çalışır. Gerçek hesap doğrulaması, çevrimiçi veritabanı, gerçek zamanlı mesajlaşma ve canlı ses için güvenli backend ve ses sağlayıcısı entegrasyonu gerekir. Giriş ekranı şu an demo amaçlıdır; kimlik bilgileri saklanmaz veya doğrulanmaz.
