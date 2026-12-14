# SPACEFIGHTER_NETCODE — PLAN ROZWOJU PROJEKTU (ROADMAP v2.5 -> v3.0)

* **Silnik:** Godot 4.7.2 (Forward+, Jolt Physics, D3D12)
* **Język:** Ściśle typowany GDScript
* **Baza:** `v2.5` (Zoptymalizowana wersja 2.0)
* **Infrastruktura:** Ubuntu Server + Kubernetes (`PostgreSQL`, `FastAPI`, `Cloudflare Tunnel`) + GitHub Actions CI/CD

---

## ARCHITEKTONICZNE ZASADY PROJEKTU (OBOWIĄZUJĄCE CAŁY ZESPÓŁ)

1. **Ścisłe typowanie (Godot 4.7):** Wszystkie zmienne, parametry i zwroty funkcji muszą posiadać jawne typy oraz rzutowanie enumów operatorem `as`.
2. **Wzorzec Doll-Controller:** `BaseShip` odpowiada wyłącznie za fizykę 6DOF, systemy broni, sensory i stan statku; `PCRig` (gracz) oraz `AIRig` (boty) czytają wejście/otoczenie i przekazują znormalizowane wektory sterowania.
3. **Autorytet serwera:** Host (`peer ID 1`) przelicza fizykę, AI botów, wieżyczki, trafienia, cooldowny oraz statusy oznaczania i replikuje stan do klientów.
4. **Wydajność D3D12 / Jolt:** Współdzielimy siatki i materiały dla VFX, unikamy `find_child()` w pętlach `_process` / `_physics_process` / `_input` i nie renderujemy nieaktywnych kamer ani `SubViewport` w tle.
5. **Separacja warstwy badawczej (Praca Licencjacka):** Dane z sensorów i wejść zapisujemy przez czysty interfejs `TelemetryRecorder` bez ingerencji w fizykę lotu; właściwe eksperymenty AI uruchamiamy po zamrożeniu wersji `v3.0`.

---

## FAZA 1 (SPRINT 1): POPRAWKI TECHNICZNE, BALANS BRONI I WARSTWA WIZUALNA (VFX)

### [1.1] Odblokowanie >240 FPS oraz ustawienia graficzne z przyciskiem APPLY
**Pliki:** `Core/SettingsManager.gd`, `UI/MainMenu.gd`
* **Odblokowanie klatek:** Wyłączenie wymuszonego V-Sync (`DisplayServer.window_set_vsync_mode(DisplayServer.VSYNC_DISABLED)`) przy wyborze limitu `UNLIMITED` (`fps_limit == 0`).
* **Ustawienia graficzne z przyciskiem APPLY:** Oddzielenie roboczego podglądu wybranych opcji (tryb okna, rozdzielczość, limit FPS) od aktywnego stanu okna i zatwierdzanie zmian dedykowanym przyciskiem `APPLY`.

### [1.2] Wzmocnienie uzbrojenia (Lasery +30%, Rakiety +50%)
**Pliki:** `Entities/Ship/BaseShip.gd`, `Entities/Weapons/HomingMissile.gd`
* **Lasery (`BaseShip.gd`):** `+30%` zasięgu (`600 m -> 780 m`) oraz `+30%` prędkości (`500 m/s -> 650 m/s`).
* **Rakiety (`HomingMissile.gd`):** `+50%` prędkości (`95 m/s -> 142.5 m/s`) wraz z korektą prędkości skrętu (`TURN_RATE`), aby rakieta nie przestrzeliwała celu przy większej prędkości.
* **Kontrakt telemetrii (`BaseShip.gd`):** Wystawienie pól stanu pod system oznaczania celów (`spotted_timer`), umiejętności klasowe (`ability_cooldown`) oraz modyfikatory masy.

### [1.3] Długie smugi (10–15 s) i ulepszenia graficzne
**Pliki:** `Entities/Ship/BaseShip.tscn`, `Entities/Weapons/FlareDecoy.gd`, `Entities/Controllers/PCRig.gd`, `Assets/Shaders/space_sky.gdshader`, `Scenes/TestArena.tscn`
* **Smuga silnika (`BaseShip.tscn`):** Wydłużenie czasu życia cząsteczek do `~12 s`, zwiększenie gęstości oraz dodanie krzywej skali i zanikania alfa, aby smuga zostawała w przestrzeni na `10–15 s` i powoli rozpraszała się na końcu.
* **Smugi flar (`FlareDecoy.gd`):** Oddzielenie 5-sekundowego spalania rdzenia (zrywanie locka) od 10–15-sekundowego dymu, który powoli rozlatuje się za flarą w przestrzeni kosmicznej.
* **Pęd z pierwszej osoby (`PCRig.gd`):** Przebudowa `SpaceDust` na dynamiczne smugi prędkości reagujące na wektor lotu i dopalacz oraz dopracowanie dynamicznego FOV.
* **Niebo i PBR (`space_sky.gdshader`, `TestArena.tscn`):** Wielowarstwowe mgławice kosmiczne, wyraźniejsze gwiazdy oraz podbicie kontrastu oświetlenia PBR.

---

## FAZA 2 (SPRINT 2): DWA RÓŻNE HUD-Y, SFERYCZNY RADAR 3D + RWR ORAZ SYSTEM SPOTTING

### [2.1] Dwa dedykowane warianty HUD pod 2 kamery (Kokpit FPP vs. 3. Osoba TPP)
**Pliki:** `UI/FlightHUD.gd`, `UI/FlightHUD.tscn`, `Entities/Ship/BaseShip.gd`
* **Tryb Kokpitu (FPP — taktyczny HUD lotniczy):** Wektor lotu (*Flight Path / Prograde Marker*) pokazujący rzeczywisty ruch w bezwładności 6DOF, drabinka przechyłu/pochylenia, centralny celownik, wskaźnik energii dopalacza oraz slot pod sferyczny radar 3D i umiejętność statku.
* **Tryb 3. Osoby (TPP — dynamiczny HUD akcji):** Czystszy widok wokół sylwetki statku, łuki/paski tarczy, kadłuba i dopalacza wokół centrum ekranu oraz czytelne ramki celów w przestrzeni.

### [2.2] Sferyczny Radar 3D (włączany/wyłączany) + System RWR w jednej kuli 3D
**Pliki:** `UI/RadarSphere3D.tscn`, `UI/RadarSphere3D.gd`, `UI/RWRDisplay.tscn`, `UI/RWRDisplay.gd`, `Core/SettingsManager.gd`, `Entities/Ship/BaseShip.gd`
* **Warstwa Radaru 3D (przełączana klawiszem `ship_toggle_radar`):**
  * **Radar WŁĄCZONY (Aktywny):** Wykrywa wrogów, sojuszników, bramki i rakiety w pełnym promieniu sfery (punkty 3D z liniami wysokości względem płaszczyzny statku), ale zdradza pozycję statku na radarach wroga.
  * **Radar WYŁĄCZONY (Tryb Cichy / Stealth):** Wygasza aktywną emisję i ukrywa własny statek na radarach przeciwników poza bliskim zasięgiem, pozostawiając lokalnie wyłącznie pasywny nasłuch RWR.
* **Warstwa RWR (*Radar Warning Receiver* — zawsze aktywna w kuli 3D):** Pokazuje wektory kierunkowe 3D emitentów namierzania (`LOCK`) oraz nadlatujących rakiet (`MISSILE`) z pulsującym wektorem zbliżania i ostrzeżeniem dźwiękowym.

### [2.3] Oznaczanie zlockowanego celu na 10 sekund (Target Spotting)
**Pliki:** `Entities/Ship/BaseShip.gd`, `Network/NetworkManager.gd`, `UI/FlightHUD.gd`
* Po pełnym zlockowaniu przeciwnika w trybie rakiety otrzymuje on status `spotted_timer = 10.0` (autorytatywnie synchronizowany przez serwer).
* Przez 10 sekund cel pozostaje oznaczony na HUD-zie i w kuli radaru 3D, nawet po opuszczeniu ramki locka lub schowaniu się za księżycem.

---

## FAZA 3 (SPRINT 3): UMIEJĘTNOŚCI STATKÓW, EKWIPUNEK VTOL VR, WIEŻYCZKI I PODSTAWOWE AI

### [3.1] Aktywne umiejętności (Abilities) dla 3 klas statków
**Pliki:** `Core/SettingsManager.gd`, `Entities/Controllers/PCRig.gd`, `Entities/Ship/BaseShip.gd`, `UI/FlightHUD.gd`
* Konfigurowalna akcja `ship_ability` (klawiatura + pad) z czasem odnowienia na HUD:
  * **Statek 1 (`Interceptor`) — Sensor Pulse:** Impuls skanujący w promieniu `X` wokół statku, oznaczający (*spotujący*) wszystkie cele w zasięgu na `Y` sekund nawet przy wyłączonym radarze aktywnym.
  * **Statek 2 (`Striker`) — Tactical Warp:** Błyskawiczny skok nadprzestrzenny w kierunku aktualnie zlockowanego celu z bezpiecznym wyhamowaniem przed celem, walidacją kolizji na trasie i efektem VFX.
  * **Statek 3 (`Bastion`) — Aegis Overshield:** Aktywacja tymczasowej dodatkowej tarczy ochronnej pochłaniającej obrażenia ponad bazowy limit osłon.

### [3.2] Ekwipunek w stylu VTOL VR i balans masy statku
**Pliki:** `Core/ShipArchetype.gd`, `Core/SettingsManager.gd`, `UI/MainMenu.gd`, `UI/MatchLobbyOverlay.gd`, `Entities/Ship/BaseShip.gd`, `Network/NetworkManager.gd`
* **System podwieszeń rakietowych i modułów ulepszeń wybieranych przed lotem:**
  * Warianty rakiet zależne od klasy statku (różny udźwig dla `Interceptor`, `Striker` i `Bastion`: lekkie przechwytujące, standardowe, ciężkie).
  * Moduły ulepszeń podsystemów: dodatkowe kondensatory dopalacza (`+pojemność` / `regeneracja boosta`) oraz wzmacniacze generatora tarcz (`+pojemność` / `szybszy start regeneracji osłon`).
* **Balans fizyczny oparty na masie (VTOL VR):** Każdy zamontowany zestaw rakiet oraz moduł tarczy/boosta dodaje masę, co obniża prędkość maksymalną i przyspieszenie statku (widoczne na żywo na paskach statystyk w lobby). Odpalenie rakiet w locie zmniejsza masę.

### [3.3] Podstawowe AI — oponenci bojowi i uczestnicy wyścigu
**Pliki:** `Entities/Controllers/AIRig.gd`, `Network/NetworkManager.gd`, `Scenes/TestArena.gd`, `UI/MatchLobbyOverlay.gd`
* **Serwerowy kontroler `AIRig.gd` zgodny ze wzorcem Doll-Controller:**
  * Nawigacja 6DOF do kolejnych punktów trasy / bramek + omijanie księżyców i przeszkód wachlarzem 5–7 promieni `RayCast3D`.
  * Tryb wyścigu: przelot przez przypisane checkpointy i powrót do spawna.
  * Tryb walki: celowanie z wyprzedzeniem na podstawie `laser_speed`, ogień z działek, lockowanie i odpalanie rakiet oraz zrzut flar w reakcji na RWR.
* **Obsługa botów w sieci i UI:**
  * Rezerwacja ujemnych ID (`-1`, `-2`, `-3`...) w `NetworkManager` (boty widoczne w lobby, tabeli K/D i klasyfikacji wyścigu bez kolizji z graczami).
  * Przyciski `+ ADD BOT` / `- REMOVE BOT` dla hosta w `MatchLobbyOverlay`.

### [3.4] Automatyczne wieżyczki obronne (laserowe i rakietowe)
**Pliki:** `Entities/Weapons/AutoTurret.tscn`, `Entities/Weapons/AutoTurret.gd`, `Network/NetworkManager.gd`
* **Wieżyczka laserowa (CIWS):** Szybki obrót, predykcja ruchu celu, ogień zaporowy średniego zasięgu.
* **Wieżyczka rakietowa (SAM):** Pełne namierzanie z emisją sygnału do RWR gracza (`2–3 s` locka) i odpalanie rakiet samonaprowadzających.

---

## FAZA 4 (SPRINT 4): TRYBY GRY, BACKEND K8S, TELEMETRIA AI I CI/CD

### [4.1] Tryb TIME TRIAL + strefa startowa w Test Environment
**Pliki:** `Scenes/TestArena.gd`, `UI/FlightHUD.gd`, `UI/MainMenu.gd`, `Core/SettingsManager.gd`, `Network/NetworkManager.gd`
* Samodzielny tryb jazdy na czas z pomiarem okrążenia/przelotu, zapisem lokalnym w `user://` oraz wysyłką rekordów do API w chmurze.
* W `TEST_ENVIRONMENT`: dedykowana bramka startowa w przestrzeni, wlecenie w którą natychmiast uruchamia próbę czasową na torze testowym.

### [4.2] Pełnoprawny tryb DEATHMATCH
**Pliki:** `Scenes/TestArena.gd`, `Network/NetworkManager.gd`, `UI/FlightHUD.gd`
* Limit fragów i czasu rundy, ekran końcowy z podium i tabelą wyników (`NEW MATCH` / `MAIN MENU`), kill-feed na HUD-zie, krótka ochrona po odrodzeniu, wieżyczki obronne strefy spawna oraz bramki regeneracji.

### [4.3] Nowe trasy wyścigowe i Time Trial (Pierścień Jowisza + Powierzchnia)
**Pliki:** `Core/ArenaGenerator.gd`, `Scenes/TestArena.gd`
* **Wyścig w pierścieniu gazowego olbrzyma (Jowisz):** Gigantyczna planeta z pasami atmosfery w tle oraz gęsty pierścień asteroid i bramek wzdłuż krzywizny.
* **Time Trial powierzchniowy:** Techniczny przelot tuż nad powierzchnią dużej planety lub wzdłuż korytarzy i nadbudówek gigantycznego statku.

### [4.4] Tryb drużynowy DOMINATION + MOTHERSHIP
**Pliki:** `Network/NetworkManager.gd`, `Scenes/TestArena.gd`, `UI/FlightHUD.gd`, `UI/MatchLobbyOverlay.gd`
* Podział graczy i botów na dwie drużyny w lobby przed meczem.
* Dwa wielkie statki-matki (`Mothership`) jako bazy drużyn chronione przez automatyczne wieżyczki laserowe i rakietowe.
* Strefy / boje do przejmowania w przestrzeni kosmicznej oraz punktacja drużynowa (kontrola sektorów + niszczenie systemów wrogiego `Mothershipa`).

### [4.5] Backend Kubernetes, Baza Danych (ERD) i Telemetria pod Badania AI
**Pliki:** `Core/TelemetryRecorder.gd`, `Network/NetworkManager.gd`, `deploy/k8s/*.yaml`, `backend/main.py`
* **Klaster Kubernetes (Ubuntu Server — zero otwierania portów na routerze):**
  * `postgres` (`StatefulSet` + `PersistentVolumeClaim`): relacyjna baza danych z 5 powiązanymi tabelami pod diagram ERD (`Players`, `ShipArchetypes`, `ShipLoadouts`, `Matches`, `TimeTrialRecords`).
  * `api` (`Deployment` w `FastAPI`): endpointy REST (`POST /timetrial/submit`, `GET /timetrial/leaderboard`, `POST /loadouts`, `POST /telemetry/upload`) z walidacją czasu przejazdu.
  * `cloudflared` (`Cloudflare Tunnel`): szyfrowane połączenie wychodzące HTTPS bez przekierowywania portów na routerze i bez problemów z CGNAT.
* **Przechwytywanie trajektorii graczy (`TelemetryRecorder.gd`):**
  * Zapis wektora obserwacji (stan statku, wektor do bramki, dane z Radaru 3D i RWR) oraz decyzji gracza w `60 Hz` podczas podejść *Time Trial* do `PackedFloat32Array`.
  * Kompresja `FileAccess.COMPRESSION_GZIP` (`~150–250 KB` na przejazd) i wysyłka po zakończeniu próby do API K8s pod trening modeli *Behavioral Cloning / RL* (praca licencjacka).

### [4.6] Automatyzacja CI/CD i Dokumentacja Inżynierii Oprogramowania (25 pkt)
**Pliki:** `.github/workflows/build.yml`, `docs/`
* **CI/CD (`GitHub Actions`):** Automatyczna walidacja składni i typowania (`godot --headless --quit`) przy każdym Pull Requeście do `beta` oraz automatyczny eksport paczki `Windows Desktop` przy merge do `main`.
* **Zarządzanie i dokumentacja PDF (`numer-indeksu_io_projekt.pdf`):** Konfiguracja GitHub Projects (Backlog z User Stories, estymacje Story Points, Sprinty 1–4), 4 diagramy UML (klas, sekwencji, aktywności, wdrożenia) oraz diagram ERD bazy danych.

---

## WORKFLOW DLA ZESPOŁU 3-OSOBOWEGO, BRANCHE I KOLEJNOŚĆ MERGOWANIA

### 1. Podział ról i wyłączność plików (brak konfliktów w `.tscn`)
* **Osoba 1 (`p1` — Core, Walka, Ekwipunek, AI & Backend API):**
  * **Edytuje:** `Entities/Ship/BaseShip.gd`, `Entities/Weapons/HomingMissile.gd`, `Core/ShipArchetype.gd`, `Network/NetworkManager.gd`
  * **Tworzy:** `Entities/Controllers/AIRig.gd`, `Entities/Weapons/AutoTurret.tscn` + `.gd`, `Core/TelemetryRecorder.gd`, `backend/main.py`
* **Osoba 2 (`p2` — UI, Awionika 3D & HUD):**
  * **Edytuje:** `Core/SettingsManager.gd`, `UI/MainMenu.gd`, `UI/MatchLobbyOverlay.gd`, `UI/FlightHUD.gd` + `.tscn`
  * **Tworzy:** `UI/RadarSphere3D.tscn` + `.gd`, `UI/RWRDisplay.tscn` + `.gd`
* **Osoba 3 (`p3` — Środowisko, VFX, Mapy, Tryby Gry & CI/CD):**
  * **Edytuje:** `Entities/Ship/BaseShip.tscn` (VFX), `Entities/Weapons/FlareDecoy.gd`, `Entities/Controllers/PCRig.gd` (VFX), `Assets/Shaders/space_sky.gdshader`, `Core/ArenaGenerator.gd`, `Entities/Course/FPVGate.gd`, `Scenes/TestArena.gd` + `.tscn`
  * **Tworzy:** `.github/workflows/build.yml`, `deploy/k8s/*.yaml`

### 2. Zasady pracy w Git
* `main` — wyłącznie stabilne kamienie milowe (obecnie `v2.5`).
* `beta` — główny branch integracyjny zespołu (zawsze musi się uruchamiać).
* Branche robocze zakładane z `beta`:
  * Osoba 1: `feat/p1-<nazwa-zadania>`
  * Osoba 2: `feat/p2-<nazwa-zadania>`
  * Osoba 3: `feat/p3-<nazwa-zadania>`
* **Zasady bezpieczeństwa:**
  1. Radar 3D, RWR, Wieżyczki oraz `Mothership` powstają jako osobne sceny `.tscn`, aby nie edytować jednocześnie głównej sceny `TestArena.tscn`.
  2. Kontrakt danych w `BaseShip.gd`: Osoba 1 wystawia pola telemetrii (`spotted_timer`, `ability_cooldown`, `current_mass_penalty`), a Osoba 2 i Osoba 3 tylko je odczytują.
  3. Przed założeniem każdego nowego brancha wykonujemy: `git checkout beta && git pull origin beta`.

### 3. Harmonogram prac (4 Fale) i kolejność łączenia do `beta`

#### FALA 1 — Poprawki, Balans i VFX (praca w 100% równoległa, zero wspólnych plików)
* `p1`: `feat/p1-weapon-balance` -> Lasery `+30%`, Rakiety `+50%` + pola telemetrii
* `p2`: `feat/p2-graphics-apply` -> Odblokowanie `>240 FPS` + przycisk `APPLY`
* `p3`: `feat/p3-trails-and-sky` -> Smugi `10–15 s`, smugi pędu FPP, niebo i PBR
* **Kolejność mergowania do `beta`:**
  1. `feat/p2-graphics-apply`
  2. `feat/p1-weapon-balance`
  3. `feat/p3-trails-and-sky`

#### FALA 2 — Dwa HUD-y, Sferyczny Radar 3D, RWR i Tryby Solo/DM
* `p1`: `feat/p1-spotting-abilities` -> Spotting celu na `10 s` + Abilities 3 statków
* `p2`: `feat/p2-radar-rwr-dual-hud` -> Radar 3D (`on/off`) + RWR w kuli + 2 HUD-y
* `p3`: `feat/p3-timetrial-deathmatch` -> Tryb `Time Trial` (`+ Test Area`) i pełny `Deathmatch`
* **Kolejność mergowania do `beta`:**
  1. `feat/p1-spotting-abilities` *(dostarcza dane dla Radaru 3D i nowego HUD)*
  2. `feat/p2-radar-rwr-dual-hud`
  3. `feat/p3-timetrial-deathmatch`

#### FALA 3 — Ekwipunek VTOL VR, Wieżyczki Ochronne i Podstawowe AI
* `p1`: `feat/p1-ai-turrets-loadout` -> `AIRig.gd` (boty), Wieżyczki AI, masa VTOL VR
* `p2`: `feat/p2-loadout-bot-lobby` -> Wybór rakiet/boosta/tarczy + przyciski `BOT` w lobby
* `p3`: `feat/p3-bot-races-maps` -> Obsługa botów na trasach + Jowisz + powierzchnia
* **Kolejność mergowania do `beta`:**
  1. `feat/p1-ai-turrets-loadout` *(dostarcza `AIRig`, `AutoTurret` i logikę masy)*
  2. `feat/p2-loadout-bot-lobby`
  3. `feat/p3-bot-races-maps`

#### FALA 4 — Tryb Drużynowy Dominacja, Backend K8s, Telemetria AI i CI/CD (Zamknięcie v3.0)
* `p1`: `feat/p1-mothership-backend` -> Logika sieciowa `Mothershipów`, `FastAPI` + `PostgreSQL` (ERD) i `TelemetryRecorder`
* `p2`: `feat/p2-domination-hud` -> Wybór drużyn w lobby + HUD Dominacji + tabela liderów `Time Trial`
* `p3`: `feat/p3-domination-infra` -> Arena Dominacji z 2 `Mothershipami`, manifesty K8s (`Cloudflare Tunnel`) i GitHub Actions CI/CD
* **Kolejność mergowania do `beta`:**
  1. `feat/p1-mothership-backend`
  2. `feat/p3-domination-infra`
  3. `feat/p2-domination-hud`
  -> Wspólne testy 3-osobowe -> merge `beta` do `main` -> tag `v3.0` (`v3.0-thesis`)