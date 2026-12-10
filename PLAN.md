================================================================================

SPACEFIGHTER_NETCODE — PLAN ROZWOJU PROJEKTU (ROADMAP)

================================================================================

Silnik:   Godot 4.7.2 (Forward+, Jolt Physics, D3D12)

Język:    Ściśle typowany GDScript

Baza:     v2.5 (Zoptymalizowana wersja 2.0)



--------------------------------------------------------------------------------

ARCHITEKTONICZNE ZASADY PROJEKTU (OBOWIĄZUJĄCE CAŁY ZESPÓŁ)

--------------------------------------------------------------------------------

1. Ścisłe typowanie (Godot 4.7): Wszystkie zmienne, parametry i zwroty funkcji

   muszą posiadać jawne typy oraz rzutowanie enumów operatorem `as`.

2. Wzorzec Doll-Controller: `BaseShip` odpowiada wyłącznie za fizykę 6DOF,

   systemy broni i stan statku; `PCRig` obsługuje lokalne wejście gracza

   (`owner_peer_id == multiplayer.get_unique_id()`).

3. Autorytet serwera: Host (peer ID 1) przelicza fizykę, trafienia, obrażenia,

   cooldowny i replikuje stan do klientów.

4. Wydajność D3D12 / Jolt: Współdzielimy siatki i materiały dla VFX, unikamy

   `find_child()` w pętlach `_process`/`_physics_process`/`_input` i nie

   renderujemy nieaktywnych kamer ani `SubViewport` w tle.



================================================================================

FAZA 1: POPRAWKI TECHNICZNE, UI GRAFIKI I BALANS BRONI

================================================================================



[Krok 1.1] Odblokowanie FPS, ustawienia graficzne (APPLY) oraz balans uzbrojenia

Pliki: Core/SettingsManager.gd, UI/MainMenu.gd, Entities/Ship/BaseShip.gd,

       Entities/Weapons/HomingMissile.gd

- Odblokowanie >240 FPS: Wyłączenie wymuszonego V-Sync

  (`DisplayServer.window_set_vsync_mode(DisplayServer.VSYNC_DISABLED)`) przy

  wyborze limitu `UNLIMITED` (`fps_limit == 0`).

- Ustawienia graficzne z przyciskiem APPLY: Oddzielenie roboczego podglądu

  wybranych opcji (tryb okna, rozdzielczość, limit FPS) od aktywnego stanu

  okna i zatwierdzanie zmian dedykowanym przyciskiem `APPLY`.

- Balans uzbrojenia:

  * Lasery (`BaseShip.gd`): +30% zasięgu (600 m -> 780 m) oraz +30% prędkości

    (500 m/s -> 650 m/s).

  * Rakiety samonaprowadzające (`HomingMissile.gd`): +50% prędkości

    (95 m/s -> 142.5 m/s) wraz z korektą prędkości skrętu (`TURN_RATE`),

    aby rakieta nie przestrzeliwała celu.



================================================================================

FAZA 2: OPRAWA GRAFICZNA, SMUGI 10-15 S I NOWOCZESNY HUD

================================================================================



[Krok 2.1] Długie, rozpraszające się smugi (10-15 s) oraz efekt pędu FPP

Pliki: Entities/Ship/BaseShip.tscn, Entities/Weapons/FlareDecoy.gd,

       Entities/Controllers/PCRig.gd

- Smuga silnika (`BaseShip.tscn`): Wydłużenie czasu życia cząsteczek do ~12 s,

  zwiększenie gęstości oraz dodanie krzywej skali i zanikania alfa, aby smuga

  zostawała w przestrzeni na 10-15 s i powoli rozpraszała się na końcu.

- Smugi flar (`FlareDecoy.gd`): Oddzielenie 5-sekundowego spalania rdzenia

  (zrywanie locka) od 10-15-sekundowego dymu, który powoli rozlatuje się za

  flarą w przestrzeni kosmicznej.

- Pęd FPP (`PCRig.gd`): Przebudowa `SpaceDust` na dynamiczne smugi prędkości

  reagujące na wektor ruchu i dopalacz + dopracowanie dynamicznego FOV.



[Krok 2.2] Ulepszenie nieba, mgławic i oświetlenia PBR

Pliki: Assets/Shaders/space_sky.gdshader, Scenes/TestArena.tscn,

       Scenes/TestArena.gd

- Wielowarstwowe mgławice kosmiczne, większy kontrast i zróżnicowanie gwiazd

  oraz dopracowanie oświetlenia krawędziowego statków i obiektów PBR.



[Krok 2.3] Nowoczesny HUD bojowy i lotniczy

Pliki: UI/FlightHUD.gd, UI/FlightHUD.tscn

- Wektor lotu (Flight Path / Prograde Marker): Wskaźnik rzeczywistego kierunku

  przemieszczania się statku w bezwładności 6DOF.

- Przeprojektowanie interfejsu kokpitu: Nowoczesny celownik, łuki/wskaźniki

  tarczy, kadłuba i energii dopalacza, czytelniejsze ramki celów oraz slot

  pod wskaźnik aktywnej umiejętności statku.



================================================================================

FAZA 3: SYSTEM OZNACZANIA CELÓW (10 S) I UMIEJĘTNOŚCI STATKÓW

================================================================================



[Krok 3.1] Oznaczanie zlockowanego celu na 10 sekund (Target Spotting)

Pliki: Entities/Ship/BaseShip.gd, Network/NetworkManager.gd, UI/FlightHUD.gd

- Po pełnym zlockowaniu przeciwnika w trybie rakiety cel otrzymuje status

  `spotted_timer = 10.0` (synchronizowany przez serwer).

- Przez 10 sekund cel pozostaje oznaczony na HUD-zie (z dystansem i znacznikiem

  kierunkowym poza ekranem), nawet po opuszczeniu ramki namierzania lub

  schowaniu się za przeszkodą.



[Krok 3.2] Aktywne umiejętności (Abilities) dla 3 klas statków

Pliki: Core/SettingsManager.gd, Entities/Controllers/PCRig.gd,

       Entities/Ship/BaseShip.gd, UI/FlightHUD.gd

- Dodanie konfigurowalnej akcji `ship_ability` (klawiatura + kontroler) oraz

  wskaźnika gotowości / cooldownu na HUD-zie:

  * Statek 1 (Interceptor) — Sensor Pulse: Impuls skanujący w promieniu X

    wokół statku, oznaczający (spotujący) wszystkie cele w zasięgu na Y sekund.

  * Statek 2 (Striker) — Tactical Warp: Błyskawiczny skok nadprzestrzenny w

    kierunku aktualnie zlockowanego celu z bezpiecznym wyhamowaniem przed

    celem, walidacją kolizji na trasie i efektem VFX.

  * Statek 3 (Bastion) — Aegis Overshield: Aktywacja tymczasowej dodatkowej

    tarczy ochronnej z efektem wzmocnienia pola siłowego.



================================================================================

FAZA 4: ROZBUDOWA DEATHMATCH I NOWE TRYBY GRY

================================================================================



[Etap 4.1] Pełnoprawny tryb DEATHMATCH

Pliki: Scenes/TestArena.gd, Network/NetworkManager.gd, UI/FlightHUD.gd

- Limit fragów i czasu rundy, ekran końcowy z podium i tabelą wyników

  (`NEW MATCH` / `MAIN MENU`), kill-feed na HUD-zie, krótka ochrona po

  odrodzeniu oraz punkty odnowy tarczy/kadłuba/rakiet na arenie.



[Etap 4.2] Wyścig w pierścieniu gazowego olbrzyma (np. Jowisz)

Pliki: Core/ArenaGenerator.gd, Scenes/TestArena.gd, Entities/Course/FPVGate.gd

- Nowa mapa / wariant trasy z gigantyczną planetą z pasami atmosfery w tle

  oraz gęstym pierścieniem asteroid i bramek ułożonych wzdłuż krzywizny

  pierścienia.



[Etap 4.3] Tryb drużynowy DOMINATION + MOTHERSHIP

Pliki: Network/NetworkManager.gd, Scenes/TestArena.gd, UI/FlightHUD.gd,

       UI/MatchLobbyOverlay.gd

- Podział graczy na dwie drużyny w lobby przed meczem.

- Dwa wielkie statki-matki (`Mothership`) jako bazy drużyn i cele strategiczne.

- Strefy / boje do przejmowania w przestrzeni kosmicznej oraz punktacja

  drużynowa (kontrola sektorów + niszczenie systemów wrogiego Mothershipa).

================================================================================