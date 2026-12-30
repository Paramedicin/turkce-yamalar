# Türkçe Yamalar — by Kai

PC oyunları için hazırladığım ücretsiz topluluk Türkçe yamalarının kalıcı indirme deposu.

Tüm kurulum paketleri [Releases](https://github.com/Paramedicin/turkce-yamalar/releases) sekmesinde yer alır. Dosyalar kalıcıdır; Google Drive veya MediaFire gibi yanlış virüs uyarılarıyla silinmez.

## Yamalar

| Oyun | Sürüm | Uyumluluk | İndirme |
| --- | --- | --- | --- |
| **Starsector** | `v2.8` | PC (0.98.5a-RC10+ · Sıfır EXE / Java 17) | [Release v2.8](https://github.com/Paramedicin/turkce-yamalar/releases/tag/starsector-v2.8) |
| **Mato Anomalies (+ Digital Shadows DLC)** | `v1.4` | Steam / Epic / GOG / RUNE | [Release v1.4](https://github.com/Paramedicin/turkce-yamalar/releases/tag/mato-anomalies-v1.4) |
| **Hero's Adventure: Road to Passion (+ DLC1)** | `v1.1` | Steam / GOG / Epic | [Release v1.1](https://github.com/Paramedicin/turkce-yamalar/releases/tag/heros-adventure-v1.1) |
| **ReStory: Chill Electronics Repairs** | `v1.1` | PC (Steam / diğer) | [Release v1.1](https://github.com/Paramedicin/turkce-yamalar/releases/tag/restory-v1.1) |
| **Pipistrello and the Cursed Yoyo** | `v1.1` | Steam / Epic / GOG / Xbox / Heroic / Portable (Oyun v2.1) | [Release v1.1](https://github.com/Paramedicin/turkce-yamalar/releases/tag/pipistrello-v1.1) |

## Kurulum & Kaldırma

1. İlgili oyunun **Release** sayfasından `.zip` dosyasını indirip bir klasöre çıkarın (kurulum dosyası ve varsa `.dat` dosyası aynı klasörde kalmalı).
2. Kurulum aracını çalıştırın — **Starsector** paketinde `.exe` yoktur, **`Yamayi_Kur.bat`** dosyasına çift tıklayın (oyunun kendi Java 17'sini kullanır, VirusTotal `0/64` temiz). Diğer oyunlarda `.exe` kurulum aracını açıp oyun klasörünü seçerek **Yamayı Kur** butonuna tıklayın.
3. Kaldırmak için kurulum aracını tekrar açıp **Yamayı Kaldır** / **Orijinale Dön** butonuna tıklayın; orijinal dosyalar yedekten geri yüklenir.

<a id="guvenlik-virustotal"></a>
## Güvenlik, VirusTotal ve Yanlış Pozitif (False Positive) Açıklaması

### Neden VirusTotal'da yanlış uyarı (False Positive) çıkabiliyor?

- **Dijital kod imzalama sertifikası olmaması:** Bu yamalar tamamen ücretsiz topluluk projeleridir; yıllık ücretli ticari bir kod imzalama (OV/EV) sertifikası taşımazlar. Küçük ve agresif antivirüs motorları ile Windows SmartScreen, yeni ve imzasız `.exe` dosyalarını otomatik olarak `Generic`, `Malware.AI`, `Heur`, `Suspicious`, `Unsafe`, `Win64:Evo-gen` gibi genel etiketlerle işaretleyebilir.
- **Sezgisel / yapay zekâ (heuristic/ML) davranışı:** Kurulum aracının oyun klasöründe dosya okuyup değiştirmesi, yedek alması ve Steam/GOG kurulum yolunu kayıt defterinden salt okunur araması bazı makine öğrenmesi modellerini yanlış tetikleyebilir.
- **Dosya entropisi ve paket mimarisi:** Eski tek-dosya `.exe` paketlerinde çeviri verisi doğrudan `.exe` içine gömüldüğü için dosya entropisi yükselebiliyordu. Güncel standartta bu riski en aza indirmek için düşük entropili küçük bir x64 `.exe` + harici `.dat` veri dosyası + `OKU_BENI.txt` tek `.zip` içinde paketlenmektedir.

### VirusTotal sonucu nasıl okunmalı?

- 70'ten fazla motor içinde yalnızca birkaç küçük veya sezgisel motorun `Generic` / `AI` / `Heur` / `Suspicious` türünde genel uyarı vermesi, buna karşılık **Microsoft Defender, Kaspersky, Bitdefender, ESET, Malwarebytes** gibi ana motorların temiz çıkması klasik bir **yanlış pozitif (false positive)** tablosudur.
- Yayın öncesinde tüm paketler **Windows Defender** ile taranır (`0` tehdit) ve her Release sayfasında resmi **SHA-256** özetleri paylaşılır.

### Kurulum araçlarımız teknik olarak ne yapar / ne yapmaz?

- **%100 Çevrimdışı:** İnternete bağlanmaz, telemetri veya veri göndermez, arka planda hiçbir dosya indirmez.
- **Sisteme müdahale etmez:** Windows başlangıcına eklenmez, servis kurmaz; kayıt defterini yalnızca Steam/GOG oyun klasörünü bulmak için **salt okunur** okur.
- **Korumalı oyun dosyalarına dokunmaz:** `*.exe`, `*.dll`, `.rne`, `steam_api*`, `steam_emu.ini` dosyaları değiştirilmez (Starsector'da çekirdek `.jar` dosyalarına bile diskte dokunulmaz).
- **Gizleme (obfuscation) veya paketleyici (UPX) yok:** Standart Windows `.NET Framework 4.x` (`csc.exe /platform:x64`) ile derlenir; **ILSpy** veya **dnSpy** ile kurulum `.exe` dosyasının kaynak kodu doğrudan açılıp incelenebilir.
- **Yedekli ve dışa aktarılabilir:** Değiştirilen tüm dosyalar oyun klasöründeki `_TR_Yedek` içine SHA-256 doğrulamalı olarak yedeklenir ve tek tıkla orijinal hâline döndürülür. Güncel kurulumlarda **Dışa Aktar** seçeneği ile içerik kurulum yapmadan da incelenebilir.

### SHA-256 Doğrulama (PowerShell)

İndirdiğiniz paketin Release sayfasındaki özetle birebir eşleştiğini doğrulamak için PowerShell'de şu komutu çalıştırabilirsiniz:

```powershell
Get-FileHash ".\<dosya-adi>.zip" -Algorithm SHA256
```

İyi oyunlar! — **by Kai**
