# Oyun şablonu: Godot 4.7 (2D ve 3D)

*English below.*

Bu şablonla yaptığın oyun, Oyunido sitesinde yayınlanır. Telefonda da bilgisayarda da çalışmalı.

[Godot](https://godotengine.org) ücretsiz, açık kaynaklı bir oyun motorudur. Sahneleri görsel bir editörde kurarsın, kodu Python'a benzeyen **GDScript** ile yazarsın. Oyunu Godot'ta web için dışa aktarırsın (`build/` klasörü) ve projeyle birlikte ZIP içinde teslim edersin; site o hazır oyunu yayınlar.

- İndir: https://godotengine.org/download (**Godot 4.7**, .NET olmayan sürüm)
- Belgeler: https://docs.godotengine.org

## Başlarken
1. Sitede (https://oyunido.com) giriş yap ve **Oyun Atölyem** sayfasını (`/ogrenci`) aç. Yeni bir oyun başlat, fikrini yaz, bu şablonu seç ve **başlangıç paketini** indir. Paket bu şablonun kendisi: `game.json` senin oyunun için kısmen doldurulmuş, içinde bir de `OGRENCI.md` notu var. GitHub hesabı gerekmez.
2. Paketi bir klasöre aç ve o klasörde çalış. Öğrenci değilsen bu sayfada **Code → Download ZIP** ile şablonu indir; bitince ZIP'i site sahibine gönder.
3. `game.json` dosyasını tamamla: `slug` (oyunun adresi) paketle hazır gelir, onu değiştirme. Sonra `title`, `author` (takma adın; gerçek adını yazmak zorunda değilsin), `category`, `orientation`. `dir` alanını `build` olarak bırak.
   İstersen oyunun kimler için olduğunu da yaz; oyun sayfasında görünür: `age` (önerilen en küçük yaş: 3, 7, 12, 16 veya 18), `audience` (kimler için), `benefits` (oynayana ne kazandırır) ve `skills` (en fazla 4 beceri: `focus`, `reflexes`, `timing`, `rhythm`, `coordination`, `spatial`, `memory`, `planning`, `strategy`, `logic`, `patience`; ne anlama geldikleri sitedeki "Oyunlar neye iyi gelir?" sayfasında). Kategoriler: `arcade`, `puzzle`, `action`, `adventure`, `strategy`, `sports`, `racing`, `board`, `educational`, `other`.
4. Godot'u aç, **Import** de ve `project/project.godot` dosyasını seç. `main.tscn` ve `main.gd` bir örnek oyun (Hedef Avcısı); onları değiştirip kendi oyununu yap. Resim, ses ve modelleri `project/` içine koy.

## Kurallar (Godot'a özel)
- **Sadece GDScript.** C# ile yapılan Godot oyunları bu sitede desteklenmiyor.
- Ayarlarda renderer **Compatibility** kalmalı (telefon tarayıcıları için).
- `project/export_presets.cfg` dosyasındaki **Web** ayarını değiştirme. Özellikle **Thread Support** kapalı kalmalı.
- Godot motoru tek başına yaklaşık 40 MB; senin dosyaların için yaklaşık 20 MB yer kalıyor. Büyük resimleri küçült, müzikleri `.ogg` yap.
- Dokunmatik ekranda oynanabilmeli. Fare tıklaması dokunmaya çevrilir (`InputEventScreenTouch` kullan).
- Uygunsuz içerik yok; site herkese açık.

## Bilgisayarında denemek
Godot editöründe **F5** ile oyunu çalıştır. Tarayıcıda denemek için sağ üstteki **Remote Deploy / Run in Browser** düğmesini kullan (Godot ilk seferde web şablonlarını indirmeni ister: **Editor → Manage Export Templates → Download**).
Editörde ya da sitenin dışında oyun **önizleme modunda** çalışır: skorlar sadece senin bilgisayarında tutulur.

## Siteyle konuşmak: `Oyun`
`project/oyun.gd` dosyasını değiştirme. Her script'ten `Oyun` adıyla kullanılır:
```gdscript
Oyun.get_language()                     # "tr" veya "en"
var player = await Oyun.get_player()    # { "nickname": ... } ya da giriş yapılmadıysa null
var best = await Oyun.submit_score(42)  # oyun bitince skoru gönder, en iyi skoru döner
Oyun.paused.connect(func(): ...)        # oyuncu sekmeyi değiştirdi; oyun kendiliğinden durur
Oyun.resumed.connect(func(): ...)
Oyun.measure("reaction_ms", 420.0)    # bir denemenin ölçümü (aşağıda "Ölçüm")
```
Skor kullanmıyorsan `game.json`'da `"scores": false` yap.

## Ölçüm: aile çocuğun gelişimini görsün
Site, çocuğun bir oyunda zamanla nasıl geliştiğini ailesine gösterir; çocuk sadece kendi önceki oyunlarıyla karşılaştırılır. Skor bunu gösteremez, bu yüzden oyun her denemede çocuğun yaptığı tek bir şeyi ölçer. Skor ve liderlik tablosu aynen devam eder.

1. **[MEASURING.md](MEASURING.md)** dosyasındaki katalogdan 1-3 ölçüm seç ve `game.json`'daki `measures` listesine yaz (örnek oyunun `game.json`'una bak).
2. Her denemede bir kez gönder: `Oyun.measure("reaction_ms", 420.0)`. Zorluk değişiyorsa seviyeyi de ekle.
3. `node scripts/check.mjs` ile kontrol et.

Kurallar, katalog ve örnek kod MEASURING.md'de.

## Teslim
**Teslimden önce dışa aktar:** Godot'ta **Project → Export… → Web → Export Project**, dosya adı `build/index.html` (ayar hazır). İlk seferde Godot web şablonlarını indirmeni ister (**Editor → Manage Export Templates → Download**). `build/` klasörü ZIP'e girmeli; dışa aktarmadan yüklersen sitede eski sürüm kalır.

1. `node scripts/check.mjs` çalıştır; "hazır / ready" demeli.
2. Oyun klasörünün tamamını ZIP yap (`game.json` dahil, `node_modules/` hariç).
3. **Oyun Atölyem**'de (`/ogrenci`) oyununun sayfasından ZIP'i yükle. Sayfa sonucu hemen gösterir: yayında, onay bekliyor ya da neyin düzeltilmesi gerektiği.

İlk sürümü site sahibi kontrol edip onaylar. Onaydan sonra yüklediğin her yeni sürüm kendiliğinden yayına girer. Repoyu kimseye vermen ya da GitHub'a taşıman gerekmez. Yapay zekâ asistanı kullanıyorsan ona "AGENTS.md 2. bölüme göre oyunu teslime hazırla" demen yeterli.

---

# Game template: Godot 4.7 (2D and 3D)

Games made from this template are published on the Oyunido site. They must work on phones and computers.

[Godot](https://godotengine.org) is a free, open-source game engine: you build scenes in a visual editor and write code in **GDScript**, which looks like Python. You export the game for the web in Godot (the `build/` folder) and hand it in with the project; the site publishes that export. Download **Godot 4.7** (not the .NET build) from https://godotengine.org/download. Docs: https://docs.godotengine.org.

**Getting started:** sign in on the Oyunido site (https://oyunido.com), open **Oyun Atölyem** (`/ogrenci`), start a game with this template and download its **starter package** (this template with `game.json` partly filled in, plus an `OGRENCI.md` note; no GitHub account needed). Not a student? Use **Code → Download ZIP** here and send the finished ZIP to the site owner. Finish `game.json` (keep the `slug` it came with; `title`, `author` as a nickname, `category`, `orientation`; leave `dir` as `build`; optionally also `age` (3, 7, 12, 16 or 18), `audience` and `benefits` (who it suits and what it helps with, in `tr`/`en`) and up to 4 `skills`, which show on the game page). In Godot, **Import** `project/project.godot`. `main.tscn` and `main.gd` are an example game, Target Hunter, that you can replace.

**Godot rules:** GDScript only (C# Godot games are not supported on this site). Keep the **Compatibility** renderer. Don't change the **Web** preset in `project/export_presets.cfg`; **Thread Support** must stay off. The engine itself is about 40 MB, which leaves about 20 MB for your files. Must be playable with touch (mouse clicks become touches; use `InputEventScreenTouch`). Nothing inappropriate.

**Testing:** press **F5** in the editor, or use **Run in Browser** (top right; download the export templates the first time via **Editor → Manage Export Templates**). Outside the site the game runs in **preview mode**, with scores kept only on your computer.

**The `Oyun` autoload:** see the code block above; `await Oyun.submit_score(score)` when a round ends. Don't edit `project/oyun.gd`.

**Measuring (the parents' progress view):** parents see how their child improves in a game, compared only with the child's own earlier play. Pick 1 to 3 measures from the catalog in **[MEASURING.md](MEASURING.md)**, list them in `game.json` → `measures`, and call `Oyun.measure(id, value, level)` once per try. Scores and leaderboards stay as they are. MEASURING.md has the catalog, the rules and example code.

**Before handing in, export:** in Godot, **Project → Export… → Web → Export Project** to `build/index.html` (the preset is ready; the first time, download the export templates via **Editor → Manage Export Templates**), and keep the `build/` folder in the ZIP. Without a fresh export the site keeps the old version.

**Handing in:** run `node scripts/check.mjs`, zip the whole game folder (with `game.json`, without `node_modules/`) and upload it on your game's page in **Oyun Atölyem** (`/ogrenci`). The page shows the result at once: live, waiting for approval, or what to fix. The first version appears after the site owner approves it; after that, each new upload goes live by itself. No GitHub repo is moved or shared. Section 2 of [AGENTS.md](AGENTS.md) has the details; an AI coding assistant can follow it for you ("prepare this game for hand-in following AGENTS.md").
