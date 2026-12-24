# Hayvan Çiftliği

Link: https://remanium.github.io/proje/
Hazırlayan: [24yöbi1017 Yağız Mert Çoşar]

## Fikir
*Hayvan Çiftliği* kitabından esinlenen, tarayıcıda çalışan **first-person 3D** bir karar, ikna ve meydan savaşı oyunudur. Oyuncu **Boxer** olarak iki taraf arasında seçim yapar (**Domuzlar** veya **Çiftçiler**), süre dolana kadar çiftlikteki hayvanları ikna etmeye çalışır ve ardından kendi safındaki orduyla meydan savaşına girer. Hangi taraf kazanırsa kazansın gerçek kazanan ana karakter (Boxer) değildir.

## İmza etkileşimi
- **Çift taraflı ters köşe finaller:**
  - **Domuzlar kazanırsa:** Giyotin sahnesinde Napoleon *"Burada bize karşı savaşıp savaşmadığınızın bir önemi yok, biz hepimiz eşitiz. Herkes eşit muamele görücek... gerçek hainler hariç."* der; ardından siyah ekranda giyotin sesi (`sfx-guillotine.mp3`) çalar. Sonra yeni dönem konuşması yapılır ve herkes dağılınca domuzlar aralarında kanunlar ve *"Her hayvan eşittir, ama bazıları diğerlerinden daha eşittir."* sözü üzerine şiddetle tartışmaya başlar.
  - **Çiftçiler kazanırsa:** *"Savaştan 2 saat sonra..."* ara ekranının ardından tüm hayvanlar ahıra kilitlenir. Bay Jones, Boxer çiftçiler safında kazandıysa teşekkür eder, domuzlar safında kaybettiyse *"yüz karasısın"* der. Ardından siyah ekranda Bay ve Bayan Jones'un yemleri yarıya indirme konuşması gelir.
- **Bölge bazlı ikna ve eşya toplama sistemi:** Hayvanlar kişiliklerine göre **Sert konuş**, **Orta şeker konuş** veya **Çok yumuşak konuş** üslubunu ister. Bazıları ek eşya da ister: köpekler (**Bluebell, Jessie, Pincher**) sert konuşma + **1 kemik** (*kemiksiz %50 şans*), eşek (**Benjamin**) orta şeker + rastgele konumdaki **1 havuç**, atlar (**Clover, Mollie**) yumuşak konuşma + elma ağacından **1 elma**, keçi (**Muriel**) ve kuzgun (**Moses**) ise **sadece söz**.
- **Taraf seçimi ve düşünce balonu:** Oyuna girildiğinde ekran ikiye bölünür (sol kırmızı Domuzlar, sağ yeşil Çiftçiler); fare hangi tarafa giderse 3D kamera o yöne döner ve sol tıkla seçim yapılır. Boxer'ın düşünce balonu kapanana kadar hazırlık süresi başlamaz.

## Görsel dil
- **Tarz ve neden bu tarz:** Sıcak ama hafif kirli, yaşanmışlık hissi veren **pastoral çiftlik** havası ve koyu mürekkep çizgili **yarı-gerçekçi yağlıboya/illüstrasyon** tarzı kullanılmıştır. [Çiftlik temasıyla uyum göstermesi için bu tarz kirli ve pastoral bir tasarım seçtim.]
- **Renkler ve yazı tipleri:**
  - Sıcak toprak / saman sarısı: `#C89B54`, `#8B6A42`
  - Ahır kırmızısı (soluk): `#8C3B32`
  - Çamurlu yeşil / otlak: `#5A6643`
  - Kirli krem / parşömen (UI): `#E8DEC8`
  - Koyu kömür / gölge: `#26211B`
  - Kodda kullanılan yazı tipleri (sistem fontları): `Book Antiqua`, `Palatino Linotype`, `Georgia`, `Bahnschrift`, `Franklin Gothic Medium`, `Arial Narrow`, `Consolas`, `monospace`.
- **Görsellerimi nasıl ürettim:** `PROJE.md` planına göre görseller **Google Flow** ile `Pigs_and_farmers_at_dusk.jpeg` ve `Farm_animals_inside_barn_18b471e3.jpg` referans alınarak üretilmiştir (`difficulty-board.jpg` zorluk seçimi panosu ise Antigravity'nin `image-generator` aracıyla üretilmiştir).
  - Stil cümlem: [koyu mürekkep taramalı, yarı-gerçekçi yağlıboya dokulu, toprak tonlarında ve hafif kirli pastoral çiftlik tarzı]
  - Örnek bir prompt (`PROJE.md`'den):
    > *Wide 16:9 visual novel background illustration matching the exact wooden barn architecture, cross-hatched dark ink linework, warm amber lantern light, and gritty painterly style of Farm_animals_inside_barn_18b471e3.jpg. Empty weathered wooden barn interior with heavy timber rafters, slatted stalls, golden hay bales, scattered straw on dirt floor, and a single glowing oil lantern resting on a wooden crate casting soft warm shadows. No characters or animals. Left-center area open for a standing character facing the camera; right side darker and slightly calmer/uncluttered for an overlaid dialogue panel; top-left corner clean for a small mood icon. Rich amber, umber and muted barn wood tones, no text, no UI boxes.*

## Teknolojiler ve kütüphaneler
- **Three.js (`three` `^0.174.0`):** First-person 3D çiftlik avlusunu, içine girilebilen ahırı, elma ağacını, 3D hayvan/çiftçi modellerini, aydınlatmayı ve meydan savaşı mekaniklerini tarayıcıda çalıştırır.
- **Vite (`vite` `^6.3.0`):** Yerel geliştirme sunucusunu sağlar ve GitHub Pages'e yüklenecek göreli yollu (`base: './'`) `dist/` derlemesini üretir.
- **Tailwind CSS (`tailwindcss` `^4.1.0`, `@tailwindcss/vite` `^4.1.0`):** Başlangıç ekranı, not defteri sıralaması, diyalog ekranları, düşünce balonları ve HUD yerleşimini oluşturur.
- **Tarayıcı API'leri (ek paket yok):**
  - **WebGL:** Başlangıç ekranında binaları ve zemini sabit tutup yalnızca karakterleri hafifçe büyütüp küçülten ve renk/vinyet uygulayan shader katmanı (`src/startScreenFx.js`).
  - **Web Audio API:** Başlangıç çöl ambiyansı, giriş ara sahnesi ritmi, final müziği, konuşma "beep" efekti ve ses filtreleri (`src/audio.js`).
  - **localStorage:** Çiftlik Kayıtları (Başarı Sıralaması) skorlarını tarayıcıda saklar (`src/leaderboard.js`).

### Proje dosyaları
- `index.html`: Ana sayfa ve tüm ekran/arayüz katmanları.
- `vite.config.js`: Vite ve Tailwind CSS eklenti ayarları (`base: './'`).
- `src/main.js`: Ekran geçişleri, oyun döngüsü, taraf seçimi ve HUD bağlantıları.
- `src/config.js`: Renk paleti, zorluk ayarları, güç sıralaması, bölge arka planları ve hayvan diyalog verileri.
- `src/farmyard.js`: 3D çiftlik avlusu, girilebilen ahır, çiftlik evi, kulübeler, kuş yuvası ve elma ağacı.
- `src/units.js`: Domuz, at, eşek, keçi, köpek, kuzgun ve çiftçi 3D modelleri ile can çubukları.
- `src/player.js`: First-person Boxer kontrolü (`WASD`, fare, sol tık çifte) ve ölüm sonrası serbest izleme kamerası.
- `src/battle.js`: Meydan savaşı yapay zekâsı, hasar, geri savurma ve zafer kontrolü.
- `src/persuasion.js`: Geri sayım, toplanabilir eşyalar (kemik, havuç, elma), bölge bazlı konuşma ekranı ve göz simgeli ipucu.
- `src/cutscene.js`: Giriş ve çift taraflı final görsel roman / siyah ekran ara sahne oynatıcısı.
- `src/leaderboard.js`: `localStorage` tabanlı sıralama kaydı, listeleme ve silgi ile temizleme.
- `src/audio.js`: Müzikler, hayvan ses efektleri, diyalog sesleri ve ses seviyesi kontrolü.
- `src/startScreenFx.js`: Başlangıç ekranı WebGL arka plan efektleri.
- `src/style.css`: Tailwind içe aktarımı ve özel arayüz stilleri.
- `public/assets/`: 25 adet `.jpg` görsel ve 8 adet `.mp3` ses dosyası (`american-venom.mp3`, `horse-voice.mp3`, `pig-grunt.mp3`, `sfx-dog.mp3`, `sfx-donkey.mp3`, `sfx-guillotine.mp3`, `sfx-raven.mp3`, `sfx-sheep.mp3`).

## Yapay zekâ ile nasıl çalıştım
- **Kullandığım araçlar:** [Google Antigravity, Google Flow]
- **En çok işe yarayan üç prompt:**
  1. [First-person Boxer, pastoral renkler, domuz toslaması / at çiftesi / çiftçi tırpanı.]
  2. [Girilebilen ahır, elma ağacı, kemik/havuç/elma mekaniği, bölge bazlı arka planlar ve göz simgeli ruh hali ipucu.]
  3. [Domuzlar zaferi giyotin idam sahnesi + siyah ekranda giyotin sesi; çiftçiler zaferi "Savaştan 2 saat sonra..." + ahırda kilitli sahne ve siyah ekranda Bay/Bayan Jones konuşması.]
- **Ajanın yanlış yaptığı ve benim düzelttiğim bir şey:** [Sayfa yenilenirken stilsiz HTML parlaması (FOUC) çıkıyordu, gizli açılış + yumuşak geçiş eklettim.]
- **İlk hâlden son hâle yaptığım en önemli tasarım değişikliği ve nedeni:** [İlk planda ara sahneler 6–8 saniyelik tam akış video olacaktı; Türkçe metinlerin okunması ve kontrolün oyuncuda kalması için görsel roman tarzı statik kareler + düşünce balonu / siyah ekran diyaloglarına çevirdim. Bunun nedeni de sahneleri daha vurucu yapma isteğimdi.]
- **Yapay zekânın önerdiği ama kabul etmediğim bir şey ve nedeni:** [Domuzlar zaferi sahnesine eklenen dinamik kazanan-taraf portre sırası sahnenin sinematik bütünlüğünü bozduğu için kaldırıldı; yerine giyotin idam sahnesi konuldu. Bunun sebebi de daha sinematik durmasını istememdi. ]

## Zorluklar ve öğrendiklerim
[Süre yönetimi ve promt verirken istediğim şeyleri net şekilde ifade etmeye çalışmak yaşadığım zorluklardı. Öğrendiğim en önemli şey oyun yapmanın çokta basit olmamasıydı. Daha yaratıcı olmam gerektiğini de öğrendim ayrıca bunun yanında.]

## Kaynaklar ve lisanslar
- **Yazı tipleri:** Sistem fontları kullanıldı (`Book Antiqua`, `Palatino Linotype`, `Georgia`, `Bahnschrift`, `Franklin Gothic Medium`, `Arial Narrow`, `Consolas`).
- **İkonlar:** Göz simgesi satır içi SVG olarak kodlandı; kapatma (`×`) ve müzik (`♪`) için düz metin karakterleri kullanıldı.
- **3B modeller:** Three.js ile kod içinde prosedürel olarak oluşturuldu (dış 3D model dosyası kullanılmadı).
- **Görseller (`public/assets/*.jpg`):** `PROJE.md`'ye göre Google Flow ile ve zorluk panosu (`difficulty-board.jpg`) AI görsel üretici ile üretildi. Tüm görseller bu proje için Google Flow ve Antigravity görsel üretici ile özel olarak üretilmiştir; dış stok görsel kullanılmamıştır. Ticari olmayan eğitim/ders projesi kapsamında kullanılmaktadır.
- **Sesler ve müzikler (`public/assets/*.mp3`):**
  - `american-venom.mp3`: Red Dead Redemption 2 oyun müziğidir (Rockstar Games / Take-Two Interactive telif hakkına sahiptir). Yalnızca ticari olmayan eğitim/ders sunumu amaçlı kullanılmıştır.
  - `pig-grunt.mp3`, `horse-voice.mp3`, `sfx-dog.mp3`, `sfx-donkey.mp3`, `sfx-raven.mp3`, `sfx-sheep.mp3`: YouTube üzerinden indirilen ücretsiz ses efektleridir (ProSounds, bhaiya choudhary2635, HD Sound Effects vb. kanallar). Yalnızca ticari olmayan eğitim/ders projesi amaçlı kullanılmıştır.
  - Diğer efektler ve sentez müzikler: Web Audio API ile `src/audio.js` içinde kodla üretildi.

