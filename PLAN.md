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

FAZA 2: OPRAWA GRAFICZNA, SMUGI 10-15 S ORAZ PODWÓJNY HUD (FPP / TPP)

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



[Krok 2.3] Dwa dedykowane warianty HUD dla widoku z kokpitu (FPP) i z 3. osoby (TPP)

Pliki: UI/FlightHUD.gd, UI/FlightHUD.tscn, Entities/Ship/BaseShip.gd

- Rozdzielenie interfejsu na dwa tryby dopasowane do aktywnej kamery (`V` / `Y`):

  * Tryb Kokpitu (FPP — taktyczny HUD lotniczy): Wektor lotu (Flight Path /

    Prograde Marker) pokazujący rzeczywisty ruch w bezwładności 6DOF,

    drabinka przechyłu/pochylenia (pitch/roll ladder), centralny celownik,

    wskaźniki energii dopalacza, tarczy, kadłuba oraz slot pod sferyczny

    radar 3D i umiejętność statku.

  * Tryb 3. Osoby (TPP — dynamiczny HUD akcji): Czysty widok wokół statku,

    paski tarczy/kadłuba i dopalacza zintegrowane wokół sylwetki lub narożników,

    wyraźne znaczniki celów w przestrzeni i kompaktowy wskaźnik zagrożeń.



================================================================================

FAZA 3: SFERYCZNY RADAR 3D + RWR, OZNACZANIE CELÓW I UMIEJĘTNOŚCI

================================================================================



[Krok 3.1] Sferyczny Radar 3D (aktywny/pasywny) + System RWR w jednej kuli 3D

Pliki: Entities/Ship/BaseShip.gd, UI/FlightHUD.gd, UI/TacticalSphere3D.gd,

       Core/SettingsManager.gd

- Wspólna taktyczna kula 3D (holograficzna sfera w kokpicie / narożniku HUD)

  łącząca dwie warstwy informacji przestrzennej w 360 stopniach:

  * Warstwa Radaru 3D (włączana i wyłączana klawiszem `ship_toggle_radar`):

    - Radar WŁĄCZONY (Aktywny): Wykrywa i wyświetla wszystkie obiekty w pełnym

      promieniu sfery (sojusznicy, wrogowie, cele misji, przeszkody) jako

      punkty 3D z liniami wysokości względem płaszczyzny statku — ale zdradza

      własną pozycję na radarach przeciwników z większego dystansu.

    - Radar WYŁĄCZONY (Tryb Cichy / Stealth): Wygasza aktywną emisję i ukrywa

      własny statek na radarach wroga poza bliskim zasięgiem wizualnym,

      pozostawiając lokalnie wyłącznie pasywny nasłuch RWR.

  * Warstwa RWR (Radar Warning Receiver — zawsze aktywna w kuli 3D):

    - Pokazuje wektory kierunkowe 3D emitentów namierzania (`LOCK`) oraz

      lecących w stronę statku rakiet (`MISSILE`) z pulsującym wektorem

      zbliżania i sygnałem dźwiękowym ostrzegającym o kierunku zagrożenia.



[Krok 3.2] Oznaczanie zlockowanego celu na 10 sekund (Target Spotting)

Pliki: Entities/Ship/BaseShip.gd, Network/NetworkManager.gd, UI/FlightHUD.gd

- Po pełnym zlockowaniu przeciwnika w trybie rakiety cel otrzymuje status

  `spotted_timer = 10.0` (synchronizowany przez serwer).

- Przez 10 sekund cel pozostaje oznaczony na HUD-zie i w kuli radaru 3D,

  nawet po opuszczeniu ramki namierzania lub schowaniu się za przeszkodą.



[Krok 3.3] Aktywne umiejętności (Abilities) dla 3 klas statków

Pliki: Core/SettingsManager.gd, Entities/Controllers/PCRig.gd,

       Entities/Ship/BaseShip.gd, UI/FlightHUD.gd

- Konfigurowalna akcja `ship_ability` (klawiatura + pad) z cooldownem na HUD:

  * Statek 1 (Interceptor) — Sensor Pulse: Impuls skanujący w promieniu X

    wokół statku, oznaczający (spotujący) wszystkie cele w zasięgu na Y sekund

    nawet przy wyłączonym radarze aktywnym.

  * Statek 2 (Striker) — Tactical Warp: Błyskawiczny skok nadprzestrzenny w

    kierunku aktualnie zlockowanego celu z bezpiecznym wyhamowaniem przed

    celem, walidacją kolizji na trasie i efektem VFX.

  * Statek 3 (Bastion) — Aegis Overshield: Aktywacja tymczasowej dodatkowej

    tarczy ochronnej z efektem wzmocnienia pola siłowego.



================================================================================

FAZA 4: KONFIGURACJA UZBROJENIA I SYSTEMÓW (STYL VTOL VR) Z BALANSEM MASY

================================================================================



[Krok 4.1] Wybór uzbrojenia i modułów podsystemów (w stylu VTOL VR)

Pliki: Core/ShipArchetype.gd, Core/SettingsManager.gd, UI/MainMenu.gd,

       UI/MatchLobbyOverlay.gd, Entities/Ship/BaseShip.gd, Network/NetworkManager.gd

- System węzłów podwieszeń (Hardpoints) i modułów kadłuba wybieranych przed

  startem (w menu wyboru statku i w lobby przed meczem/respawnem):

  * Warianty dział podstawowych (różna szybkostrzelność, prędkość pocisku,

    obrażenia przeciwko tarczom vs kadłubowi).

  * Warianty rakiet zależne od klasy statku (różne limity udźwigu dla

    Interceptor / Striker / Bastion):

    - Lekkie rakiety przechwytujące (szybkie, zwrotne, mniejsze obrażenia).

    - Standardowe rakiety wielozadaniowe (zbalansowane).

    - Ciężkie rakiety przeciwpancerne (duże obrażenia i spowolnienie, wolniejsze).

  * Moduły ulepszeń podsystemów:

    - Dodatkowe kondensatory dopalacza (+pojemność / szybsza regeneracja boosta).

    - Wzmacniacze generatora tarcz (+maksymalna pojemność / szybszy start

      regeneracji osłon).

- Balans fizyczny oparty na masie i mocy (VTOL VR):

  * Każde podwieszenie rakietowe oraz moduł tarczy/boosta dodaje masę i pobór

    energii, co bezpośrednio wpływa na prędkość maksymalną, przyspieszenie

    i zwrotność statku (wyświetlane na żywo na paskach statystyk przed lotem).

  * Odpalenie rakiet w trakcie walki zmniejsza aktualną masę statku i stopniowo

    przywraca mu pełną zwinność.



================================================================================

FAZA 5: AUTONOMICZNE WIEŻYCZKI OBRONNE (LASEROWE I RAKIETOWE)

================================================================================



[Krok 5.1] Uniwersalne wieżyczki obronne AI (Turrets)

Pliki: Entities/Weapons/DefenseTurret.gd, Entities/Weapons/DefenseTurret.tscn,

       Network/NetworkManager.gd

- Autorytatywne po stronie serwera obiekty obronne (wielokrotnego użytku na

  mapach Deathmatch, Time Trial oraz do ochrony bazy/Mothershipa w Dominacji):

  * Wieżyczka laserowa (CIWS / Point Defense): Szybki obrót wieżyczki,

    predykcja ruchu celu, ogień zaporowy średniego zasięgu.

  * Wieżyczka rakietowa (SAM / Space Launcher): Wykrywa cele w zasięgu,

    generuje prawdziwy sygnał namierzania w RWR gracza (2-3 s locka) i odpala

    rakiety samonaprowadzające, które można zmylić flarami lub ukryć się

    wyłączając aktywny radar.

  * Możliwość zniszczenia wieżyczek lub ich czasowego wyłączenia na arenie.



================================================================================

FAZA 6: ROZBUDOWA DEATHMATCH, TIME TRIAL I NOWE TRYBY GRY

================================================================================



[Etap 6.1] Pełnoprawny tryb DEATHMATCH

Pliki: Scenes/TestArena.gd, Network/NetworkManager.gd, UI/FlightHUD.gd

- Limit fragów i czasu rundy, ekran końcowy z podium i tabelą wyników

  (`NEW MATCH` / `MAIN MENU`), kill-feed na HUD-zie, krótka ochrona po

  odrodzeniu, wieżyczki obronne strefy spawnu oraz bramki regeneracji.



[Etap 6.2] Tryb TIME TRIAL (samodzielny + strefa startowa w Test Area)

Pliki: Scenes/TestArena.gd, Core/ArenaGenerator.gd, Entities/Course/FPVGate.gd,

       UI/FlightHUD.gd

- Dedykowany tryb Time Trial z pomiarem czasu okrążenia/przelotu, punktami

  kontrolnymi i zapisem najlepszych wyników lokalnych/sesji.

- W `TEST_ENVIRONMENT`: dedykowana bramka startowa w przestrzeni, wlecenie

  w którą natychmiast uruchamia próbę czasową na torze testowym bez opuszczania

  mapy.



[Etap 6.3] Wyścigi i Time Trial na powierzchni mega-obiektów (Planeta / Gigantyczny Statek)

Pliki: Core/PlanetaryCourseGenerator.gd, Scenes/PlanetaryArena.tscn,

       Scenes/TestArena.gd

- Dwie widowiskowe scenerie niskiego przelotu (trench-run / kaniony):

  * Przelot nad powierzchnią dużej planety (lub w pierścieniu gazowego olbrzyma

    typu Jowisz) z bramkami umieszczonymi nisko nad terenem i wśród asteroid.

  * Przelot wzdłuż nadbudówek i korytarzy gigantycznego krążownika / stacji

    kosmicznej z aktywnymi wieżyczkami obronnymi na trasie.



[Etap 6.4] Tryb drużynowy DOMINATION + MOTHERSHIP

Pliki: Network/NetworkManager.gd, Scenes/TestArena.gd, UI/FlightHUD.gd,

       UI/MatchLobbyOverlay.gd

- Podział graczy na dwie drużyny w lobby przed meczem.

- Dwa wielkie statki-matki (`Mothership`) jako bazy drużyn chronione przez

  automatyczne wieżyczki laserowe i rakietowe.

- Strefy / boje do przejmowania w przestrzeni kosmicznej oraz punktacja

  drużynowa (kontrola sektorów + niszczenie systemów i osłon wrogiego

  Mothershipa).

================================================================================