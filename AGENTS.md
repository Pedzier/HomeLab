# Zasady pracy z Home Assistant (MCP: home-assistant)

## Zakres
- Dotyczy wszystkich zmian w HA przez serwer MCP "home-assistant".
- HA: http://192.168.0.50:8123 (HAOS, VM 100 na Proxmoxie).

## Zanim cokolwiek zmienisz
1. Opisz plan: co zmieniasz, które encje, automatyzacje i dashboardy.
2. Zrób backup HA (ha_manage_backup) przed każdą serią zmian.
   Zapisz nazwę backupu w podsumowaniu.
3. Odczytaj aktualną konfigurację obiektu i zachowaj ją w repo
   (backups/<data>/<obiekt>.yaml) jako punkt do rollbacku.

## Wprowadzanie zmian
- Dashboardy: najpierw "centrum-test". Na "dashboard-centrum"
  przenoś dopiero po akceptacji Mateusza.
- Dashboard zawsze jako jeden kompletny YAML, nie fragmenty.
- Automatyzacje: nowe twórz jako wyłączone. Włącza je Mateusz
  albo agent po jego zgodzie.
- Pokazuj diff (przed i po) każdej zmienionej konfiguracji.
- Jedna logiczna zmiana na raz. Bez masowych edycji
  bez wcześniejszej zgody.

## Zakazy (bez wyraźnej zgody Mateusza w tym wątku)
- Restart HA, przeładowanie core, aktualizacje.
- Usuwanie encji, urządzeń, integracji, automatyzacji, dashboardów.
- Zmiany w Zigbee2MQTT, sieci, Tailscale, AdGuard.
- Sterowanie urządzeniami fizycznymi poza testem,
  o który poprosił Mateusz (np. ogrzewanie, pompa ciepła, zamki).

## Po zmianie
- Zweryfikuj: odczytaj stan i logi (ha_get_logs), sprawdź błędy.
- Jeśli coś nie działa: przywróć poprzednią wersję z repo
  i opisz, co poszło źle.
- Podsumowanie: co zmieniono, nazwa backupu, jak cofnąć.

## Modele
- Odczyty, raporty, proste zmiany: tańszy model (Haiku/Sonnet).
- Złożone automatyzacje i diagnostyka: mocniejszy model.
