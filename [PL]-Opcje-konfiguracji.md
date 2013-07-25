**(Ta strona nie jest jeszcze kompletna)**
Na tej stronie znajduje się opis wszystkich ustawień serwera jakie można znaleźć w bazie danych i plikach konfiguracji.

* [**Baza danych**](https://github.com/Michciu/UniEngine/wiki/%5BPL%5D-Opcje-konfiguracji#baza-danych)
* [**Plik "includes/constants.php"**]
* [**Plik "includes/vars.php**]

**Opcja zaznaczona wykrzyknikiem (!) to zmienna systemowa, które zalecamy nie zmieniać o ile nie ma takiej potrzeby**

# Baza danych
* **game_name** - Nazwa gry
* **users_amount (!)** - Ilość graczy zarejestrowanych na serwerze
* **game_speed** - Prędkość gry (budowa, badania itp.). Wartość "2500" odpowiada za prędkość 1x
* **fleet_speed** - Prędkość flot (czas lotu). Wartość "2500" odpowiada za prędkość 1x
* **resource_multiplier** - Współczynnik wydobycia. Wartość "1" odpowiada za prędkość 1x
* **Fleet_Cdr** - Procentowa wartość kosztu statków, jaka zostanie zamieniona na złom po walce. Wartość "100" odpowiada za 100% konwersji.
* **Defs_Cdr** - Procentowa wartość kosztu obrony, jaka zostanie zamieniona na złom po walce. Wartość "100" odpowiada za 100% konwersji.
* **Debris_Def_Rocket** - Procentowa wartość kosztu obrony, jaka zostanie zamieniona na złom po ataku rakietowym. Wartość "100" odpowiada za 100% konwersji.
* **initial_fields** - Ilość pól startowych na każdej planecie matce gracza
* **COOKIE_NAME (!)** - Nazwa ciasteczka tworzonego przez system w celu utrzymania sesji gracza
* **game_disable** - Zmienna kontrolująca dostęp dla graczy do gry (osoby o odpowiednim poziomie uprawnień dalej mogą korzystać z gry) . Wartość "0" oznacza serwer wyłączony, "1" serwer włączony.
* **close_reason** - Tekst, który zostanie wyświetlony graczom przy próbie zalogowania na wyłączony serwer.
* **rekord (!)** - Rekord graczy online
* **metal_basic_income** - Podstawowe wydobycie metalu na planecie. Wartość jest automatycznie mnożona przez współczynnik wydobycia.
* **crystal_basic_income** - Podstawowe wydobycie kryształu na planecie. Wartość jest automatycznie mnożona przez współczynnik wydobycia.
* **deuterium_basic_income** - Podstawowe wydobycie deuteru na planecie. Wartość jest automatycznie mnożona przez współczynnik wydobycia.
* **energy_basic_income** - Podstawowa produkcja energii na planecie.
* **last_update (!)** - Ostatnia aktualizacja statystyk serwera.
* **BuildLabWhileRun** - Opcja odpowiada za blokadę rozbudowy Laboratorium podczas przeprowadzania badań. Wartość "0" odpowiada za włączenie blokady, "1" za jej wyłączenie.
* **noobprotection** - Opcja włącza ("1") lub wyłącza ("0") system ochrony słabych graczy na serwerze.
* **noobprotectiontime** - Ilość punktów gracza, do których jest on objęty całkowitą ochroną przed atakami.
* **noobprotectionmulti** - Współczynnik punktów graczy, odpowiadający za sprawdzanie, czy danych gracz może zaatakować drugiego (jeśli stosunek ich punktów jest większy lub mniejszy od współczynnika, blokada jest aktywowana)
* **no_noob_protect** - Ilość punktów gracza, do których aktywny jest system ochrony słabych graczy. Po jego przekroczeniu nie ma żadnej ochrony przed atakami przez silniejszych
* **no_idle_protect** - Ilość dni nieaktywności gracza, po upływie których zdejmowana jest ochrona słabych graczy.
* **OverviewNewsFrame** - Uruchamia pokazywanie wiadomości ustalonej w zmiennej "OverviewNewsText" na stronie Podglądu ("0" - wiadomość niewidoczna, "1" - wiadomość widoczna)
* **OverviewNewsText** - Tekst wiadomości wyświetlanej na stronie Podglądu
* **OverviewBanner** - Uruchamia pokazywanie banerów i linków reklamowych ustalonych w zmiennej "OverviewClickBanner" na stronie Podglądu ("0" - wiadomość niewidoczna, "1" - wiadomość widoczna)
* **OverviewClickBanner** - Kod banerów i linków reklamowych wyświetlanych na stronie Podglądu
* **stat_settings** - Ilość surowców wydanych przez gracza, która daje 1 punkt w statystykach
* **enable_bbcode** - Uruchamia lub wyłącza konwertowanie BBCode w wiadomościach graczy ("1" - włączone, "0" - wyłączone)
* **adminprotection** - Uruchamia lub wyłącza ochronę kont administracji przed atakami (działa również w drugą stronę - administracja nie może nikogo atakować) ("1" - włączone, "0" - wyłączone)
* **allyprotection** - Uruchamia lub wyłącza ochronę graczy w jednym sojuszu przed atakami między sobą ("1" - włączone, "0" - wyłączone)
* **banned_ip_list** - Lista zbanowanych adresów IP, które nie mają wstępu do gry (kolejne adresy oddzielane znakiem "|")
* **last_db_optimization (!)** - Znacznik czasu ostatniej optymalizacji bazy danych przez skrypt automatycznego budowania statystyk
* **last_stats_daily (!)** - Znacznik czasu ostatniego dziennego podliczania zmian miejsc w statystykach, wykorzystywany przez skrypt automatycznego budowania statystyk
* **BannedMailDomains** - Lista zbanowanych domen skrzynek email, które nie mogą być użyte podczas rejestracji i zmiany adresu email konta (kolejne domeny oddzielane dowolnym znakiem)
* **Protection_NewPlayerTime** - Czas (w sekundach), przez który uruchomiona jest ochrona konta nowego gracza. Ochrona uaktywnia się po pierwszym zalogowaniu do gry.
* **Protection_AntiFarmEnabled** - Uruchamia lub wyłącza ochronę graczy przed nadmiernym farmieniem przez silniejszych ("1" - aktywne, "0" - nieaktywne)
* **Protection_AntiFarmRate** - Współczynnik stosunku punktów graczy, powyżej którego aktywowana jest ochrona przed nadmiernym farmieniem
* **Protection_AntiFarmCountTotal** - Ilość ataków na gracza (łącznie przez cały dzień), po której system blokuje dalsze ataki
* **Protection_AntiFarmCountPlanet** - Ilość ataków na planetę lub księżyc (łącznie przez cały dzień, osobna dla każdej planety/księżyca), po której system blokuje dalsze ataki na tą planetę/księżyc
* **Protection_BashLimitEnabled** - Uruchamia lub wyłącza ochronę przed przekraczaniem limitu Reguły Bashu ("1" - aktywne, "0" - nieaktywne)
* **Protection_BashLimitInterval** - Odstęp czasowy (sekundy), wg. którego system ma sprawdzać ataki (jak odległe ataki w czasie powinny być brane pod uwagę przy blokadzie)
* **Protection_BashLimitCountTotal** - Ilość ataków na gracza (łącznie przez cały okres odstępu czasowego), po której system blokuje dalsze ataki
* **Protection_BashLimitCountPlanet** - Ilość ataków na planetę lub księżyc (łącznie przez cały okres odstępu czasowego, osobna dla każdej planety/księżyca), po której system blokuje dalsze ataki na tą planetę/księżyc
* **TelemetryEnabled** - Uruchamia lub wyłącza telemetrię systemu ("1" - aktywne, "0" - nieaktywne)
* **enforceRulesAcceptance** - Uruchamia lub wyłącza sprawdzanie zaakceptowania Regulaminu przez graczy ("1" - aktywne, "0" - nieaktywne)
* **last_rules_changes** - Znacznik czasu ostatniej zmiany w Regulaminie
* **EngineInfo_Version** - Wersja silnika na serwerze (nie mylić z wersją samego UniEngine)
* **EngineInfo_BuildNo** - Numer "kompilacji" silnika na serwerze (nie mylić z rewizją samego UniEngine)
* **UniEngine_Updater_LastUpdateApplied (!)** - Numer ostatniego uruchomionego skryptu aktualizacji UniEngine
* **cron_GC_LastOptimize (!)** - Znacznik czasu ostatniej optymalizacji tabel uruchomionej przez skrypt automatycznego odśmiecania