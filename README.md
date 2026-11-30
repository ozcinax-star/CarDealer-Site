# Oto Galeri Simülasyonu - indirme sitesi

Düz statik site (sunucu kodu, build, framework yok).

## Dosyalar
- `index.html` - tek sayfa (CSS/JS içinde)
- `assets/icon.png`, `assets/banner.png`

## Oyunu güncelleme
1. GitHub'da `ozcinax-star/CarDealer-Site` deposunda yeni bir **Release** oluşturun.
2. Dosya adlarını aynen kullanarak yükleyin: `CarDealer-Windows.zip` ve `CarDealer-Android.apk`.
   Sitedeki linkler `releases/latest/download/...` olduğu için otomatik olarak en son sürümü indirir.
3. Sürüm numarası değiştiyse `index.html` içinde "Test sürümü 0.9" (ve EN sözlükteki `ver`) metnini güncelleyin.

## Yayınlama (Hostinger)
Bu klasörün içeriğini (`index.html` ve `assets/`) Hostinger `public_html` klasörüne yükleyin.
