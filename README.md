<div align="center">

# 🐣 Maskot Logo Skill

**Sevimli bir IP'yi, zarif bir ürün logosuna sıkıştır.**
Yapay zekâ ajanınla (Claude, Codex, Gemini, Cursor…) tek cümle yaz, App Icon'a hazır bir maskot logosu al.

![Maskot Logo Skill örnekleri](assets/maskot-wall.png)

![MIT](https://img.shields.io/badge/lisans-MIT-2ea44f) ![Dil](https://img.shields.io/badge/dil-TR%20%2B%20EN-1BA9A5) ![Stil](https://img.shields.io/badge/stil-flat--first-4c6ef5) ![Made in](https://img.shields.io/badge/made%20in-T%C3%BCrkiye-E30A17)

</div>

---

## 🇹🇷 Türkçe

### Bu ne işe yarıyor?

Grok, Coze, Doubao, Kiro, WorkBuddy… fark ettim ki hepsi ürünün **IP maskotunu doğrudan logo** olarak kullanıyor. Sonuç: tanınırlık tavan, marka hafızası güçlü, App Store'da göz bir anda ona kayıyor.

Vibe-coding ile ürün üretmek kolaylaştı ama her ürüne **kimlik** kazandırmak hâlâ zor. Bu skill tam da onu çözüyor: ajanına ürününü anlatıyorsun, o da sana **32×32 px'te bile net kalan** sade, yuvarlak, sevimli bir maskot logosu çıkarıyor. İllüstrasyon değil — **logo**.

> Tek cümlelik özet: *Sevimli bir maskotu, zarif bir ürün logosuna sıkıştır.*

### Çekirdek felsefe — 6 ilke

1. **Önce Logo, Sonra IP** — Önce sade ve tanınır bir işaret; sonra sevimlilik. Karmaşık illüstrasyondan kaç.
2. **Aşırı minimalizm** — Sadece en tanınır siluet ve yüz hatları. Küçülünce bile net.
3. **Yuvarlak, dolgun çizgiler** — Keskin köşe/ince çizgi yok. Dostça, stabil, App Icon'a uygun.
4. **Flat-first, ultra hafif gerçekçilik** — Genelde düz; sadece %8–12 iç ton. Ağır 3D'ye kaçmaz.
5. **Kısıtlı renk** — 2 IP rengi + 1 zemin = **toplam 3 renk.**
6. **Kişileştirilmiş kompozisyon** — Maskot alt köşeden çıkar, ekranı doldurur; basit göz-ağızla karakter kazanır.

### Kurulum

En kolay yol — [Agent Skills CLI](https://github.com/vercel-labs/skills) ile tek komut:

```bash
npx skills@latest add as4fyilm/maskot-logo-skill
```

Global kurmak için `--global` ekle. Ya da elle: bu repoyu klonla, `SKILL.md` dosyasını ajanının skill/klasör yapısına koy.

> **Depo:** [github.com/as4fyilm/maskot-logo-skill](https://github.com/as4fyilm/maskot-logo-skill)

### Nasıl kullanılır?

Ajanına ne istediğini söyle — gerisini skill yönetir. Örnekler:

```text
To-do uygulamam için sevimli bir maskot logosu istiyorum: uykulu bir baykuş, turkuaz zemin.
```
```text
Fintech uygulamama bir maskot yap. Güven versin ama samimi olsun. Boğaziçi laciverti.
```
```text
Bir ürün deposundayım; README'yi oku, ürünü anla, 3 yön öner sonra 6 aday üret.
```

Skill sana önce **3 yön** önerir, onaylayınca **6 bağımsız aday** üretir (görsel üretebilen bir ajan/model gerekir: Codex ImageGen, Gemini, Nano Banana, Seedream vb.).

### 🎨 Türk renk paletleri

Hazır, isimlendirilmiş paletlerle geliyor — turkuaz, İznik çinisi, Anadolu toprağı, Boğaziçi, Nazar, Kapadokya, Ege, Çay keyfi ve daha fazlası.
→ **[`references/paletler.md`](references/paletler.md)**

### 💡 Brief örnekleri

Türk indie/vibe-coder ürünleri için hazır başlangıç brief'leri (to-do, fintech, chatbot, kargo, kafe…).
→ **[`examples/brief-ornekleri.md`](examples/brief-ornekleri.md)**

### 🖼️ Bedava maskot seti

Yukarıdaki 12 örnek maskot, tek tek SVG olarak repoda: **[`assets/mascots/`](assets/mascots/)**. MIT — dilediğin gibi kullan.

---

## 🇬🇧 English

### What is this?

Products like Grok, Coze, Doubao, Kiro and WorkBuddy all use their **IP mascot directly as the logo** — sky-high recognition and strong brand memory. This is a compact **Agent Skill** that turns a one-line brief into a clean, rounded, personified mascot logo that stays sharp even at **32×32 px**. It produces a *symbol*, not an illustration.

> One line: *Compress a cute mascot into an elegant product logo.*

### Six principles

1. **Logo first, IP second** — a recognizable mark before cuteness.
2. **Radical minimalism** — only the essential silhouette + face; sharp at small sizes.
3. **Round, weighty forms** — no sharp corners or thin lines; app-icon-ready.
4. **Flat-first, ultra-light realism** — mostly flat, only 8–12% internal shading.
5. **Restricted palette** — 2 IP colors + 1 background = **3 total.**
6. **Personified composition** — mascot emerges from a lower corner and fills the canvas.

### Install

```bash
npx skills@latest add as4fyilm/maskot-logo-skill
```

Add `--global` for a global install, or drop `SKILL.md` into your agent's skill folder manually.

### Use it

Just describe your product; the skill proposes **3 directions**, then generates **6 candidates** on approval (needs an image-capable agent/model). See [`SKILL.md`](SKILL.md) for the full spec, [`references/paletler.md`](references/paletler.md) for palettes, and [`examples/brief-ornekleri.md`](examples/brief-ornekleri.md) for briefs.

---

## Katkı / Contributing

PR ve issue'lara açığız — yeni palet, yeni brief örneği, çeviri, iyileştirme. / PRs welcome: new palettes, briefs, translations, improvements.

## Lisans / License

MIT — bkz. [`LICENSE`](LICENSE).

## Kredi / Credits

Konsept ilhamı: [s1dashu/ip-as-logo-skill](https://github.com/s1dashu/ip-as-logo-skill) (MIT). Bu proje bağımsız olarak çift dilli (TR+EN) yeniden yazıldı; Türkçe renk paletleri, brief örnekleri ve örnek maskot seti eklendi.

<div align="center">
<sub>Beğendiysen bir ⭐ bırak — daha çok Türkçe açık kaynak skill'e vesile olur. 🇹🇷</sub>
</div>
