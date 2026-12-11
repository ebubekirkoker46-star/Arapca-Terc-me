# Arapça Tercüman – Android projesi

Bu proje, gönderdiğiniz `tercuman-pwa.zip` içindeki mevcut arayüz ve tercüme akışı korunarak Android WebView uygulamasına sarılmıştır.

## APK oluşturma
1. Android Studio'yu kurun.
2. Bu klasörü Android Studio ile **Open** diyerek açın.
3. Gradle senkronizasyonunun tamamlanmasını bekleyin. Android SDK Platform 35 ve Android SDK Build-Tools kurulu olmalıdır.
4. Menüden **Build > Build Bundle(s) / APK(s) > Build APK(s)** seçin.
5. APK genellikle `app/build/outputs/apk/debug/app-debug.apk` konumunda oluşur.

## Kullanım
- Uygulamayı açın.
- Anthropic API anahtarınızı ayarlar alanına girip kaydedin.
- Arapça metni yapıştırıp **Çevir** düğmesine basın.
- İlk kullanım ve çeviri istekleri için internet gerekir.

## Önemli güvenlik notu
Mevcut web altyapısındaki gibi API anahtarı cihazın yerel depolamasında tutulur ve istek doğrudan Anthropic'e gönderilir. Bu yöntem kişisel kullanım içindir; APK dağıtıldığında anahtar güvenli bir sunucu sırrı sayılmaz. Uygulamayı başkalarına dağıtacaksanız API anahtarını bir sunucu üzerinden yönetmek daha güvenlidir.

## Gereksinimler
- Android Studio (Giraffe veya daha yeni)
- JDK 17 veya 21
- Android SDK Platform 35

## GitHub üzerinden telefondan APK derleme
1. Bu ZIP'i telefona indirip arşivden çıkarın.
2. GitHub'da yeni, boş bir repository oluşturun (README ve .gitignore eklemeyin).
3. Repository ana sayfasında **Add file > Upload files** seçin.
4. ZIP'ten çıkardığınız klasörün içindeki tüm dosya ve klasörleri yükleyin. `.github` gizli klasörünü de yükleyin.
5. **Commit changes** ile `main` dalına kaydedin.
6. Repository'de **Actions** sekmesine girin. **Android APK** iş akışını açın.
7. İlk otomatik derleme bitince ilgili çalıştırmayı açın. **Artifacts** bölümündeki `ArapcaTercuman-debug-apk` dosyasını indirin.
8. İndirilen ZIP'i açın; içindeki `app-debug.apk` dosyasını Android'e kurun.

Not: Bu, test amaçlı imzasız olmayan debug APK'dır (Android debug anahtarıyla imzalanır). Google Play yayını için ayrıca release imzası gerekir.
