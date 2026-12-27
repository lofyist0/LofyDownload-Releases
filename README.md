<div align="center">

# LofyDownloader

**Download anything**

Windows’ta video, müzik ve fotoğraf indir. Bağlantıyı uygulamaya yapıştır veya Chrome / Firefox’tan tek tıkla gönder.

[**⬇ Windows x64 için indir (.exe)**](https://github.com/lofyist0/LofyDownload-Releases/releases/latest/download/LofyDownload-Setup.exe) · [Sürüm notları](https://github.com/lofyist0/LofyDownload-Releases/releases) · [Sorun bildir](https://github.com/lofyist0/LofyDownload-Releases/issues/new)

</div>

## v3.4.0 Yenilikler
- **9 Animasyonlu Hashira Efekti:** Her Hashira temasına özel canlı ekran parçacık efektleri (Giyu yağmur & su halkaları, Rengoku alev & köz, Shinobu kelebekler, Tengen ses dalgaları & yıldız ışımaları, Mitsuri sakura & kalpler, Muichiro sis, Gyomei taş parçaları & altın toz, Sanemi rüzgâr & yapraklar, Obanai kıvrılan yılan enerjisi).
- **7 ColorHunt Koyu Tema:** Deep Ocean, Sunset Retro, Emerald Forest, Crimson Rose, Midnight Indigo, Cyberpunk Neon ve Warm Espresso.
- **Sekmeli Eklenti Popup Arayüzü:** **Video**, **Audio** ve **Image** sekmeleri birbirinden kesin olarak ayrıldı; her sekmede öğe sayısı rozeti ve görsel sekmesinde küçük önizlemeler bulunur.
- **Yeni Sade Logo:** Minimalist **Midnight Violet** uygulama ve eklenti simgesi.
- **Firefox Desteği:** Chrome/Chromium/Edge/Brave yanında **Firefox** Native Messaging ve MV3 eklentisi (`Extension-Firefox` + `LofyDownloader-Firefox.xpi`) eklendi.

## İlk indirme

1. **LofyDownload-Setup.exe** dosyasını çalıştır.
2. Eksik olan `yt-dlp`, `FFmpeg` ve `Deno` araçlarını kurmak için uygulama klasöründeki **Setup-Tools.cmd** dosyasını çalıştır (WinGet kullanır).
3. Başlat menüsünden **LofyDownloader**’ı aç. **Video**, **Audio** veya **Image** sekmesini seçip bağlantıyı yapıştır ve **Download** düğmesine bas.

## Tarayıcı eklentisi

Kurulum klasörü:
```text
%LOCALAPPDATA%\Programs\LofyDownloader
```

- **Chrome / Chromium / Edge / Brave:** `chrome://extensions` → **Geliştirici modu** → **Paketlenmemiş öğe yükle** → `Extension` klasörünü seç.
- **Firefox (geçici test):** `about:debugging#/runtime/this-firefox` → **Geçici Eklenti Yükle…** → `Extension-Firefox\manifest.json` dosyasını seç.
- **Firefox Developer Edition (kalıcı):** `LofyDownloader-Firefox.xpi` dosyasını yükle (`xpinstall.signatures.required = false`).

## Güncellemeler

Otomatik güncelleme varsayılan olarak açıktır. Uygulama açılışta GitHub’daki son sürümü kontrol eder, `lofy.json` RSA-SHA256 imzasını ve kurulum dosyasının SHA-256 değerini doğrular, aktif indirmeler tamamlanınca güncellemeyi kurup yeniden başlar.
