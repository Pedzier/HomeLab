# Raport: encje `unavailable` i `unknown` w Home Assistant

Data: 2026-12-15, ok. 00:15 CET. HA Core 2026.12.2, HAOS 18.4. Zakres: tylko odczyt, w HA niczego nie zmieniono (bez backupu, bo nie było zmian).

## Executive summary

- **176 encji `unavailable`** na 976 stanów, do tego 123 `unknown`. Żadna z 176 nie jest ukryta ani wyłączona (wyłączone encje nie mają stanu i nie wchodzą do tej liczby).
- **Największy problem: `imgw_pib_monitor` (96 encji, 55%).** Wpis „Wola Żelechowska” jest w `setup_error` od restartu 13.12 ok. 23:08: start przekroczył limit czasu. 34 z tych encji są na dashboardach, w tym na `dashboard-centrum`. Pierwszy krok to przeładowanie tej integracji (wymaga Twojej zgody).
- **Lampki świąteczne (Tuya, 4 encje) są niedostępne co najmniej od 06.12**, a dwie automatyzacje nadal próbują nimi sterować. Sprawdź zasilanie i Wi-Fi gniazdka.
- **54 encje `zepp2hass` nie dostały danych od ostatniego restartu**, historia z 9 dni to samo `unavailable`, a w statystykach z 6 miesięcy nie ma żadnego wiersza. Nigdzie ich nie używasz: decyzja, czy naprawiać, czy usunąć integrację.
- **12 encji `glances` to sieroty** po interfejsach, których host 192.168.0.20 już nie ma (`docker0`, `hassio`, `veth…`). Kandydaci do usunięcia. Pozostałe 10 encji to normalne zachowanie (TV w czuwaniu, czujniki telefonu, zmywarka, brak subskrypcji Nabu Casa).
- **Poza zakresem, ale pilniejsze niż część powyższych:** dashboardy i automatyzacje wskazują **33 encje, które nie istnieją lub są wyłączone**. Automatyzacje nawilżacza i ekranu Galaxy S22 nie mogą przez to działać poprawnie.

## Tabela grup

| Integracja | Liczba | Przyczyna | Rekomendacja | Pewność |
|---|---:|---|---|---|
| `imgw_pib_monitor` | 96 | `setup_error` po przekroczeniu limitu startu | **NAPRAW** | wysoka |
| `zepp2hass` | 54 | brak danych push z zegarka/aplikacji | **DO DECYZJI MATEUSZA** | średnia |
| `glances` | 12 | osierocone interfejsy sieciowe | **USUŃ** (po zgodzie) | wysoka |
| `mobile_app` | 6 | czujniki telefonu raportujące tylko w określonych warunkach | **ZOSTAW** | średnia |
| `tuya` | 4 | gniazdko lampek offline | **NAPRAW** | wysoka |
| `androidtv_remote` | 2 | TV w czuwaniu odłącza się od sieci | **ZOSTAW** | wysoka |
| `cloud` | 1 | brak aktywnej subskrypcji zdalnego dostępu | **ZOSTAW** | wysoka |
| `home_connect` | 1 | opcja dostępna tylko w trakcie programu zmywarki | **ZOSTAW** | średnia |
| **Razem** | **176** | NAPRAW 100 · USUŃ 12 · ZOSTAW 10 · DECYZJA 54 | | |

## Szczegóły per grupa

Godziny `last_changed` są w CET. Większość pokazuje moment restartu, a nie początek niedostępności. Recorder trzyma 10 dni (najstarszy stan: 04.12).

### 1. imgw_pib_monitor (96) — NAPRAW

- **Stan integracji:** `setup_error`, wpis „Wola Żelechowska” (`01M2CXFJ6YXV8PM49S0Q6GZTC4`). Wszystkie 96 encji ma `restored: true`, ale **to nie są sieroty**.
- **Logi:** `Setup of config entry 'Wola Żelechowska' for imgw_pib_monitor integration cancelled` z `Global task timeout: Bootstrap stage 2 timeout` (zapytanie do API IMGW w `coordinator.py`). Wcześniej 5× `Waiting for integrations to complete setup` i 7× `Radar … unavailable at startup` (infrared, water_vapor, cloud_type, oze_pv, oze_wind).
- **Historia:** `sensor.kozienice_temperatura_2` działał normalnie do restartu 13.12.
- **Krok:** Ustawienia → Urządzenia i usługi → IMGW-PIB Monitor → „Wola Żelechowska” → Przeładuj. Jeśli znów padnie, sprawdzić dostępność API IMGW, ograniczyć produkty radarowe w opcjach albo zgłosić autorowi integracji (wolny start blokuje cały bootstrap HA).
- **Nie usuwać** encji ani integracji. Uwaga: osobna integracja `meteo_imgw_pib` (4 wpisy) działa.

**Kozienice** · obszar: — · `last_changed` 12-13 23:13 · 8 szt.

- `sensor.kozienice_temperatura_2` (restored)
- `sensor.kozienice_predkosc_wiatru_2` (restored)
- `sensor.kozienice_kierunek_wiatru_2` (restored)
- `sensor.kozienice_wilgotnosc_2` (restored)
- `sensor.kozienice_suma_opadu` (restored)
- `sensor.kozienice_cisnienie_2` (restored) ⚠️ używana
- `sensor.kozienice_id_stacji_synop` (restored)
- `sensor.kozienice_odleglosc_stacji_synop` (restored)

**JARCZEW** · obszar: — · `last_changed` 12-13 23:13 · 9 szt.

- `sensor.jarczew_temperatura_powietrza` (restored) ⚠️ używana
- `sensor.jarczew_temperatura_gruntu` (restored) ⚠️ używana
- `sensor.jarczew_srednia_predkosc_wiatru` (restored) ⚠️ używana
- `sensor.jarczew_maksymalna_predkosc_wiatru` (restored) ⚠️ używana
- `sensor.jarczew_kierunek_wiatru` (restored) ⚠️ używana
- `sensor.jarczew_wilgotnosc` (restored) ⚠️ używana
- `sensor.jarczew_opad` (restored) ⚠️ używana
- `sensor.jarczew_id_stacji_meteo` (restored)
- `sensor.jarczew_odleglosc_stacji_meteo` (restored)

**OZIEMKÓWKA (Wilga)** · obszar: — · `last_changed` 12-13 23:13 · 7 szt.

- `sensor.oziemkowka_wilga_poziom_wody` (restored) ⚠️ używana
- `sensor.oziemkowka_wilga_przeplyw` (restored) ⚠️ używana
- `sensor.oziemkowka_wilga_stan_wody` (restored) ⚠️ używana
- `sensor.oziemkowka_wilga_trend_poziomu_wody` (restored) ⚠️ używana
- `sensor.oziemkowka_wilga_stan_zagrozenia` (restored) ⚠️ używana
- `sensor.oziemkowka_wilga_id_stacji_hydro` (restored)
- `sensor.oziemkowka_wilga_odleglosc_stacji_hydro` (restored)

**Ostrzeżenia meteo — garwoliński** · obszar: — · `last_changed` 12-13 23:13 · 8 szt.

- `sensor.ostrzezenia_meteo_garwolinski_aktywne_ostrzezenia_pogodowe` (restored) ⚠️ używana
- `sensor.ostrzezenia_meteo_garwolinski_najwyzszy_stopien_ostrzezenia` (restored)
- `sensor.ostrzezenia_meteo_garwolinski_zdarzenie_meteorologiczne` (restored) ⚠️ używana
- `sensor.ostrzezenia_meteo_garwolinski_stopien_ostrzezenia` (restored) ⚠️ używana
- `sensor.ostrzezenia_meteo_garwolinski_prawdopodobienstwo_ostrzezenia_meteo` (restored) ⚠️ używana
- `sensor.ostrzezenia_meteo_garwolinski_ostrzezenie_obowiazuje_od` (restored) ⚠️ używana
- `sensor.ostrzezenia_meteo_garwolinski_ostrzezenie_obowiazuje_do` (restored) ⚠️ używana
- `sensor.ostrzezenia_meteo_garwolinski_tresc_ostrzezenia` (restored) ⚠️ używana

**Ostrzeżenia hydro — garwoliński** · obszar: — · `last_changed` 12-13 23:13 · 8 szt.

- `sensor.ostrzezenia_hydro_garwolinski_aktywne_ostrzezenia_hydro` (restored) ⚠️ używana
- `sensor.ostrzezenia_hydro_garwolinski_najwyzszy_stopien_ostrzezenia_hydro` (restored)
- `sensor.ostrzezenia_hydro_garwolinski_zdarzenie_hydrologiczne` (restored) ⚠️ używana
- `sensor.ostrzezenia_hydro_garwolinski_stopien_ostrzezenia_hydro` (restored) ⚠️ używana
- `sensor.ostrzezenia_hydro_garwolinski_prawdopodobienstwo_ostrzezenia_hydro` (restored)
- `sensor.ostrzezenia_hydro_garwolinski_ostrzezenie_hydro_obowiazuje_od` (restored) ⚠️ używana
- `sensor.ostrzezenia_hydro_garwolinski_ostrzezenie_hydro_obowiazuje_do` (restored) ⚠️ używana
- `sensor.ostrzezenia_hydro_garwolinski_opis_ostrzezenia_hydro` (restored) ⚠️ używana

**Ostrzeżenia meteo (rozszerzone) — garwoliński** · obszar: — · `last_changed` 12-13 23:13 · 44 szt.

- `sensor.ostrzezenia_meteo_rozszerzone_garwolinski_rozszerzone_ostrzezenia_ogloszone` (restored)
- `sensor.ostrzezenia_meteo_rozszerzone_garwolinski_rozszerzone_ostrzezenia_aktywne` (restored)
- `sensor.ostrzezenia_meteo_rozszerzone_garwolinski_najwyzszy_stopien_rozszerzonego_ostrzezenia_ogloszone` (restored)
- `sensor.ostrzezenia_meteo_rozszerzone_garwolinski_najwyzszy_stopien_rozszerzonego_ostrzezenia_aktywne` (restored)
- `sensor.ostrzezenia_meteo_rozszerzone_garwolinski_zjawiska_rozszerzonych_ostrzezen_ogloszone` (restored)
- `sensor.ostrzezenia_meteo_rozszerzone_garwolinski_zjawiska_rozszerzonych_ostrzezen_aktywne` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_ostrzezenie_1_stopnia_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_ostrzezenie_1_stopnia_aktywne` (restored) ⚠️ używana
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_ostrzezenie_2_stopnia_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_ostrzezenie_2_stopnia_aktywne` (restored) ⚠️ używana
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_ostrzezenie_3_stopnia_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_ostrzezenie_3_stopnia_aktywne` (restored) ⚠️ używana
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_burze_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_burze_aktywne` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_burze_z_gradem_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_burze_z_gradem_aktywne` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_intensywne_opady_sniegu_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_intensywne_opady_sniegu_aktywne` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_intensywne_opady_deszczu_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_intensywne_opady_deszczu_aktywne` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_mgla_osadzajaca_szadz_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_mgla_osadzajaca_szadz_aktywne` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_oblodzenie_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_oblodzenie_aktywne` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_opady_marznace_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_opady_marznace_aktywne` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_opady_sniegu_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_opady_sniegu_aktywne` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_przymrozki_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_przymrozki_aktywne` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_roztopy_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_roztopy_aktywne` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_silny_deszcz_z_burzami_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_silny_deszcz_z_burzami_aktywne` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_gesta_mgla_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_gesta_mgla_aktywne` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_silny_mroz_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_silny_mroz_aktywne` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_silny_wiatr_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_silny_wiatr_aktywne` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_upal_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_upal_aktywne` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_zawieje_zamiecie_sniezne_ogloszone` (restored)
- `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_zawieje_zamiecie_sniezne_aktywne` (restored)

**IMGW Prognoza — Wola Żelechowska** · obszar: — · `last_changed` 12-13 23:13 · 1 szt.

- `weather.imgw_prognoza_wola_zelechowska` (restored) ⚠️ używana

**IMGW Radar — Wola Żelechowska** · obszar: — · `last_changed` 12-13 23:13 · 11 szt.

- `camera.imgw_radar_wola_zelechowska_odbiciowosc_cmax` (restored)
- `camera.imgw_radar_wola_zelechowska_opady_sri` (restored) ⚠️ używana
- `camera.imgw_radar_wola_zelechowska_suma_opadow_1h_pac` (restored) ⚠️ używana
- `camera.imgw_radar_wola_zelechowska_zdjecie_satelitarne` (restored) ⚠️ używana
- `camera.imgw_radar_wola_zelechowska_zachmurzenie_ir` (restored) ⚠️ używana
- `camera.imgw_radar_wola_zelechowska_para_wodna` (restored)
- `camera.imgw_radar_wola_zelechowska_typy_chmur` (restored)
- `camera.imgw_radar_wola_zelechowska_prognoza_generacji_pv` (restored)
- `camera.imgw_radar_wola_zelechowska_prognoza_generacji_wiatr` (restored)
- `camera.imgw_radar_wola_zelechowska_animacja_generacji_pv_24h` (restored)
- `camera.imgw_radar_wola_zelechowska_animacja_generacji_wiatr_24h` (restored)

### 2. zepp2hass (54) — DO DECYZJI MATEUSZA

- **Stan integracji:** `loaded`. Encje czekają na dane wysyłane przez zegarek.
- **Historia:** dla `sensor.zepp_device_battery` wyłącznie `unavailable` od 06.12 (początek dostępnej historii encji). Statystyki długoterminowe (bateria, tętno, kroki) nie mają żadnego wiersza z 6 miesięcy.
- **Logi:** tylko ostrzeżenie o przestarzałym `via_device` (przestanie działać w HA 2027.8). Błędów brak.
- **Hipoteza (niepotwierdzona):** adres w aplikacji na zegarku wskazuje starą instalację (HA Supervised) albo aplikacja przestała działać w tle.
- **Jeśli używasz zegarka:** NAPRAW, czyli wpisać w aplikacji Zepp aktualny adres z konfiguracji integracji i wymusić wysłanie danych. **Jeśli nie:** usunąć całą integrację (nie pojedyncze encje).

**zepp_device** · obszar: Mateusz · `last_changed` 12-13 23:08 · 34 szt.

- `sensor.zepp_device_record_time`
- `sensor.zepp_device_screen_status`
- `sensor.zepp_device_screen_aod_mode`
- `sensor.zepp_device_screen_brightness`
- `sensor.zepp_device_trigger_event`
- `sensor.zepp_device_last_error`
- `sensor.zepp_device_battery`
- `sensor.zepp_device_body_temperature`
- `sensor.zepp_device_stress`
- `sensor.zepp_device_distance`
- `sensor.zepp_device_heart_rate`
- `sensor.zepp_device_heart_rate_resting`
- `sensor.zepp_device_heart_rate_max`
- `sensor.zepp_device_sleep_start`
- `sensor.zepp_device_sleep_end`
- `sensor.zepp_device_sleep_deep`
- `sensor.zepp_device_sleep_total`
- `sensor.zepp_device_steps`
- `sensor.zepp_device_calories`
- `sensor.zepp_device_fat_burning`
- `sensor.zepp_device_stands`
- `sensor.zepp_device_device`
- `sensor.zepp_device_user`
- `sensor.zepp_device_blood_oxygen`
- `sensor.zepp_device_pai`
- `sensor.zepp_device_sleep_score`
- `sensor.zepp_device_sleep_rem`
- `sensor.zepp_device_sleep_light`
- `sensor.zepp_device_sleep_awake`
- `sensor.zepp_device_raw_data`
- `binary_sensor.zepp_device_is_wearing`
- `binary_sensor.zepp_device_is_moving`
- `binary_sensor.zepp_device_is_sleeping`
- `binary_sensor.zepp_device_is_charging`

**zepp_device Workout** · obszar: Mateusz · `last_changed` 12-13 23:08 · 20 szt.

- `sensor.zepp_device_workout_state`
- `sensor.zepp_device_workout_speed`
- `sensor.zepp_device_workout_avg_speed`
- `sensor.zepp_device_workout_pace`
- `sensor.zepp_device_workout_avg_pace`
- `sensor.zepp_device_workout_distance`
- `sensor.zepp_device_workout_duration`
- `sensor.zepp_device_workout_calories`
- `sensor.zepp_device_workout_cadence`
- `sensor.zepp_device_workout_avg_cadence`
- `sensor.zepp_device_workout_altitude`
- `sensor.zepp_device_workout_total_up_altitude`
- `sensor.zepp_device_workout_total_count`
- `sensor.zepp_device_workout_vertical_speed`
- `sensor.zepp_device_workout_downhill_count`
- `sensor.zepp_device_workout_total_downhill_distance`
- `sensor.zepp_device_workout_stride`
- `sensor.zepp_device_workout_zepp_device_last_workout`
- `sensor.zepp_device_workout_count`
- `sensor.zepp_device_workout_zepp_device_training_load`

### 3. glances (12) — USUŃ po zgodzie

- **Stan integracji:** `loaded`; inne encje interfejsów z tego hosta działają (`veth102i0`, `veth103i0`, `veth105i0`, `veth106i0`).
- Wszystkie 12 ma `restored: true`, czyli integracja ich już nie dostarcza. Nazwy (`docker0`, `hassio`, losowe `veth<hex>`) pasują do kontenerów sprzed migracji z HA Supervised. To wniosek z nazw, nie z historii.
- **Logi:** brak błędów `glances`. Mostek HomeKit próbuje dodać część tych czujników i przekracza limit 150 urządzeń (43× `Cannot add sensor…`), więc porządek tu pomoże też HomeKit.
- **Krok:** po backupie usunąć te 12 encji z rejestru. Warto też wyłączyć czujniki `veth*`, bo ich nazwy zmieniają się po restarcie kontenerów.

**192.168.0.20** · obszar: Gabinet · `last_changed` 12-13 23:13 · 12 szt.

- `sensor.192_168_0_20_docker0_rx` (restored)
- `sensor.192_168_0_20_docker0_tx` (restored)
- `sensor.192_168_0_20_hassio_rx` (restored)
- `sensor.192_168_0_20_hassio_tx` (restored)
- `sensor.192_168_0_20_veth6944645_rx` (restored)
- `sensor.192_168_0_20_veth6944645_tx` (restored)
- `sensor.gabinet_192_168_0_20_vethef07ae0_rx` (restored)
- `sensor.gabinet_192_168_0_20_vethef07ae0_tx` (restored)
- `sensor.gabinet_192_168_0_20_veth81545eb_rx` (restored)
- `sensor.gabinet_192_168_0_20_veth81545eb_tx` (restored)
- `sensor.gabinet_192_168_0_20_veth2a7b080_rx` (restored)
- `sensor.gabinet_192_168_0_20_veth2a7b080_tx` (restored)

### 4. mobile_app (6) — ZOSTAW

- **Stan integracji:** `loaded`. iPhone: tempo i kadencja pojawiają się tylko podczas chodu lub biegu. Samsung SM-S901B: dane auta tylko przy połączeniu z Android Auto, `media_session` tylko przy odtwarzaniu (dostępny ostatnio 10.12).
- Jeśli nie korzystasz z Android Auto, można wyłączyć te czujniki w aplikacji Companion.

**iPhone (Mateusz)** · obszar: Urządzenia mobilne · `last_changed` 12-13 23:08 · 2 szt.

- `sensor.urzadzenia_mobilne_iphone_mateusz_current_pace`
- `sensor.urzadzenia_mobilne_iphone_mateusz_current_cadence`

**SM-S901B** · obszar: — · `last_changed` 12-13 23:08 · 4 szt.

- `sensor.sm_s901b_car_battery`
- `sensor.sm_s901b_car_name`
- `sensor.sm_s901b_car_odometer`
- `sensor.sm_s901b_media_session`

### 5. tuya (4) — NAPRAW

- **Stan integracji:** `loaded`; pozostałe encje Tuya (23 w sumie) są dostępne, więc problem dotyczy tego jednego urządzenia.
- **Od kiedy:** co najmniej od 06.12 16:07.
- **Logi:** 2× `Referenced entities switch.lampki_zewnetrzne_socket_1 are missing or not currently available`.
- **Krok:** sprawdzić, czy gniazdko jest wpięte i ma zasięg Wi-Fi (podwórko, bezpiecznik, zewnętrzne zasilanie), potem status w aplikacji Tuya/Smart Life. **Nie usuwać**: to urządzenie sezonowe i właśnie trwa sezon.

**Lampki zewnętrzne** · obszar: Podwórko · `last_changed` 12-13 23:08 · 4 szt.

- `select.lampki_zewnetrzne_power_on_behavior`
- `select.lampki_zewnetrzne_indicator_light_mode`
- `switch.lampki_zewnetrzne_blokada_dziecieca`
- `switch.lampki_zewnetrzne_socket_1` ⚠️ używana

### 6. androidtv_remote (2) — ZOSTAW

- **Stan integracji:** `loaded`. W 10 dni ok. 3000 okresów `unavailable` przeplatanych z `off` i `on`, czyli TV w czuwaniu co chwilę gubi połączenie. Aktualna przerwa od 14.12 23:31.
- **Opcjonalnie:** włączyć w TV sieć w czuwaniu i ustawić stały adres IP. `tcl_home_unofficial` też zgłasza ten TV jako offline.

**Telewizor w salonie** · obszar: Salon · `last_changed` 12-14 23:31 · 2 szt.

- `media_player.telewizor_w_salonie_4` ⚠️ używana
- `remote.telewizor_w_salonie` ⚠️ używana

### 7. cloud (1) — ZOSTAW

- Konto zalogowane, ale data wygaśnięcia subskrypcji to 2018-01-01 (brak aktywnej), `relayer_connected: false`, `remote_connected: false`.
- Zdalny dostęp masz innymi drogami (Tailscale, NGINX, DuckDNS są zainstalowane). Jeśli nie planujesz subskrypcji, można tę encję wyłączyć.

**brak urządzenia** · obszar: — · `last_changed` 12-13 23:08 · 1 szt.

- `binary_sensor.remote_ui`

### 8. home_connect (1) — ZOSTAW

- **Stan integracji:** `loaded`. Encja była dostępna 13.12 przez ok. godzinę, poza tym `unavailable`.
- **Logi:** 20× `Error while listening for events … 503 envoy overloaded` (przejściowy błąd chmury Home Connect, niezwiązany z tą encją).

**Dishwasher** · obszar: Kuchnia · `last_changed` 12-13 23:08 · 1 szt.

- `switch.dishwasher_silence_on_demand`

## Encje używane w automatyzacjach i dashboardach

Przeszukane: 17 automatyzacji, 4 skrypty, dashboardy `dashboard-centrum`, `centrum-test`, `mobile-test`, `tablet-test` (domyślny dashboard nie ma zapisanej konfiguracji). Sceny sprawdzone po liście członków: brak encji `unavailable`.

**37 encji `unavailable` jest w użyciu** (34 IMGW, 2 TV, 1 Tuya). Żadnej z nich nie usuwać.

| Encja | Gdzie |
|---|---|
| `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_ostrzezenie_1_stopnia_aktywne` | tablet-test / Start |
| `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_ostrzezenie_2_stopnia_aktywne` | tablet-test / Start |
| `binary_sensor.ostrzezenia_meteo_rozszerzone_garwolinski_ostrzezenie_3_stopnia_aktywne` | tablet-test / Start |
| `camera.imgw_radar_wola_zelechowska_opady_sri` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `camera.imgw_radar_wola_zelechowska_suma_opadow_1h_pac` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `camera.imgw_radar_wola_zelechowska_zachmurzenie_ir` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `camera.imgw_radar_wola_zelechowska_zdjecie_satelitarne` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `media_player.telewizor_w_salonie_4` | automation.movie_climate, centrum-test / Salon, centrum-test / Stan centralny, dashboard-centrum / Salon, dashboard-centrum / Stan centralny |
| `remote.telewizor_w_salonie` | automation.movie_climate, centrum-test / Salon, centrum-test / Stan centralny, dashboard-centrum / Salon, dashboard-centrum / Stan centralny, mobile-test / Dom, mobile-test / Pilot |
| `sensor.jarczew_kierunek_wiatru` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.jarczew_maksymalna_predkosc_wiatru` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.jarczew_opad` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.jarczew_srednia_predkosc_wiatru` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.jarczew_temperatura_gruntu` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.jarczew_temperatura_powietrza` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.jarczew_wilgotnosc` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.kozienice_cisnienie_2` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.ostrzezenia_hydro_garwolinski_aktywne_ostrzezenia_hydro` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.ostrzezenia_hydro_garwolinski_opis_ostrzezenia_hydro` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.ostrzezenia_hydro_garwolinski_ostrzezenie_hydro_obowiazuje_do` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.ostrzezenia_hydro_garwolinski_ostrzezenie_hydro_obowiazuje_od` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.ostrzezenia_hydro_garwolinski_stopien_ostrzezenia_hydro` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.ostrzezenia_hydro_garwolinski_zdarzenie_hydrologiczne` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.ostrzezenia_meteo_garwolinski_aktywne_ostrzezenia_pogodowe` | centrum-test / Stacja pogodowa, centrum-test / Stan centralny, dashboard-centrum / Stacja pogodowa, dashboard-centrum / Stan centralny, mobile-test / Dom |
| `sensor.ostrzezenia_meteo_garwolinski_ostrzezenie_obowiazuje_do` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.ostrzezenia_meteo_garwolinski_ostrzezenie_obowiazuje_od` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.ostrzezenia_meteo_garwolinski_prawdopodobienstwo_ostrzezenia_meteo` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.ostrzezenia_meteo_garwolinski_stopien_ostrzezenia` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.ostrzezenia_meteo_garwolinski_tresc_ostrzezenia` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.ostrzezenia_meteo_garwolinski_zdarzenie_meteorologiczne` | centrum-test / Stacja pogodowa, centrum-test / Stan centralny, dashboard-centrum / Stacja pogodowa, dashboard-centrum / Stan centralny, mobile-test / Dom |
| `sensor.oziemkowka_wilga_poziom_wody` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.oziemkowka_wilga_przeplyw` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.oziemkowka_wilga_stan_wody` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.oziemkowka_wilga_stan_zagrozenia` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `sensor.oziemkowka_wilga_trend_poziomu_wody` | centrum-test / Stacja pogodowa, dashboard-centrum / Stacja pogodowa |
| `switch.lampki_zewnetrzne_socket_1` | automation.wylaczenie_lampek_swiatecznych, automation.zpalenie_lamek_swiatecznych, tablet-test / Pokoje |
| `weather.imgw_prognoza_wola_zelechowska` | centrum-test / Stacja pogodowa, centrum-test / Stan centralny, dashboard-centrum / Stacja pogodowa, dashboard-centrum / Stan centralny, tablet-test / Start |

### Referencje do encji nieistniejących lub wyłączonych (33)

To nie są encje `unavailable`, więc nie liczą się do 176, ale karty i automatyzacje z nimi nie działają.

| Gdzie | Encje | Co wiadomo |
|---|---|---|
| automatyzacje „Nawilżacz - sterowanie wg wilgotności” i „tryb pracy dzień/noc”, `centrum-test` | `humidifier.nawilzacz_sypialnia` | wyłączona razem z wpisem `xiaomi_miio` (wyłączony przez użytkownika). Logi: 87× i 2× `unknown entity` |
| `tablet-test`, `centrum-test`, częściowo `dashboard-centrum` | `binary_sensor.nawilzacz_sypialnia_water_tank`, `sensor.nawilzacz_sypialnia_water_level`, `…_temperatura`, `…_wilgotnosc` | sprawdzone `water_tank` i `water_level`: wyłączone z `xiaomi_miio`. Temperatura i wilgotność nie mają stanu |
| automatyzacja „Gabinet - ekran Galaxy S22” | `switch.galaxy_s22_ekran`, `switch.wlacznik_dodatkowy` | nie istnieją. Warunek automatyzacji nigdy nie będzie spełniony. Prawdopodobnie nowe nazwy: `switch.gabinet_galaxy_s22_ekran` i inny włącznik |
| `dashboard-centrum`, `centrum-test`, `tablet-test` | `switch.gniazdko_telefon_socket` | nie istnieje; jest `switch.gabinet_gniazdko_telefon_socket` |
| `dashboard-centrum`, `centrum-test` (widok „Asystent Urządzeń Osobistych”) | `device_tracker.iphone_mateusz`, `device_tracker.laptop`, `binary_sensor.iphone_mateusz_focus`, 19 czujników `sensor.iphone_mateusz_*` | nie istnieją; dzisiejsze encje iPhone'a mają prefiks `urzadzenia_mobilne_iphone_mateusz` |
| `dashboard-centrum`, `centrum-test` (Kuchnia) | `light.grupa_salon` | nie istnieje |
| `centrum-test` (Salon, Gabinet) | `light.schody_schody_left`, `light.wlacznik_gabinet_left` | nie istnieją |

Zamienniki to propozycje na podstawie nazw, do potwierdzenia przed zmianą.

## Encje `unknown` (123)

`unknown` zwykle nie jest awarią: przycisk ma taki stan do pierwszego naciśnięcia. Nic z tej listy nie rekomenduję do usunięcia. Listę policzyłem per integracja, ale nie badałem historii ani użycia każdej encji.

| Integracja | Liczba | Co to | Rekomendacja | Pewność |
|---|---:|---|---|---|
| `proxmoxve` | 58 | 57 przycisków VM/LXC i 1 czujnik czasu pracy | ZOSTAW (rozważyć wyłączenie groźnych przycisków stop/reset) | wysoka |
| `mqtt` | 12 | selecty trybu przełączników, 2 switche, przycisk, scena (Z2M) | ZOSTAW | średnia |
| `mobile_app` | 10 | tryby telefonu, powiadomienia, air_x | ZOSTAW | średnia |
| `fully_kiosk` | 10 | przyciski, notify, zrzut ekranu | ZOSTAW | wysoka |
| `meteo_imgw_pib` | 9 | intensywność opadów (Kozienice, Lublin, Otwock) | ZOSTAW; w logach 7× błąd pobierania dla Otwocka | średnia |
| `openai_conversation` | 4 | encje AI/STT/TTS, zdarzenia lub czujniki bez danych | ZOSTAW | średnia |
| `home_connect` | 4 | program, postęp i stop zmywarki | ZOSTAW (bezczynna zmywarka) | wysoka |
| `jellyha` | 3 | encje AI/STT/TTS, zdarzenia lub czujniki bez danych | ZOSTAW | średnia |
| `came_connect` | 3 | brama: phase, error, moving (`moving` na tablet-test) | DO SPRAWDZENIA przy ruchu bramy | niska |
| `xai_conversation` | 3 | encje AI/STT/TTS, zdarzenia lub czujniki bez danych | ZOSTAW | średnia |
| `anthropic` | 2 | encje AI/STT/TTS, zdarzenia lub czujniki bez danych | ZOSTAW | średnia |
| `cloud` | 1 | encje AI/STT/TTS, zdarzenia lub czujniki bez danych | ZOSTAW | średnia |
| `telegram_bot` | 1 | encje AI/STT/TTS, zdarzenia lub czujniki bez danych | ZOSTAW | średnia |
| `playstation_network` | 1 | encje AI/STT/TTS, zdarzenia lub czujniki bez danych | ZOSTAW | średnia |
| `google_translate` | 1 | encje AI/STT/TTS, zdarzenia lub czujniki bez danych | ZOSTAW | średnia |
| `wyoming` | 1 | encje AI/STT/TTS, zdarzenia lub czujniki bez danych | ZOSTAW | średnia |

<details><summary>Lista encji unknown</summary>

- **anthropic**: `ai_task.online_claude_ai_task`, `conversation.online_claude_conversation`
- **came_connect**: `sensor.podworko_gate_phase`, `sensor.podworko_gate_error`, `binary_sensor.podworko_gate_moving`
- **cloud**: `stt.home_assistant_cloud`
- **fully_kiosk**: `button.gabinet_galaxy_s22_uruchom_ponownie_przegladarke`, `button.gabinet_galaxy_s22_uruchom_ponownie_urzadzenie`, `button.gabinet_galaxy_s22_przywroc_na_pierwszy_plan`, `button.gabinet_galaxy_s22_uruchom_dzialanie_w_tle`, `button.gabinet_galaxy_s22_zaladuj_startowy_adres_url`, `button.gabinet_galaxy_s22_clear_browser_cache`, `button.gabinet_galaxy_s22_trigger_motion_activity`, `image.gabinet_galaxy_s22_zrzut_ekranu`, `notify.gabinet_galaxy_s22_wiadomosc_w_oknie_dialogowym`, `notify.gabinet_galaxy_s22_zamiana_tekstu_na_mowe`
- **google_translate**: `tts.google_translate_pl_pl`
- **home_connect**: `button.dishwasher_stop_program`, `sensor.dishwasher_program_finish_time`, `sensor.dishwasher_program_progress`, `select.dishwasher_active_program`
- **jellyha**: `sensor.online_jellyha_library_series_watched_percentage`, `sensor.online_jellyha_library_episodes_watched_percentage`, `sensor.online_jellyha_latest_episode`
- **meteo_imgw_pib**: `sensor.kozienice_intensywnosc_opadow`, `sensor.kozienice_intensywnosc_opadow_deszczu`, `sensor.kozienice_intensywnosc_opadow_sniegu`, `sensor.lublin_intensywnosc_opadow`, `sensor.lublin_intensywnosc_opadow_deszczu`, `sensor.lublin_intensywnosc_opadow_sniegu`, `sensor.otwock_intensywnosc_opadow`, `sensor.otwock_intensywnosc_opadow_deszczu`, `sensor.otwock_intensywnosc_opadow_sniegu`
- **mobile_app**: `binary_sensor.telefon_agata_work_profile`, `binary_sensor.telefon_agata_high_accuracy_mode`, `sensor.telefon_agata_high_accuracy_update_interval`, `device_tracker.air_x`, `notify.air_x`, `binary_sensor.sm_s901b_work_profile`, `binary_sensor.sm_s901b_high_accuracy_mode`, `sensor.sm_s901b_last_notification`, `sensor.sm_s901b_high_accuracy_update_interval`, `sensor.sm_s901b_last_removed_notification`
- **mqtt**: `button.zigbee2mqtt_bridge_restart`, `scene.wlacznik_gabinet_1_scene_1`, `select.wlacznik_gabinet_operation_mode_left`, `select.wlacznik_gabinet_operation_mode_right`, `select.wlacznik_gabinet_mode_switch`, `select.wlacznik_salon_korytarz_operation_mode_right`, `select.wlacznik_kuchnia_operation_mode_left`, `select.wlacznik_kuchnia_operation_mode_right`, `select.wlacznik_kuchnia_mode_switch`, `select.schody_operation_mode`, `switch.wlacznik_kuchnia_power_outage_memory`, `switch.schody_led_disabled_night`
- **openai_conversation**: `ai_task.openai_ai_task`, `ai_task.openai_evaluation`, `stt.openai_stt`, `tts.openai_tts`
- **playstation_network**: `sensor.konto_glowne_now_playing`
- **proxmoxve**: `button.pve_uruchom_ponownie`, `button.pve_shut_down`, `button.pve_start_all`, `button.pve_stop_all`, `button.pve_suspend_all`, `button.t3_start`, `button.t3_stop`, `button.t3_uruchom_ponownie`, `button.t3_pause`, `button.t3_suspend`, `button.t3_resume`, `button.t3_reset`, `button.t3_shut_down`, `button.t3_create_snapshot`, `button.openmediavault_start`, `button.openmediavault_stop`, `button.openmediavault_uruchom_ponownie`, `button.openmediavault_pause`, `button.openmediavault_suspend`, `button.openmediavault`, `button.openmediavault_reset`, `button.openmediavault_shut_down`, `button.openmediavault_create_snapshot`, `button.ai_services_start`, `button.ai_services_stop`, `button.ai_services_uruchom_ponownie`, `button.ai_services_pause`, `button.ai_services_suspend`, `button.ai_services`, `button.ai_services_reset`, `button.ai_services_shut_down`, `button.ai_services_create_snapshot`, `button.haos_18_2_start`, `button.haos_18_2_stop`, `button.haos_18_2_uruchom_ponownie`, `button.haos_18_2_pause`, `button.haos_18_2_suspend`, `button.haos_18_2`, `button.haos_18_2_reset`, `button.haos_18_2_shut_down`, `button.haos_18_2_create_snapshot`, `button.adguard_start`, `button.adguard_stop`, `button.adguard_uruchom_ponownie`, `button.adguard_create_snapshot`, `button.reverse_proxy_start`, `button.reverse_proxy_stop`, `button.reverse_proxy_uruchom_ponownie`, `button.reverse_proxy_create_snapshot`, `button.n8n_start`, `button.n8n_stop`, `button.n8n_uruchom_ponownie`, `button.n8n_create_snapshot`, `button.media_start`, `button.media_stop`, `button.media_uruchom_ponownie`, `button.media_create_snapshot`, `sensor.openmediavault_czas_pracy`
- **telegram_bot**: `event.main_arthur_bot_update_event`
- **wyoming**: `stt.faster_whisper`
- **xai_conversation**: `conversation.nabu`, `stt.xai_stt`, `tts.xai_tts`

</details>

## Proponowany plan działań

Każda zmiana wymaga Twojej zgody, a przed serią zmian robimy backup (`ha_manage_backup`), zgodnie z AGENTS.md. Jedna zmiana na raz.

1. **Lampki:** sprawdzić fizycznie gniazdko (bez zmian w HA).
2. **IMGW:** przeładować wpis „Wola Żelechowska”, potem sprawdzić stany i logi. Po tym kroku powinno zostać ok. 80 encji `unavailable`.
3. **Nawilżacz:** zdecydować, czy wraca `xiaomi_miio`, czy automatyzacje i karty przechodzą na encje z `xiaomi_home`.
4. **Automatyzacja ekranu Galaxy S22:** poprawić encje albo wyłączyć.
5. **Dashboardy:** poprawić martwe referencje, najpierw na `centrum-test`, po akceptacji na `dashboard-centrum`.
6. **Zepp:** zdecydować, czy naprawiamy, czy usuwamy integrację.
7. **Glances:** usunąć 12 sierot i ponownie przeszukać konfigurację.
8. Opcjonalnie: filtr HomeKit (limit 150), czujniki Android Auto, `binary_sensor.remote_ui`.

## Założenia i niepewności

- `last_changed` po restarcie pokazuje restart. Dla większości grup wiadomo tylko „co najmniej od 06.12”.
- `restored: true` (108 encji: 96 IMGW i 12 Glances) nie oznacza sam w sobie osierocenia. Za sieroty uznaję tylko Glances, bo ich integracja działa.
- **Nie przeszukane:** dane i opcje wpisów konfiguracyjnych (m.in. filtry mostków HomeKit, helpery), ekspozycja do asystentów, blueprinty jako pliki, AppDaemon, n8n i inne zewnętrzne systemy. „Nieużywana” znaczy: brak w przeszukanych miejscach.
- Referencje szukane po tekście w konfiguracjach. Karty dobierające encje dynamicznie (po obszarze lub wzorcu) mogą nie być widoczne.
- Przyczyny dla `mobile_app`, `home_connect` i TV wynikają z typowego działania tych integracji i historii, nie z testów na urządzeniach.
- Raport to migawka z 15.12 ok. 00:15. TV i telefony zmieniają stan w ciągu dnia.
