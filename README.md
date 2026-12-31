# Palandöken — 3D Winter Survival

Doğu Anadolu / Erzurum atmosferinde geçen, tek dosyalı (`index.html`) **3D kış hayatta kalma ve hikâye oyunu** (Three.js + Web Audio API).

## Özellikler
- **25000×25000 açık dünya:** Karlı vadi, ladin ve huş ormanları, donmuş göl, elektrik direkleri, `Köy Evi` ve yanında akan **`Köy Çeşmesi`** ile haritaya yayılmış **17 yapı**.
- **15 Bölümlü Bağlantılı Hikâye Modu (`Öğretmenin Emaneti` → `Şafaktaki Işık`):** Her kulübenin çekmecesindeki parşömen mektup yeni bölümü açar; 25 parlayan göktaşı (32 km rota), uzun vadi geçişleri, kamp kurma, işaret atışları ve altın şafak final ekranı.
- **Gerçekçi hayatta kalma sistemleri:** Hava durumuna göre değişen vücut ısısı (sakin hava, hafif/yoğun kar, **Tipi** uyarısı), koşuyla düşen/yürüyünce dolan enerji, açlık, susuzluk, sobalar (kibrit/çakmakla yakma), **6 saat / 25 saniye** karanlık uyku ekranı.
- **Üretim & kamp:** `2 Odun + Kibrit/Çakmak` ile kamp ateşi, `3 Odun + 1 Kumaş` ile uyunabilir 3D kış çadırı.
- **Gelişmiş köy iç mekânları:** `512×640` dokulu eski çiçekli duvar halıları, şark köşesi/sedir, `LatheGeometry` gaz lambaları ve büyük evlerde oda bölmeleri.
- **Mobil yatay optimizasyon:** Kalıcı yatay mod desteği, tam ekran yakınlaştırılabilir harita, sıfır gecikmeli hotbar, balta ile ağaç kesme, dürbünlü tüfek ve mesafeye göre gizleme (culling).


## Yeni Eklenen Özellikler & Yan Hikâye Görevleri
- **Kurt Yapay Zekâsı (5 adet 3D kurt):** Gece/tipide sarı gözleri parlayan, uluma/hırıltı sesli kurt sürüleri; ateş ve silah sesinden kaçarlar.
- **Islaklık & Kuruma Barı:** Yoğun kar, tipi ve donmuş göl buzunda ıslaklık artar ve üşümeyi hızlandırır; soba/kamp ateşi yanında hızla kurursunuz.
- **Telsiz & Trafo Direği Onarımı (`16, -24`):** Onarılınca ışık yeşile döner, Murat Hoca'nın mesajı çalar ve erzak ödülü verir.
- **8 Yan Hikâye Görevi (`🎯 Yan Görevler: 0/8`):**
  1. Tipide Kayıp Öğrencinin Çantası (`-48, -36`)
  2. Donmuş Gölün Altındaki Sandık (`46, 36`)
  3. Donmuş Eski Çeşme (`-20, -2`)
  4. Gece Nöbeti / 60 sn Kurt Sürüsü Savunması (`6, -12`)
  5. Yaralı Dağcı Kemal & Gizli Erzak Zulası (`28, -8`)
  6. Eski Çığın Kapattığı Geçit (`-4.2 ile 1.4, -38`)
  7. Murat Hoca'nın Fotoğraf ve Günlük Sayfaları (5 nokta)
  8. Terk Edilmiş Meteoroloji İstasyonu & Canlı Hava Tahmini (`40, -26`)
- **Atmosfer:** Soğukta ağızdan çıkan nefes buharı ve berrak gecelerde kuzey gökyüzünde kutup ışığı (aurora).

## GitHub Pages ile Yayınlama
1. Bu ZIP içeriğini GitHub deponuzun ana dizinine yükleyin (`index.html`, `README.md`, `LICENSE`, `.gitignore`).
2. **Settings → Pages** bölümüne girin.
3. **Branch** olarak `main` (veya `master`) ve klasör olarak `/ (root)` seçip kaydedin.
4. Birkaç dakika içinde oyununuz doğrudan tarayıcıda ve mobilde açılır.

## Kontroller
- **Mobil:** Sol joystick hareket, sağ dokunmatik kamera, koşma/zıplama, silah seçildiğinde dürbün ve ateş ikonları.
- **Klavye:** `WASD` hareket, `Shift` koşma, `Space` zıplama, `C` eğilme, `E` etkileşim, `I` çanta, `K` üretim.
