# WAKEBOARD RUSH 3D

Przeglądarkowa gra 3D (three.js r160) o wakeboardingu za wyciągiem linowym. Mobile‑first (Android, dotyk), działa też na desktopie (klawiatura/mysz). Grafika i dźwięki są generowane proceduralnie (Web Audio API), bez zewnętrznych assetów. **Gra działa w pełni offline** i można ją zainstalować jako aplikację (PWA). three.js jest dołączony lokalnie (`vendor/three.module.js`), bez CDN.

**▶ Zagraj teraz: [albertarrt.github.io/wakeboard-rush](https://albertarrt.github.io/wakeboard-rush/)**

## Pad / kontroler (Gamepad API)

Działa z padem w układzie „standard” (DualShock 3/4, DualSense, Xbox…), po kablu lub Bluetooth. Przeglądarka ujawnia pada dopiero po naciśnięciu dowolnego przycisku. Gdy pad jest aktywny, znikają przyciski trików na ekranie.

| Pad | Działanie |
|---|---|
| Lewa gałka / krzyżak ←→ | skręt (analogowy, martwa strefa 20%). W powietrzu / na rampie / na raili szybkie wychylenie = obrót |
| Prawa gałka | w powietrzu: ←/→ obrót, ↑/↓ salto (jak swipe) |
| ✕ (lub krzyżak ↑) | skok / pop na rampie / salto do przodu |
| ○ (lub krzyżak ↓) | salto do tyłu |
| □ / L1 | obrót w lewo (na wodzie: mocny skręt) |
| △ / R1 | obrót w prawo |
| Start | pauza / wznowienie |
| Select | dźwięk wł./wył. |
| Menu | krzyżak lub lewa gałka = wybór przycisku, ✕ = zatwierdź, ○ = wstecz, □ = restart (pauza / ekran porażki), Start = wznów z pauzy |

## Co nowego (wersja 2)

**Czucie jazdy i balans**
- **PERFECT LANDING** i duże triki: krótkie spowolnienie czasu (slow‑motion, można wyłączyć w SETTINGS), złoty błysk, wybuch cząsteczek, „kopnięcie” kamery (FOV) i wstrząs.
- Mocniejsze rozbryzgi i pióropusz wody, efekt prędkości przy dopalaczu.
- **Bufor wejścia**: triki wciśnięte jeszcze na rampie wykonują się w chwili wybicia (możesz zaplanować np. POP + 360 przed skocznią).
- **Okno łaski przy lądowaniu**: prawie domknięty obrót zalicza się jako „SKETCHY”/„SAVED IT!” zamiast wywrotki.
- **Pojedynczy swipe nigdy nie kończy biegu** – nieudany prosty trik = „BAILED” (bez punktów), wywrotka grozi tylko przy przesadzonym combo.
- Płynniejszy skręt (wygładzone sterowanie palcem i klawiaturą).
- **Mnożnik rośnie wolniej i znaczy więcej**: pasek XP pod mnożnikiem napełniają triki, PERFECT, grindy i mijanki o włos; po osiągnięciu limitu poziomu pokazuje „MAX”. Cele poziomów przeliczono pod nowy mnożnik.
- Łagodniejsza krzywa trudności (prędkość, gęstość przeszkód i czas reakcji rosną stopniowo przez 40 poziomów). Każdy poziom ma **stały, powtarzalny układ trasy** (seed) – dzięki temu można się go nauczyć i ścigać z ducha.

**Gwiazdki, misje, wyzwanie dnia**
- **3 gwiazdki na poziom**: ★ cel poziomu, ★ próg punktów, ★ misja poziomu. Widoczne w wyborze poziomu, w karcie lokacji, w menu i na ekranie ukończenia. Każda nowa gwiazdka = +10 💎. Po ukończeniu celu możesz wybrać **KEEP RIDING**, żeby dobić punkty do gwiazdki.
- **Misje** (menu → MISSIONS & DAILY): zawsze 3 aktywne, z puli 30; po wykonaniu dostajesz rubiny, a na miejsce wskakuje następna. Misję można wymienić za 10 💎. Część misji ma **ograniczenie** (bez wywrotki, bez power‑upów, bez rubinów, bez ratunku tarczy) – postęp liczy się tylko wtedy, gdy przejazd trzyma warunek, a wywrotka zeruje go do końca biegu. Na tablicy zawsze jest **przynajmniej jedna misja z ograniczeniem** (maks. dwie), więc pojawiają się regularnie.
- **Wyzwanie dnia**: generowane z daty (każdy gracz ma tego dnia to samo), na wskazanej lokacji, w jednym przejeździe. Nagroda rośnie z **serią dni (streak)** – 50 💎 + 10 za każdy kolejny dzień (maks. +70). Opuszczony dzień zeruje serię, chyba że masz **❄ streak freeze** (30 💎, maks. 2) – jeden freeze chroni dokładnie jeden opuszczony dzień.
- **Nagroda za powrót**: po 3 lub więcej dniach przerwy dostajesz +20 💎 i misję „powrót” (600 m w jednym przejeździe) – przerwa nie jest karana, tylko nagradzana powrotem.

**Post‑processing (bloom + SMAA + grading)**
- **Bloom** (UnrealBloomPass): świecą woda, słońce, neonowe akcenty i złote rubiny. Baza 0.42 na MED i 0.55 na HIGH, strojona per motyw – na śniegu znacznie słabsza i z wyższym progiem, żeby biel trasy nie zalewała kadru.
- **Grading** (`ShaderPass`, MED+): delikatny kontrast i nasycenie, winieta i drobny grain spinają wszystkie lokacje w jeden filmowy look.
- **Linie prędkości**: ten sam pass dorysowuje cienkie smugi uciekające promieniowo od środka kadru, z siłą rosnącą od ~12 m/s w górę i mocniej przy dopalaczu. Środek ekranu zostaje czysty, więc zawodnik i przeszkody są czytelne; przy zwolnieniu, pauzie i na ekranie wyniku efekt wygasa do zera.
- **SMAA** (Subpixel Morphological Anti‑Aliasing): wygładza krawędzie, bo render trafia do bufora HDR bez MSAA.
- **LOW** renderuje bez post‑processingu (czysty `renderer.render`), a przy spadku FPS auto‑jakość sama schodzi z HIGH → MED → LOW. Wyłącznik: SETTINGS → POST FX.
- Karta wyniku i zrzut z canvasa nadal działają: kompozycja i kopiowanie do 1080×1080 odbywają się w tym samym takcie co render.

**Cienie i odbicia**
- **Cienie kontaktowe**: każda przeszkoda, skocznia, box i rail dostaje miękką plamę cienia na wodzie/śniegu (jeden instanced draw call). Zawodnik ma własny cień, skalowany wysokością skoku.
- **Prawdziwe cienie na HIGH**: kierunkowe światło słońca rzuca sylwetkę zawodnika na śnieg, z wąskim frustum 1024 podążającym za graczem. MED i LOW zostają przy samych plamach, więc mobile nie płaci za shadow mapę.
- **Odbicia środowiskowe (PMREM)**: jednorazowy snapshot nieba na motyw trafia do `scene.environment`, dzięki czemu deska, kask, metal, rubiny i power‑upy odbijają horyzont i słońce.

**Nowe lokacje**
- **ARCTIC FJORD** (po Neon Night Park): skute lodem pomosty, góry lodowe, ośnieżone sosny, padający śnieg i falująca zorza polarna nad fiordem. Szybsza i węższa od poprzednich tras.
- **VOLCANO LAGOON**: bazaltowe kolumny, czarna plaża, świecące szczeliny z lawą, wulkany na horyzoncie, unoszące się iskry i popiół w powietrzu. Najszybsza lokacja w grze.
- Razem **5 lokacji × 5 poziomów = 25 poziomów** i **75 gwiazdek**. Nowe lokacje mają własne cele, progi punktowe, misje poziomów i muzykę; odblokowują się po ukończeniu PRO RIDER w poprzedniej lokacji (stare zapisy dostają od razu to, co już sobie wywalczyły).

**Zjazd na snowboardzie (trasy górskie)**
- **ALPINE RIDGE**: zjazd o wschodzie słońca szeroką trasą – slalomowe bramki, ośnieżone sosny, skalne ściany doliny i kolejka nad głową. Wstęp do snowboardu.
- **POWDER FOREST**: gęsty las i puszysty śnieg – wąskie przejścia między sosnami, zasypane skocznie, mgła i gęsta zamieć.
- **GLACIER EDGE**: lodowiec w środku burzy – lód, ostre granie, mocna zamieć i najwyższa prędkość w grze.
- Na trasach górskich zawodnik stoi na **szerszej desce snowboardowej** (z bindingami), a woda znika: podłoże to śnieg, zamiast rozbryzgu leci **puch**, a za deską zostają **dwie wąskie koleiny** zamiast fali. Prędkość jest wyższa (dodatkowy „zjazd” z góry), a wiatr i śnieg tworzą klimat zjazdu.
- Podłoże, przeszkody, skocznie i raile używają własnych, śnieżnych materiałów; „fale” na trasach górskich są zamienione na skały, bo na śniegu ich nie ma.
- Razem **8 lokacji × 5 poziomów = 40 poziomów** i **120 gwiazdek** (5 tras wakeboardowych + 3 snowboardowe). Trasy górskie mają własne cele, progi punktowe, misje i muzykę i odblokowują się tak samo: po ukończeniu PRO RIDER w poprzedniej lokacji (czyli VOLCANO LAGOON otwiera ALPINE RIDGE).

**Duch i power‑upy**
- **Duch najlepszego przejazdu** (półprzezroczysty, błękitny) dla każdego poziomu; w HUD widać przewagę/stratę w metrach. Wyłącznik: SETTINGS → GHOST.
- **Power‑upy** na trasie: 🧲 **MAGNES** (przyciąga rubiny), 🛡️ **TARCZA** (pochłania jedną wywrotkę), ⚡ **BOOST** (przyspieszenie, rozbija przeszkody), ✖2 **SCORE x2**. Każdy ma licznik czasu w HUD, własny efekt i dźwięk.
- Rzadkie **złote rubiny** (+5 💎 i bonus punktowy).

**Samouczek przy pierwszym uruchomieniu**
- Nowy gracz dostaje przed pierwszym przejazdem trzy karty z podstawami: skręcanie i rubiny, skok na rampie i triki w powietrzu, lądowanie i combo. Bieg jest wtedy zamrożony na linii startu, więc czytanie nic nie kosztuje.
- Karty przewijasz przyciskiem DALEJ, można je też pominąć. Wybór jest zapisywany jako `tutorialSeen`, więc samouczek pokazuje się **tylko raz**; gracz z istniejącym postępem nigdy go nie zobaczy, a pełna instrukcja zostaje pod HOW TO PLAY.

**Telefon i aktualizacje**
- W trakcie biegu gra trzyma **Wake Lock** — ekran telefonu nie przygasa i nie blokuje się w środku przejazdu; blokada wraca po powrocie z innej karty i jest zwalniana przy pauzie, wyniku i powrocie do menu.
- **Wibracje** (Android): krótki impuls na PERFECT, mocniejszy wzór na wywrotkę, średni na ratunek tarczą. Wyłącznik: SETTINGS → Vibration · Wibracje — wiersz pokazuje się tylko tam, gdzie przeglądarka ma Vibration API.
- W zainstalowanej aplikacji / pełnym ekranie gra blokuje **orientację poziomą**; w zwykłej karcie przeglądarki API na to nie pozwala, więc blokada jest wtedy po cichu pomijana.
- Gdy w tle pojawi się nowa wersja, na górze wyskakuje pasek **„Nowa wersja gotowa”** z przyciskiem ODŚWIEŻ. Gra nigdy nie przeładowuje się w trakcie biegu — to gracz decyduje, kiedy się zaktualizować.

**Język PL / EN**
- Cały interfejs mówi w jednym języku naraz: menu, HUD, pauza, ekran wyniku, wyzwanie dnia, misje, garaż, rekordy, ustawienia, ekran pomocy, komunikaty w trakcie jazdy i karta wyniku. Nazwy lokacji, poziomy trudności i opisy tras są tłumaczone, a misje i cele mają własne wersje językowe (EN + PL).
- Język wybiera się w **SETTINGS → Language · Język** (PL / EN), a przy pierwszym uruchomieniu ustawia się automatycznie według języka przeglądarki. Wybór jest zapisywany w localStorage razem z resztą ustawień, więc zostaje po odświeżeniu i po powrocie do gry.
- Encyklopedyczne terminy trików (NEAR MISS, PERFECT, BAILED, SAVED IT, grindy) zostają w obu językach — tak samo nazywają się w pomocy i na ekranie wyniku.

**Offline + PWA**
- `manifest.webmanifest`, ikony 192/512 (też „maskable”), orientacja pozioma, kolor motywu.
- Service worker (`sw.js`) zapisuje w pamięci podręcznej wszystkie pliki – po pierwszym uruchomieniu gra działa bez internetu.
- Przycisk **INSTALL APP · ZAINSTALUJ** w menu i w SETTINGS (pojawia się, gdy przeglądarka pozwala zainstalować grę).

Zapis jest **zgodny wstecz**: stare postępy (rubiny, garaż, odblokowania, rekordy) są automatycznie migrowane do nowego formatu, a za już pobite rekordy/cele od razu przyznawane są pasujące gwiazdki. Migracja v4 dokłada wiersze dla nowych lokacji (w tym tras górskich), nie ruszając starych wyników, i przenosi odblokowania zgodnie z dotychczasowym postępem.

## Struktura

| Ścieżka | Opis |
|---|---|
| `index.html` | Gotowa gra (zbudowana) |
| `manifest.webmanifest` | Manifest PWA |
| `sw.js` | Service worker (offline) |
| `vendor/three.module.js` | three.js r160 (lokalnie, bez CDN) |
| `vendor/jsm/` | passes z three.js (EffectComposer, UnrealBloomPass, SMAAPass, OutputPass + shadery), lokalnie, bez bundlera |
| `icons/` | Ikony aplikacji (generuje `tools/make_icons.py`, PIL) |
| `index.src.html` | Szablon HTML/CSS (znacznik `<!--GAME-->`) |
| `src/*.js` | Kod źródłowy (core, audio, świat, otoczenie, rider, obiekty, gra, meta: misje/gwiazdki/duch/PWA, UI) |
| `build.py` | Skleja `src/*.js` → `game.js` i wstawia do `index.html` |
| `tools/make_zip.py` | Pakuje pliki do publikacji → `wakeboard-rush-web.zip` |
| `tests/*.py` | Testy automatyczne (Playwright + headless Chromium) |
| `screenshots/` | Zrzuty ekranu |

**Do publikacji potrzebne są tylko:** `index.html`, `manifest.webmanifest`, `sw.js`, `vendor/`, `icons/` – dokładnie to zawiera `wakeboard-rush-web.zip` (pliki w katalogu głównym archiwum).

## Uruchomienie lokalnie

Moduły ES i service worker nie działają z `file://`, więc potrzebny jest prosty serwer:

```bash
cd wakeboard-rush
python3 -m http.server 8000
```

Otwórz `http://localhost:8000/` w Chrome/Firefox/Edge.

Po zmianach w `src/` lub `index.src.html`:

```bash
python3 build.py
cp game.js /tmp/game.mjs && node --check /tmp/game.mjs   # kontrola składni
python3 tools/make_zip.py                                # nowy ZIP do publikacji
```

**Ważne przy aktualizacjach:** service worker serwuje pliki z pamięci podręcznej („cache‑first”). Po każdej zmianie publikowanych plików podbij `VERSION` w `sw.js` (np. `wbr3d-v2.0.1`) – inaczej gracze mogą widzieć starą wersję. Nowa wersja wczytuje się po ponownym otwarciu gry.

## Sterowanie

**Dotyk (telefon):**
- przeciągnij palcem w lewo/prawo – skręt (rider podąża za palcem),
- przesunięcie w górę – skok (na rampie/kickerze = mocniejszy POP),
- w powietrzu: swipe w lewo/prawo = obrót (każdy swipe +180°), w górę = backflip, w dół = frontflip,
- swipe na rampie jest buforowany i wykona się przy wybiciu,
- opcjonalne przyciski trików na ekranie (SETTINGS), przycisk pauzy i wyciszenia w HUD.

**Klawiatura:**
- `A`/`D` lub `←`/`→` – skręt,
- `W` / `↑` / `Spacja` – skok,
- w powietrzu: `←`/`→` (lub `A`/`D`) obrót, `↑`/`W` backflip, `↓`/`S` frontflip,
- `P` / `Esc` – pauza (w menu `Esc` = powrót), `R` – szybki restart, `Enter` – graj / ponów, `M` – wycisz.

Zbyt ambitne combo (np. obrót + flip przy małym wyskoku) nadal grozi wywrotką – ale pojedynczy nieudany swipe kończy się tylko „BAILED”.

## Android: gra offline i instalacja (PWA)

**Instalacja wymaga HTTPS** (np. GitHub Pages / Netlify) **albo `localhost`.** Z adresu `http://192.168.x.x` (LAN) gra działa, ale Chrome nie pozwoli jej zainstalować i nie włączy trybu offline.

1. Opublikuj grę (patrz niżej) i otwórz link `https://…` w Chrome na telefonie.
2. Poczekaj chwilę, aż gra się wczyta (service worker zapisze pliki).
3. Stuknij **INSTALL APP · ZAINSTALUJ** w menu gry albo w Chrome: menu ⋮ → **„Zainstaluj aplikację”** / „Dodaj do ekranu głównego”.
4. Ikona WAKEBOARD RUSH pojawi się na ekranie głównym; gra uruchamia się na pełnym ekranie w poziomie.
5. Test offline: włącz tryb samolotowy i uruchom grę z ikony – działa w pełni (zapis postępu też, bo jest lokalny).

Przycisk instalacji pojawia się tylko wtedy, gdy przeglądarka zgłosi taką możliwość (Chrome/Edge na Androidzie i desktopie). Na iPhonie: Safari → Udostępnij → „Do ekranu początkowego”.

## Test na telefonie z Androidem (LAN, bez instalacji)

1. Komputer i telefon w **tej samej sieci Wi‑Fi**.
2. Na komputerze: `python3 -m http.server 8000 --bind 0.0.0.0`.
3. Sprawdź IP komputera (`ip addr` / `ipconfig`), np. `192.168.1.23`.
4. Na telefonie w Chrome otwórz `http://192.168.1.23:8000/`.
5. Jeśli nie działa – zezwól na port 8000 w zaporze (Windows Defender Firewall / `ufw allow 8000`).
6. Debugowanie: `chrome://inspect` na komputerze + debugowanie USB na telefonie (tam też można przekierować port: „Port forwarding” `8000 → localhost:8000`, wtedy na telefonie działa `http://localhost:8000/` razem z PWA).

## Publikacja

Publikuj **cały folder** (albo rozpakowany `wakeboard-rush-web.zip`): `index.html`, `manifest.webmanifest`, `sw.js`, `vendor/`, `icons/`. Sam `index.html` już nie wystarczy – three.js i ikony są w osobnych plikach.

**GitHub Pages** (HTTPS → instalacja PWA działa)
1. Utwórz repozytorium i wrzuć do katalogu głównego zawartość ZIP‑a (lub cały folder projektu).
2. Settings → Pages → Source: „Deploy from a branch”, gałąź `main`, folder `/ (root)`.
3. Po chwili gra jest pod `https://<login>.github.io/<repo>/` – dla tego repozytorium: **[https://albertarrt.github.io/wakeboard-rush/](https://albertarrt.github.io/wakeboard-rush/)**. Wszystkie ścieżki są względne, więc podkatalog repo nie przeszkadza.

**Netlify Drop** (HTTPS)
1. Rozpakuj `wakeboard-rush-web.zip`.
2. Wejdź na https://app.netlify.com/drop i przeciągnij rozpakowany folder – dostaniesz publiczny link HTTPS.

**itch.io**
1. Wgraj `wakeboard-rush-web.zip` (index.html jest w katalogu głównym archiwum).
2. Nowy projekt → Kind of project: **HTML** → zaznacz „This file will be played in the browser”.
3. Ustaw rozmiar okna (np. 960×540), włącz „Mobile friendly” i przycisk pełnego ekranu.
4. Na itch.io gra działa w ramce (iframe) – instalacja PWA i offline tam nie zadziałają; do instalacji użyj GitHub Pages/Netlify.

## Testy

Wymagania: Python 3, Playwright, Pillow, Chromium/Chrome.

```bash
pip install playwright pillow
python3 -m http.server 8765 &               # testy oczekują portu 8765
python3 tests/smoke.py      # ładowanie strony, brak błędów w konsoli
python3 tests/play.py       # bieg, skręt, skok + trik, wywrotka → ekran porażki → restart
python3 tests/features.py   # misje, gwiazdki, wyzwanie dnia + seria, migracja zapisu, duch, power-upy, slow-mo, bufor/okno łaski, przycisk instalacji
python3 tests/pwa.py        # manifest + ikony, service worker, gra offline (context.set_offline)
python3 tests/shots.py      # zrzuty ekranu 01–12 + mobile
python3 tests/shots2.py     # zrzuty ekranu 20–25 (misje, gwiazdki, duch, power-up, slow-mo, instalacja)
python3 tests/soak.py       # losowe sterowanie na wszystkich etapach
python3 tests/autopilot.py  # bot omijający przeszkody
python3 tests/persist.py    # garaż + zapis po przeładowaniu
python3 tests/calibrate.py  # bot z trikami na wszystkich 15 poziomach (kontrola balansu)
```

`tests/pwa.py` można też odpalić na rozpakowanym ZIP‑ie: `python3 tests/pwa.py http://localhost:8766/`.
Ścieżka przeglądarki w testach to `/usr/bin/google-chrome` (flagi SwiftShader dla trybu headless bez GPU) – zmień w `tests/common.py`, jeśli masz inną.

## Zapis

Postęp (rubiny, garaż, odblokowania, rekordy, gwiazdki, misje, wyzwanie dnia i seria, statystyki, ustawienia) jest w `localStorage` pod kluczem `wakeboardRush3D_save_v1` (format v4, automatyczna migracja z v1/v2/v3). Duchy przejazdów są w osobnym kluczu `wakeboardRush3D_ghosts_v1`. Wyczyszczenie danych strony resetuje postęp; RESET PROGRESS w SETTINGS czyści też duchy.
