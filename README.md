[README.md](https://github.com/user-attachments/files/35871220/README.md)
# EcoBot-01 | Proje Tanıtım Web Sayfası

Güneş enerjili otonom çöp ve izmarit toplayan robot projesini tanıtan, tek dosyalık bir web sayfasıdır.
Proje raporuna dayanır; simülasyon, tanıtım videosu özeti ve 3 soruluk bir quiz içerir.

## Hızlı Başlangıç

1. `ecobot01_proje_tanitim.html` dosyasını çift tıklayarak modern bir tarayıcıda (Chrome, Edge, Firefox, Safari) açın.
2. Kurulum, internet bağlantısı veya sunucu gerekmez.

## Özellikler

| Bölüm | Açıklama |
|---|---|
| Proje özeti | Rapordaki temel rakamlar: 500 L su kirliliği, 10–15 yıl çözünme süresi, %90 önleme hedefi, 20 W güneş paneli |
| Çevresel etki | Önce/sonra görseli ve atık türleri karşılaştırma tablosu |
| Mimari ve mekanik | Sistem şeması, genel mimari infografiği, Terra-Bot iç yapı çizimi, robot fotoğrafı |
| Canlı saha simülasyonu | Tıklayarak atık bırakılır; robot en yakın atığı toplar. Hazne %90 dolunca durur, "Hazneyi boşalt" düğmesi beklenir |
| Tanıtım videosu | 6 sahneli, 1 dakikalık, altyazılı görsel gösteri (oynat/duraklat, ilerleme çubuğuna tıklayıp atlama) |
| Quiz | Rapora dayalı 3 çoktan seçmeli soru, anında geri bildirim ve puan |
| İndirmeler | Rapor (.docx) ve iki orijinal demo (.html) sayfaya gömülüdür |

## Teknik Bilgiler

- **Teknolojiler:** HTML, CSS, saf (vanilla) JavaScript. Simülasyon için `<canvas>` kullanılır.
- **Harici kütüphane yok:** Tailwind, Three.js, MediaPipe vb. kullanılmaz; CDN veya web fontu çağrısı yoktur.
- **Kişisel veri yok:** Kamera, mikrofon, konum, form, çerez, `localStorage` kullanılmaz. Quiz sonuçları kaydedilmez.
- **Tek dosya:** Görseller ve ekler base64 olarak dosyanın içine gömülüdür (yaklaşık 2,8 MB).
- **Tema:** Tarayıcının açık/koyu tema ayarına uyum sağlar. Mobil uyumludur.

## Simülasyon Kullanımı

- **Sahaya tıkla:** Tıklanan yere rastgele atık (izmarit, plastik kapak, kağıt) bırakır.
- **+10 rastgele atık:** Sahaya 10 atık ekler.
- **Hazneyi boşalt:** Hazne %90 dolduğunda robotu yeniden çalıştırır.
- **Sıfırla:** Simülasyonu başa alır.
- Her toplanan izmarit için korunan su 500 L artar (rapordaki varsayım).

## Kullanılan Proje Dosyaları

| Dosya | Sayfadaki kullanımı |
|---|---|
| `Otonom_Çöp_ve_İzmarit_Toplayan_Robot_Proje_Raporu.docx` | Tüm metin içeriği ve quiz soruları; indirme bağlantısı |
| `Gemini_Generated_Image_kntldnkntldnkntl.jpg` | Açılış görseli ve mekanik bölümü (robot parkta) |
| `Gemini_Generated_Image_kntldnkntldnkntl__1_.jpg` | Terra-Bot iç yapı çizimi |
| `Gemini_Generated_Image_kntldnkntldnkntl__2_.jpg` | Sistem mimarisi şeması |
| `Gemini_Generated_Image_kntldnkntldnkntl__3_.jpg` | Önce/sonra çevresel etki görseli |
| `Autonomous_Waste_Sorting_Robot_Architecture.png` | Genel mimari infografiği |
| `otonom_p_ve_i_zmarit_toplama_robotu_mediapipe_sim_lasyonu__1_.html` | Simülasyon bölümüne esin kaynağı; indirme bağlantısı |
| `ecobot_01_3d_sinematik_proje_tan_t_m_videosu.html` | Tanıtım videosu bölümünün altyazı metinleri; indirme bağlantısı |

## Notlar

- İki orijinal demo (MediaPipe simülasyonu ve 3D video) Tailwind, Three.js, Tone.js ve MediaPipe'ı internetten yükler; MediaPipe ayrıca kamera izni ister. Bu nedenle sayfada çalıştırılmaz. Yerine kamerasız, kütüphanesiz sürümleri yazılmıştır. Orijinalleri indirip ayrı olarak açabilirsiniz.
- Büyük görseller dosya boyutunu küçültmek için JPEG olarak yeniden sıkıştırılmıştır.
- Sayfadaki indirme bağlantıları dosyayı doğrudan tarayıcıdan açtığınızda çalışır.
