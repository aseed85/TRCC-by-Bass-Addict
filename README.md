# TRCC by Bass Addict 2.0.4

## ⬇️ [Pobierz / Download – TRCC by Bass Addict 2.0.4 (Windows, 993 MB)](https://github.com/aseed85/TRCC-by-Bass-Addict/releases/download/v2.0.4/TRCC.by.Bass.Addict.-.Instalator.2.0.4.exe)

**[Polski](https://github.com/aseed85/TRCC-by-Bass-Addict#polski) · [English](https://github.com/aseed85/TRCC-by-Bass-Addict#english)**

---

## Polski

> 🎵 **Kilka słów ode mnie**
>
> Bass Addict to mój własny projekt muzyczny. Muzykę tworzę od 25 lat, a TRCC by Bass Addict powstało między innymi z miłości do muzyki: żeby słuchając jej, można ją było również „widzieć” 🙂
>
> Jeśli korzystasz z TRCC by Bass Addict, wejdź na moją stronę, Spotify, YouTube albo TikToka, zaobserwuj i napisz komentarz. Zrób dla mnie aż tyle, bo dla mnie to wiele, a przy okazji posłuchaj 🙂
>
> 🌐 [bassaddictedm.pro](https://www.bassaddictedm.pro) · 🎧 [Spotify](https://open.spotify.com/artist/47OTn3pe3aWEI2wffyBtJQ) · ▶️ [YouTube](https://www.youtube.com/@bassaddictedm) · 🎶 [TikTok](https://www.tiktok.com/@bassaddictedm)
TRCC by Bass Addict obsługuje wyświetlacz LCD w obudowie lub chłodzeniu, na przykład Thermalright Grand Vision 360. Na ekranie mogą być motywy, czujniki, wideo oraz wizualizacje muzyki AVS i MilkDrop. Program synchronizuje też podświetlenie RGB całego komputera z obrazem i muzyką.

### Pobieranie i instalacja
1. Pobierz instalator: **[TRCC by Bass Addict - Instalator 2.0.4.exe](https://github.com/aseed85/TRCC-by-Bass-Addict/releases/download/v2.0.4/TRCC.by.Bass.Addict.-.Instalator.2.0.4.exe)** (993 MB). Jest też w sekcji *Assets* wydania.
2. Uruchom instalator. Windows zapyta **raz** o uprawnienia administratora (UAC), bo w tym kroku instaluje sterownik PawnIO i rejestruje zadania czujników oraz RGB.
3. Potem program działa bez pytań UAC, także przy starcie systemu.

> Instalator nie jest podpisany cyfrowo. Jeśli Windows SmartScreen pokaże „Nieznany wydawca”, kliknij **Więcej informacji → Uruchom mimo to**.

### Dlaczego instalator waży prawie 1 GB?
Prawie cały rozmiar to gotowe biblioteki presetów. Sam program jest mały.

| Składnik | Rozmiar | Zawartość |
|---|---|---|
| Presety LCD: biblioteka motywów | ~860 MB | 2039 motywów LCD z tłami, maskami i animacjami (PNG, JPG, GIF, `Theme.zt`) we wszystkich rozdzielczościach ekranów |
| Presety LCD Bass Addict | ~105 MB | 11 własnych motywów z wideo i animacjami |
| Presety MilkDrop | ~77 MB | 645 presetów MilkDrop / MilkDrop 2 z teksturami |
| Silnik RGB (OpenRGB) | ~68 MB | obsługa płyt głównych, kart graficznych, RAM i peryferiów |
| Program | ~20 MB | aplikacja w Rust z własnym silnikiem AVS i MilkDrop |
| Sterownik PawnIO | ~3 MB | dostęp do czujników i magistrali SMBus (RAM RGB) |
| Presety AVS | ~2 MB | 192 presety AVS: oryginalne z Winampa i 32 od TRCC |

Po instalacji wszystko zajmuje około 1,1 GB.

### Funkcje

**Wyświetlacz LCD**
- Automatyczne wykrywanie wyświetlacza Grand Vision przez USB. Obrót 0/90/180/270° i regulacja jasności.
- Studio LCD: motywy, szablony, galeria z kategoriami, miniatury i podgląd na żywo.
- Edytor: tło, maska, wideo, karty danych, pozycja, czcionka, kolor i jednostki.
  - Przesuwanie elementów myszą i klawiszami.
  - **Delete** usuwa zaznaczony element.
- Krycie maski, krycie każdego napisu i **łączny suwak krycia wszystkich napisów**.
- Karty danych: czujniki, czas 12/24 h, dzień tygodnia, data, własny tekst, ikony.
- Multimedia: obrazy, GIF i wideo (MP4/MKV/MOV/AVI) z kadrowaniem i obrotem.
- Przechwytywanie fragmentu ekranu na LCD.
- Import i eksport motywów `.tr` / `.lzt` / `Theme.zt`. Pliki oryginalnych presetów nie są zmieniane, a zapis dokładnie odtwarza ich format.

**Czujniki** (własny silnik, bez HWiNFO)
- CPU: temperatury, obciążenie, zegary, moc.
- GPU: temperatury, obciążenie, pamięć, moc, wiele kart przez NVML.
- RAM: zajętość, moc DRAM i GT.
- Dyski: temperatury i aktywność.
- Sieć, wentylatory i napięcia płyty (Super I/O ITE).
- Liczniki Windows (PDH) i dane SMBIOS.

**Wizualizacje AVS**
- Pełny silnik Winamp AVS: import, odtwarzanie na żywo, edycja drzewa efektów i eksport do oryginalnego formatu.
- Edytor wszystkich efektów, w tym kodu SuperScope, Texer i EEL2.

**Wizualizacje MilkDrop**
- Własny silnik MilkDrop / MilkDrop 2 w Rust z renderowaniem na GPU.
- Wyświetlanie na LCD, jako tapeta pulpitu, na pełnym ekranie i w podglądzie.
- Edytor presetów MilkDrop z podglądem na żywo.
- **Pełna automatyczna synchronizacja**: zmiana w edytorze, zapis lub wybór innego presetu (z listy, następny lub poprzedni, losowy, automatyczne przełączanie) od razu pojawia się na LCD, tapecie, pełnym ekranie i w podglądzie.
- Rozdzielczość pełnego ekranu i tapety dobierana automatycznie do monitora.
- Przy pierwszym uruchomieniu włącza się „Bass Addict - Spectrum Mountains v3 Beat”.

**RGB**
- Synchronizacja podświetlenia całego komputera z obrazem na LCD lub z muzyką.
- Obsługiwane urządzenia:
  - płyty główne i taśmy ARGB;
  - karty graficzne;
  - pamięć RAM (także Kingston Fury DDR4);
  - klawiatury i myszy Corsair;
  - urządzenia obsługiwane przez OpenRGB 1.1.
- Automatyczne mapowanie jak w OpenRGB: typ urządzenia, macierze LED, pojedyncze diody.
- Schemat `presets\TRCC-RGB-layout.json` powstaje sam przy pierwszym wykryciu sprzętu.
- Test adresów diod, kalibracja kolorów, jasność i żywe kolory.

**Presety i ustawienia**
- Przy zapisie nowego presetu wpisujesz własną nazwę.
- Interfejs w 6 językach: PL, EN, DE, ES, RU, ZH.
- Autostart z systemem i ikona w zasobniku.

### Co nowego w 2.0.4
- **Więcej ekranów Thermalright (eksperymentalnie).** Program wykrywa teraz wszystkie mostki USB z oryginalnego TRCC, nie tylko `87AD:70DB`: także `0416:5302` (WinUSB i HID), `0416:5406`, `0416:5408` i `0416:5409`, każdy z własnym protokołem. Obejmuje to m.in. **Core Matrix VISION / Core Vision**, Hyper Vision, Elite Vision, Frozen Warframe (Pro/Ultra/SE), Mjolnir Vision i Stream Vision.
- **Uwaga:** na sprzęcie sprawdzony jest tylko Grand Vision 360. Jeśli masz inny ekran — prosimy o zgłoszenie (zdjęcie ekranu + plik logu + VID:PID z Menedżera urządzeń).

### Co nowego w 2.0.3
- **Inne ekrany Thermalright (eksperymentalnie).** Program sam rozpoznaje model ekranu z odpowiedzi urządzenia (tak jak oryginalny TRCC 2.1.8.2) i wysyła obraz w jego natywnej rozdzielczości: m.in. 1600×720 (Trofeo Vision), 1280×480, 1920×462 / 1920×440, 960×540, 960×320, 854×480, 800×480, 640×480, 640×172, 320×320 i 320×240. Dotyczy ekranów podłączonych przez mostek USB `87AD:70DB` (USBDISPLAY).
- 🙂 W wersji 2.0.2 zapomniałem o innych ekranach Thermalright — nadrabiam!
- **Pełne proporcje na każdym ekranie.** Studio, edytor i cały tor obrazu pracują w natywnej rozdzielczości wykrytego ekranu, a nie w kwadracie 480×480. Ekrany szerokie (np. 1920×462, 1600×720, 1280×480) i pionowe dostają obraz na całą szerokość, bez pasów.
- Tapeta, tło, wideo, maska, karty danych, MilkDrop i AVS są rysowane w natywnych współrzędnych ekranu. Nic nie jest sztucznie rozciągane: obraz o innych proporcjach jest przycinany (wypełnienie) albo dostaje pasy (dopasowanie).
- Po wykryciu innego ekranu biblioteka motywów sama przełącza się na pasujący folder (`Theme1600720`, `Theme1920462`, `Theme1280480` itd.), z motywami w ich natywnych współrzędnych. Dla 1600×720 wybierany jest też wariant `u` lub `l` zależnie od trybu ekranu, tak jak w oryginale.
- Status połączenia pokazuje nazwę wykrytego ekranu z dopiskiem „nietestowany”.
- **Uwaga:** autor ma tylko Grand Vision 360 — pozostałe ekrany (także pełne proporcje na nich) są obsługiwane na podstawie analizy oryginalnego programu i **nie były testowane na sprzęcie**. Prosimy o zgłoszenia (zdjęcie ekranu + plik logu). Grand Vision 360 działa dokładnie jak w 2.0.2.

### Co nowego w 2.0.2
- **RGB:**
  - lepsze wykrywanie sprzętu innych użytkowników: Fury DDR4 na płytach AMD, dwa identyczne urządzenia, bardzo duże strefy LED;
  - automatyczne mapowanie urządzeń;
  - plik schematu RGB tworzony automatycznie;
  - po wyłączeniu synchronizacji klawiatura i mysz wracają do własnego podświetlenia;
  - nowa opcja „Gaś podświetlenie przy starcie i zamknięciu”, domyślnie wyłączona.
- **MilkDrop:**
  - pełna automatyczna synchronizacja LCD, tapety, pełnego ekranu i podglądu;
  - poprawione chwilowe zawieszanie.
- **Czujniki:** dużo więcej odczytów z własnego silnika, bez HWiNFO.
- **Edytor LCD:**
  - łączny suwak krycia napisów i krycie każdego napisu;
  - Delete usuwa element;
  - poprawiony układ suwaków.
- **Presety:**
  - własne nazwy przy zapisie, koniec z dopiskami „-moj-2-moj-…”;
  - nowe presety LCD i MilkDrop od Bass Addict.
- **Instalator:** jedno okno UAC przy instalacji zamiast kilku podczas używania programu.

### Wymagania
- Windows 10/11 64-bit.
- Do RGB trzeba zamknąć inne programy RGB (SignalRGB, iCUE, Armoury Crate, RGB Fusion), bo sterują tymi samymi urządzeniami.

### Licencje
Program korzysta z OpenRGB (GPL-2.0), PawnIO, projectM / MilkDrop oraz presetów AVS. Licencje i źródła są w folderze `Licencje` po instalacji.

Biblioteka motywów LCD pochodzi z darmowego programu TRCC firmy Thermalright i pozostaje jej własnością. Jest dołączona dla wygody właścicieli ekranów Thermalright i zostanie usunięta na prośbę właściciela. TRCC by Bass Addict nie jest oficjalnym programem Thermalright.

---

## English

> 🎵 **A few words from me**
>
> Bass Addict is my own music project. I've been making music for 25 years, and TRCC by Bass Addict was born, among other things, out of a love of music: so that while you listen to it, you can also "see" it 🙂
>
> If you use TRCC by Bass Addict, visit my website, Spotify, YouTube or TikTok, follow me and leave a comment. Do just that much for me, because it means a lot to me, and give it a listen while you're there 🙂
>
> 🌐 [bassaddictedm.pro](https://www.bassaddictedm.pro) · 🎧 [Spotify](https://open.spotify.com/artist/47OTn3pe3aWEI2wffyBtJQ) · ▶️ [YouTube](https://www.youtube.com/@bassaddictedm) · 🎶 [TikTok](https://www.tiktok.com/@bassaddictedm)
TRCC by Bass Addict drives the LCD screen in your case or cooler, for example the Thermalright Grand Vision 360. The screen can show themes, sensors, video, and AVS and MilkDrop music visualizations. The app also syncs the whole PC's RGB lighting with the picture and the music.

### Download and install
1. Download the installer: **[TRCC by Bass Addict - Instalator 2.0.4.exe](https://github.com/aseed85/TRCC-by-Bass-Addict/releases/download/v2.0.4/TRCC.by.Bass.Addict.-.Instalator.2.0.4.exe)** (993 MB). It is also under the release's *Assets*.
2. Run it. Windows asks for administrator rights (UAC) **once**, because this step installs the PawnIO driver and registers the sensor and RGB tasks.
3. After that the app runs without UAC prompts, including at system startup.

> The installer is not digitally signed. If Windows SmartScreen shows "Unknown publisher", click **More info → Run anyway**.

### Why is the installer almost 1 GB?
Almost all of it is ready-made preset libraries. The program itself is small.

| Component | Size | Contents |
|---|---|---|
| LCD presets: theme library | ~860 MB | 2039 LCD themes with backgrounds, masks and animations (PNG, JPG, GIF, `Theme.zt`) for every screen resolution |
| Bass Addict LCD presets | ~105 MB | 11 own themes with video and animations |
| MilkDrop presets | ~77 MB | 645 MilkDrop / MilkDrop 2 presets with textures |
| RGB engine (OpenRGB) | ~68 MB | support for motherboards, graphics cards, RAM and peripherals |
| Program | ~20 MB | Rust app with its own AVS and MilkDrop engines |
| PawnIO driver | ~3 MB | access to sensors and the SMBus (RAM RGB) |
| AVS presets | ~2 MB | 192 AVS presets: Winamp originals and 32 from TRCC |

About 1.1 GB once installed.

### Features

**LCD screen**
- Detects the Grand Vision screen over USB automatically. Rotation 0/90/180/270° and brightness control.
- LCD Studio: themes, templates, a gallery with categories, thumbnails and live preview.
- Editor: background, mask, video, data cards, position, font, color and units.
  - Move elements with the mouse or the keyboard.
  - **Delete** removes the selected element.
- Opacity for the mask, for each text, and a **combined slider for all texts**.
- Data cards: sensors, 12/24 h time, weekday, date, custom text, icons.
- Media: images, GIF and video (MP4/MKV/MOV/AVI) with cropping and rotation.
- Screen capture of a chosen area to the LCD.
- `.tr` / `.lzt` / `Theme.zt` import and export. Original preset files are never changed, and saving reproduces their format exactly.

**Sensors** (own engine, no HWiNFO)
- CPU: temperatures, load, clocks, power.
- GPU: temperatures, load, memory, power, multiple cards through NVML.
- RAM: usage, DRAM and GT power.
- Drives: temperatures and activity.
- Network, fans and board voltages (ITE Super I/O).
- Windows counters (PDH) and SMBIOS data.

**AVS visualizations**
- Full Winamp AVS engine: import, live playback, effect tree editing, and export to the original format.
- Editors for every effect, including SuperScope, Texer and EEL2 code.

**MilkDrop visualizations**
- Own MilkDrop / MilkDrop 2 engine in Rust, rendered on the GPU.
- Shows on the LCD, as desktop wallpaper, fullscreen and in the preview.
- MilkDrop preset editor with live preview.
- **Full automatic sync**: an edit, a save, or picking another preset (from the list, next or previous, random, auto-switch) shows up at once on the LCD, wallpaper, fullscreen and preview.
- Fullscreen and wallpaper resolution follows your monitor automatically.
- "Bass Addict - Spectrum Mountains v3 Beat" starts on first launch.

**RGB**
- Syncs the whole PC's lighting with the LCD picture or with the music.
- Supported devices:
  - motherboards and ARGB strips;
  - graphics cards;
  - RAM (including Kingston Fury DDR4);
  - Corsair keyboards and mice;
  - devices supported by OpenRGB 1.1.
- Automatic mapping like OpenRGB: device type, LED matrices, single LEDs.
- The layout file `presets\TRCC-RGB-layout.json` is created on the first hardware scan.
- LED address test, color calibration, brightness and vivid colors.

**Presets and settings**
- You type your own name when you save a new preset.
- Interface in 6 languages: PL, EN, DE, ES, RU, ZH.
- Starts with Windows, with a tray icon.

### What's new in 2.0.4
- **More Thermalright screens (experimental).** The app now detects every USB bridge the original TRCC supports, not only `87AD:70DB`: also `0416:5302` (WinUSB and HID), `0416:5406`, `0416:5408` and `0416:5409`, each with its own protocol. This covers e.g. **Core Matrix VISION / Core Vision**, Hyper Vision, Elite Vision, Frozen Warframe (Pro/Ultra/SE), Mjolnir Vision and Stream Vision.
- **Note:** only the Grand Vision 360 is tested on hardware. If you own another screen, please report (photo of the screen + log file + VID:PID from Device Manager).

### What's new in 2.0.3
- **Other Thermalright screens (experimental).** The app identifies the screen model from the device's handshake reply (as the original TRCC 2.1.8.2 does) and sends pictures at its native resolution, including 1600×720 (Trofeo Vision), 1280×480, 1920×462 / 1920×440, 960×540, 960×320, 854×480, 800×480, 640×480, 640×172, 320×320 and 320×240. This covers screens connected through the `87AD:70DB` (USBDISPLAY) USB bridge.
- 🙂 In 2.0.2 I forgot about the other Thermalright screens — catching up now!
- **Full proportions on every screen.** The Studio, the editor and the whole picture pipeline work at the detected screen's native resolution instead of a 480×480 square. Wide screens (e.g. 1920×462, 1600×720, 1280×480) and portrait screens get a full-width picture with no bars.
- Wallpaper, background, video, mask, data cards, MilkDrop and AVS are drawn in the screen's native coordinates. Nothing is artificially stretched: a picture with other proportions is cropped (fill) or letterboxed (fit).
- When another screen is detected, the theme library switches to the matching folder (`Theme1600720`, `Theme1920462`, `Theme1280480` and so on), with themes in their native coordinates. For 1600×720 the `u` or `l` variant is chosen from the screen mode, as in the original.
- The connection status shows the detected screen name marked "untested".
- **Note:** the author only owns a Grand Vision 360 — the other screens (including full proportions on them) are supported from analysis of the original software and **have not been tested on hardware**. Reports (photo of the screen + log file) are welcome. The Grand Vision 360 behaves exactly as in 2.0.2.

### What's new in 2.0.2
- **RGB:**
  - better detection on other people's hardware: Fury DDR4 on AMD boards, two identical devices, very large LED zones;
  - automatic device mapping;
  - RGB layout file created automatically;
  - when sync is off, the keyboard and mouse go back to their own lighting;
  - new option "Turn lighting off at startup and shutdown", off by default.
- **MilkDrop:**
  - full automatic sync of LCD, wallpaper, fullscreen and preview;
  - fixed short freezes.
- **Sensors:** many more readings from the own engine, no HWiNFO.
- **LCD editor:**
  - combined text opacity slider and per-text opacity;
  - Delete removes the element;
  - fixed slider layout.
- **Presets:**
  - your own names when saving, no more "-moj-2-moj-…" suffixes;
  - new LCD and MilkDrop presets by Bass Addict.
- **Installer:** one UAC prompt at install time instead of several while using the app.

### Requirements
- Windows 10/11 64-bit.
- For RGB, close other RGB apps (SignalRGB, iCUE, Armoury Crate, RGB Fusion), because they control the same devices.

### Licenses
The app uses OpenRGB (GPL-2.0), PawnIO, projectM / MilkDrop and AVS presets. Licenses and sources are in the `Licencje` folder after installation.

The LCD theme library comes from Thermalright's free TRCC software and remains Thermalright's property. It is included for the convenience of Thermalright screen owners and will be removed at the owner's request. TRCC by Bass Addict is not official Thermalright software.

---

© 2026 Przemysław Maciejkiewicz - Bass Addict

Kontakt / Contact: maciejkiewicz.ft@gmail.com
