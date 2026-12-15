# Inwentaryzacja dashboardu `centrum-test` (2026-12-15)

Tryb: tylko odczyt. Nic w HA nie zmieniono. Wersja HA 2026.12.2. Hash konfiguracji dashboardu: `ad99128ab4fb705e`.

Dashboardy w HA: `dashboard-centrum` (produkcyjny), `centrum-test` (admin only), `mobile-test`, `tablet-test`. Tu opisano tylko `centrum-test`.

## 1. Struktura

18 widoków: 17 typu `sections` (max_columns 4) i jeden ze strategią `light`. Brak masonry i panel. 13 widoków jest `subview`, 5 widocznych w zakładkach (Stan centralny, Światła, Obecność, Stacja pogodowa, Asystent Urządzeń Osobistych).

| Widok (path) | Typ | Sekcje | Uwagi |
|---|---|---|---|
| Stan centralny (domyślny) | sections | 5 | nagłówek markdown z powitaniem i liczbą zapalonych świateł |
| Światła (`swiatla`) | strategia `light` | – | widok generowany automatycznie |
| Obecność (`obecnosc`) | sections | 3 | mapa, historia, logbook |
| Stacja pogodowa (`pogoda`) | sections | 7 | IMGW, radar, rzeka Wilga |
| Salon | subview | 4 | najdłuższy widok, w sekcji TV jest 22 kart |
| Kuchnia | subview | 2 | |
| Gabinet | subview | 5 | komputer, kontroler, drukarka |
| Gospodarczy | subview | 5 | PGE, serwer, kontenery, AdGuard, internet |
| Sypialnia Główna | subview | 2 | pierwsza sekcja jest pusta |
| Garderoba | subview | 1 | |
| Podwórko | subview | 2 | brama, pogoda |
| Asystent Urządzeń Osobistych (`urzadzenia-osobiste`) | sections | 6 | iPhone, Fully Kiosk, laptop; to nie subview, ale nie ma go w nawigacji z głównego |
| Korytarz dół, Łazienka, Łazienka Góra, Korytarz Góra, Sypialnia Aleks, Gabinet_NEW | subview | 1 | **puste**: sekcja bez kart |

**Typy kart** (łącznie około 300 węzłów):

| Typ | Liczba |
|---|---|
| bubble-card button | 154 |
| grid (kontenery sekcji) | 48 |
| bubble-card separator | 44 |
| sections (widoki) | 17 |
| markdown | 9 |
| history-graph | 8 |
| weather-forecast | 5 |
| picture-entity | 4 |
| bubble-card climate | 4 |
| bubble-card media-player | 2 |
| bubble-card cover | 2 |
| map | 2 |
| entity | 2 |
| bubble-card select | 1 |
| light, logbook, statistics-graph, humidifier, humidifier-toggle, gauge | po 1 |

Karty bubble-card to razem 207 z 300, czyli około 70%. Nie ma kart `tile`, `entities` ani `picture-elements`.

**Zasoby frontendu** (`ha_config_list_dashboard_resources`, 5 modułów):
1. Bubble-Card
2. ha-youtubevideocard
3. JellyHA cards
4. layout-card v2 (dashboard-layout-card-v2)
5. kiosk-mode v16.1.0

Z tych zasobów dashboard faktycznie używa tylko bubble-card. YouTube card, JellyHA, layout-card i kiosk-mode nie występują w jego konfiguracji. Konfiguracja nie zawiera też klucza `kiosk_mode`.

## 2. Grupy funkcjonalne (unikalne encje, szacunek)

Dashboard odwołuje się do 146 unikalnych encji. Część encji powtarza się w kilku widokach.

| Grupa | Encje | Gdzie |
|---|---|---|
| Pogoda IMGW (Jarczew, ostrzeżenia meteo i hydro, Wilga, radar) | ~42 | `pogoda` i skrót na głównym |
| Serwer, Proxmox, kontenery, AdGuard, internet | ~26 | Gospodarczy |
| Urządzenia osobiste (iPhone, laptop, Kiosk) | ~26 | `urzadzenia-osobiste` |
| Gabinet (komputer, FingerBot, drukarka DCP, światło) | ~20 | Gabinet |
| Kuchnia (zmywarka, światła) | ~16 | Kuchnia |
| Salon (TV, światła, nawilżacz/oczyszczacz) | ~14 | Salon |
| Światła | 8 w widokach pokojowych (Salon 5, Kuchnia 2, Gabinet 1), 9 w strategii `light` | |
| Klimat (klimatyzatory) | 4 `climate.*` | Salon/Gabinet/Garderoba/Sypialnia |
| Nawilżacz + oczyszczacz | ~8 | Salon, Sypialnia |
| Obecność | 2 `person.*` + tracker Agaty | Obecność, Stan centralny |
| Podwórko (brama CAME) | ~5 | Podwórko |
| Tryb świąteczny | 1 `input_boolean.tryb_swiateczny` | Stan centralny |
| Energia (PGE awarie) | 1 | Stan centralny i Gospodarczy |
| Tablet S22 | **0 właściwych** (patrz pkt 5) | |
| Kamery | 4, wszystkie radary IMGW | `pogoda` |

## 3. Czego na dashboardzie brakuje, a istnieje w HA

- **Kamery**: w HA jest 12 `camera.*`. Na dashboardzie są tylko 4 z radaru IMGW. Zostaje 7 innych map IMGW (m.in. odbiciowość CMAX, typy chmur, para wodna, prognoza PV i wiatru) oraz `camera.gabinet_galaxy_s22`. Kamer monitoringu nie ma w HA wcale.
- **Czujniki drzwi/okien/ruchu, alarm**: nie ma ich w HA. Wśród 111 `binary_sensor` nie ma czujników o takim charakterze, a domena `alarm_control_panel` w ogóle nie występuje. Bezpieczeństwo ogranicza się do bramy CAME (jest na dashboardzie).
- **Energia/PGE**: Energy Dashboard "never configured", czyli brak źródeł i urządzeń. Jest tylko sensor awarii PGE. Brak licznika zużycia.
- **Pompa ciepła**: brak encji (wyszukiwanie "pompa" zwróciło 0 wyników).
- **AdGuard**: pokryty widokiem Gospodarczy (4 sensory, przełącznik ochrony, aktualizacja).
- **Proxmox/Glances**: częściowo. Są CPU, RAM i dysk hosta 192.168.0.20 oraz statusy kontenerów. Poza dashboardem zostają m.in. `binary_sensor.pve_status`, `n8n_status`, `t3_status`. `binary_sensor.openmediavault_status` jest na dashboardzie i ma teraz stan `off`.
- **Zigbee2MQTT**: jest tylko `binary_sensor.zigbee2mqtt_bridge_connection_state`, bez widoku. Na dashboardzie go nie ma.
- **Osoby**: `person.mateusz` jest na dashboardzie, `person.agata` tylko pośrednio (Agata jest reprezentowana przez `binary_sensor.192_168_0_10_2`, czyli ping jej telefonu po Wi-Fi, a nie przez `person.agata`).
- **Powiadomienia/repairs**: brak repairs, 1 powiadomienie (HA-MCP). Na dashboardzie nie ma o nich widoku.
- **Aktualizacje**: 1 oczekująca, `update.gospodarczy_pve_software_update`. Na dashboardzie jest tylko aktualizacja AdGuarda.
- **Galaxy S22 / Fully**: patrz pkt 5.
- **Obszar Dekoracje** (5 encji, lampki świąteczne): jest tylko przełącznik trybu świątecznego, bez samych lampek.

## 4. Obszary i osoby

3 piętra (Parter, Piętro, Podwórko), 19 obszarów. Liczba encji (nie urządzeń) według `area_analysis`:

| Obszar | Encje | Obszar | Encje |
|---|---|---|---|
| Gabinet | 166 | Garderoba | 5 |
| Gospodarczy | 118 | Dekoracje | 5 |
| Urządzenia mobilne | 106 | Sypialnia (nowy, `sypialnia_2`) | 6 |
| ONLINE | 82 | Sypialnia_Główna | 11 |
| Salon | 50 | Ganek | 10 |
| Podwórko | 39 | Schody | 9 |
| Kuchnia | 29 | Software | 15 |
| Łazienka, Łazienka_gora, Korytarz, Sypialnia_Aleks, Mateusz | 0 | | |

Liczba urządzeń na obszar nie wynika z użytych narzędzi, więc podano encje.

Osoby: `person.mateusz` i `person.agata`, obie `home`. Trackery: iPhone Mateusz, MacOS Mateusz, Telefon Agata, AIR X, SM-S901B (to Galaxy S22 w gabinecie).

Rozjazd nazewnictwa: w HA są dwa obszary "Sypialnia" (`sypialnia_2` oraz `Sypialnia_Główna`).

## 5. Problemy UX

1. **Sekcja "Kiosk (Fully Kiosk)" pokazuje encje iPhone'a**, nie tabletu: `…iphone_mateusz_kiosk_brightness`, `…kiosk_volume`, `…kiosk_mode`. Prawdziwe encje Galaxy S22 istnieją i nie są użyte (`number.gabinet_galaxy_s22_jasnosc_ekranu`, `switch.gabinet_galaxy_s22_ekran`, `sensor.gabinet_galaxy_s22_bateria` itd.).
2. **6 pustych widoków** (Korytarz dół, Łazienka, Łazienka Góra, Korytarz Góra, Sypialnia Aleks, Gabinet_NEW) oraz pusta sekcja w Sypialni Głównej. Gabinet_NEW to najpewniej pozostałość po przeróbce.
3. **Salon ma 22 karty w jednej sekcji TV**, a cała strona 4 sekcje. To najdłuższy widok.
4. **Karty z encjami niedostępnymi (`unavailable`)**: `media_player.telewizor_w_salonie_4` i `remote.telewizor_w_salonie`. Na głównym widoku karta TV jest ukryta warunkiem, ale w widoku Salon będzie pusta lub błędna. Pozostałe niedostępne encje w HA (zmywarka: postęp i czas końca, SM-S901B car, `iphone … cadence/pace`) nie są na dashboardzie.
5. **Duplikaty**: 22 encje występują w więcej niż jednym widoku. Najczęściej `person.mateusz`, `binary_sensor.192_168_0_10_2`, `cover.podworko_gate_stan_bramy`, `sensor.salon_czujnik_temperatury_*`, oczyszczacz (`switch.air_purifier_*`, `fan.air_purifier`) i światła kuchni. Część to celowe skróty ze strony głównej, ale oczyszczacz i światła kuchni są zdublowane między widokami pokojowymi.
6. **Nawigacja**: brak wspólnego paska nawigacji w widokach. Przejścia robią karty bubble z `navigation_path` (14 różnych ścieżek), brak wspólnego menu ani przycisku powrotu. Widok `urzadzenia-osobiste` nie jest z niczego podlinkowany, widok `swiatla` tylko z nagłówka powitania.
7. **Słabe wykorzystanie typów kart**: ~70% to bubble-card button w trybie `state`, czyli płaskie przyciski ze stanem. Historia, wykresy i mapa pojawiają się tylko w kilku widokach.
8. **Nieużywane zasoby** (patrz pkt 1): 4 z 5 zainstalowanych modułów nie są użyte w tym dashboardzie.
9. **Encje typu "kod/diagnostyka"** w widoku urządzeń osobistych (SIM 1, SIM 2, BSSID, floors ascended…) są poza zasięgiem sensownego użycia na ścianie.

## 6. Urządzenia docelowe

- **Tablet na ścianie: Galaxy S22 w Gabinecie.** Integracja Fully Kiosk (kamera, przyciski "Clear browser cache"/"Restart browser", jasność ekranu 90, wygaszacz 120 s, wykrywanie ruchu).
- **Orientacja**: `sensor.gabinet_galaxy_s22_orientacja_ekranu` = 90, czyli poziomo.
- **Aktualnie ładowany adres**: `sensor.gabinet_galaxy_s22_biezaca_strona` = `http://192.168.0.50:8123/dashboard-centrum/gabinet`. Tablet pokazuje więc dashboard produkcyjny, a nie `centrum-test`. `binary_sensor…tryb_kiosku` i blokada kiosku są wyłączone, ekran jest teraz wyłączony.
- **Jeśli chodzi o `tablet-test`**: dashboard istnieje, ale nie sprawdzano jego zawartości (poza zakresem).
- **Telefon**: iPhone Mateusza (aplikacja Companion, z trybem kiosk jako funkcją aplikacji) i Telefon Agaty (Android). `mobile-test` istnieje.
- Z konfiguracji `centrum-test` nie wynika wprost docelowa rozdzielczość ani układ per urządzenie: brak `kiosk_mode`, brak widoczności per użytkownik/urządzenie (`visibility` używa tylko stanów encji). Kolumny: `max_columns: 4` na wszystkich widokach, co dobrze pasuje do poziomego tabletu, ale na telefonie wymusza zawijanie.

## Źródła

Konfiguracja pobrana z `ha_config_get_dashboard` (centrum-test), `ha_config_list_dashboard_resources`, `ha_list_floors_areas`, `ha_get_overview`, `ha_search`, `ha_manage_energy_prefs` (get). Liczniki kart policzono skryptem na pobranym JSON. Liczby encji w grupach to szacunki z jednoznacznych odwołań w konfiguracji.
