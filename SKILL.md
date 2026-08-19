---
name: maskot-logo
description: >-
  Generate highly simplified, personified IP mascot logos — flat-first geometry,
  rounded heavy forms, exactly two purposeful IP colors over one solid background,
  and ultra-light neo-skeuomorphic modeling. Use when turning an animal, creature,
  robot, ghost, plant, or object into a minimal square logo / app-icon. Türkçe:
  sevimli bir maskotu, App Icon boyutunda bile net kalan sade bir ürün logosuna
  sıkıştırır.
license: MIT
---

# Maskot Logo · IP-as-Logo

> **TR —** Amaç: sevimli bir maskotu, **32×32 px**'te bile tanınan zarif bir ürün
> logosuna sıkıştırmak. Karakter illüstrasyonu **değil**, sembol üretiyoruz.
>
> **EN —** Goal: compress a cute mascot into an elegant product logo that stays
> recognizable even at **32×32 px**. You are producing a *symbol*, not a character
> illustration.

Grok, Coze, Doubao, Kiro, WorkBuddy gibi ürünler IP'sini doğrudan logo yapıyor —
tanınırlık yüksek, marka hafızası güçlü. Bu skill aynı işi tek komutla yapmak için.

---

## 1. Altı İlke · Six Principles

| # | Türkçe | English |
|---|--------|---------|
| 1 | **Önce Logo, Sonra IP** — Önce sade, net, tanınır bir logo; sonra sevimli bir maskot. Karmaşık illüstrasyondan kaç. | **Logo first, IP second** — a clean recognizable mark first, a cute character second. Avoid illustration. |
| 2 | **Aşırı minimalizm** — Sadece en tanınır kontur ve yüz hatları. En az şekille tamamla, küçülünce net kalsın. | **Radical minimalism** — only the most recognizable silhouette and facial features; fewest shapes, sharp at small sizes. |
| 3 | **Yuvarlak, dolgun çizgiler** — Keskin köşe, ince çizgi, sivri uç yok. Daha dostça, stabil, App Icon'a uygun. | **Round, weighty forms** — no sharp corners, thin lines, or spikes. Friendlier, stable, app-icon-ready. |
| 4 | **Flat-first, ultra hafif gerçekçilik** — Genelde düz; sadece çok hafif iç gölge/ton. Doku artar ama ağır 3D'ye kaçmaz. | **Flat-first, ultra-light realism** — mostly flat with only faint internal shading. Texture without heavy 3D. |
| 5 | **Kısıtlı renk** — Tek/çift renk maskot; IP içinde en fazla 2 renk + 1 zemin = **toplam 3**. | **Restricted palette** — one/two IP colors + one background = **3 total**. |
| 6 | **Kişileştirilmiş kompozisyon** — Maskot sol/sağ alt köşeden çıkar, tuvalin büyük kısmını kaplar; basit göz-ağız-duruşla karakter kazanır. | **Personified composition** — mascot emerges from a lower corner, fills most of the canvas; personality via simple eyes/mouth/pose. |

**Tek cümle · One line:** *Sevimli bir maskotu zarif bir ürün logosuna sıkıştır. ·
Compress a cute mascot into an elegant product logo.*

---

## 2. İş Akışı · Workflow

1. **Konuyu ayrıştır.** Kullanıcı bir IP öznesi (hayvan/yaratık/nesne) verdi mi,
   ürün bağlamı var mı bak. Renk modunu, kullanıcı açıkça istemedikçe sorma.
   *Parse the request for an explicit subject and product context.*
2. **Bağlamı oku (repo içindeyse).** Özne verilmediyse ve bir ürün deposundaysan;
   README, ürün dokümanları, `package.json`/manifest, landing kopyası ve tasarım
   token'larını **salt-okunur** incele. Ürünün ne yaptığı, kime hitap ettiği ve nasıl
   hissettirmesi gerektiği çıkarılabiliyorsa bağlam yeterlidir.
3. **Gerekirse tek tur soru sor.** Bağlam yetersizse; "ne yapıyor / kime / nasıl
   hissettirmeli" üçlüsünü **tek seferde** sor. İkinci bir anket açma.
4. **Üretimden önce 3 yön öner.** Bağlam yeterliyse üretmeden önce 3 kısa yön sun ve
   **tek partide 6 bağımsız aday** üretmeyi açıkça teklif et. Kullanıcı onaylamadan
   (veya istek zaten 6 çıktı için açık yetki vermedikçe) üretme.
5. **Yönleri bilinçli seç:**
   - Özne belliyse: aynı özneyle **3 farklı tasarım işleyişi** (kompozisyon, siluet,
     ikincil renk bölgesi, kişilik vurgusu).
   - Özne belli değilse: **3 gerçekten farklı özne/metafor**; her birini farklı bir
     ürün özelliğine bağla. Rastgele üç hayvan atma.
6. **Cevabı birebir uygula:**
   - 3 yön + 6 görsel kabul → yön başına 2 varyant: `A1 A2 B1 B2 C1 C2`.
   - Tek yön + 6 görsel → o yönün 6 kontrollü varyantı: `A1…A6`.
   - Kullanıcı sayıyı/dağılımı reddederse, savunmaya geçmeden onun kuralını uygula.
7. **Varsayılan 3 renk.** Her aday tam eserde **tam olarak 2 IP rengi + 1 zemin**.
   Yüz işaretleri ve iç modelleme için yeni renk ekleme; iki IP rengini yeniden kullan.
8. **Görsel-üretim yolunu netleştir.** Söz vermeden önce hangi image modeli var belirle
   (Codex→ImageGen, diğerlerinde yapılandırılmış üretici). Yoksa kullanıcıya sor.
   **Sahte sonuç uydurma.**
9. **Paralelleştir.** Runtime subagent destekliyorsa 6 adayı eşzamanlılık kadar paralel
   üret; her subagent'a aynı brief + ortak kısıtlar + tek yön ver. Yoksa ayrı çağrılarla.
10. **Her adayı ayrı tam-çözünürlük kare üret.** Asla tek görselde grid/contact-sheet
    isteme. Kardeş adayları referans olarak kullanma.
11. **Her çıktıyı kurala göre denetle.** Pratikse tek hedefli düzeltmeyle yeniden üret;
    başarısız bir kısıtı sessiz post-işlemle gizleme.
12. **Hepsini sakla ve etiketle.** Her etiket, yön + gerekçe, kayıt yolu, prompt/renk
    eşlemesi, boyut, zemin modu ve kalan sapmaları raporla. Hangi adayı geliştireceğini sor.

Yön önerirken her yönü tek satırda tarif et:
`<özne> — <ürün bağlantısı> — <tanımlayıcı siluet>`. Keşfi uzun bir marka çalıştayına
çevirme; kullanıcı istemedikçe kısa tut.

---

## 3. Karmaşıklık Bütçesi · Complexity Budget

- Tek baskın dış siluet, kabaca **6–10 temel geometrik şekil**.
- En fazla **bir türe özgü özellik**: tek büyük gaga, tek çift kıvrık boynuz, tek geniş vizör.
- En fazla **iki geniş iç renk bölgesi** (iki IP rengine karşılık). Yüz = **iki göz + bir ağız**;
  kaş, parlama, burun deliği, doku, süs işaretleri — şart değilse **koyma**.
- Kafa veya kompakt üst-gövde kadrajı tercih et. Tüm anatomi/kostüm/makine/hikâye anlatma.
- Tekrar eden tüy, pul, kürk, zırh plakası, düğme, vida, sayı, etiket — **çıkar**.
- Okunur bir **siyah siluet** ve **32×32**'de tanınırlık şart.

---

## 4. Biçim ve Kompozisyon · Shape & Composition

- Kalın, yuvarlak, ağırlıklı konturlar ve geniş renk kütleleri.
- **Yasak:** keskin köşe, sivri kulak/gaga, iğne kuyruk, ince anten, ince gülümseme,
  dar boşluk, keskin alev/tüy uçları. Gereken her ucu **görünür şekilde küt** yap.
- Çift kimlik özelliklerinin (kulak, boynuz, kanat, solungaç, çıngırak) **ikisini de** göster.
- Maskot **sol-alt veya sağ-alt köşeden** çıksın, tuvalin **%75–85**'ini doldursun.
  Alttan/yandan kırpma bilinçlidir; ama tanımlayıcı çift özelliği kırpma.
- Eseri **dik** tut; açık istek olmadan tuvali döndürme, ana işareti eğme.

---

## 5. Flat-first, Ultra Hafif Neo-Skeuomorfizm

- Düz semantik şekillerden ve güçlü, sade bir siluetten başla. İlk okuma **temiz düz grafik**
  olmalı.
- Yalnızca **%8–12** kadar aşırı hafif iç ton modellemesi ekle. Sonuç ancak *hafifçe*
  neo-skeuomorfik; çoğunlukla düz kütlelerden oluşur.
- Bu ton değişimini image modeli **doğal** gerçekleştirsin. Gradyan konumu/yönü/genişliği,
  parlama/gölge sayısı, hue/chroma miktarı **belirtme**.
- Küçük yüz işaretlerini sade ve ikincil tut. Göz/ağız/buruna parlak nokta veya oyuk gölgesi ekleme.
- Zemini **düz ve tekdüze** tut. Ton modellemesi yalnızca IP'nin **içinde**; zeminde vinyet,
  spot ışık, yönlü gradyan yok.
- **Asla dış gölge yok.** Dramatik eğim, derin oklüzyon, parlak highlight, ekstrüzyon,
  fotogerçekçi malzeme, belirgin hacim yok.
- Kil, şişme, plastik, peluş, oyuncak, fotogerçekçi veya güçlü 3D sonuçları **reddet**.

---

## 6. Renk ve Tuval · Color & Canvas

- Varsayılan: tam eserde **3 semantik renk = 2 IP rengi + 1 zemin**. İzin verilen iç
  modellemenin yakın ton varyantları aynı renk ailesindendir, ekstra sayılmaz.
- İki IP rengini üründen, öznenin kimliğinden, hedeflenen kişilikten ve kullanıcıdan seç.
  İkisini de geniş, amaçlı kütlelere yay; birini yüz işaretlerinde yeniden kullan, diğerini
  **tek sürekli** tanımlayıcı bölgede tut — dağınık süs parçalarına bölme.
- Özne renklerini zeminden **bağımsız** seç. IP'ye global doygunluk/OKLCH/hue-shift dayatma.
- Zemini bağlam için veya kullanıcının verdiği paletten seç. **Örnek paletler yalnızca ilham**,
  zorunlu liste değil. → Türkçe hazır paletler için: **[`references/paletler.md`](references/paletler.md)**
- IP silueti, yüz işaretleri ve zemin arasında net görsel ayrım koru. Kullanıcının verdiği
  zemin zayıf ayrım yaratıyorsa önce **özne renklerini** değiştir, zemini değil.
- Partide iki-IP-rengi stratejisini bilinçli çeşitlendir; hep aynı nötr-ağırlıklı kombini tekrarlama.
- Opak zemin görünür şekilde **düz ve tekdüze**; vinyet/gradyan varsa raporla, sessizce düzleştirme.
- Varsayılan: **tam opak, kenardan kenara** zemin — dört köşede de görünür, normal kare dış köşeler.
  Üretici saydam döndürürse koru ve raporla.
- Doğrudan **1:1 kare**, kare dış köşeler. Yaklaşık **1536×1536** iste; servis limiti **1254×1254**
  ise onu kabul et ve koru. Sırf sayıya ulaşmak için yeniden örnekleme yapma.

---

## 7. Prompt İskeleti · Prompt Skeleton

> **TR notu —** İş akışı ve rehber Türkçe; ama görsel modelleri İngilizce prompt'ta daha
> tutarlı çalıştığı için **üretim prompt'unu İngilizce tutuyoruz.** İstersen Türkçeye çevir,
> ama kalite testini iki dilde de yap.

### Modelin yeteneğine göre kısıtları yönlendir
- **Modern, talimat izleyen modeller** (GPT Image 2, Nano Banana Pro, Seedream 5.0 Pro):
  tüm pozitif prompt'u koru, minimal dışlamaları ana prompt içindeki doğal dil `Constraints:`
  satırında ver. Ayrı negatif-prompt yükü **oluşturma**.
- **`negative_prompt` parametresi olan eski modeller:** pozitif satırları aynen tut,
  dışlamaları o parametreye taşı, ana prompttaki `Constraints:` satırını çıkar.
- Kullanılan model/sağlayıcıyı, kısıt-teslim modunu ve tam kısıt metnini rapora yaz.

Eski negatif-prompt parametresi için minimal yük:

```text
text, watermark, borders, frames, cards, App-icon masks, extra subjects, scenery, thin fragile lines, sharp tips, photorealistic materials, strong three-dimensional rendering, external cast shadows
```

Modern / tek-prompt arayüzler için tam prompt:

```text
Create one complete full-bleed 1:1 square IP mascot logo artwork.
Backdrop: cover the entire canvas with one visible, fully opaque solid <background>. Keep <background> clearly visible in all four square corners and every open area around the mascot.
Subject: place one highly simplified <subject> mascot over the backdrop, reduced to one rounded continuous silhouette and one defining feature.
Complexity: use 6–10 broad basic shapes, at most two broad internal color regions, and a face with two eyes and one mouth. Keep the symbol readable at 32×32.
Color behavior: use exactly three semantic colors — exactly two IP base colors plus the backdrop color. Choose the two IP colors from the subject and context, organize both into broad purposeful masses, and reuse them for facial marks. Choose the backdrop independently or follow the user's supplied background. Keep the IP, facial marks, and backdrop clearly separated. Treat any example palette as optional inspiration, never as an allowlist. Closely related tonal variants used for the ultra-light internal modeling do not count as additional semantic colors.
Composition: keep the mascot upright, emerging from the lower-left or lower-right, filling 75–85% of the square, with both paired identifying features visible.
Style: use an ultra-clean flat-first logo treatment with minimal graphic masses and only 8–12% extremely subtle internal tonal modeling inside the IP; barely neo-skeuomorphic, thick, soft, restrained, and scalable. Keep the result mostly flat. Do not prescribe a gradient location, direction, span, edge width, or number of highlights and shadows.
Finish: show only the mascot over the full-canvas backdrop, with clean geometric surfaces and normal square outer corners.
Constraints: Use no text or watermark. Add no borders, frames, cards, or App-icon masks. Include one mascot only, with no extra subjects or scenery. Keep contours thick and rounded, without fragile lines or sharp tips. Add no photorealistic material, dramatic bevel, glossy hotspot, deep occlusion, extrusion, strong 3D rendering, or external cast shadow. Keep the background flat, with no gradient, texture, vignette, or lighting variation.
```

`<subject>` ve `<background>` yer tutucularını doldur. Zemin için Türkçe paletlerden
somut bir hex/renk adı geçir (bkz. `references/paletler.md`).

---

## 8. Ne Zaman "Önerilmez" İşaretle · Reject When

- Sembol değil illüstrasyon gibi okunuyorsa, karmaşıklık bütçesini aşıyorsa veya küçükte çöküyorsa.
- Açık kullanıcı izni olmadan **2 IP + 1 zemin** kuralını ihlal ediyorsa ya da ikinci IP rengi
  dağınık süs parçalarına bölünüp sembolü zayıflatıyorsa. (Saydam sonuçta zeminin olmaması serbesttir.)
- Palet gri, çamurlu, soluk veya kötü ayrılmış görünüyorsa (haklı ürün nedeni yoksa).
- Sadece-zemin için verilen bir renk IP bölgesinde boyalı çıkıyorsa.
- Zemin/yüz işaretleri özneden yeterince ayrılmıyorsa.
- Herhangi bir kontur ince, keskin, sivri veya kırılgan görünüyorsa.
- Çift kimlik özelliği (kulak, boynuz, kanat, solungaç, çıngırak) eksik ya da kırpılmışsa.
- Maskot çok küçük, sticker gibi ortalanmış, eğik, çerçeveli veya fazla boşlukla çevriliyse.
- İç ton modellemesi hedeflenen **%8–12**'den belirgin güçlüyse ya da sonucu render edilmiş nesne gibi gösteriyorsa.
- Sonuç düz-neredeyse-düz işaret yerine hacimli, şişkin, kalıplanmış veya tam gölgeli okunuyorsa.
- Opak zemin; katı bir alan yerine sahne, doku, hale, vinyet veya güçlü gradyana dönüşüyorsa.

Saydam zemin **tek başına** kusur değildir. Her aday için tam bulguları yaz, opak ve saydam
sonuçları koru, birlikte sun; hiçbirini kodla sessizce "onarma".

---

*İlham: [s1dashu/ip-as-logo-skill](https://github.com/s1dashu/ip-as-logo-skill) (MIT).
Bu sürüm çift dilli (TR+EN) olarak yeniden yazıldı, Türkçe renk paletleri ve brief örnekleriyle genişletildi.*
