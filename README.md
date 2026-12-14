<div align="center">

# LofyDownloader

**Download anything**

Windows’ta video, müzik ve fotoğraf indir. Bağlantıyı uygulamaya yapıştır veya Chrome’dan tek tıkla gönder.

[**⬇ Windows x64 için indir (.exe)**](https://github.com/lofyist0/LofyDownload-Releases/releases/latest/download/LofyDownload-Setup.exe) · [Sürüm notları](https://github.com/lofyist0/LofyDownload-Releases/releases) · [Sorun bildir](https://github.com/lofyist0/LofyDownload-Releases/issues/new)

</div>

## İlk indirme

1. **LofyDownload-Setup.exe** dosyasını çalıştır. Kurulum, eksik olan yt-dlp, FFmpeg ve Node.js araçlarını onayınla WinGet üzerinden yükler.
2. Başlat menüsünden **LofyDownloader**’ı aç. **Video**, **Audio** veya **Image** sekmesini seç.
3. Bağlantıyı **Paste** ile yapıştır. Kaliteyi veya biçimi seç. Kayıt klasörünü değiştirmek için **Change**’e tıkla.
4. **Download** düğmesine bas. İndirme tamamlandığında **Open folder** ile dosyana ulaş.

| Sekme | Seçenekler |
| --- | --- |
| **Video** | En iyi kalite (**Best**) veya 2160p, 1440p, 1080p, 720p, 480p |
| **Audio** | MP3, WAV, M4A, FLAC, Opus |
| **Image** | Kaynağın sunduğu özgün görsel (**Original**) |

Kullanılabilir kalite ve içerik, kaynağa göre değişir. Yalnızca indirme hakkın olan içerikleri indir.

## Chrome eklentisi

Eklenti Windows kurulumuyla birlikte gelir. Önceki sürümden güncellediysen mevcut eklenti klasörün korunur. Bu durumda `chrome://extensions` sayfasından eklentiyi yenileyebilirsin. Chrome’a bir kez eklemen yeterli.

1. Chrome’da `chrome://extensions` adresini aç ve **Geliştirici modu**’nu etkinleştir.
2. **Paketlenmemiş öğe yükle**’ye tıkla. Klasör seçim penceresinin adres çubuğuna aşağıdaki yolu yapıştır ve klasörü seç.

   ```text
   %LOCALAPPDATA%\Programs\LofyDownloader\Extension
   ```

3. İndirmek istediğin içeriğin bulunduğu sekmede eklentiyi aç. Gerekirse **Scan** ile yeniden tara.
4. Listeden doğru öğeyi seç ve **Send to LofyDownloader**’a tıkla.

**Tema seçimi** için masaüstü uygulamasında ⚙️ **Settings → Themes** bölümünü aç. Klasik mor temayı veya dokuz Hashira temasından birini seçip vurgu rengini ayarlayabilirsin. Eklenti paneli açıldığında aynı görünümü kullanır.

## Güncellemeler

Otomatik güncelleme varsayılan olarak açıktır. Uygulama açılışta GitHub’daki son sürümü kontrol eder. Yeni sürüm varsa güncelleme kaydının imzasını ve kurulum dosyasının SHA-256 değerini doğrular. Aktif indirmeler tamamlanınca güncellemeyi kurup yeniden başlar.

- **Elle kontrol** için ⚙️ **Settings → Updates → Check for updates**’i seç.
- **Chrome eklentisini yenilemek** için güncellemeden sonra `chrome://extensions` sayfasında LofyDownloader kartındaki yenile simgesine tıkla.

## Sık sorulanlar

**Releases sayfasında hangi dosyayı indirmeliyim?**  
Windows kurulumu için yalnızca [LofyDownload-Setup.exe](https://github.com/lofyist0/LofyDownload-Releases/releases/latest/download/LofyDownload-Setup.exe) yeterli. Uygulama `lofy.json` dosyasını güncelleme kontrolü için kendisi okur. GitHub’ın oluşturduğu **Source code** arşivlerinde kurulum dosyası bulunmaz.

**Kurulum WinGet’i bulamıyor. Ne yapmalıyım?**  
Microsoft Store’dan **Uygulama Yükleyicisi (App Installer)** uygulamasını yükle veya güncelle. Ardından kurulumu yeniden çalıştır.

**Eklenti yanlış videoyu gösteriyor. Ne yapmalıyım?**  
İstediğin videoyu oynatıp **Scan**’e tıkla. Sorun devam ederse videonun paylaşım bağlantısını doğrudan masaüstü uygulamasına yapıştır.
