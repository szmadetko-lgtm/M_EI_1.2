# Military and Economy Informations

Edukacyjna aplikacja webowa w Pythonie, korzystająca z publicznych źródeł danych. Projekt nie wymaga płatnych bibliotek Python ani klucza API do podstawowych funkcji. Główna aplikacja pozostaje w `app.py`; lokalnie używa SQLite, a po ustawieniu `DATABASE_URL` na Renderze może korzystać z trwałej bazy PostgreSQL w Neon.

## Uruchomienie lokalne

```bash
pip install -r requirements.txt
python app.py
```

Następnie otwórz `http://localhost:8000`.

## Co zawiera ta wersja

- **Osobne widoki w jednej stronie:** panel główny, profil państwa, gospodarka, giełda, waluty, Counter, AI Studio, historia i asystent. Nawigacja przełącza widoki bez otwierania osobnych witryn.
- **Okna szczegółów:** wybrana spółka otwiera się w oknie modalnym na stronie. Ustawienia profilu otwierają się ikoną koła zębatego w górnym pasku.
- **Porównanie państw:** dwa pola z podpowiedziami nazw krajów; można wpisać nazwę lub wybrać podpowiedź. Zestawienie obejmuje wskaźniki gospodarcze i zagregowane dane obronne, pokazuje rok obserwacji i jawnie oznacza braki danych. Wskaźniki o wartości 0 nie są pomijane.
- **Gospodarka:** wskaźniki makroekonomiczne World Bank z rokiem obserwacji, w tym rezerwy międzynarodowe (aktywa rezerwowe, w tym złoto, w USD); jeśli seria łączna nie ma obserwacji, aplikacja próbuje serię rezerw bez złota i oznacza właściwy kod źródłowy.
- **Giełda:** wyszukiwanie spółek korzysta z Yahoo Finance oraz globalnego katalogu referencyjnego obejmującego około 48,8 tys. spółek (dodatkowo katalog źródłowy zawiera ETF-y), z ponad 80 giełd i około 97 krajów. Uzupełniają go katalogi Nasdaq Trader i SEC. Globalny katalog jest pobierany z publicznego repozytorium i buforowany przez 24 godziny; jeśli źródło katalogu jest niedostępne, aplikacja nadal próbuje wyszukiwać przez Yahoo, Nasdaq i SEC. Dzienne wykresy Stooq/Yahoo Finance pokazują historię kursu, daty i podpowiedź po najechaniu.
- **Wzrosty i spadki akcji:** listy do 20 największych wzrostów i spadków bazują na publicznym rankingu Yahoo Finance day_gainers/day_losers, czyli rzeczywistych dziennych zmianach kursów względem poprzedniego zamknięcia, a nie na historii wyszukiwań użytkownika. Bezpłatny ranking dostępny bez klucza obejmuje rynek USA, nie cały świat; może być opóźniony. Aplikacja pokazuje czas ostatniej aktualizacji i nie zastępuje niedostępnych notowań wynikami wyszukiwania.
- **Waluty:** katalog walut z Frankfurter API, podpowiedzi podczas wpisywania kodu, nazwy lub kraju, kursy historyczne i wykresy z osiami oraz podpowiedzią daty i kursu po najechaniu na wykres. Dane referencyjne z banków centralnych, a nie notowania transakcyjne na żywo. Waluty i wyszukiwanie spółek są dostępne bez logowania.
- **Counter:** zdjęcie przedmiotu, OCR (odczyt tekstu z etykiet i napisów), opis stanu oraz szukanie cen ofertowych z publicznych wyników. Zapytania obejmują m.in. Allegro, OLX, eBay i Ceneo, o ile wyszukiwarki zwrócą indeksowane wyniki. Nie jest to bezpośrednia integracja z API Allegro. OCR odczytuje widoczne znaki, ale nie rozpoznaje pewnie samego obiektu ani jego stanu. Jeśli nie ma dość porównywalnych cen, Counter nie zgaduje.
- **AI Studio — symulacje:** scenariusze wzrostu PKB, wartości akcji, inflacji/siły nabywczej, zagregowanego budżetu obronnego oraz obrazkowa symulacja aerodynamiki Formuły 1 z regulowaną prędkością i kątem skrzydła. Model F1 jest poglądowy i nie zastępuje obliczeń CFD. Wyniki są obliczeniami opartymi na podanych założeniach, nie prognozami ani rekomendacjami. Symulacje zapisują się w bazie serwerowej (PostgreSQL/Neon po ustawieniu `DATABASE_URL`, w przeciwnym razie SQLite) i są widoczne w przewijanej historii, z przyciskiem ponownego otwarcia.
- **AI Studio — obrazy:** generator korzysta z zewnętrznego, bezpłatnego endpointu obrazu. Usługa może mieć limity, kolejki lub przerwy w działaniu; nie jest częścią hostingu Render i nie ma gwarancji dostępności.
- **Asystent M&E-AI:** wyszukiwanie internetowe dla pytań o aktualne informacje oraz kalkulator. To asystent oparty na istniejących regułach i źródłach danych, nie podłączony do płatnego modelu językowego.
- **Języki:** polski, angielski, niemiecki, hiszpański, chiński, francuski, portugalski, rosyjski, japoński, włoski i arabski. Wybór znajduje się w zakładce Ustawienia oraz w okienku pod ikoną koła zębatego.

## Logowanie i przechowywanie historii

Logowanie działa przez własną nazwę użytkownika i hasło. Aplikacja nie używa Google OAuth, Gmail ani Google Fonts. Konta, sesje i historia są zapisywane po stronie serwera; dla trwałości na Renderze skonfiguruj Neon zgodnie z sekcją poniżej.

**Ważne dla Render Free:** lokalny plik SQLite może zostać utracony po restarcie lub wdrożeniu. Aby zachować konta i historię, ustaw `DATABASE_URL` na bazę PostgreSQL Neon. Szczegóły: `https://render.com/docs/free`.

## Źródła i ograniczenia

- World Bank Open Data: `https://data.worldbank.org/`
- Our World in Data: `https://ourworldindata.org/`
- Yahoo Finance: publiczne, nieoficjalnie udokumentowane endpointy wyszukiwania, wykresów i rankingu dziennych zmian; mogą zostać ograniczone lub zmienione. Ranking wzrostów/spadków nie jest wyliczany z historii wyszukiwania użytkownika i obejmuje rynek USA.
- Globalny katalog referencyjny tickerów: `https://github.com/adanos-software/free-ticker-database` (repozytorium na licencji MIT; dane katalogowe służą do wyszukiwania nazw i symboli, nie są źródłem cen akcji).
- Stooq: `https://stooq.com/`
- Frankfurter: `https://frankfurter.dev/` — bezpłatne API kursów referencyjnych.
- Counter: publiczne wyniki wyszukiwarek i indeksowane oferty; wartości mogą pochodzić z cen ofertowych, nie z potwierdzonych transakcji. Czasem wyniki mogą być niekompletne lub zawierać nietrafne porównania.
- OCR: Tesseract.js ładowany z CDN; wymaga połączenia z internetem w przeglądarce.
- Obrazy: zewnętrzna usługa generowania obrazów; bez gwarancji limitów i ciągłej dostępności.

Dane giełdowe i walutowe mogą być opóźnione, niekompletne lub niedostępne dla części instrumentów. Rankingi pokazują historyczną zmianę ceny, a nie prognozę ani rekomendację kupna lub sprzedaży. Aplikacja nie świadczy doradztwa inwestycyjnego.

## Wdrożenie

W Render ustaw Build Command: `pip install -r requirements.txt` oraz Start Command: `python app.py`. Aplikacja używa własnego serwera HTTP w `app.py` (nie jest aplikacją WSGI/Flask dla `gunicorn app:app`).

Plik `render.yaml` zachowuje dotychczasową konfigurację usługi. Aby wdrożyć aktualizację, podmień pliki w repozytorium GitHub i pozwól Render wykonać wdrożenie. Nie mam dostępu do Twojego konta GitHub ani Render, więc nie wdrażam zmian bezpośrednio.


## Trwałe konta i historia przez Neon PostgreSQL

Aplikacja używa PostgreSQL, gdy w środowisku ustawiono `DATABASE_URL`; bez tej zmiennej uruchamia lokalne SQLite (do pracy lokalnej). Na Renderze ustaw w **Environment** zmienną `DATABASE_URL` na connection string z Neon (najlepiej pooled connection string z `sslmode=require`). Pakiet `psycopg[binary]` jest instalowany z `requirements.txt`.

W PostgreSQL przechowywane są konta, zahaszowane hasła, sesje logowania, historia wyszukiwania, historia symulacji i zdjęcia profilowe. Dane pozostają w bazie Neon po restartach i wdrożeniach Render. Przy pierwszym uruchomieniu, jeśli stary plik `mai.sqlite3` nadal istnieje i baza Neon jest pusta, aplikacja spróbuje przenieść z niego konta i historię. Jeśli starego pliku nie ma, wcześniej utraconych danych nie da się odtworzyć.

**Ważne:** samo utworzenie projektu w Neon nie łączy go ze stroną. Zmienna `DATABASE_URL` musi być dodana do usługi Render i aplikacja musi zostać ponownie wdrożona. Nie publikuj connection stringu ani hasła do bazy.

## Personel wojskowy

Profil państwa i porównanie państw pokazują publiczny wskaźnik personelu w czynnej służbie wraz z rokiem i źródłem. Aplikacja korzysta z szeregu World Bank/IISS, a gdy dostępna jest nowsza obserwacja — z Our World in Data / Correlates of War. Definicje tych zbiorów nie są identyczne: World Bank/IISS uwzględnia także kwalifikowane formacje paramilitarne, a Correlates of War opisuje regularne jednostki wojskowe. Oba wskaźniki wykluczają rezerwy. Rezerwy międzynarodowe są osobnym wskaźnikiem makroekonomicznym z World Bank/IMF (aktywa rezerwowe, w tym złoto, w bieżących USD). Gdy seria łączna jest niedostępna, aplikacja próbuje dodatkowo serię rezerw z wyłączeniem złota; rok i kod wskaźnika są widoczne w profilu.

## Stabilność danych państw

- Odczyty wskaźników World Bank są buforowane osobno dla każdego kraju i wskaźnika.
- Przy błędach sieci aplikacja ponawia zapytanie i zachowuje ostatnią poprawną wartość, jeśli wcześniej została pobrana.
- Potwierdzony brak obserwacji również jest buforowany, aby nie wysyłać bez końca tych samych zapytań.
- Wspólny, ograniczony zestaw wątków zmniejsza liczbę równoległych połączeń podczas porównywania dwóch państw.
- Profil i porównanie pokazują liczbę dostępnych wskaźników; dodano przyciski ręcznego odświeżenia danych.
- Brak obserwacji w publicznym źródle nadal jest oznaczany jako „Brak danych” — aplikacja nie dopisuje fikcyjnych wartości.


## Aktualizacja interfejsu i giełdy

- Porównanie państw wyświetla wszystkie wspólne wskaźniki w jednej obramowanej tabeli: nazwa zmiennej po lewej, wartości obu państw obok siebie. Stolica pozostaje pod nazwą państwa i nie jest punktowana.
- Na telefonach pojawia się przewijane menu zakładek zamiast ukrytej nawigacji bocznej.
- Wyszukiwarka giełdowa najpierw pokazuje szybkie wyniki Yahoo Finance, a duże katalogi tickerów ładuje w tle. Działa też bezpośrednie otwieranie wpisanego symbolu, jeśli katalog nie zwróci nazwy.
- Dodano panel waluty wykresu. Można wybrać popularny kod lub wpisać własny trzyliterowy kod; przeliczenie wykorzystuje najnowszy dostępny kurs referencyjny Frankfurter/ECB, więc jest orientacyjne, a nie historycznie dopasowane do każdego dnia wykresu.
- Brakujące serie profilu państwa są uzupełniane równolegle z otwartych źródeł OWID, a częściowe odpowiedzi są odświeżane częściej. Nieznalezione dane nie są zastępowane wymyślonymi wartościami.


## Przelicznik walut i porównanie

- Przelicznik ma osobny, responsywny panel z wyraźnym wynikiem, kursem referencyjnym, przyciskiem zamiany walut i tłumaczeniami interfejsu na dostępne języki.
- W porównaniu kolumna ze znakiem `>` / `<` / `=` znajduje się pomiędzy kolumnami wartości dwóch państw.


## Aktualizacja giełdy i języków (19.12.2026)
- Nazwy wszystkich głównych zakładek w nawigacji bocznej i mobilnej są przełączane zgodnie z językiem wybranym w ustawieniach (PL, EN, DE, ES, ZH, FR, PT, RU, JA, IT, AR).
- Wyszukiwanie giełdowe nie wyświetla komunikatu o braku dopasowania, gdy wpisany został ticker możliwy do sprawdzenia bezpośrednio; próbuje otworzyć wykres po symbolu.
- Profil spółki pokazuje pełną nazwę emitenta, klasę akcji, rynek notowania oraz kraj rejestracji, jeśli informacja jest potwierdzona w źródle. Nie utożsamia kraju notowania z krajem rejestracji.
- Dodano endpoint `/api/stocks/company` do pobierania danych o emitencie. Dla LBTYA/LBTYB/LBTYK nazwa emitenta to Liberty Global Ltd., akcje są notowane na Nasdaq, a spółka jest zarejestrowana na Bermudach.
- Dla innych tickerów kraj rejestracji jest pokazywany tylko wtedy, gdy jest dostępny w danych emitenta SEC; w przeciwnym razie interfejs nie zgaduje.


## Naprawa logowania i tworzenia kont

Najnowsza wersja uruchamia serwer kont również wtedy, gdy połączenie z PostgreSQL/Neon jest niedostępne: zapisuje wtedy konta tymczasowo w lokalnym SQLite, aby formularz logowania nie blokował całej strony. W logach Render pojawi się ostrzeżenie `[DATABASE WARNING]`. **SQLite na darmowym Renderze nie jest trwałe** — aby konta i historia przetrwały restart lub ponowne wdrożenie, ustaw poprawne `DATABASE_URL` z Neon i upewnij się, że `psycopg[binary]` zostało zainstalowane z `requirements.txt`.

Jeżeli logowanie nadal nie działa, w Render → Logs szukaj wpisów `[DATABASE WARNING]`, `[AUTH DATABASE ERROR]` lub `[AUTH ERROR]`. Nie publikuj publicznie pełnego `DATABASE_URL`, ponieważ zawiera dane dostępowe.
