**(Ta strona nie jest jeszcze kompletna)**  
Na tej stronie znajduje się opis wszystkich ustawień serwera jakie można znaleźć w bazie danych i plikach konfiguracji.

* [**Baza danych**](https://github.com/Michciu/UniEngine/wiki/%5BPL%5D-Opcje-konfiguracji#baza-danych)
* [**Plik "includes/constants.php"**](https://github.com/Michciu/UniEngine/wiki/%5BPL%5D-Opcje-konfiguracji#plik-includesconstantsphp)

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

# Plik "includes/constants.php"
* **UNIENGINE_UNIID** - 
* **LOGINPAGE_UNIVERSUMCODE** - 
* **LOGINPAGE_ALLOW_LOGINPHP** - 
* **ADMINEMAIL** - 
* **GAMEURL** - 
* **GAMEURL_DOMAIN** - 
* **GAMEURL_STRICT** - 
* **GAMEURL_UNISTRICT** - 
* **GAMEURL_REMOTE_TESTSERVERHOST** - 
* **BETA** - 
* **UNIENGINE_HASAPC** - 
* **AUTOTOOL_ZIPLOGS_PASSWORDHASH** - 
* **AUTOTOOL_STATBUILDER_PASSWORDHASH** - 
* **AUTOTOOL_GARBAGECOLLECTOR_PASSWORDHASH** - 
* **MAILER_SMTP_USE** - 
* **MAILER_SMTP_HOST** - 
* **MAILER_SMTP_PORT** - 
* **MAILER_SMTP_USER** - 
* **MAILER_SMTP_PASSWORD** - 
* **MAILER_MSGFIELDS_FROM** - 
* **MAILER_MSGFIELDS_FROM_NAME** - 
* **MORALE_ENABLED** - 
* **MORALE_MINIMALFACTOR** - 
* **MORALE_MAXIMALFACTOR** - 
* **MORALE_MAXDROPTIME_POSITIVE** - 
* **MORALE_MAXDROPTIME_NEGATIVE** - 
* **MORALE_ROCKETATTACK_MODIFIER** - 
* **MORALE_DROPINTERVAL_POSITIVE** - 
* **MORALE_DROPINTERVAL_NEGATIVE** - 
* **MORALE_POSITIVE** - 
* **MORALE_NEGATIVE** - 
* **MORALE_BONUS_SOLOIDLERSTEAL** - 
* **MORALE_BONUS_SOLOIDLERSTEAL_STEALPERCENT** - 
* **MORALE_BONUS_FLEETSPEEDUP1** - 
* **MORALE_BONUS_FLEETSPEEDUP1_VALUE** - 
* **MORALE_BONUS_FLEETSPEEDUP2** - 
* **MORALE_BONUS_FLEETSPEEDUP2_VALUE** - 
* **MORALE_BONUS_FLEETPOWERUP1** - 
* **MORALE_BONUS_FLEETPOWERUP1_FACTOR** - 
* **MORALE_BONUS_FLEETSHIELDUP1** - 
* **MORALE_BONUS_FLEETSHIELDUP1_FACTOR** - 
* **MORALE_BONUS_FLEETSDADDITION** - 
* **MORALE_BONUS_FLEETSDADDITION_VALUE** - 
* **MORALE_PENALTY_EMPTYSPYREPORT** - 
* **MORALE_PENALTY_EMPTYSPYREPORT_CHANCE** - 
* **MORALE_PENALTY_FLEETSLOWDOWN** - 
* **MORALE_PENALTY_FLEETSLOWDOWN_VALUE** - 
* **MORALE_PENALTY_IDLERSTEAL** - 
* **MORALE_PENALTY_IDLERSTEAL_STEALPERCENT** - 
* **MORALE_PENALTY_STEAL** - 
* **MORALE_PENALTY_STEAL_STEALPERCENT** - 
* **MORALE_PENALTY_RESOURCELOSE** - 
* **MORALE_PENALTY_RESOURCELOSE_STEALPERCENT** - 
* **MORALE_PENALTY_FLEETSHIELDDOWN1** - 
* **MORALE_PENALTY_FLEETSHIELDDOWN1_FACTOR** - 
* **MORALE_PENALTY_FLEETSHIELDDOWN2** - 
* **MORALE_PENALTY_FLEETSHIELDDOWN2_FACTOR** - 
* **MORALE_PENALTY_FLEETPOWERDOWN1** - 
* **MORALE_PENALTY_FLEETPOWERDOWN1_FACTOR** - 
* **MORALE_PENALTY_FLEETPOWERDOWN2** - 
* **MORALE_PENALTY_FLEETPOWERDOWN2_FACTOR** - 
* **MORALE_PENALTY_FLEETSDDOWN** - 
* **MORALE_PENALTY_FLEETSDDOWN_FACTOR** - 
* **AUTHLEVEL_GAMEOWNER** - 
* **AUTHLEVEL_PROGRAMMER** - 
* **AUTHLEVEL_MAINADMIN** - 
* **AUTHLEVEL_SUPPORTADMIN** - 
* **AUTHLEVEL_SUPERGAMEOPERATOR** - 
* **AUTHLEVEL_GAMEOPERATOR** - 
* **AUTHLEVEL_FORUMTEAM** - 
* **AUTHLEVEL_USER** - 
* **AUTHCHECK_NORMAL** - 
* **AUTHCHECK_HIGHER** - 
* **AUTHCHECK_EXACT** - 
* **LOGINPROTECTION_MAXATTEMPTS** - 
* **LOGINPROTECTION_LOCKTIME** - 
* **BASH_PERUSER** - 
* **BASH_PERPLANET** - 
* **MAX_GALAXY_IN_WORLD** - 
* **MAX_SYSTEM_IN_GALAXY** - 
* **MAX_PLANET_IN_SYSTEM** - 
* **SPY_REPORT_ROW** - 
* **MINURLOP_FREE** - 
* **MINURLOP_PRO** - 
* **MAXVACATIONS_REG** - 
* **ACCOUNT_DELETION_TIME** - 
* **NONACTIVE_PLAYTIME** - 
* **NONACTIVE_DELETETIME** - 
* **FIELDS_BY_MOONBASIS_LEVEL** - 
* **FIELDS_ADDED_BY_TERRAFORMER** - 
* **PLANET_ABANDONTIME** - 
* **MAX_PLAYER_PLANETS** - 
* **MAX_BUILDING_QUEUE_SIZE** - 
* **MAX_BUILDING_QUEUE_SIZE_PRO** - 
* **MAX_FLEET_OR_DEFS_PER_ROW** - 
* **MAX_FLEET_OR_DEFS_PER_ROW_PRO** - 
* **MAX_TECH_QUEUE_LENGTH** - 
* **MAX_TECH_QUEUE_LENGTH_PRO** - 
* **MAX_OVERFLOW** - 
* **DISASSEMBLER_PERCENT** - 
* **SHOW_ADMIN_IN_RECORDS** - 
* **ALLYPACT_NONAGGRESSION** - 
* **ALLYPACT_MERCANTILE** - 
* **ALLYPACT_DEFENSIVE** - 
* **ALLYPACT_MILITARY** - 
* **BASE_STORAGE_SIZE** - 
* **BUILD_METAL** - 
* **BUILD_CRISTAL** - 
* **BUILD_DEUTERIUM** - 
* **MAX_REFUND_VALUE** - 
* **COOKIE_BLOCK** - 
* **COOKIE_BLOCK_VAL** - 
* **REGISTER_REQUIRE_EMAILCONFIRM** - 
* **REGISTER_RECAPTCHA_ENABLE** - 
* **REGISTER_RECAPTCHA_PRIVATEKEY** - 
* **REGISTER_RECAPTCHA_PUBLICKEY** - 
* **REGISTER_CHECK** - 
* **REFERING_COOKIENAME** - 
* **REFERING_PROVISION** - 
* **COMBAT_DRAW** - 
* **COMBAT_ATK** - 
* **COMBAT_DEF** - 
* **MAX_ACS_JOINED_PLAYERS** - 
* **ACS_MAX_JOINED_FLEETS** - 
* **ACS_MINIMALFORCECONTRIBUTION** - 
* **COMBAT_MOONPERCENT_RESOURCES** - 
* **BATTLE_MAX_ROUNDS** - 
* **COMBAT_RESOURCESTEAL_PERCENT** - 
* **SERVER_MAINOPEN_TSTAMP** - 
* **TIME_ONLINE** - 
* **TIME_HOUR** - 
* **TIME_DAY** - 
* **TIME_YEAR** - 
* **QUANTUMGATE_INTERVAL_HOURS** - 
* **PHALANX_DEUTERIUMCOST** - 
* **SILO_PERLEVELPLACE** - 
* **REGEXP_POLISHSIGNS** - 
* **REGEXP_USERNAME** - 
* **REGEXP_USERNAME_ABSOLUTE** - 
* **REGEXP_IP** - 
* **REGEXP_ALLYNAMEANDTAG** - 
* **REGEXP_ALLYTAG** - 
* **REGEXP_ALLYNAME_ABSOLUTE** - 
* **REGEXP_ALLYTAG_ABSOLUTE** - 
* **REGEXP_PLANETNAME_ABSOLUTE** - 
* **REGEXP_SANITIZELIKE_SEARCH** - 
* **REGEXP_SANITIZELIKE_REPLACE** - 
* **REGEXP_EMAIL_STRICT** - 
* **REGEXP_EMAIL_SIGNS** - 
* **REGEXP_HEXCOLOR** - 