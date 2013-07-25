**(Ta strona nie jest jeszcze kompletna)**  
Na tej stronie przedstawione są wszystkie cechy i możliwości silnika UniEngine, pogrupowane wg. kategorii.

* [**Wnętrze UniEngine**](https://github.com/Michciu/UniEngine/wiki/[PL]-Możliwości-silnika#wn%C4%99trze-uniengine)
* [**Silnik Walk**](https://github.com/Michciu/UniEngine/wiki/[PL]-Możliwości-silnika#silnik-walk)
* [**Ataki Rakietowe**](https://github.com/Michciu/UniEngine/wiki/[PL]-Możliwości-silnika#ataki-rakietowe)
* [**Panel Administratora**](https://github.com/Michciu/UniEngine/wiki/[PL]-Możliwości-silnika#panel-administratora)
* [**Automatyka**](https://github.com/Michciu/UniEngine/wiki/[PL]-Możliwości-silnika#automatyka)
* [**Rejestracja**](https://github.com/Michciu/UniEngine/wiki/[PL]-Możliwości-silnika#rejestracja)
* [**Budynki, Laboratorium, Stocznia**](https://github.com/Michciu/UniEngine/wiki/[PL]-Możliwości-silnika#budynki-laboratorium-stocznia)
* [**Floty**](https://github.com/Michciu/UniEngine/wiki/[PL]-Możliwości-silnika#floty)
* [**Zadania**](https://github.com/Michciu/UniEngine/wiki/[PL]-Możliwości-silnika#zadania)
* [**Wiadomości**](https://github.com/Michciu/UniEngine/wiki/[PL]-Możliwości-silnika#wiadomości)
* [**Sojusze**](https://github.com/Michciu/UniEngine/wiki/[PL]-Możliwości-silnika#sojusze)
* [**Galaktyka**](https://github.com/Michciu/UniEngine/wiki/[PL]-Możliwości-silnika#galaktyka)
* [**Handlarz**](https://github.com/Michciu/UniEngine/wiki/[PL]-Możliwości-silnika#handlarz)
* [**Demontownia**](https://github.com/Michciu/UniEngine/wiki/[PL]-Możliwości-silnika#demontownia)
* [**Lista Ataków**](https://github.com/Michciu/UniEngine/wiki/[PL]-Możliwości-silnika#lista-ataków)
* [**Chat**](https://github.com/Michciu/UniEngine/wiki/[PL]-Możliwości-silnika#chat)
* [**Polecanie graczy**](https://github.com/Michciu/UniEngine/wiki/[PL]-Możliwości-silnika#polecanie-graczy)


# Wnętrze UniEngine
* **Floty** - Całkowicie sprawny system flot, obliczający wszystkie floty zgodnie z ich poprawną kolejnością.
* **Archiwum flot** - wszystkie ruchy flot są rejestrowane i zapisywane w bazie danych, wraz ze wszystkimi szczegółami dotyczącymi przebiegu lotu. Umożliwia to działanie niektórych systemów gry (jak Wykrywanie Bashu, ochrona "AntyBashowa" czy Lista Ataków) oraz daje możliwość administracji sprawniejsze wykrywanie ewentualnych oszustw.
* **System wiadomości** - optymalny pod względem zajmowania miejsca w bazie system, który przechowuje w pełni tylko te wiadomości, które nie mogą być skompresowane do prostych identyfikatorów i krótkich fraz (wszystkie wiadomości systemowe są wczytywane z pliku językowego, w bazie przechowywane są tylko identyfikatory i ewentualnie krótkie frazy przesłane przez danych skrypt, które następnie są wstawiane do wiadomości w odpowiednie miejsca). Dodatkowo, wszystkie wiadomości masowe (np. wiadomości administracji czy z sojuszu) są zapisywane bezpośrednio tylko raz, wszystkie następne kopie są zapisywane jako referencje.
* **Raporty Wojenne** - raporty mają własny system przechowywania danych, który podobnie jak system wiadomości, minimalizuje zapotrzebowanie na miejsce w bazie danych. Przy odtwarzaniu danych z bazy z łatwością można przekonwertować to na tekst czytelny dla użytkownika, czy inny format (np. konwerter na BBCode czy nawet dane dla tabel Excella).
* **System Zadań** - zintegrowany z całym silnikiem system zadań pozwala na ciągłe wykonywanie zadań i automatyczne sprawdzanie ich wykonania poprzez prosty system wyzwalaczy. Gracz nie musi wchodzić na żadne dodatkowe strony, by system sprawdził, czy jakieś zadanie zostało wykonane (wystarczy, że programista w odpowiednie miejsce doda nowy wyzwalacz).
* **Inteligentna Blokada Flot** - zintegrowany system blokowania flot, więcej informacji w opisie Panelu Administratora
* **System Logowania Akcji Gracza** - wszystkie akcje, jakie gracz wykona w grze, są zapisywane do specjalnego formatu logów na serwerze. Następnie mogą one zostać odczytane przez administrację w Panelu Administratora. [Obecnie jedyną metodą wyłączenia tej opcji jest zablokowanie funkcji "CreateAccessLog", np. wrzucając słowo kluczowe "return;" na samym jej początku. Opcja zdalnego wyłączenia tej opcji pojawi się w kolejnych aktualizacjach]
* **System Logowania Rozwoju Gracza** - osobny system logujący wszystkie akcje "rozwojowe" gracza (jak np. rozbudowa planet, przeprowadzanie badań) umożliwiający działanie systemu Analizy Gracza w Panelu Administracyjnym. [Obecnie jedyną metodą wyłączenia tej opcji jest zablokowanie funkcji "Handler_UserDevLogs", np. wrzucając słowo kluczowe "return;" na samym jej początku. Opcja zdalnego wyłączenia tej opcji pojawi się w kolejnych aktualizacjach]


# Silnik walk
* **Oryginalny**, napisany od podstaw specjalnie dla UniEngine
* **Szybkość działania** - wielkie bitwy są obliczane w kilka, kilkanaście milisekund
* **Pełna obsługa Ataków Związku Sojuszu** (z ang. ACS - Alliance Combat System)
* **Pełna obsługa Szybkich Dział** (oraz możliwość wyłączenia ich)
* **Obsługa zwiększania mocy broni** poprzez rozwój innych technologii niż "Technologia bojowa" (np. Technologia Laserowa, Plazmowa, Strumień Dezintegracyjny) - możliwość ustawienia w pliku "includes/vars_militaryupgrades.php"
* **Silnik zwraca dodatkowe statystyki bitwy** - wkład ataku danego gracza w związku do bitwy oraz ile jednostek wroga zniszczyły statki danego gracza
* **Symulator Walk** - silnik został przygotowany tak, by bezproblemowo można go było używać do symulowania walk przed realnymi atakami.

# Ataki Rakietowe
* **Oryginalny**, napisany od podstaw silnik ataków rakietowych, specjalnie przystosowany do UniEngine
* **Zasada ataku obszarowego** - jedna rakieta nie niszczy nominalnie tylko jednego systemu obronnego, lecz ataku "konkretny obszar". Oznacza to, że przy dostatecznej mocy rakiety, jest ona w stanie zniszczyć wszystkie systemy obronne w obszarze pola rażenia. Zasięg pola rażenia jest obliczany w skali logarytmicznej, więc im bardziej rozwijane są rakiety, tym trudniej zwiększyć ich zasięg rażenia.
* **Obsługa pól zniszczeń** - programista ma możliwość ustalenia, jaki procent ze zniszczonych systemów obronnych zostanie wyrzucony na orbitę, przez co utworzy pole zniszczeń. Oczywiście, można całkowicie wyłączyć tą opcję.
* **Nakierowanie rakiet** - gracz może przed atakiem wybrać typ systemów obronnych, który powinien być priorytetem dla rakiet.
* **Symulator Ataków Rakietowych** - silnik ataków rakietowych został napisany tak, by bezproblemowo umożliwiał symulację ataków przed ich rzeczywistym wysłaniem.

# Panel Administratora
* **Zaawansowana wyszukiwarka graczy** - możliwość filtrowania wg. nazwy gracza, jego ID, sojuszu (lub jego ID) do którego należy, IP z którego kiedykolwiek się logował lub rejestrował. Możliwość filtrowania graczy online, na urlopie, zbanowanych, ze statusem kasacji konta, ze statusem "bota", statusem aktywności konta czy obecności w jakimkolwiek sojuszu. Możliwość "multiwyszukiwania" (kilka wartości naraz).
* **Podgląd gracza** - bardziej rozbudowana tabela zawierająca informacje o koncie gracza, jego statystykach, flotach lecących od niego lub na niego. [Opcje podglądu technologii i planet nie zostały jeszcze stworzone]
* **Przeglądarka akcji gracza** - przeglądarka wszystkich logów akcji, które gracz wykonał w grze. Umożliwia filtrowanie wg. dni, godzin i miejsc w których gracz bywał. Dodatkowo, system pokazuje wszelkie dane, jakie gracz wysyłał do serwera.
* **Przeglądarka IP** - możliwość wyszukiwania wg. nazwy lub ID gracza (pokazuje z jakich IP się kiedykolwiek logował) lub wg. ciągu IP lub jego ID (pokazuje wszystkich graczy, którzy kiedykolwiek logowali się z podanego IP). Możliwość "multiwyszukiwania" (kilka wartości naraz). Możliwość ustawiania statusu danego IP jako "proxy IP".
* **Kontrola ruchu floty** - przeglądarka wszystkich flot, które aktualnie lecą gdziekolwiek w grze. Przeglądarka pokazuje wszelkie informacje o flocie (właściciela, skład, towar, koordynaty startu i celu oraz czasy startu, dotarcia do celu itp.). Pokazuje również informacje o tym, czy flota została obliczona przez system czy nie (np. gdy doleciała do celu, ale żaden z graczy nie wszedł jeszcze do gry). Możliwość zawracania lub "teleportacji" floty na koordynaty startowe (z możliwością wysłania powiadomienia do graczy). Możliwość zaznacza flot, na których ma być wykonana dana akcja.
* **Inteligentna Blokada Flot** - możliwość blokowania wysyłania określonych misji flot (lub wszystkich) oraz ataków rakietowych na całym serwerze, dla/na konkretnego gracza lub na konkretną planetę/księżyc. Możliwość określenia daty startu i końca blokady (można ustawiać blokady z wyprzedzeniem w czasie). Dodatkowa możliwość ochrony "poblokadowej", która podtrzymuje blokadę na określony czas w stosunku do graczy, którzy nie zdążą zalogować się do gry zaraz po zdjęciu blokady. Możliwość deaktywacji blokady w stosunku do graczy "nieaktywnych" (nieobecnych w grze od dłuższego, ustalonego czasu).
* **System banowania** - zaawansowany system banowania, umożliwiający dowolne przedłużanie, skracanie i odbanowywanie gracza z dodatkowymi systemami ochronnymi (jak np. pozostawienie urlopu po odbanowaniu). Przy banowaniu można również zawrócić wszystkie floty gracza, lecące na gracza, oraz nałożyć dodatkową blokadę na COOKIES (jeśli gracz nie jest na tyle sprytny, powinno mu to skuteczniej umożliwić dalszą grę na innych kontach). System jest wyposażony również w przeglądarkę banów (wszystkich nałożonych) z dodatkowym filtrem umożliwiającym filtrowanie po nazwie lub ID gracza oraz po okresie między którym gracz miał być zbanowany.
* **Wykrywanie Bashu** - prosty system ułatwiający obsłudze gry sprawdzanie, czy wystąpiły sytuacje niezgodne z regułą Bashu zawartą w Regulaminie.
* **Przeglądarka wiadomości** - możliwość przeglądania wszystkich wiadomości znajdujących się w systemie. Możliwość filtrowania ich po ID gracza lub ID sojuszu. Możliwość masowego kasowania lub ustawiania statusu jako "przeczytana/nieprzeczytana".
* **Wiadomość Masowa** - prosty system umożliwiający wysyłanie wiadomości masowych, tzn. do każdego gracza na serwerze.
* **Alerty Systemowe** - możliwość filtrowania pewnych akcji graczy i oznaczania ich jako "warte uwagi", przez co informacja o ich wykonaniu będzie wysłana do administracji (umożliwia to łatwiejsze wykrywanie multikont przy podejrzanych graczach). [Uwaga, ten system może być nieoptymalny przy dużej ilości filtrów. Zalecana jest rozwaga w użyciu, póki system nie otrzyma aktualizacji optymalizacyjnej]
* **Zarządzanie graczem i planetą** - dwa systemy umożliwiające dowolne dodawanie, usuwanie lub ustawianie "na sztywno" wartością związanych z rozwojem gracza (czyli stanem jego technologii, surowcami i zasobami na planecie/księżycu)
* **System Raportowania** - prosty system składania raportów przez graczy (mogą składać skargi na innych graczy, czy zgłaszać błędy)
* **Zgłoszenia MultiKont** - prosty system zgłaszania przez graczy możliwości wystąpienia "konfliktów IP" między ich kontem a kontami innych graczy. Przydatne przy wykrywaniu niezaakceptowanej przez obsługę gry multikontowości
* **Tworzenie księżyców** - prosty system dodający księżyc do danej planety
* **Kompleksowa analiza gracza** - system analizujący logi rozwoju gracza i sprawdzający, czy nie doszło do oszustw związanych z używaniem potencjalnych błędów gry (jak klonowanie floty czy surowców). **UWAGA!** Obecnie system nie jest w pełni sprawny i nie zaleca się bezwzględne zawierzanie temu systemowi. W razie wątpliwości co do gracza, lepiej ręcznie analizować logi z tabeli "user_developmentlog", dopóki system nie zostanie poprawiony (lub w razie potrzeby wycofany).
* **Telemetria Systemu** - system umożliwiający badanie wydajności wykonywania poszczególnych skryptów w grze, poprzez pokazywanie czasów wykonania na wykresie. System można wyłączyć w Konfiguracji serwera.

# Automatyka
**(Wszystkie poniższe systemy powinny być umieszczone w harmonogramie systemu, np. w demonie Cron pod systemami z rodziny UNIX)**
* **Przeliczanie statystyk** - szybki i optymalny system przeliczania statystyk graczy znajdujących się na serwerze. Wykonuje przebudowę statystyk serwera oraz rekordów serwera. Co jakiś czas dokonuje też optymalizacji odpowiednich tabel.
* **Pakowanie Logów Graczy** - system pakujący wszystkie znalezione logi graczy (z folderów "action_logs") i pakuje je do jednego pliku. [System powinien być uruchamiany raz dziennie, by zmniejszyć zużycie przestrzeni dysku, o ile system logowania akcji graczy jest aktywny]
* **Odśmiecanie Serwera** - system zajmujący się usuwaniem śmieci pozostawianych w bazie danych (jak np. stare wiadomości, niepotrzebne logi, stare zaproszenia do sojuszu). [System musi być uruchamiany co kilka minut, o ile włączone jest czasowe porzucanie planet]

# Rejestracja
* **AJAX** - strona jest w pełni oparta o AJAX, przez co użytkownik nie widzi przeładowań strony gdy kliknie przycisk "Rejestruj"
* **Wsparcie dla wielu "universów"** - skrypt został przystosowany do obsługi wielu światów gry z jednego miejsca.
* **Integracja z reCaptcha** - system domyślnie został przystosowany do obsługi systemu reCaptcha, utrudniającemu pracę wszelkim botom. Dodatkowo, istnieje możliwość łatwego włączenia i wyłączenia tego systemu.
* **System aktywacji konta** - system umożliwia uwierzytelnianie kont email graczy poprzez wysłanie wiadomości aktywującej konto na podaną skrzynkę podczas rejestracji. Dodatkowo, istnieje możliwość udostępnienia graczowi możliwości zalogowania się do gry bez aktywacji, lecz tylko przez pewien okres czasu. System ten można łatwo włączyć i wyłączyć.
* **Blokowanie niechcianych domen email** - system umożliwia blokowanie danych domen skrzynek pocztowych, co pozwala zabezpieczyć się przed np. skrzynkami tymczasowymi.
* **Wybór galaktyki startowej** - gracz może wybrać, w której galaktyce chce rozpocząć grę
* **Wspomaganie gracza** - system domyślnie ma uruchomioną opcję "wspomagania startu gracza". Opcja ta dodaje dodatkowe surowce wszystkim graczom, którzy zarejestrowali się przynajmniej jeden dzień później, niż dane universum zostało uruchomione (odpowiedzialna jest za to funkcja "CalculateBasicResourceSet")

# Budynki, Laboratorium, Stocznia
* **Wygląd** - unikalny wygląd, niespotykany w innych silnikach. Wszystkie elementy możliwe do budowy/rozbudowy/rozwoju są zwarte, wszystkie są widoczne razem na ekranie, a przy braku wyboru widoczne jest krótkie podsumowanie danej planety/księżyca. Również kolejki są zawsze na wierzchu i widoczne bez przesuwania ekranu.
* **Kolejki** - wszystkie trzy miejsca (budowa budynków, rozwój badań oraz tworzenie statków/systemów obronnych/rakiet) zostały wyposażone w kolejki ułatwiające rozgrywkę
* **Wymagania technologiczne** - jeśli dany element (np. budynek) nie jest jeszcze dostępny ze względu na brak spełnionych warunków technologicznych, system pokaże co jeszcze należy zbadać.
* **Podliczanie łącznych kosztów** - w Stoczni przed zatwierdzeniem dodania statków/obrony do budowy, gracz widzi łączny koszt dodawanych jednostek do kolejki.
* **Integracja z obliczaniem flot** - systemy kolejek są w pełni zintegrowane z obliczaniem flot. Oznacza to, że przy obliczaniu flot, system wcześniej obliczy wszystkie kolejki i sprawdzi, czy np. jakaś nowa technologia nie została odkryta przed atakiem, lub czy nie zostały dobudowane nowe statki.
* **Dwa schematy wyglądu** - użytkownik może wybrać, czy chce korzystać z nowego widoku list, czy może ze starego, wzorowanego na pierwszych wersjach OGame. [Uwaga, za tworzenie starego wyglądu list odpowiadają inne funkcje niż za nowy wygląd. Proszę mieć to na uwadze przy zmianach w tej sekcji gry]

# Floty
* **Wysyłanie** - kolejne etapy wysyłania floty zostały odpowiednio przygotowane, by gracz jak najłatwiej mógł zaplanować i przygotować swoją flotę do odlotu. We wszystkich etapach dostępne są dynamiczne liczniki czasu pokazujące czas dolotu i powrotu floty. Dodatkowo, w ostatnim kroku gracz widzi gdzie wysyła swoją flotę, by miał pewność, że wszystko poszło zgodnie z planem.
* **Lista lecących flot** - tu gracz również znajdzie dynamiczne liczniki czasu pokazujące czas dolotu i powrotu floty. Dodatkowo, w przypadku chęci zawrócenia floty, gracz widzi, ile czasu zajmie powrót floty na pozycję startową.
* **Kolorowanie misji** - gracz ma możliwość ustawienia kolorów dla każdej z misji flot z osobna. Dzięki temu o wiele łatwiej rozpoznawać lecące floty w Podglądzie.
* **Zakładanie związków flot** - zakładanie związków zostało uproszone do maksimum. Po założeniu nowego związku dla danej floty, wystarczy przenieść z widocznej listy osoby, które gracz chce zaprosić do danego związku. W tym samym czasie wyznaczeniu gracze otrzymują wiadomość z zaproszeniem do związku, z możliwością szybkiego dołączenia do niego za pomocą jednego kliknięcia. Dodatkowo, po założeniu związku, gracz może bardzo szybko dołączać własne floty do niego poprzez zaznaczenie odpowiedniej opcji na liście flot.

# Zadania
* **Mnogość zadań** - obecnie silnik posiada ponad 100 zadań podzielonych na kilka kategorii, o zróżnicowanym poziomie trudności. [Zadania zostały przystosowane do dużej prędkości serwera, więc przed uruchomieniem własnego zaleca się przejrzenie wymagań i nagród oraz dostosowanie ich pod własne potrzeby]
* **Elastyczność systemu** - dodawanie nowych zadań do systemu jest bardzo proste i nie wymaga dużych modyfikacji kodu. System opiera się na wyzwalaczach, które umożliwiają sprawdzanie wykonania zadania tylko wtedy, kiedy jest to potrzebne.
* **Ciągłość w sprawdzaniu** - system automatycznie sprawdza wykonanie zadań, przez co gracz nie musi wchodzić na żadne dodatkowe strony, by sprawdzić czy wykonał zadanie i otrzymał nagrodę (system pokazuje wysuwające się powiadomienie, gdy gracz wykona zadanie).

# Wiadomości
* **Wygodny system** - Wiadomości można przeglądać zarówno wg. kategorii jak i wszystkie jednocześnie - wtedy są odpowiednio kolorowane wg. kategorii. Każda nowa wiadomość jest odpowiednio oznaczona, dzięki czemu gracz od razu wie, której wiadomości jeszcze nie przeczytał.
* **Dynamiczny system konwersacji** - przy rozmowie między graczami, system domyślnie pokazuje tylko ostatnią, najnowsza otrzymaną wiadomość, co pozwala zaoszczędzić miejsce na liście wiadomości. Gracz może też w łatwy sposób obejrzeć przebieg całej konwersacji z jednego miejsca, rozwijając wiadomość.
* **Konwertowanie raportów wojennych** - do każdego raportu wojennego dołączona jest opcja umożliwiająca konwersję raportu do BBCode, co umożliwia graczowi wklejenie swojej potyczki np. na Forum
* **Zwijanie raportów szpiegowskich** - każdy raport szpiegowski może być automatycznie zwinięty lub rozwinięty, w zależności od ustawień gracza.

# Sojusze
* **Zarządzanie sojuszem** - gracze odpowiedzialni za zarządzanie sojuszem mają szeroki wachlarz dostępnych funkcji ułatwiających prowadzenie sojuszu - listę graczy, system rang, listę podań i w końcu wiadomości masowe.
* **Zaproszenia** - gracze z odpowiednią rangą (nadaną przez zarządcę sojuszu) mogą wysyłać zaproszenia do innych graczy, by ci dołączyli do ich sojuszu. Zaproszenia działają w pełni automatycznie, wystarczy że gracz zaakceptuje zaproszenie, a automatycznie znajdzie się w nowym sojuszu.
* **Chat sojuszu** - gracze w sojuszu mają do dyspozycji własny chat, na którym tylko oni będą mogli ze sobą rozmawiać i wymieniać informacjami.
* **System paktów** - sojusze mogą między sobą nawiązywać porozumienia w formie paktów. Obecnie istnieją cztery rodzaje paktów: o nieagresji, handlowy, obronny i militarny. Nawiązywanie paktów udostępnia dodatkowe opcje, np. zakładanie Związku flot dla dwóch sojuszy jednocześnie.

# Galaktyka
* **AJAX** - cały widok galaktyki jest oparty o dynamiczne ładowanie za pomocą AJAXa, wliczając w to szybkie wysyłanie flot, ataki rakietowe czy kolonizację. Dodatkowo, gracz ma możliwość wyłączenia tej opcji i przeglądania galaktyki w normalnym widoku ładującym każdą stronę osobno w całości.
* **Avatary** - gracz ma możliwość włączenia i wyłączania wyświetlania Avatarów innych graczy na żądanie.

# Handlarz
* **Kupno/Sprzedaż** - handlarz umożliwia zarówno kupno jak i sprzedaż surowców, przez co łatwiej wymieniać surowce. Dodatkowo, np. jeśli chcemy sprzedać metal i otrzymać w zamian 100 jednostek kryształu, możemy wpisać właśnie ile kryształu nam potrzeba, a system automatycznie wpisze odpowiednią ilość metalu.
* **Autokonwersja** - handlarz umożliwia konwertowanie wpisanej ilości surowca na inne wg. wag procentowych: możemy określić ile procent jednego surowca ma zostać zamienione na drugi, a ile procent na kolejny surowiec.
* **Dynamiczne wpisywanie** - system odpowiednio poinformuje gracza, jeśli przekroczył ilość dostępnych surowców
* **Restrykcje dostępu** - handlarz został przystosowany do działania w trybach: darmowym, dostępnym tylko dla Konta Pro oraz dostępny na określoną ilość użyć. Programista może swobodnie wybrać, która opcja najbardziej odpowiada profilowi jego serwera.

# Demontownia
* **Wygląd** - zwarty wygląd (podobny do tego ze Stoczni) ułatwia korzystanie z demontowni
* **Dynamiczne przeliczanie zysków** - system na bieżąco pokazuje graczowi ile surowców otrzyma po zdemontowaniu jednostek w specjalnym bocznym panelu.

# Lista Ataków
* **Zasada działania** - ten system odpowiada za wyświetlanie wszystkich ataków z jednego dnia na konkretnych graczy i konkretne planety. Umożliwia to szybkie sprawdzenie, czy nie przekroczono limitu ataków ustalonego przez Regułę Bashu w Regulaminie.

# Chat
* **Pełna integracja** - chat serwera jest w pełni zintegrowany z grą. Nie trzeba tworzyć dodatkowych kont i nic ustawiać - każdy piszący na chacie podpisuje się swoim nickiem z gry.
* **AJAX i inteligencja systemu** - chat został całkowicie oparty o AJAXie oraz przystosowany tak, by zużywał jak najmniej czasu procesora serwera oraz transferu zarówno serwera jak i użytkownika. Pobiera tylko nowe dane, a stare utrzymuje w pamięci przeglądarki. Dodatkowo, w przypadku długiego braku aktywności na chacie, system będzie zwiększał odstępy między kolejnymi pobraniami danych do czasu, aż nie pojawi się jakaś aktywność.
* **Powiadomienia w przeglądarce** - chat został przygotowany tak, by można go było uruchomić w osobnej karcie przeglądarki i pozostawić tam, póki nie będzie żadnej aktywności. System działa podobnie do tego znanego np. z Facebooka - zmienia tytuł karty, gdy nadejdzie nowa wiadomość.
* **Powiadomienia poza chatem** - jeśli gracz jest poza czatem ale ciągle w grze, na górnym pasku gry będą pokazywać się proste powiadomienia o liczbie nieprzeczytanych wiadomości z chatu.
* **Opcje zarządzania** - obsługa gry ma możliwość bezproblemowego usuwania wpisów, ich edytowania, oraz zyskuje możliwość ukrycia swojej obecności na chacie (zwykli gracze nie będą widzieć nicku np. administratora na liście dostępnych osób)

# Polecanie graczy
* **Zasada działania** - każdy gracz otrzymuje własny link polecający. Jeśli z tego linku zarejestruje się nowy gracz, ląduje on na liście poleconych graczy właściciela linku. Jeśli ta osoba kiedykolwiek doładuje swoje konto Ciemną Energią, osoba polecająca zawsze otrzyma prowizję od tego doładowania na swoje konto.