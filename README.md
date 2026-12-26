# Yeşil İz Ankara — Android MVP

Konum tabanlı sürdürülebilirlik değerlendirmesi için Flutter ile hazırlanmış başlangıç uygulaması.

## İlk sürümde neler var?

- Ankara başlangıç merkezli OpenStreetMap haritası.
- GPS konumu alma (yalnızca kullanıcı istediğinde).
- Bina, işletme, otobüs/araç, park, toplu taşıma durağı, kamu kurumu, şehir altyapısı ve diğer kategorileri.
- Kamera veya galeriden fotoğraf ekleme.
- Nesne türüne göre değişen sürdürülebilirlik soruları.
- 0–4 cevap ölçeği, "Bilmiyorum" seçeneği ve kategori ağırlıklı puanlama.
- Değerlendirme kapsamı, nesne listesi ve yerel istatistikler.
- Kayıtları cihazda saklama.

## Önemli prototip sınırları

Bu ilk sürüm çevrimdışı/yerel bir MVP'dir. Kayıtlar yalnızca uygulamanın kurulu olduğu telefonda saklanır; farklı kullanıcıların telefonları arasında paylaşılmaz. Yönetici paneli, bulut sunucusu, uzman doğrulaması, gerçek ödül/sertifika altyapısı ve kurum entegrasyonları henüz eklenmemiştir. Uygulamadaki puanlar kullanıcı öz değerlendirmesidir; resmî çevre sertifikası değildir.

## Gerekli araçlar

1. Flutter SDK (stable kanal).
2. Android Studio ve Android SDK.
3. Android lisansları kabul edilmiş olmalı (`flutter doctor --android-licenses`).
4. Python 3 (AndroidManifest dosyasına izinleri eklemek için).

## Bilgisayarda APK derleme

Proje klasörünün içinde terminal açın:

```bash
flutter doctor
flutter create --platforms=android --org org.yesilizankara --project-name yesil_iz_ankara .
python3 scripts/patch_android.py
flutter pub get
flutter build apk --release
```

Daha kısa yol:

```bash
bash scripts/build_apk.sh
```

Derlenen APK burada oluşur:

```text
build/app/outputs/flutter-apk/app-release.apk
```

APK'yı Android telefona kopyalayıp yükleyebilirsiniz. Android, Play Store dışından yükleme sırasında kullanıcıdan izin isteyebilir.

## GitHub Actions ile APK derleme

1. Bu ZIP'i açın ve içindeki dosyaları bir GitHub deposuna yükleyin.
2. Deponun `Actions` sekmesini açın.
3. `Build Android APK` iş akışını seçin ve `Run workflow` düğmesine basın (veya `main` dalına push yapın).
4. İşlem tamamlanınca çalışmanın altındaki `Artifacts` bölümünden `yesil-iz-ankara-apk` dosyasını indirin.
5. İndirilen ZIP'in içindeki `app-release.apk` dosyasını Android cihaza aktarın.

## Harita ve gizlilik notları

- Harita döşemeleri OpenStreetMap sunucusundan internet üzerinden yüklenir. OpenStreetMap kullanım politikalarına uyulmalı ve uygun atıf korunmalıdır.
- Konum yalnızca kullanıcı GPS düğmesine bastığında alınır; arka planda konum takibi yapılmaz.
- Fotoğraflar uygulamanın özel dosya alanında saklanır.
- Gerçek yayına çıkmadan önce KVKK aydınlatma metni, açık rıza gereklilikleri, fotoğraf güvenliği ve içerik moderasyonu ayrıca tasarlanmalıdır.

## Sürüm bilgisi

MVP 0.1.0 — yarışma prototipi / yerel demo.
