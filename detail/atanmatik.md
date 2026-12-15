# Atanmatik
- **App adı:** Atanmatik: KPSS Soru Çözümü
- **App size:** 32 MB (iOS)
- **App url:** [App Store](https://apps.apple.com/app/id6773512524)
- **Developer:** [atanmatik.com](https://atanmatik.com)
- **Platform:** Flutter (iOS / Android), backend Laravel / Filament
> KPSS adayları için yapay zekâ destekli soru çözme, flashcard ve tekrar uygulaması. Ders ve konu bazlı sorular, özetler, istatistikler ve token tabanlı kullanım var.
## Genel Görüş
- Native push ve swipe-back çalışıyor; navigasyon doğal hissettiriyor.
- Önerilen çalışma, günün denemesi, özet okuma, görev ekleme ve istatistik grafikleri ihtiyacı doğrudan karşılıyor.
- Özetlerde markdown düzgün render ediliyor; token ve günlük 5 token mantığı oyunlaştırmayı güzel kurmuş.
- Ekranlar son kullanıcıya uygun, sıkmadan kullanılabiliyor.
- İlk açılışta giriş zorunlu. Önce kısa bir tutorial ile flashcard ve soru akışını göstermek, girişi sonra istemek dönüşümü artırır.
- Yapay zekâ üretimi hata verdiğinde token harcanmış görünüyor; hata durumunda iade edilmesi güven verir.
- Program eklerken backend'den gelen hata kullanıcıya ham haliyle yansıyor; arayüzde anlamlı bir mesaja çevir.
## Teknik Görüş
- Onboarding'de karanlık modda renkler ve görseller birbirine karışıyor; "tek ekranda" bölümü anlaşılmıyor.
- Alttaki ana buton scroll'la kayıyor; sabit (sticky) olmalı. Floating buton arkasındaki gölge de fazla sert.
- Özette metin seçme, highlight ve not alma yok; uzun özetlere de bir içindekiler listesi iyi olur. Soruyu favorilemek de eksik.
