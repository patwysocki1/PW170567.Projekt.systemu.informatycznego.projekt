# Dokumentacja projektu: Uczelniana Wypożyczalnia Sprzętu (UWS)

* **Nazwa systemu:** Uczelniana Wypożyczalnia Sprzętu (UWS)
* **Numer tematu:** 2 – Wypożyczalnia sprzętu (kody QR, płatności online, kary za zwłokę)
* **Skład zespołu:** Patryk Wysocki, nr albumu: 170567 *(realizacja indywidualna; założenia wdrożeniowe w `OGR-1` oraz analiza ekonomiczna kalkulowane są dla modelowego zespołu wdrożeniowego 4 osób zgodnie z założeniami domyślnymi przedmiotu)*

---

## 1. Wymagania

### 1.1. Problem i cel biznesowy
Dziś proces wypożyczania sprzętu uczelnianego (np. laptopów, projektorów, aparatów fotograficznych, zestawów audio) studentom i pracownikom odbywa się ręcznie w zeszycie papierowym i arkuszu Excel oraz poprzez wymianę wiadomości e-mail. Skutek: w około **12%** rezerwacji dochodzi do rozbieżności między ewidencją a stanem fizycznym sprzętu na półce, obsługa pojedynczego wydania lub zwrotu trwa średnio **4 minuty**, a około **40%** naliczonych kar za zwłokę pozostaje nieściągniętych z powodu braku automatycznych przypomnień i płatności online.

* **Cel biznesowy:** zwiększenie liczby wypożyczeń o **+30%** w ciągu **12 miesięcy** od wdrożenia przy jednoczesnym wyeliminowaniu podwójnych wypożyczeń, skróceniu obsługi w punkcie wypożyczalni oraz zautomatyzowaniu rozliczania kar za zwłokę.

---

### 1.2. Słownik dziedziny
* **Sprzęt (model):** typ urządzenia w katalogu (np. *Laptop Dell Latitude 5440*, *Projektor Epson EB-FH06*) przypisany do kategorii i punktu odbioru.
* **Egzemplarz:** pojedynczy fizyczny przedmiot oznaczony unikalnym **kodem QR** (np. `UWS-LAP-014`), posiadający własny status (`DOSTEPNY`, `ZAREZERWOWANY`, `WYPOZYCZONY`, `SERWIS`).
* **Wypożyczenie:** powiązanie użytkownika z konkretnym egzemplarzem w określonym czasie (od rezerwacji po skanie QR, przez fizyczne wydanie w punkcie, aż do zwrotu) ze statusem (`OCZEKUJE_NA_ODBIOR`, `AKTYWNE`, `PRZETERMINOWANE`, `ZWROCONE`, `ANULOWANE`).
* **Kara za zwłokę:** opłata naliczana automatycznie za każdy rozpoczęty dzień przekroczenia planowanej daty zwrotu (stawka dzienna konfigurowana przez `Administratora`, domyślnie 10 zł/dzień).
* **Płatność:** transakcja online inicjowana przez użytkownika w zewnętrznej bramce płatności w celu uregulowania naliczonej kary ze statusem (`OCZEKUJE`, `OPLACONA`, `NIEUDANA`).
* **Przypadki graniczne reguł tematu:**
  * *Okno odbioru 24 h:* rezerwacja utworzona o godz. 14:00 dnia D wygasa po upływie dokładnie 24 godzin (14:00 dnia D+1), jeśli `Opiekun wypożyczalni` nie potwierdzi fizycznego wydania.
  * *Rozpoczęty dzień zwłoki:* wypożyczenie z `planowanyTerminZwrotu = 2026-12-10` jest w terminie do godz. 23:59:59 dnia `2026-12-10`; o godz. 00:00:00 dnia `2026-12-11` rozpoczyna się 1. dzień zwłoki (kara naliczana przez zadanie nocne o 01:00).
  * *Limit 3 wypożyczeń studenta:* dotyczy łącznie statusów `OCZEKUJE_NA_ODBIOR`, `AKTYWNE` i `PRZETERMINOWANE` (`3` sztuki są dozwolone, `4.` próba jest odrzucana; limit nie dotyczy roli `PRACOWNIK`).
  * *Opóźniona płatność a zwrot sprzętu:* nieopłacona kara ani płatność w statusie `OCZEKUJE` blokuje jedynie tworzenie **nowych** wypożyczeń (`WF-08`), natomiast **nigdy nie blokuje fizycznego zwrotu** sprzętu w punkcie (`WN-03`).
* **Systemy zewnętrzne:**
  * *Microsoft Entra ID (SSO uczelni):* dostawca tożsamości (OIDC), udostępnia uwierzytelnianie użytkowników oraz ich dane podstawowe i rolę (kierunek odczytu: Entra ID → UWS).
  * *Bramka płatności online:* zewnętrzny operator płatności, przyjmuje z UWS żądania utworzenia sesji płatności (REST/HTTPS) i przesyła asynchroniczne potwierdzenia statusu wpłaty (webhooki HTTPS + odpytywanie statusu przez UWS).
  * *Serwer poczty uczelni (SMTP):* uczelniana bramka pocztowa przyjmująca od UWS powiadomienia e-mail dla użytkowników (kierunek: UWS → SMTP).

---

### 1.3. Wymagania funkcjonalne (WF)
| ID | Wymaganie funkcjonalne |
|---|---|
| **WF-01** | `Student` i `Pracownik` uczelni mogą przeglądać katalog sprzętu z filtrami (kategoria, dostępność, wyszukiwanie po nazwie lub kodzie). |
| **WF-02** | Użytkownik inicjuje wypożyczenie przez zeskanowanie kodu QR na egzemplarzu (lub ręczne wpisanie kodu) i wskazanie planowanej daty zwrotu (maks. 7 dni dla `STUDENT`, 14 dni dla `PRACOWNIK`). |
| **WF-03** | System blokuje równoczesne wypożyczenie tego samego egzemplarza sprzętu (0 podwójnych wypożyczeń). |
| **WF-04** | `Opiekun wypożyczalni` potwierdza fizyczne wydanie sprzętu (skan QR → `AKTYWNE`), przyjęcie zwrotu (skan QR → `ZWROCONE`) oraz może zmienić status rezerwacji/wypożyczenia (np. anulować) **z obowiązkowym podaniem powodu**. |
| **WF-05** | Użytkownik może anulować własne wypożyczenie w statusie `OCZEKUJE_NA_ODBIOR` przed fizycznym wydaniem; nieodebrana rezerwacja wygasa automatycznie po 24 godzinach. |
| **WF-06** | `Student` może mieć jednocześnie maksymalnie **3** wypożyczenia w statusach `OCZEKUJE_NA_ODBIOR`, `AKTYWNE` lub `PRZETERMINOWANE` (limit nie dotyczy roli `PRACOWNIK`). |
| **WF-07** | System codziennie wykrywa przeterminowane wypożyczenia (`AKTYWNE` → `PRZETERMINOWANE`) i automatycznie nalicza karę za zwłokę według aktualnej stawki dziennej. |
| **WF-08** | Użytkownik z nieopłaconą karą za zwłokę ma zablokowaną możliwość tworzenia nowych wypożyczeń do czasu jej uregulowania; nieopłacona lub opóźniona płatność **nie blokuje fizycznego zwrotu sprzętu**. |
| **WF-09** | Użytkownik opłaca naliczoną karę online przez zewnętrzną bramkę płatności z widocznym statusem (`OCZEKUJE`, `OPLACONA`, `NIEUDANA`). |
| **WF-10** | System wysyła powiadomienia e-mail (potwierdzenie rezerwacji/wydania/zwrotu, przypomnienie 24 h przed terminem, wezwanie do zapłaty kary, potwierdzenie wpłaty) w ciągu 60 s od zdarzenia. |
| **WF-11** | `Opiekun wypożyczalni` zarządza katalogiem (dodaje/edytuje modele i egzemplarze, generuje kody QR, oznacza egzemplarz jako `SERWIS`, awaryjnie rozlicza wpłatę w kasie). |
| **WF-12** | `Administrator` zarządza słownikami (kategorie, punkty odbioru), uprawnieniami ról, stawkami kar i limitami oraz przegląda alerty systemowe i historię zmian statusów (dziennik audytu). |
| **WF-13** | `Student` i `Pracownik` uczelni przeglądają listę własnych wypożyczeń wraz z aktualnym statusem, terminami odbioru/zwrotu i naliczonymi karami. |
| **WF-14** | `Opiekun wypożyczalni` przegląda listę wszystkich wypożyczeń z filtrami (zakres dat, status, użytkownik) i eksportuje ją do pliku **CSV**. |

---

### 1.4. Wymagania niefunkcjonalne (WN)
| ID | Wymaganie niefunkcjonalne |
|---|---|
| **WN-01** | Czas odpowiedzi katalogu oraz weryfikacji egzemplarza po skanie QR **< 1 s dla 95%** żądań (pozostałe widoki **< 2 s dla 95%** żądań). |
| **WN-02** | **0** rozbieżności między stanem fizycznym sprzętu a systemem po skanie kodu QR oraz **0** podwójnych wypożyczeń tego samego egzemplarza przy **20 równoczesnych żądaniach** w szczycie (początek semestru / sesja projektowa). |
| **WN-03** | Odpowiedź API przy inicjacji płatności **< 2 s** mimo opóźnień bramki (> 30 s); **0** utraconych wpłat i **0** podwójnych obciążeń; uzgodnienie statusu **≤ 15 min**; opóźniona lub nieudana płatność **nie blokuje fizycznego zwrotu sprzętu**. |
| **WN-04** | Dostępność systemu **99,5%** w godzinach pracy uczelni (7:00–20:00 w dni robocze). |
| **WN-05** | Logowanie wyłącznie przez uczelniane SSO (Microsoft Entra ID / OIDC), transmisja wyłącznie HTTPS (TLS 1.3), kontrola dostępu RBAC. |
| **WN-06** | Zgodność z RODO: hosting w UE na infrastrukturze uczelni, anonimizacja danych osobowych zakończonych i rozliczonych wypożyczeń po **12 miesiącach**. |
| **WN-07** | Responsywna aplikacja webowa (PWA) działająca w przeglądarce desktop i mobile z dostępem do aparatu (skaner QR) oraz ręcznym wpisem kodu. |
| **WN-08** | Zgodność interfejsu z **WCAG 2.2 na poziomie AA** (wymóg ustawy z 4 kwietnia 2019 r. o dostępności cyfrowej podmiotów publicznych). |
| **WN-09** | **Historia zmian statusu (audyt):** 100% zmian statusu obiektu `Wypozyczenie` oraz awaryjnych rozliczeń kar jest zapisywanych w historii z informacją: kto, kiedy, z jakiego statusu na jaki i z jakim powodem. |

---

### 1.5. Ograniczenia (OGR)
| ID | Rodzaj | Ograniczenie |
|---|---|---|
| **OGR-1** | Zespół i czas | Modelowy zespół wdrożeniowy 4 osoby, ok. 4 miesiące do pierwszego wdrożenia produkcyjnego (MVP). |
| **OGR-2** | Budżet | Maksymalnie **70 000 zł** na wytworzenie (wycena akademicka MVP: 66 000 zł) oraz maksymalnie **2 000 zł miesięcznie** na utrzymanie infrastruktury. |
| **OGR-3** | Infrastruktura i prawo | Hosting wyłącznie na infrastrukturze uczelni w Unii Europejskiej (przetwarzanie danych osobowych zgodnie z RODO). |
| **OGR-4** | Technologia | Wykorzystanie technologii, które zespół już zna: **Java 21 (Spring Boot)**, **TypeScript (React)**, **PostgreSQL 16**. |
| **OGR-5** | Bezpieczeństwo | Logowanie użytkowników wyłącznie przez uczelniane SSO (**Microsoft Entra ID / OIDC**). |
| **OGR-6** | System zewnętrzny | Zewnętrzna bramka płatności może odpowiadać z opóźnieniem > 30 s, nakłada limit zapytań (rate limit) i dostarcza potwierdzenia asynchronicznie przez webhooki HTTPS. |

---

### 1.6. Diagram przypadków użycia (UML)
Diagram w notacji Mermaid (`flowchart LR`): aktorzy i systemy zewnętrzne jako prostokąty, przypadki użycia jako owale, granica systemu jako `subgraph`, asocjacje bez grotu (`---`), a relacje `«include»` strzałką przerywaną.

```mermaid
flowchart LR
    U["👤 Student /<br/>Pracownik uczelni"]
    O["👤 Opiekun<br/>wypożyczalni"]
    A["👤 Administrator"]
    CZAS["⏱ Harmonogram<br/>«czas»"]

    subgraph SYS["Uczelniana Wypożyczalnia Sprzętu (UWS)"]
        UC0(["UC-00 Zaloguj się przez SSO (WN-05)"])
        UC1(["UC-01 Przeglądaj katalog i dostępność (WF-01)"])
        UC2(["UC-02 Wypożycz sprzęt przez kod QR (WF-02, WF-03)"])
        UC3(["UC-03 Przeglądaj własne wypożyczenia (WF-13)"])
        UC4(["UC-04 Anuluj własną rezerwację (WF-05)"])
        UC5(["UC-05 Opłać karę online (WF-09)"])
        UC6(["UC-06 Wydaj, przyjmij zwrot QR i zmień status (WF-04)"])
        UC7(["UC-07 Zarządzaj katalogiem i kodami QR (WF-11)"])
        UC8(["UC-08 Przeglądaj listę i eksportuj CSV (WF-14)"])
        UC9(["UC-09 Zarządzaj słownikami, karami i audytem (WF-12)"])
        UC10(["UC-10 Nalicz kary i wygaś nieodebrane (WF-05, WF-07)"])
        CHK(["Sprawdź limit i zaległe kary (WF-06, WF-08)"])
        POW(["Wyślij powiadomienie e-mail (WF-10)"])
    end

    SSO["🖥 Microsoft Entra ID<br/>«system»"]
    PAY["🖥 Bramka płatności online<br/>«system»"]
    SMTP["🖥 Serwer poczty SMTP<br/>«system»"]

    U --- UC0
    U --- UC1
    U --- UC2
    U --- UC3
    U --- UC4
    U --- UC5

    O --- UC0
    O --- UC1
    O --- UC6
    O --- UC7
    O --- UC8

    A --- UC0
    A --- UC9

    CZAS --- UC10

    UC0 --- SSO
    UC5 --- PAY
    POW --- SMTP

    UC2 -.->|«include»| CHK
    UC2 -.->|«include»| POW
    UC5 -.->|«include»| POW
    UC6 -.->|«include»| POW
    UC10 -.->|«include»| POW
```

---

## 2. Architektura

### 2.1. Wymagania architektonicznie znaczące (ASR)
| ID | Wymaganie (ASR) | Dlaczego zmienia architekturę? (Kryterium) |
|---|---|---|
| **ASR-1** | **Spójność stanu fizycznego i w systemie (QR) oraz brak podwójnych wypożyczeń** (`WF-02`, `WF-03`, `WN-01`, `WN-02`) – wydanie i zwrot sprzętu odbywa się przez skanowanie kodu QR na egzemplarzu; system gwarantuje 0 rozbieżności stanu i 0 podwójnych wypożyczeń tego samego egzemplarza przy 20 równoczesnych żądaniach. | Stawia twardy próg spójności danych (transakcje ACID, częściowy indeks unikalny w PostgreSQL, obsługa aparatu/QR w interfejsie). |
| **ASR-2** | **Niezawodna obsługa płatności online bez blokowania zwrotu sprzętu** (`WF-08`, `WF-09`, `WN-03`, `OGR-6`) – integracja z zewnętrzną bramką płatności odporna na opóźnienia odpowiedzi (> 30 s) i czasową niedostępność bramki, przy zachowaniu możliwości natychmiastowego zwrotu sprzętu. | Wymusza izolację integracji zewnętrznej (adapter, asynchroniczne webhooki HMAC, klucz idempotencji, cykliczne uzgadnianie statusów) oraz rozdzielenie cyklu życia zwrotu od cyklu życia płatności. |
| **ASR-3** | **Automatyczne naliczanie kar, powiadomienia, audyt zmian i bezpieczeństwo dostępu** (`WF-05`, `WF-07`, `WF-10`, `WN-05`, `WN-06`, `WN-09`) – cykliczne wykrywanie przeterminowanych wypożyczeń, niezawodna wysyłka powiadomień e-mail, pełna historia zmian statusów oraz logowanie wyłącznie przez uczelniane SSO (HTTPS, RODO). | Wymusza zadania w tle (scheduler), asynchroniczną kolejkę powiadomień (tabela outbox), rejestrowanie historii zmian w transakcji biznesowej oraz delegowane uwierzytelnianie OIDC. |

---

### 2.2. Scenariusze jakości i taktyki architektoniczne

| Element | QS-1: Równoczesne wypożyczenie tego samego egzemplarza (`ASR-1`) | QS-2: Opóźnienie lub chwilowa awaria bramki płatności (`ASR-2`) |
|---|---|---|
| **Źródło** | 20 studentów / pracowników uczelni | Zewnętrzna bramka płatności online |
| **Bodziec** | Równocześnie próbują zarezerwować skanem QR ten sam egzemplarz sprzętu | Odpowiada z opóźnieniem > 30 s lub nie dostarcza webhooka przez 15 minut podczas opłacania kary za zwłokę |
| **Środowisko** | Szczyt obciążenia (początek semestru / sesja projektowa), normalna praca systemu | Normalna praca systemu, degradacja systemu zewnętrznego |
| **Artefakt** | Moduł `Wypożyczenia` + Baza danych (`PostgreSQL 16`) | Moduł `Płatności` + `AdapterBramkiPlatnosci` |
| **Reakcja** | Dokładnie 1 operacja kończy się sukcesem (`201 Created`), pozostałe 19 zostają odrzucone z komunikatem „Sprzęt niedostępny” (`409 Conflict`) wraz z listą wolnych egzemplarzy; fizyczne wydanie i zwrot sprzętu działają bez zakłóceń | Płatność otrzymuje status `OCZEKUJE`, użytkownik dostaje natychmiastową informację zwrotną; zadanie w tle cyklicznie odpytuje bramkę i idempotentnie księguje ostateczny status; opóźniona płatność nie blokuje zwrotu sprzętu |
| **Miara** | **0** podwójnych wypożyczeń i **0** rozbieżności stanu QR; czas odpowiedzi **< 1 s dla 95%** żądań | **0** podwójnych obciążeń i **0** utraconych wpłat; odpowiedź API dla użytkownika **< 2 s**; uzgodnienie statusu w ciągu **≤ 15 min** od powrotu bramki |

#### Taktyki architektoniczne
| Scenariusz / ASR | Wybrane taktyki | Komentarz |
|---|---|---|
| **QS-1 (ASR-1)** | Transakcje ACID + częściowy indeks unikalny w bazie danych (`PostgreSQL 16`) | Baza pilnuje spójności stanu egzemplarza niezależnie od liczby replik aplikacji. |
| **QS-2 (ASR-2)** | Adapter na system zewnętrzny + asynchroniczne webhooki HMAC + klucz idempotencji + cykliczne uzgadnianie statusu (polling / reconciliation) | Aplikacja nie blokuje wątków w oczekiwaniu na bramkę, nie gubi płatności przy utracie webhooka i nie blokuje zwrotów. |
| **ASR-3** | Delegowane uwierzytelnianie (SSO/OIDC), tabela `outbox_wiadomosc` dla e-maili, zadania cykliczne (scheduler), tabela `historia_wypozyczenia` | Separuje wysyłkę poczty od transakcji biznesowych, gwarantuje pełny audyt i spójność z katalogiem użytkowników uczelni. |

---

### 2.3. Dekompozycja systemu (C4)

#### Poziom 1: Kontekst systemu
```mermaid
flowchart TB
    student["👤 Student / Pracownik uczelni<br/><i>[Osoba]</i><br/>Przegląda katalog, skanuje QR,<br/>wypożycza sprzęt i opłaca kary"]
    opiekun["👤 Opiekun wypożyczalni<br/><i>[Osoba]</i><br/>Wydaje i przyjmuje sprzęt (QR),<br/>zarządza katalogiem i raportami CSV"]
    admin["👤 Administrator<br/><i>[Osoba]</i><br/>Konfiguruje słowniki i stawki kar,<br/>przegląda alerty i audyt"]

    uws["Uczelniana Wypożyczalnia Sprzętu (UWS)<br/><i>[System]</i><br/>Zarządza katalogiem, wypożyczeniami QR,<br/>karami za zwłokę, płatnościami i audytem"]

    sso["Microsoft Entra ID<br/><i>[System zewnętrzny]</i><br/>Uczelniane SSO"]
    pay["Bramka płatności online<br/><i>[System zewnętrzny]</i><br/>Obsługa płatności i kar"]
    smtp["Serwer poczty uczelni<br/><i>[System zewnętrzny]</i><br/>Wysyłka powiadomień e-mail"]

    student -- "Wypożycza sprzęt, skanuje QR, płaci<br/>[HTTPS]" --> uws
    opiekun -- "Potwierdza wydania/zwroty QR, zarządza sprzętem<br/>[HTTPS]" --> uws
    admin -- "Konfiguruje cenniki, przegląda alerty i audyt<br/>[HTTPS]" --> uws

    uws -- "Uwierzytelnia użytkowników<br/>[OIDC / HTTPS]" --> sso
    uws -- "Inicjuje płatność i sprawdza status<br/>[REST/JSON over HTTPS]" --> pay
    pay -- "Przesyła potwierdzenie płatności<br/>[Webhook / HTTPS]" --> uws
    uws -- "Wysyła potwierdzenia i wezwania do zapłaty<br/>[SMTP / TLS]" --> smtp
```

#### Poziom 2: Kontenery
```mermaid
flowchart TB
    users["👤 Użytkownicy<br/>(Student, Pracownik, Opiekun wypożyczalni, Administrator)"]

    subgraph uws["Uczelniana Wypożyczalnia Sprzętu (Klaster uczelni, UE)"]
        web["Aplikacja webowa (PWA)<br/><i>[TypeScript, React]</i><br/>Udostępnia interfejs dla przeglądarek desktop i mobile, w tym skaner kodów QR przez aparat telefonu."]
        api["Aplikacja serwerowa<br/><i>[Java 21, Spring Boot]</i><br/>Realizuje logikę wypożyczeń, naliczania kar, audytu, zadań w tle (scheduler, outbox) oraz integracji zewnętrznych."]
        db[("Baza danych<br/><i>[PostgreSQL 16]</i><br/>Przechowuje dane o sprzęcie, wypożyczeniach, historii zmian, karach, płatnościach i tabeli outbox z gwarancją ACID.")]
    end

    sso["Microsoft Entra ID<br/><i>[SSO / OIDC]</i>"]
    pay["Bramka płatności<br/><i>[REST / Webhook]</i>"]
    smtp["Serwer SMTP uczelni<br/><i>[SMTP / TLS]</i>"]

    users -- "HTTPS" --> web
    web -- "REST / JSON (HTTPS)" --> api
    api -- "SQL / JDBC (TLS)" --> db
    api -- "OIDC / HTTPS" --> sso
    api -- "HTTPS (REST + Webhook)" --> pay
    api -- "SMTP / TLS" --> smtp
```

#### Poziom 3: Komponenty (Aplikacja serwerowa)
Kontener `Aplikacja serwerowa` podzielony jest na warstwę wejściową `API REST` oraz **5 acyklicznych modułów dziedzinowych** zgodnych z `ADR-0001`: `Użytkownicy`, `Katalog`, `Wypożyczenia`, `Płatności`, `Powiadomienia`. Każda tabela w bazie ma dokładnie jednego moduł-właściciela, a systemy zewnętrzne obsługują dedykowane adaptery wewnątrz właściwych modułów.

```mermaid
flowchart TB
    web["Aplikacja webowa (PWA)<br/><i>[TypeScript, React]</i>"]

    subgraph app["Aplikacja serwerowa [Java 21, Spring Boot]"]
        api["API REST<br/><i>[Komponent]</i><br/>Uwierzytelnianie, walidacja DTO,<br/>mapowanie błędów na 4xx"]
        users["Użytkownicy<br/><i>[Moduł]</i><br/>Profile, role, OIDC<br/><i>właściciel: uzytkownik</i>"]
        cat["Katalog<br/><i>[Moduł]</i><br/>Sprzęt, egzemplarze, kody QR<br/><i>właściciel: sprzet, egzemplarz</i>"]
        loans["Wypożyczenia<br/><i>[Moduł]</i><br/>Cykl życia wypożyczeń, reguły, audyt, CSV<br/><i>właściciel: wypozyczenie, historia_wypozyczenia</i>"]
        paymod["Płatności<br/><i>[Moduł]</i><br/>Kary, płatności, webhooki, reconciliation<br/><i>właściciel: kara, platnosc, konfiguracja_kar</i>"]
        notif["Powiadomienia<br/><i>[Moduł]</i><br/>Szablony, outbox + Adapter SMTP<br/><i>właściciel: outbox_wiadomosc</i>"]
    end

    db[("PostgreSQL 16<br/><i>[Baza danych]</i>")]
    sso["Microsoft Entra ID<br/><i>[SSO / OIDC]</i>"]
    pay["Bramka płatności<br/><i>[REST / Webhook]</i>"]
    smtp["Serwer SMTP uczelni<br/><i>[SMTP / TLS]</i>"]

    web -- "REST / JSON" --> api
    api --> users
    api --> cat
    api --> loans
    api --> paymod

    loans --> users
    loans --> cat
    loans --> paymod
    loans --> notif
    paymod --> users
    paymod --> notif

    users -- "SQL" --> db
    cat -- "SQL" --> db
    loans -- "SQL (ACID)" --> db
    paymod -- "SQL (ACID)" --> db
    notif -- "SQL" --> db

    users -- "OIDC" --> sso
    paymod -- "REST / Webhook" --> pay
    notif -- "SMTP / TLS" --> smtp
```

##### Przejście scenariuszy jakości przez C4 Poziom 3
* **QS-1 (20 równoczesnych prób wypożyczenia tego samego egzemplarza QR):**
  1. `Aplikacja webowa (PWA)` → `API REST`: 20 równoległych żądań `POST /api/wypozyczenia` z tym samym `kodQr`.
  2. `API REST` → `Wypożyczenia`: wywołanie publicznego `WypozyczeniaApi.utworzWypozyczenie(...)`.
  3. `Wypożyczenia` → `Katalog` i `Płatności`: weryfikacja istnienia egzemplarza (status ≠ `SERWIS`), limitu 3 wypożyczeń (`WF-06`) oraz braku nieopłaconych kar (`WF-08`).
  4. `Wypożyczenia` → `PostgreSQL 16`: zapis w transakcji ACID. **Częściowy indeks unikalny** w bazie (`uq_aktywne_wypozyczenie_egzemplarza`) przepuszcza dokładnie **1** zapis, a dla pozostałych 19 zwraca naruszenie unikalności (`23505`).
  5. Dla zwycięskiego żądania `Wypożyczenia` → `Katalog` ustawia status egzemplarza na `ZAREZERWOWANY`, zapisuje wpis w `historia_wypozyczenia` (`WN-09`) oraz zleca modułowi `Powiadomienia` zapis do `outbox_wiadomosc` w tej samej transakcji.
  6. `API REST` zwraca `1 × 201 Created` oraz `19 × 409 Conflict` z listą alternatywnych wolnych egzemplarzy. ✔ **Miara spełniona: 0 podwójnych wypożyczeń.**
* **QS-2 (Opóźnienie bramki płatności > 30 s lub utrata webhooka przez 15 min):**
  1. `Aplikacja webowa (PWA)` → `API REST` → `Płatności`: `POST /api/platnosci` tworzy rekord w `platnosc` ze statusem `OCZEKUJE` i unikalnym `klucz_idempotencji`.
  2. `AdapterBramkiPlatnosci` inicjuje sesję z krótkim timeoutem (1,5 s) i zwraca link przekierowania lub natychmiast informuje o statusie `OCZEKUJE` (odpowiedź API < 2 s).
  3. Jeśli webhook nie dotrze, zadanie cykliczne w `Płatności` co 5 min odpytuje API bramki o płatności w statusie `OCZEKUJE` starsze niż 2 min i idempotentnie domyka stan (`OPLACONA` / `NIEUDANA`), odblokowując konto studenta i zlecając modułowi `Powiadomienia` wpis potwierdzenia do `outbox_wiadomosc`. ✔ **Miara spełniona: 0 utraconych wpłat, uzgodnienie ≤ 15 min.**

#### Śledzenie (`ASR` → elementy architektury)
| Motor / Ograniczenie | Element architektury, na który wpłynął |
|---|---|
| **ASR-1** (QR + brak podwójnych wypożyczeń) | `Aplikacja webowa (PWA)` ze skanerem QR + moduły `Katalog` i `Wypożyczenia` + `PostgreSQL 16` z transakcjami ACID i częściowym indeksem unikalnym. |
| **ASR-2** (Płatności online, opóźnienia bramki, zwrot niezależny od kary) | Moduł `Płatności` z `AdapterBramkiPlatnosci`, obsługa webhooków HMAC, zapis statusu `OCZEKUJE` w `PostgreSQL 16`, zadanie cykliczne reconciliation oraz rozdzielenie zwrotu (`Wypożyczenia`) od płatności (`Płatności`). |
| **ASR-3** (Kary za zwłokę, e-maile, audyt, SSO) | Zadania cykliczne w `Wypożyczenia` i `Płatności`, moduł `Powiadomienia` z tabelą `outbox_wiadomosc`, tabela `historia_wypozyczenia` w `Wypożyczenia` oraz moduł `Użytkownicy` z integracją OIDC (`Microsoft Entra ID`). |
| **OGR-1, OGR-2, OGR-3, OGR-4** | Wybór modularnego monolitu w `Java 21 / Spring Boot + React + PostgreSQL 16` hostowanego na klastrze uczelni (UE) zamiast kosztownych mikroserwisów lub chmury publicznej. |

---

### 2.4. Rejestr decyzji architektonicznych (ADR)

#### ADR-0001: Zastosuj styl modularnego monolitu z jedną bazą PostgreSQL
* **Status:** przyjęta
* **Powiązane wymagania:** `QS-1`, `QS-2`, `OGR-1`, `OGR-2`, `OGR-3`, `OGR-4`

##### Kontekst
Modelowy zespół wdrożeniowy 4 osób ma 4 miesiące na zbudowanie systemu wypożyczalni sprzętu działającego na infrastrukturze uczelni w budżecie do 70 000 zł na wytworzenie i do 2 000 zł/mies. na utrzymanie. System wymaga silnej spójności danych (stan egzemplarza QR, powiązane wypożyczenia, historia zmian, naliczane kary i płatności) oraz łatwego utrzymania po wdrożeniu.

##### Alternatywy
| Kryterium | Monolit warstwowy | Modularny monolit | Mikroserwisy | Serverless |
|---|---|---|---|---|
| **QS-1** (spójność wypożyczeń) | ✔ jedna transakcja | ✔ jedna transakcja | ⚠ transakcje rozproszone | ⚠ zależy od bazy, zimny start |
| **OGR-1** (4 osoby, 4 mies.) | ✔ niski narzut | ✔ niski narzut | ✘ wysoki koszt operacyjny | ⚠ nowa technologia dla zespołu |
| **OGR-2** (budżet ≤ 2 000 zł/mies.) | ✔ 1 aplikacja + 1 baza | ✔ 1 aplikacja + 1 baza | ✘ wiele kontenerów i brokerów | ⚠ zmienne koszty chmury |
| **OGR-3** (hosting na klastrze uczelni UE) | ✔ pełna kontrola | ✔ pełna kontrola | ✔ możliwe, ale złożone | ✘ wymaga chmury publicznej |
| **Utrzymywalność po 2 latach** | ⚠ ryzyko „kuli błota” | ✔ wyraźne granice modułów | ✔ niezależne wdrożenia | ⚠ rozproszona logika |

*Legenda: ✔ spełnia · ⚠ spełnia z kosztem/ryzykiem · ✘ nie spełnia (twarde ograniczenie odrzuca opcję).*

##### Decyzja
Wybieramy **modularny monolit** w Java 21 (Spring Boot) z podziałem na 5 modułów dziedzinowych (**`Użytkownicy`**, **`Katalog`**, **`Wypożyczenia`**, **`Płatności`**, **`Powiadomienia`**) oraz jedną relacyjną bazę danych **PostgreSQL 16**. Zapewnia to silną spójność transakcyjną (`QS-1`), mieści się w budżecie (`OGR-2`) i harmonogramie (`OGR-1`), wykorzystuje znany stack (`OGR-4`) i działa na klastrze uczelni (`OGR-3`).

##### Konsekwencje
* ✔ **Zyski:** Proste wdrożenie (jeden pipeline CI/CD), brak kosztów sieciowych między modułami, natywne transakcje ACID między wypożyczeniem, historią zmian, karą a tabelą outbox.
* ⚠ **Koszty i ryzyka:** Cała aplikacja skaluje się jako całość; dyscypliny granic modułów trzeba pilnować testami architektury **ArchUnit**, aby projekt nie zdegradował się do monolitu warstwowego.
* ↻ **Warunek powrotu do decyzji:** Wracamy do decyzji i rozważamy wydzielenie osobnych usług, gdy liczba aktywnych użytkowników przekroczy **15 000** (np. wdrożenie międzyuczelniane) lub moduł `Płatności` będzie wymagał niezależnego cyklu wydań i certyfikacji bezpieczeństwa.

---

#### ADR-0002: Obsługuj płatności asynchronicznie przez webhooki z idempotencją i okresowym uzgadnianiem statusów
* **Status:** przyjęta
* **Powiązane wymagania:** `ASR-2`, `QS-2`, `OGR-6`

##### Kontekst
Zewnętrzna bramka płatności może odpowiadać z dużym opóźnieniem (> 30 s) lub chwilowo nie dostarczyć powiadomienia (webhooka) o zmianie statusu wpłaty. Synchroniczne blokowanie żądania użytkownika prowadziłoby do przekroczenia limitu czasu (timeout), rozbieżności między stanem konta bankowego a systemem oraz ryzyka wielokrotnego obciążenia studenta.

##### Alternatywy
| Kryterium | Synchroniczne oczekiwanie na odpowiedź bramki | Tylko asynchroniczne webhooki | Webhooki + klucz idempotencji + okresowe uzgadnianie (polling) |
|---|---|---|---|
| **QS-2** (odpowiedź API < 2 s przy opóźnieniu bramki) | ✘ blokuje wątek do timeoutu | ✔ natychmiastowy status `OCZEKUJE` | ✔ natychmiastowy status `OCZEKUJE` |
| **QS-2** (0 utraconych płatności przy awarii webhooka) | ✘ timeout = nieznany stan | ✘ zgubiony webhook = zawieszona płatność | ✔ zadanie w tle odpytuje bramkę i domyka stan |
| **QS-2** (0 podwójnych obciążeń) | ⚠ użytkownik klika ponownie | ⚠ powtórzony webhook wymaga ochrony | ✔ wymuszony klucz idempotencji po stronie bazy i bramki |
| **Złożoność implementacji** | ✔ najprostsza | ✔ umiarkowana | ⚠ wymaga zadania cyklicznego (reconciliation) |

##### Decyzja
Wybieramy **model hybrydowy (webhooki + idempotencja + okresowe uzgadnianie statusów)**. Inicjacja płatności tworzy rekord w bazie ze statusem `OCZEKUJE` i unikalnym kluczem idempotencji, a następnie zwraca link do bramki. Potwierdzenie przychodzi asynchronicznie webhookiem (weryfikowanym podpisem kryptograficznym HMAC-SHA256). Dodatkowo co **5 minut** zadanie w tle (scheduler) odpytuje API bramki o wszystkie płatności pozostające w statusie `OCZEKUJE` dłużej niż 2 minuty i idempotentnie aktualizuje ich stan.

##### Konsekwencje
* ✔ **Zyski:** Interfejs użytkownika nie zawiesza się przy spowolnieniu bramki, a system samoczynnie naprawia skutki utraconych webhooków bez ręcznej interwencji `Opiekuna wypożyczalni`.
* ⚠ **Koszty i ryzyka:** Przejściowy stan `OCZEKUJE` musi być jasno zakomunikowany użytkownikowi w UI (Rozdział 3); konieczne jest monitorowanie liczby zaległych płatności i limitów zapytań (rate limit) API bramki.
* ↻ **Warunek powrotu do decyzji:** Wracamy do decyzji, jeśli liczba równoczesnych nieuzgodnionych płatności przekroczy **1 000 na minutę** (wtedy zastąpimy prosty scheduler dedykowaną kolejką komunikatów, np. RabbitMQ).

---

### 2.5. Weryfikacja architektury (test zmiany „Co jeśli…”)
W ramach weryfikacji odporności architektury na zmiany (zgodnie z kartami testowymi z zajęć) przeanalizowano scenariusz **K3 – Nowy klient** (*inny zespół buduje natywną aplikację mobilną i chce korzystać z naszego API*) oraz **K2 – Awaria** (*bramka płatności nie działa przez 2 dni*):

| Pytanie weryfikacyjne | K3: Nowy klient mobilny | K2: Awaria bramki płatności przez 2 dni |
|---|---|---|
| **Czy zmiana dotyka ASR, czy jednego modułu?** | Nie zmienia żadnego ASR – zmiana dotyczy wyłącznie konfiguracji OIDC/CORS w warstwie `API REST`. | Dotyka **ASR-2 / QS-2**, ale jest już zaadresowana przez izolację w module `Płatności`. |
| **Które elementy architektury się zmieniają?** | Żaden moduł dziedzinowy ani baza nie ulega zmianie; dodajemy klienta mobilnego w Microsoft Entra ID i wykorzystujemy istniejące kontrakty `REST / JSON`. | Wypożyczanie i zwroty QR działają bez przerw (nieopłacona/opóźniona kara nie blokuje zwrotu); opłacanie kar przechodzi w tryb `OCZEKUJE` lub ręczne rozliczenie przez `Opiekuna wypożyczalni` w panelu awaryjnym po wpłacie w kasie uczelni. |
| **Czy ADR-0001 nadal obowiązuje?** | **Tak** – modularny monolit z jawnym REST API naturalnie obsługuje wielu klientów (PWA + mobile). | **Tak** – nadal obowiązuje również `ADR-0002` (zadanie reconciliation domknie płatności po powrocie bramki). |

* **Zidentyfikowane ryzyko architektoniczne:** przy 2-dniowej awarii bramki płatności studenci z naliczoną karą nie mogliby jej opłacić online i mieliby zablokowane nowe wypożyczenia (`WF-08`). **Mitygacja:** w panelu `Opiekuna wypożyczalni` udostępniono funkcję awaryjnego oznaczenia kary jako uregulowanej w kasie uczelni z obowiązkowym zapisem powodu w historii (`WN-09`).

---

## 3. Interfejs użytkownika

### 3.1. Kluczowy przypadek użycia
* **Aktor i cel:** `Student` (lub `Pracownik` uczelni) skanuje kod QR na egzemplarzu sprzętu w aplikacji webowej (PWA), aby zarezerwować i wypożyczyć sprzęt bez ryzyka konfliktu z innymi osobami, śledzi jego status, a w razie przekroczenia terminu zwrotu opłaca naliczoną karę online.
* **Główny obiekt dziedziny:** `Wypozyczenie` (powiązany z obiektami `Egzemplarz`, `Uzytkownik`, `Kara` oraz `Platnosc`).
* **Realizowane wymagania:** `WF-02`, `WF-03`, `WF-04`, `WF-05`, `WF-06`, `WF-07`, `WF-08`, `WF-09`, `WF-10`, `WF-13`, `WN-01`, `WN-02`, `WN-03`, `WN-07`, `WN-08`, `WN-09`.

---

### 3.2. Model dziedziny (diagram klas)
Model przedstawia 6 klas dziedziny niezależnie od technologii (bez kluczy technicznych, kontrolerów ani repozytoriów) oraz 4 enumeracje spójne z modelem danych w Rozdziale 4. Operacje w klasach `Wypozyczenie` i `Platnosc` odpowiadają dokładnie przejściom z maszyny stanów w sekcji 3.3.

```mermaid
classDiagram
    class Uzytkownik {
        +imieNazwisko: String
        +email: String
        +rola: RolaUzytkownika
        +czyWLimicieWypozyczen() Boolean
    }

    class Sprzet {
        +nazwa: String
        +kategoria: String
        +opis: String
        +punktOdbioru: String
    }

    class Egzemplarz {
        +kodQr: String
        +numerSeryjny: String
        +status: StatusEgzemplarza
        +oznaczZarezerwowany()
        +oznaczWypozyczony()
        +oznaczDostepny()
        +przekazDoSerwisu()
    }

    class Wypozyczenie {
        +dataUtworzenia: DateTime
        +terminOdbioru: DateTime
        +planowanyTerminZwrotu: Date
        +dataWydania: DateTime
        +dataZwrotu: DateTime
        +status: StatusWypozyczenia
        +utworz()
        +potwierdzWydanie(String kodQr)
        +anuluj(String powod)
        +wygas()
        +oznaczPrzeterminowane()
        +potwierdzZwrot(String kodQr)
    }

    class Kara {
        +kwota: Decimal
        +dniZwloki: Integer
        +czyOplacona: Boolean
        +przeliczKwote(Decimal stawkaDzienna)
        +oznaczOplacona()
    }

    class Platnosc {
        +kwota: Decimal
        +kluczIdempotencji: String
        +dataUtworzenia: DateTime
        +status: StatusPlatnosci
        +rozpocznij()
        +potwierdz()
        +oznaczNieudana()
    }

    class RolaUzytkownika {
        <<enumeration>>
        STUDENT
        PRACOWNIK
        OPIEKUN_WYPOZYCZALNI
        ADMINISTRATOR
    }

    class StatusWypozyczenia {
        <<enumeration>>
        OCZEKUJE_NA_ODBIOR
        AKTYWNE
        PRZETERMINOWANE
        ZWROCONE
        ANULOWANE
    }

    class StatusEgzemplarza {
        <<enumeration>>
        DOSTEPNY
        ZAREZERWOWANY
        WYPOZYCZONY
        SERWIS
    }

    class StatusPlatnosci {
        <<enumeration>>
        OCZEKUJE
        OPLACONA
        NIEUDANA
    }

    Sprzet "1" -- "1..*" Egzemplarz : posiada
    Uzytkownik "1" -- "0..*" Wypozyczenie : składa
    Egzemplarz "1" -- "0..*" Wypozyczenie : dotyczy
    Wypozyczenie "1" -- "0..1" Kara : generuje
    Kara "1" -- "0..*" Platnosc : regulowana przez

    Uzytkownik ..> RolaUzytkownika
    Wypozyczenie ..> StatusWypozyczenia
    Egzemplarz ..> StatusEgzemplarza
    Platnosc ..> StatusPlatnosci
```

---

### 3.3. Maszyna stanów głównego obiektu

#### Maszyna stanów obiektu `Wypozyczenie`
Każde przejście posiada zdarzenie oraz warunek w nawiasie kwadratowym. Stany końcowe to `ZWROCONE` i `ANULOWANE` – każdy pozostały stan posiada co najmniej jedno wyjście.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> OCZEKUJE_NA_ODBIOR : utworz [egzemplarz DOSTEPNY, brak kar, w limicie]
    OCZEKUJE_NA_ODBIOR --> AKTYWNE : potwierdzWydanie [skan QR opiekuna, czas <= 24 h]
    OCZEKUJE_NA_ODBIOR --> ANULOWANE : anuluj [przed wydaniem, z podaniem powodu]
    OCZEKUJE_NA_ODBIOR --> ANULOWANE : wygas [minęło > 24 h bez odbioru]
    AKTYWNE --> ZWROCONE : potwierdzZwrot [skan QR opiekuna, w terminie]
    AKTYWNE --> PRZETERMINOWANE : oznaczPrzeterminowane [data > planowanyTerminZwrotu]
    PRZETERMINOWANE --> ZWROCONE : potwierdzZwrot [skan QR opiekuna, kara nie blokuje zwrotu]
    ZWROCONE --> [*]
    ANULOWANE --> [*]
```

#### Maszyna stanów obiektu `Platnosc` (realizacja `ADR-0002`)
Zgodnie z konsekwencją zapisaną w **`ADR-0002`**, przejściowy stan `OCZEKUJE` ma bezpośrednie odwzorowanie w interfejsie użytkownika, aby zapobiec ponownemu klikaniu płatności podczas opóźnień bramki.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> OCZEKUJE : rozpocznij [utworzenie z kluczem idempotencji]
    OCZEKUJE --> OPLACONA : potwierdz [webhook lub reconciliation = OK]
    OCZEKUJE --> NIEUDANA : oznaczNieudana [webhook lub reconciliation = BŁĄD/WYGAŚNIĘCIE]
    OPLACONA --> [*]
    NIEUDANA --> [*]
```

#### Tabela mapowania: stan → ekran i dostępne akcje
| Obiekt / Stan | Co widzi Student / Pracownik uczelni | Dostępne akcje (przyciski) | Akcje Opiekuna wypożyczalni |
|---|---|---|---|
| `Wypozyczenie`: **OCZEKUJE_NA_ODBIOR** | Etykieta „OCZEKUJE NA ODBIÓR”, kod QR/odbioru, punkt odbioru i czas pozostały z 24 h | **Pokaż kod odbioru**, **Anuluj rezerwację** | **Potwierdź wydanie (skan QR)**, **Anuluj (z powodem)** |
| `Wypozyczenie`: **AKTYWNE** | Etykieta „AKTYWNE”, data zwrotu i przypomnienie o punkcie zwrotu | Brak anulowania (wyjaśnienie tekstowe: „Sprzęt wydany fizycznie – zwrot w punkcie”) | **Potwierdź zwrot (skan QR)** |
| `Wypozyczenie`: **PRZETERMINOWANE** | Alert „⚠ PRZETERMINOWANE (X dni)”, aktualna kwota kary i komunikat o blokadzie nowych wypożyczeń | **Opłać karę online** (aktywny, gdy brak płatności w statusie `OCZEKUJE`; zablokowany z opisem, gdy płatność w toku) | **Potwierdź zwrot (skan QR)** (niezależnie od płatności), awaryjne rozliczenie kary (z powodem) |
| `Wypozyczenie`: **ZWROCONE** | Etykieta „ZWRÓCONE”, data zwrotu; jeśli kara nieopłacona – kwota do uregulowania | **Wypożycz ponownie** (lub **Opłać karę online**, jeśli pozostała kara) | Podgląd historii zmian i eksport CSV |
| `Wypozyczenie`: **ANULOWANE** | Etykieta „ANULOWANE” z powodem (anulowanie własne / przez obsługę / przekroczono 24 h) | **Wypożycz ponownie** | Podgląd historii zmian |
| `Platnosc`: **OCZEKUJE** | Baner ostrzegawczy „⏳ Płatność w trakcie weryfikacji – nie płać ponownie” | **Odśwież status** (przycisk ponownej płatności nieaktywny) | Podgląd statusu |
| `Platnosc`: **OPLACONA** | Komunikat „✓ Kara opłacona – konto odblokowane” | **Pobierz potwierdzenie**, powrót do katalogu | Podgląd historii wpłat |
| `Platnosc`: **NIEUDANA** | Alert „⚠ Płatność nie powiodła się” + powód | **Spróbuj zapłacić ponownie** (nowy klucz idempotencji) | Podgląd statusu |

---

### 3.4. Diagram sekwencji kluczowego przypadku użycia

#### Przepływ 1: Wypożyczenie egzemplarza po skanie QR (z gałęziami błędów 400, 404/422, 409)
Uczestnicy odpowiadają elementom z diagramów C4 (poziom 2 i 3). Każda operacja zapisu do bazy wykonywana jest wyłącznie przez moduł-właściciela danej tabeli (`ADR-0001`), a każda gałąź `alt` ma swój stan lub komunikat na makietach i w tabeli mapowania.

```mermaid
sequenceDiagram
    autonumber
    actor S as Student
    participant W as Aplikacja webowa (PWA)
    participant API as API REST
    participant L as Wypożyczenia
    participant K as Katalog
    participant P as Płatności
    participant N as Powiadomienia
    participant DB as PostgreSQL 16

    S->>W: Skanuje kod QR (np. UWS-LAP-014)
    W->>API: GET /api/egzemplarze/qr/UWS-LAP-014
    API->>K: pobierzPoKodzieQr(kodQr)
    K->>DB: SELECT egzemplarz + sprzet
    DB-->>K: dane egzemplarza (DOSTEPNY)
    K-->>API: EgzemplarzDto
    API-->>W: 200 OK (dane sprzętu + status)
    W-->>S: Wyświetla kartę sprzętu, limit (1/3) i wybór daty zwrotu

    S->>W: Wybiera datę zwrotu i klika „Zarezerwuj do odbioru”
    W->>API: POST /api/wypozyczenia {kodQr, planowanyTerminZwrotu}
    API->>L: utworzWypozyczenie(uzytkownikId, rola, kodQr, data)
    L->>K: pobierzEgzemplarzDoWypozyczenia(kodQr)
    K->>DB: SELECT egzemplarz
    DB-->>K: rekord egzemplarza lub brak

    alt D1 Nie: Egzemplarz nie istnieje lub status = SERWIS
        K-->>L: Brak / Wyjątek EgzemplarzNiedostepny
        L-->>API: Wyjątek (404 / 422)
        API-->>W: 404 Not Found / 422 Unprocessable Entity
        W-->>S: Alert: „Nieznany kod QR lub sprzęt wyłączony w serwisie”
    else D1 Tak: Walidacja reguł (D2 termin, D3 kary, D4 limit)
        L->>L: Sprawdź termin zwrotu (D2: jutro..+7/+14 dni)
        L->>P: czyMaNieoplaconeKary(uzytkownikId)
        P->>DB: SELECT kara WHERE czy_oplacona = false
        DB-->>P: wynik
        P-->>L: false / true
        L->>DB: SELECT COUNT(*) FROM wypozyczenie (aktywne/oczekujące)
        DB-->>L: liczba aktywnych

        alt D2/D3/D4 Nie: Błędny termin (400), kara (422) lub limit 3 szt. (422)
            L-->>API: Wyjątek walidacji / RegulaZlamana
            API-->>W: 400 Bad Request / 422 Unprocessable Entity
            W-->>S: Alert: „Popraw datę zwrotu / opłać karę / limit 3 szt.”
        else D2..D4 Tak: Próba zapisu w transakcji ACID
            L->>DB: INSERT wypozyczenie (OCZEKUJE_NA_ODBIOR)
            alt D5 Nie: Konflikt równoczesnego wypożyczenia (QS-1 / indeks unikalny)
                DB-->>L: Błąd 23505 (naruszenie uq_aktywne_wypozyczenie_egzemplarza)
                L->>K: znajdzWolneEgzemplarzeModelu(sprzetId)
                K-->>L: lista innych wolnych egzemplarzy
                L-->>API: Wyjątek KonfliktEgzemplarza + alternatywy
                API-->>W: 409 Conflict {komunikat, alternatywneEgzemplarze}
                W-->>S: Ekran błędu 409: „Sprzęt niedostępny” + wolne egzemplarze
            else D5 Tak: Zapis udany (happy path)
                L->>K: oznaczZarezerwowany(egzemplarzId)
                K->>DB: UPDATE egzemplarz SET status = 'ZAREZERWOWANY'
                L->>DB: INSERT historia_wypozyczenia (WN-09)
                L->>N: dodajDoOutbox(POTWIERDZENIE_REZERWACJI)
                N->>DB: INSERT outbox_wiadomosc (w tej samej transakcji)
                DB-->>L: COMMIT OK
                L-->>API: WypozyczenieDto (OCZEKUJE_NA_ODBIOR)
                API-->>W: 201 Created
                W-->>S: Komunikat: „Zarezerwowano. Odbierz sprzęt w punkcie B-104 w ciągu 24 h”
            end
        end
    end
```

#### Przepływ 2: Opłacenie kary online przy opóźnieniu bramki (`QS-2` / `ADR-0002`)
```mermaid
sequenceDiagram
    autonumber
    actor S as Student
    participant W as Aplikacja webowa (PWA)
    participant API as API REST
    participant P as Płatności
    participant N as Powiadomienia
    participant DB as PostgreSQL 16
    participant GW as Bramka płatności

    S->>W: Klika „Opłać karę online”
    W->>API: POST /api/platnosci {karaId}
    API->>P: rozpocznijPlatnosc(uzytkownikId, karaId)
    P->>DB: INSERT platnosc (status=OCZEKUJE, klucz_idempotencji)
    P->>GW: POST /sessions (timeout 1,5 s, Idempotency-Key)

    alt Bramka odpowiada w czasie < 1,5 s
        GW-->>P: 200 OK {redirectUrl}
        P-->>API: PlatnoscDto (OCZEKUJE, redirectUrl)
        API-->>W: 201 Created
        W-->>S: Przekierowanie do bramki i powrót z komunikatem statusu OCZEKUJE
    else Bramka opóźniona (> 1,5 s) lub chwilowo niedostępna (QS-2)
        GW--xP: Timeout / 503
        P-->>API: PlatnoscDto (OCZEKUJE, weryfikacja w tle)
        API-->>W: 202 Accepted
        W-->>S: Baner: „Płatność weryfikowana (OCZEKUJE) – nie płać ponownie”
    end

    Note over P,GW: Domknięcie asynchroniczne: Webhook (HMAC) lub Scheduler co 5 min
    GW->>API: POST /api/webhook/platnosci (podpis HMAC, status=PAID)
    API->>P: obsluzWebhook(payload, podpis)
    P->>DB: UPDATE platnosc=OPLACONA, kara.czy_oplacona=true
    P->>N: dodajDoOutbox(POTWIERDZENIE_WPLATY)
    N->>DB: INSERT outbox_wiadomosc (w tej samej transakcji)
```

#### Mapowanie odpowiedzi API na komunikaty dla użytkownika
| Sytuacja | Kod HTTP | Co widzi użytkownik (komunikat + akcja naprawcza) |
|---|---|---|
| Rezerwacja/wypożyczenie udane | `201 Created` | „✓ Zarezerwowano egzemplarz. Odbierz sprzęt w punkcie B-104 w ciągu 24 h. Potwierdzenie wysłaliśmy e-mailem.” |
| Egzemplarz zajęty przez inną osobę (`QS-1`) | `409 Conflict` | „⚠ Sprzęt jest już niedostępny – został właśnie zarezerwowany przez inną osobę.” + lista wolnych egzemplarzy tego modelu z przyciskiem „Wybierz” |
| Nieznany kod QR lub status `SERWIS` | `404` / `422` | „⚠ Nieznany kod QR lub egzemplarz znajduje się w serwisie.” + powrót do katalogu |
| Limit 3 wypożyczeń (`WF-06`) | `422 Unprocessable Entity` | „⚠ Osiągnąłeś limit 3 aktywnych wypożyczeń. Zwróć jeden ze sprzętów lub anuluj nieodebraną rezerwację.” + link do „Moje wypożyczenia” |
| Nieopłacona kara (`WF-08`) | `422 Unprocessable Entity` | „⚠ Masz nieopłaconą karę za zwłokę (20,00 zł). Opłać ją, aby odblokować wypożyczanie.” + przycisk „Przejdź do płatności” |
| Niepoprawna data zwrotu | `400 Bad Request` | „⚠ Wybierz datę zwrotu od jutra do maksymalnie 7 dni od dziś (14 dni dla pracownika).” (pole pozostaje podświetlone z opisem) |
| Opóźnienie bramki płatności (`QS-2`) | `202 Accepted` | „⏳ Płatność jest w trakcie weryfikacji (OCZEKUJE). Nie opłacaj ponownie – system zaktualizuje status w ciągu 15 min.” + „Odśwież status” |
| Brak połączenia z siecią | brak odpowiedzi | „⚠ Brak połączenia z serwerem. Wybrana data i kod QR zostały zachowane.” + przycisk „Spróbuj ponownie” |

---

### 3.5. Makiety ekranów (lo-fi)
Makiety przygotowano w wersji mobilnej (szerokość 375 px, brak przewijania w poziomie – `WN-07`, WCAG 1.4.10) jako niskopoziomowe szkice struktury ekranu bez ozdobników graficznych (obrazy PNG wyeksportowane ze źródeł wektorowych w `makiety/`).

#### Ekran 1: Skaner QR i formularz wypożyczenia (stan domyślny / zapobieganie błędom)
![Makieta Ekran 1: Skaner QR i formularz wypożyczenia](makiety/ekran-1-skaner-wypozyczenie.png)

* **Realizowane stany i akcje z tabeli (3.3):** inicjacja przejścia `[*] → OCZEKUJE_NA_ODBIOR` przez przycisk **„Zarezerwuj do odbioru (QR)”**; alternatywne pole ręcznego wpisania kodu QR dla urządzeń bez kamery oraz użytkowników klawiatury.
* **Heurystyki Nielsena:** *Zapobieganie błędom* (pasek limitu „1 / 3 aktywne wypożyczenia” i status kar widoczne **przed** kliknięciem), *Rozpoznawanie zamiast przypominania* (wyświetlona pełna nazwa modelu, punkt odbioru i stawka kary).

#### Ekran 2: Stan błędu `409 Conflict` – „Sprzęt jest już niedostępny” (`QS-1`)
![Makieta Ekran 2: Błąd 409 Sprzęt niedostępny](makiety/ekran-2-blad-409-zajety.png)

* **Realizowane stany i akcje:** obsługa gałęzi błędu `409 Conflict` z diagramu sekwencji (równoczesny skan QR tego samego egzemplarza).
* **Heurystyki Nielsena:** *Pomoc w rozpoznawaniu i naprawie błędów* (komunikat mówi, co się stało, i od razu podaje inne wolne egzemplarze tego samego modelu z przyciskiem **„Wybierz UWS-LAP-019”**, zachowując wybraną wcześniej datę zwrotu).

#### Ekran 3: Moje wypożyczenia, kara za zwłokę i status płatności `OCZEKUJE` (`ADR-0002`)
![Makieta Ekran 3: Moje wypożyczenia, kara i status płatności OCZEKUJE](makiety/ekran-3-moje-wypozyczenia-kara.png)

* **Realizowane stany i akcje z tabeli (3.3):** prezentacja kluczowych stanów obiektu `Wypozyczenie` (`PRZETERMINOWANE`, `OCZEKUJE_NA_ODBIOR`, `AKTYWNE`) oraz przejściowego stanu `Platnosc = OCZEKUJE`.
  * W stanie `OCZEKUJE_NA_ODBIOR` aktywne są przyciski **„Pokaż kod odbioru”** i **„Anuluj rezerwację”**.
  * W stanie `AKTYWNE` anulowanie jest ukryte z jasnym wyjaśnieniem tekstowym.
  * W stanie `PRZETERMINOWANE` przy trwającej płatności `OCZEKUJE` przycisk **„Opłać karę online”** jest zablokowany z opisem, a baner u góry udostępnia akcję **„Odśwież status”**.
* **Heurystyki Nielsena:** *Widoczność stanu systemu* (czytelne etykiety statusów z ikonami) oraz *Spójność i standardy* (stała dolna nawigacja 3-zakładkowa na wszystkich ekranach).

---

### 3.6. Dostępność cyfrowa (WCAG 2.2, poziom AA)
Każdy ekran makiety zweryfikowano według listy kontrolnej WCAG 2.2 AA (zgodność z ustawą z 4 kwietnia 2019 r. o dostępności cyfrowej podmiotów publicznych).

| # | Pytanie z listy kontrolnej | Kryterium WCAG 2.2 | Ekran 1 | Ekran 2 | Ekran 3 | Wprowadzone poprawki / uzasadnienie |
|---|---|---|---|---|---|---|
| 1 | Czy każde pole formularza ma widoczną etykietę (a nie tylko tekst zastępczy w polu)? | 3.3.2 Etykiety lub instrukcje | **Tak** | **Tak** | **Tak** | Na Ekranie 1 zrezygnowano z samych placeholderów (`#999999`) – nad polem kodu QR i daty zwrotu umieszczono stałe etykiety tekstowe z oznaczeniem wymagalności `*`. |
| 2 | Czy błąd jest opisany tekstem i ikoną, a nie tylko kolorem? Czy komunikat mówi, jak go naprawić? | 1.4.1, 3.3.1, 3.3.3 | **Tak** | **Tak** | **Tak** | Na Ekranie 2 błąd 409 ma ikonę `⚠`, ciemną czerwień `#C62828` i listę wolnych egzemplarzy do wyboru. Na Ekranie 3 statusy mają ikony (`⚠`, `⏳`, `●`) i jasny opis dalszego działania. |
| 3 | Czy tekst ma kontrast ≥ 4,5:1 (duży tekst i ramki pól ≥ 3:1)? | 1.4.3, 1.4.11 | **Tak** | **Tak** | **Tak** | Poprawiono domyślne ramki pól z `#CCCCCC` (1,61:1 – niespełniające) na `#767676` (4,54:1) oraz czerwień błędu z `#FF0000` (4,00:1) na `#C62828` (5,62:1). |
| 4 | Czy wszystko da się zrobić samą klawiaturą, w sensownej kolejności, z widocznym fokusem? | 2.1.1, 2.4.3, 2.4.7 | **Tak** | **Tak** | **Tak** | Z uwagi na brak możliwości użycia kamery klawiaturą dodano pole ręcznego wpisu kodu QR. Zdefiniowano wymaganą kolejność `Tab`: pasek górny → formularz/alert (góra-dół) → przycisk główny → dolna nawigacja; ramka fokusu `outline: 3px solid #1A365D`. |
| 5 | Czy przyciski i linki mają rozmiar ≥ 24 × 24 px (na telefonie zalecane ≥ 44 × 44 px)? | 2.5.8 Rozmiar celu | **Tak** | **Tak** | **Tak** | Pola tekstowe i główne przyciski zaprojektowano o wysokości **44–48 px** i pełnej szerokości na ekranie mobilnym (powiększono pierwotnie zbyt niskie przyciski w kartach). |
| 6 | Czy ekran działa na szerokości telefonu bez przewijania w poziomie? | 1.4.10 Dopasowanie | **Tak** | **Tak** | **Tak** | Wszystkie 3 makiety zaprojektowano w układzie jednokolumnowym dla szerokości **375 px** bez poziomych tabel. |

#### Weryfikacja kontrastu użytej palety (obliczenia wg wzoru WCAG 2.2)
| Zastosowanie | Para kolorów | Zmierzony kontrast | Tekst AA (≥ 4,5:1) | Element UI (≥ 3:1) |
|---|---|---|---|---|
| Tekst podstawowy | `#111111` na `#FFFFFF` | **18,88:1** | ✔ tak | ✔ tak |
| Tekst pomocniczy | `#595959` na `#FFFFFF` | **7,00:1** | ✔ tak | ✔ tak |
| Przycisk główny | `#FFFFFF` na `#1A365D` | **12,14:1** | ✔ tak | ✔ tak |
| Komunikat błędu (na białym / na tle alertu) | `#C62828` na `#FFFFFF` / `#FDECEA` | **5,62:1** / **4,92:1** | ✔ tak | ✔ tak |
| Ostrzeżenie / status `OCZEKUJE` | `#8A5300` na `#FFF8E1` | **5,96:1** | ✔ tak | ✔ tak |
| Status pozytywny (`DOSTĘPNY` / `AKTYWNE`) | `#1B5E20` na `#E8F5E9` | **7,00:1** | ✔ tak | ✔ tak |
| Ramki pól formularza | `#767676` na `#FFFFFF` | **4,54:1** | ✔ tak | ✔ tak |

---

### 3.7. Test makiety
Zgodnie z ustaleniami z zajęć formalny test makiety w parach z sąsiednim zespołem został pominięty. W ramach wewnętrznego przeglądu heurystycznego (heurystyki Nielsena) wykryto i naprawiono dwa problemy projektowe przed fazą implementacji:
1. **Brak alternatywy dla aparatu QR:** dodano pole ręcznego wpisania kodu egzemplarza (`UWS-LAP-014`), co rozwiązuje zarówno problem urządzeń bez kamery/odmowy uprawnień przeglądarki, jak i wymaganie dostępności klawiaturowej (WCAG 2.1.1).
2. **Ryzyko podwójnego kliknięcia „Opłać karę”:** na Ekranie 3 zablokowano przycisk ponownej płatności podczas trwania statusu `OCZEKUJE` i dodano wyraźny baner informacyjny wynikający z **`ADR-0002`**.

---

## 4. Implementacja

Rozdział opisuje decyzje implementacyjne, strukturę pakietów, rozmieszczenie reguł, model danych, schemat blokowy oraz strategię testów i integracji.

### 4.1. Stos technologiczny
Każdy kontener z diagramu C4 (poziom 2) ma dobraną technologię i wersję wynikającą wprost z wymagań, ograniczeń lub podjętych decyzji ADR.

| Kontener / element (C4) | Technologia i wersja | Dlaczego (powiązanie z WF, WN, OGR, ADR) |
|---|---|---|
| **Aplikacja webowa (PWA)** | **TypeScript 5.x, React 19, Vite 6**, biblioteka `html5-qrcode`, `vite-plugin-pwa` | Zespół zna TypeScript i React (**OGR-4**); działanie w przeglądarce desktop i mobile bez instalacji natywnej aplikacji (**WN-07**); natywny dostęp do aparatu telefonu dla skanera QR (**ASR-1, WF-02**). |
| **Aplikacja serwerowa** | **Java 21 LTS, Spring Boot 3.4** (Web, Security OAuth2/OIDC, Data JPA, Validation, Actuator), **Flyway**, **Maven** | Zespół zna Javę (**OGR-4**); lekkie wsparcie dla modularnego monolitu (**ADR-0001**), wbudowany `@Scheduled` dla kar, outbox i uzgadniania płatności (**ASR-2, ASR-3**); migracje schematu Flyway gwarantują powtarzalność bazy. |
| **Baza danych** | **PostgreSQL 16** | Zespół zna PostgreSQL (**OGR-4**); transakcje ACID, ograniczenia `CHECK` i **częściowe indeksy unikalne** gwarantujące 0 podwójnych wypożyczeń niezależnie od liczby replik (**QS-1, WN-02**); brak kosztów licencji (**OGR-2**). |
| **Uwierzytelnianie** | **Microsoft Entra ID (OIDC)** (produkcja) + profil `dev` z lokalną atrapą SSO | Wymóg logowania wyłącznie przez SSO uczelni (**OGR-5, WN-05**). Profil `dev` (przełącznik ról: `Student` / `Pracownik` / `Opiekun wypożyczalni` / `Administrator`) pozwala uruchomić i przetestować pełną aplikację lokalnie bez produkcyjnych kluczy uczelni. |
| **Środowisko uruchomieniowe i lokalne atrapy** | **Docker + Docker Compose**, **Mailpit** (lokalny SMTP w `dev`), wbudowany symulator bramki płatności (w `dev`) | Powtarzalne wdrożenie na klastrze uczelni w UE (**OGR-3**) w niskim budżecie (**OGR-2**) oraz możliwość lokalnego uruchomienia całego systemu jedną komendą (wraz z symulacją opóźnienia bramki z **QS-2**). |

---

### 4.2. Struktura implementacji (pakiety modułów)
5 modułów z diagramu **C4 poziom 3** (`Użytkownicy`, `Katalog`, `Wypożyczenia`, `Płatności`, `Powiadomienia`) odwzorowano 1:1 na pakiety kodu w aplikacji serwerowej (`uws-backend`). Każdy moduł udostępnia na zewnątrz **wyłącznie publiczny interfejs (`*Api`), niemutowalne DTO oraz wyjątki domenowe**. Encje JPA, repozytoria, reguły biznesowe, zadania cykliczne i adaptery systemów zewnętrznych znajdują się w pakiecie `wewnetrzne/`.

#### Struktura backendu (`uws-backend`, Java 21 / Spring Boot)
```text
pl/uws/
├── UwsAplikacja.java
├── api/                                       # Warstwa REST, mapowanie błędów (400/404/409/422), OpenAPI
│   ├── KatalogKontroler.java
│   ├── WypozyczeniaKontroler.java
│   ├── PlatnosciKontroler.java
│   ├── AdminKontroler.java
│   └── GlobalnyObslugiwaczBledow.java
├── uzytkownicy/                               # Moduł Użytkownicy (właściciel: uzytkownik)
│   ├── UzytkownicyApi.java                    # Publiczny interfejs (rola, limit, dane użytkownika)
│   ├── UzytkownikDto.java
│   └── wewnetrzne/
│       ├── Uzytkownik.java
│       ├── RolaUzytkownika.java               # STUDENT, PRACOWNIK, OPIEKUN_WYPOZYCZALNI, ADMINISTRATOR
│       ├── UzytkownikRepozytorium.java
│       ├── AdapterOidc.java                   # Integracja z Microsoft Entra ID (prod)
│       └── LokalnyFiltrDevAuth.java           # Atrapa SSO (tylko profil dev)
├── katalog/                                   # Moduł Katalog (właściciel: sprzet, egzemplarz)
│   ├── KatalogApi.java                        # Publiczny interfejs (odczyt QR, wolne egzemplarze, zmiana stanu)
│   ├── EgzemplarzDto.java
│   └── wewnetrzne/
│       ├── Sprzet.java
│       ├── Egzemplarz.java
│       ├── StatusEgzemplarza.java
│       ├── SprzetRepozytorium.java
│       └── EgzemplarzRepozytorium.java
├── wypozyczenia/                              # Moduł Wypożyczenia (właściciel: wypozyczenie, historia_wypozyczenia)
│   ├── WypozyczeniaApi.java                   # Publiczny interfejs (utworz, wydaj, zwroc, anuluj, raport CSV)
│   ├── WypozyczenieDto.java
│   ├── KonfliktEgzemplarzaWyjatek.java        # Mapowany na 409 Conflict
│   └── wewnetrzne/
│       ├── Wypozyczenie.java
│       ├── StatusWypozyczenia.java
│       ├── HistoriaWypozyczenia.java
│       ├── RegulyWypozyczen.java              # Walidacja WF-02, WF-05, WF-06, WF-08
│       ├── WygasanieRezerwacjiZadanie.java    # Scheduler co 15 min (WF-05: 24 h)
│       ├── WykrywaniePrzeterminowanZadanie.java # Scheduler 01:00 (WF-07)
│       ├── WypozyczenieRepozytorium.java
│       └── HistoriaWypozyczeniaRepozytorium.java
├── platnosci/                                 # Moduł Płatności (właściciel: kara, platnosc, konfiguracja_kar)
│   ├── PlatnosciApi.java                      # Publiczny interfejs (kary, płatność, webhook)
│   ├── KaraDto.java
│   ├── PlatnoscDto.java
│   └── wewnetrzne/
│       ├── Kara.java
│       ├── Platnosc.java
│       ├── StatusPlatnosci.java
│       ├── KonfiguracjaKar.java
│       ├── AdapterBramkiPlatnosci.java        # REST + weryfikacja podpisu HMAC (prod/dev)
│       ├── UzgadnianiePlatnosciZadanie.java   # Scheduler co 5 min (ADR-0002 / QS-2)
│       └── PlatnoscRepozytorium.java
└── powiadomienia/                             # Moduł Powiadomienia (właściciel: outbox_wiadomosc)
    ├── PowiadomieniaApi.java                  # Publiczny interfejs: dodajDoOutbox(...)
    └── wewnetrzne/
        ├── OutboxWiadomosc.java
        ├── WysylkaOutboxZadanie.java          # Scheduler co 10 s (WF-10)
        ├── AdapterSmtp.java                   # Wysyłka SMTP/TLS (prod) lub Mailpit (dev)
        └── OutboxRepozytorium.java
```

#### Struktura frontendu (`uws-frontend`, TypeScript / React PWA)
```text
src/
├── api/              # Klient HTTP (fetch) + typy DTO zgodne z kontraktem OpenAPI
├── auth/             # Obsługa sesji OIDC (prod) i przełącznika ról (dev)
├── components/       # Komponenty UI (SkanerQr, KartaEgzemplarza, BanerPlatnosci, AlertWCAG)
├── pages/            # Widoki: KatalogPage, SkanerWypozyczeniaPage, MojeWypozyczeniaPage,
│                     #         PanelOpiekunaPage, PanelAdminaPage
└── App.tsx           # Routing i stała dolna nawigacja mobilna
```

#### Pilnowanie granic modułów (`ADR-0001`)
Aby modularny monolit nie zdegradował się w monolit warstwowy, w zestawie testów automatycznych działa test architektury **ArchUnit**, który **zatrzymuje build Maven**, jeśli:
1. którykolwiek pakiet sięga do klas z pakietu `..wewnetrzne..` innego modułu,
2. powstanie cykl zależności między modułami (`slices().matching("pl.uws.(*)..").should().beFreeOfCycles()`),
3. kontroler w `api` bezpośrednio wstrzykuje repozytorium JPA z pominięciem `*Api`.

---

### 4.3. Gdzie mieszkają reguły
Zgodnie z zasadą projektową: reguły krytyczne dla spójności trafiają do **bazy danych**, reguły biznesowe do **kodu modułu**, a reguły oparte na upływie czasu do **zadań cyklicznych**.

| Reguła (`WF` / `WN`) | Moduł-właściciel | Gdzie mieszka | Mechanizm |
|---|---|---|---|
| **WF-03, WN-02:** 0 podwójnych wypożyczeń tego samego egzemplarza | `Wypożyczenia` | **Baza danych (PostgreSQL 16)** | Częściowy indeks unikalny `uq_aktywne_wypozyczenie_egzemplarza` na `wypozyczenie(egzemplarz_id)` dla statusów `OCZEKUJE_NA_ODBIOR`, `AKTYWNE`, `PRZETERMINOWANE` w transakcji ACID. |
| **WF-06:** Limit maks. 3 aktywnych/oczekujących wypożyczeń dla studenta | `Wypożyczenia` | **Kod modułu** | `RegulyWypozyczen` zlicza wypożyczenia użytkownika w statusach `OCZEKUJE_NA_ODBIOR`, `AKTYWNE`, `PRZETERMINOWANE` w transakcji przed zapisem (z pominięciem roli ≠ `STUDENT`); przy przekroczeniu rzuca wyjątek `422`. |
| **WF-08, WN-03:** Blokada nowych wypożyczeń przy nieopłaconej karze (bez blokowania zwrotu) | `Wypożyczenia` (pyta `Płatności`) | **Kod modułu** | Wywołanie `PlatnosciApi.czyMaNieoplaconeKary(uzytkownikId)` wyłącznie przy tworzeniu nowego wypożyczenia (`422`); ścieżka zwrotu (`potwierdzZwrot`) pomija sprawdzanie kar. |
| **WF-05:** Wygaśnięcie nieodebranej rezerwacji po 24 h | `Wypożyczenia` | **Zadanie cykliczne** | `WygasanieRezerwacjiZadanie` co **15 min** przełącza rekordy z `OCZEKUJE_NA_ODBIOR` i `termin_odbioru < NOW()` na `ANULOWANE`, dopisuje wpis do `historia_wypozyczenia` i zleca `KatalogApi` zwolnienie egzemplarza (`DOSTEPNY`). |
| **WF-07:** Wykrywanie przeterminowań i naliczanie kar | `Wypożyczenia` + `Płatności` | **Zadanie cykliczne** | `WykrywaniePrzeterminowanZadanie` codziennie o **01:00** zmienia przeterminowane `AKTYWNE` na `PRZETERMINOWANE`, zapisuje wpis w `historia_wypozyczenia`, wywołuje `PlatnosciApi.naliczLubZaktualizujKare(...)` i zleca e-mail modułowi `Powiadomienia`. |
| **WF-09, WN-03 (ADR-0002):** Brak podwójnych obciążeń i uzgadnianie płatności | `Płatności` | **Baza danych + zadanie cykliczne** | `UNIQUE(klucz_idempotencji)` i `UNIQUE(kara_id) WHERE status='OCZEKUJE'` w PostgreSQL + `UzgadnianiePlatnosciZadanie` co **5 min** odpytuje bramkę dla płatności `OCZEKUJE` > 2 min. |
| **WF-10:** Wysyłka e-maili w ciągu 60 s bez utraty wiadomości | `Powiadomienia` | **Kod modułu + zadanie cykliczne** | Zapis do `outbox_wiadomosc` w jednej transakcji z operacją biznesową; `WysylkaOutboxZadanie` co **10 s** wysyła oczekujące wiadomości przez SMTP z ponawianiem (exponential backoff). |
| **WN-09:** Historia zmian statusu (audyt: kto, kiedy, z jakim powodem) | `Wypożyczenia` | **Baza danych + kod modułu** | Każda zmiana statusu `Wypozyczenie` zapisuje nieedytowalny wiersz w `historia_wypozyczenia` w tej samej transakcji ACID; integralności statusów pilnują ograniczenia `CHECK`. |

---

### 4.4. Model danych
Klasy dziedziny z Rozdziału 3 przełożono na tabele PostgreSQL 16 z zachowaniem jednoznacznej własności (jeden moduł zapisuje do danej tabeli) oraz walidacji statusów na poziomie bazy (`CHECK`).

```mermaid
erDiagram
    UZYTKOWNIK ||--o{ WYPOZYCZENIE : "sklada"
    SPRZET ||--|{ EGZEMPLARZ : "posiada"
    EGZEMPLARZ ||--o{ WYPOZYCZENIE : "dotyczy"
    WYPOZYCZENIE ||--|{ HISTORIA_WYPOZYCZENIA : "posiada_historie"
    UZYTKOWNIK ||--o{ HISTORIA_WYPOZYCZENIA : "wykonuje"
    WYPOZYCZENIE ||--o| KARA : "generuje"
    KARA ||--o{ PLATNOSC : "oplacana_przez"

    UZYTKOWNIK {
        uuid id PK
        text oidc_subject UK
        text email UK
        text imie_nazwisko
        text rola "CHECK: STUDENT, PRACOWNIK, OPIEKUN_WYPOZYCZALNI, ADMINISTRATOR"
        timestamptz utworzono
    }

    SPRZET {
        uuid id PK
        text nazwa
        text kategoria
        text opis
        text punkt_odbioru
    }

    EGZEMPLARZ {
        uuid id PK
        uuid sprzet_id FK
        text kod_qr UK
        text numer_seryjny UK
        text status "CHECK: DOSTEPNY, ZAREZERWOWANY, WYPOZYCZONY, SERWIS"
    }

    WYPOZYCZENIE {
        uuid id PK
        uuid uzytkownik_id FK
        uuid egzemplarz_id FK
        text status "CHECK: OCZEKUJE_NA_ODBIOR, AKTYWNE, PRZETERMINOWANE, ZWROCONE, ANULOWANE"
        timestamptz data_utworzenia
        timestamptz termin_odbioru
        date planowany_termin_zwrotu
        timestamptz data_wydania
        timestamptz data_zwrotu
        text powod_anulowania
    }

    HISTORIA_WYPOZYCZENIA {
        uuid id PK
        uuid wypozyczenie_id FK
        uuid wykonawca_id FK
        text status_poprzedni "CHECK: NULL, OCZEKUJE_NA_ODBIOR, AKTYWNE, PRZETERMINOWANE, ZWROCONE, ANULOWANE"
        text status_nowy "CHECK: OCZEKUJE_NA_ODBIOR, AKTYWNE, PRZETERMINOWANE, ZWROCONE, ANULOWANE"
        text powod
        timestamptz utworzono
    }

    KARA {
        uuid id PK
        uuid wypozyczenie_id FK "UNIQUE"
        uuid uzytkownik_id FK
        numeric kwota
        integer dni_zwloki
        boolean czy_oplacona
        timestamptz ostatnia_aktualizacja
    }

    PLATNOSC {
        uuid id PK
        uuid kara_id FK
        numeric kwota
        text klucz_idempotencji UK
        text zewnetrzne_id_sesji
        text status "CHECK: OCZEKUJE, OPLACONA, NIEUDANA"
        timestamptz data_utworzenia
        timestamptz data_zakonczenia
    }

    KONFIGURACJA_KAR {
        integer id PK
        numeric stawka_dzienna
        integer limit_wypozyczen_student
        integer maks_dni_student
        integer maks_dni_pracownik
        timestamptz zaktualizowano
    }

    OUTBOX_WIADOMOSC {
        uuid id PK
        text odbiorca_email
        text typ_zdarzenia
        text temat
        text tresc
        text status "CHECK: NOWA, WYSLANA, BLAD"
        integer proby
        timestamptz nastepna_proba
        timestamptz utworzono
    }
```

#### Własność tabel i kluczowe ograniczenia integralności (PostgreSQL 16)
| Tabela | Moduł-właściciel (wyłączny zapis) | Kluczowe ograniczenia w bazie |
|---|---|---|
| `uzytkownik` | `Użytkownicy` | `UNIQUE(oidc_subject)`, `UNIQUE(email)`, `CHECK (rola IN ('STUDENT','PRACOWNIK','OPIEKUN_WYPOZYCZALNI','ADMINISTRATOR'))` |
| `sprzet`, `egzemplarz` | `Katalog` | `UNIQUE(kod_qr)`, `UNIQUE(numer_seryjny)`, `CHECK (status IN ('DOSTEPNY','ZAREZERWOWANY','WYPOZYCZONY','SERWIS'))` |
| `wypozyczenie` | `Wypożyczenia` | `CHECK (status IN ('OCZEKUJE_NA_ODBIOR','AKTYWNE','PRZETERMINOWANE','ZWROCONE','ANULOWANE'))` oraz **częściowy indeks unikalny (QS-1)**: `CREATE UNIQUE INDEX uq_aktywne_wypozyczenie_egzemplarza ON wypozyczenie (egzemplarz_id) WHERE status IN ('OCZEKUJE_NA_ODBIOR', 'AKTYWNE', 'PRZETERMINOWANE');` |
| `historia_wypozyczenia` | `Wypożyczenia` | `CHECK (status_nowy IN ('OCZEKUJE_NA_ODBIOR','AKTYWNE','PRZETERMINOWANE','ZWROCONE','ANULOWANE'))`, `NOT NULL(utworzono)`, indeks na `(wypozyczenie_id, utworzono)` |
| `kara`, `platnosc`, `konfiguracja_kar` | `Płatności` | `UNIQUE(wypozyczenie_id)` na `kara`; `UNIQUE(klucz_idempotencji)` i `CHECK (status IN ('OCZEKUJE','OPLACONA','NIEUDANA'))` na `platnosc`; częściowy indeks unikalny dla maks. jednej aktywnej płatności `OCZEKUJE` na karę (`WHERE status = 'OCZEKUJE'`) |
| `outbox_wiadomosc` | `Powiadomienia` | `CHECK (status IN ('NOWA','WYSLANA','BLAD'))`, indeks na `(status, nastepna_proba)` dla szybkiego odpytywania przez scheduler |

---

### 4.5. Schemat blokowy kluczowej operacji (ISO 5807)
Poniższy schemat przedstawia algorytm kluczowej operacji **„Zarezerwuj / wypożycz egzemplarz po skanie QR”** (`POST /api/wypozyczenia`) zgodnie z normą ISO 5807 (jeden blok *Początek*, decyzje zamknięte z wyjściami *Tak/Nie*, operacje od czasownika, każda ścieżka zakończona odpowiedzią HTTP i blokiem *Koniec*).

* **Osobny plik źródłowy Mermaid (`.mmd`):** [`diagramy/schemat-blokowy-wypozyczenie.mmd`](diagramy/schemat-blokowy-wypozyczenie.mmd)
* **Wersja graficzna (PNG):**
  ![Schemat blokowy ISO 5807: Wypożyczenie egzemplarza po skanie QR](diagramy/schemat-blokowy-wypozyczenie.png)
* **Kod Mermaid osadzony w dokumentacji:**

```mermaid
flowchart TD
    start(["Początek"]) --> input[/"Wczytaj: kodQr, terminZwrotu, uzytkownikId, rola"/]
    input --> d1{"D1: Egzemplarz istnieje i status != SERWIS?"}

    d1 -- "Nie" --> out404[/"Odpowiedź 404 lub 422: Nieznany kod QR lub sprzęt w serwisie"/]
    out404 --> end1(["Koniec"])

    d1 -- "Tak" --> d2{"D2: Termin w przyszłości i <= 7 dni (14 dla pracownika)?"}
    d2 -- "Nie" --> out400[/"Odpowiedź 400: Niepoprawny termin zwrotu"/]
    out400 --> end2(["Koniec"])

    d2 -- "Tak" --> d3{"D3: Użytkownik nie ma nieopłaconych kar?"}
    d3 -- "Nie" --> out422a[/"Odpowiedź 422: Konto zablokowane – opłać zaległą karę"/]
    out422a --> end3(["Koniec"])

    d3 -- "Tak" --> d4{"D4: Aktywne/oczekujące < 3 lub rola != STUDENT?"}
    d4 -- "Nie" --> out422b[/"Odpowiedź 422: Przekroczony limit 3 wypożyczeń"/]
    out422b --> end4(["Koniec"])

    d4 -- "Tak" --> op1["Zapisz wypożyczenie (OCZEKUJE_NA_ODBIOR), historię zmian i ustaw egzemplarz = ZAREZERWOWANY (ACID)"]
    op1 --> d5{"D5: Zapis bez konfliktu indeksu unikalności (QS-1)?"}

    d5 -- "Nie" --> out409[/"Odpowiedź 409 Conflict: Sprzęt zajęty + lista wolnych egzemplarzy"/]
    out409 --> end5(["Koniec"])

    d5 -- "Tak" --> op2["Dodaj powiadomienie potwierdzające do tabeli outbox"]
    op2 --> out201[/"Odpowiedź 201 Created: Zarezerwowano (kod odbioru)"/]
    out201 --> end6(["Koniec"])
```

---

### 4.6. Strategia testów i przypadki testowe
Każdy scenariusz jakości (`QS`), decyzja architektoniczna (`ADR`) oraz kluczowa reguła biznesowa (`WF`/`WN`) posiadają przypisany test z mierzalnym kryterium zaliczenia.

| Co sprawdzamy (`QS`, `WF`, `WN`, `ADR`) | Test (co robi) | Poziom | Kryterium zaliczenia |
|---|---|---|---|
| **WF-02, WF-05, WF-06, WF-08** (reguły wypożyczeń) | Zestaw testów przypadków `P1`–`P9` (JUnit 5, bez bazy i sieci) | Jednostkowy | 100% ścieżek schematu blokowego i wartości granicznych przechodzi. |
| **WF-07** (naliczanie kar) | Obliczenie kwoty kary dla 0, 1 i 10 dni zwłoki przy różnych stawkach dziennych | Jednostkowy | Dokładna kwota co do grosza; 0 zł dla zwrotu w terminie. |
| **QS-1 / WN-02** (0 podwójnych wypożyczeń) | 20 wątków równocześnie (bariera `CountDownLatch`) wysyła `POST /api/wypozyczenia` dla tego samego `kodQr` na prawdziwym PostgreSQL 16 (Testcontainers) | Integracyjny (współbieżny) | Dokładnie **1** odpowiedź `201 Created`, **19** odpowiedzi `409 Conflict`, dokładnie **1** aktywny rekord w tabeli `wypozyczenie`, czas < 1 s dla 95%. |
| **QS-2 / WN-03 / ADR-0002** (opóźnienie bramki, zwrot przy karze) | Atrapa bramki (WireMock) odpowiada po 35 s lub nie wysyła webhooka; `UzgadnianiePlatnosciZadanie` + 3× webhook + zwrot sprzętu przy karze `OCZEKUJE` | Integracyjny | Odpowiedź inicjacji `< 2 s`; status `OPLACONA` po reconciliation; **0** podwójnych obciążeń; zwrot QR kończy się `200 OK` mimo zaległej kary. |
| **WN-09, WF-14** (audyt i eksport CSV) | Wykonanie pełnego cyklu (`utworz → wydaj → przeterminowane → zwroc`) + wywołanie eksportu CSV przez `Opiekuna wypożyczalni` | Integracyjny | W `historia_wypozyczenia` powstają wpisy dla 100% zmian statusu; plik CSV zawiera poprawne nagłówki i filtry. |
| **WF-10** (wysyłka e-maili przez outbox) | Utworzenie wypożyczenia z podpiętą atrapą SMTP (Mailpit / GreenMail) | Integracyjny | Wpis w `outbox_wiadomosc` powstaje w tej samej transakcji; wiadomość dociera w **< 60 s**; przy awarii SMTP jest ponawiana bez utraty. |
| **ADR-0001** (granice modularnego monolitu) | Testy **ArchUnit** weryfikujące brak cykli między modułami i zakaz odwołań do `..wewnetrzne..` | Architektury | **0** naruszeń granic modułów; build Maven przerywany przy naruszeniu. |
| **WN-01** (wydajność katalogu i skanu QR) | Test obciążeniowy (k6): 200 jednoczesnych użytkowników przegląda katalog i skanuje QR przez 5 min | Wydajnościowy | 95. percentyl czasu odpowiedzi **< 1 s**, 0% błędów `5xx`. |
| **WN-07, WN-08** (przepływ PWA + WCAG) | Testy **Playwright** na widoku mobilnym (375 px) + automatyczny audyt `axe-core` | E2E + dostępność | Wszystkie ścieżki przechodzą na mobile bez przewijania w poziomie; **0** krytycznych błędów WCAG 2.2 AA. |

#### Przypadki testowe ze schematu blokowego (`P1`–`P9`)
Zestaw 9 przypadków testowych pokrywa **każde wyjście (Tak / Nie) każdej decyzji (`D1`–`D5`)** ze schematu blokowego (sekcja 4.5) oraz kluczowe **wartości graniczne**.

| Nr | Ścieżka (decyzje) | Dane wejściowe | Oczekiwany wynik |
|---|---|---|---|
| **P1** | `D1=Nie` | Student, `kodQr = "UWS-NIEISTNIEJE"` (lub egzemplarz w statusie `SERWIS`) | `404` / `422`, brak zapisu w bazie |
| **P2** | `D1=Tak → D2=Nie` | Student, dostępny `UWS-LAP-014`, `terminZwrotu = wczoraj` | `400 Bad Request`, niepoprawny termin |
| **P3** | `D1=Tak → D2=Nie` *(graniczny)* | Student, dostępny `UWS-LAP-014`, `terminZwrotu = dziś + 8 dni` (limit studenta: 7 dni) | `400 Bad Request`, przekroczony maks. okres 7 dni |
| **P4** | `D1=Tak → D2=Tak → D3=Nie` | Student z nieopłaconą karą 20,00 zł, dostępny `UWS-LAP-014`, `termin = dziś + 3 dni` | `422 Unprocessable Entity`, blokada za nieopłaconą karę |
| **P5** | `D1..D3=Tak → D4=Nie` | Student ma już **3** aktywne/oczekujące wypożyczenia, brak kar, dostępny `UWS-LAP-014` | `422 Unprocessable Entity`, osiągnięty limit 3 wypożyczeń |
| **P6** | `D1..D4=Tak → D5=Nie` | 2 równoczesne żądania na ten sam `UWS-LAP-014` (drugie trafia na konflikt indeksu) | `409 Conflict`, komunikat „Sprzęt zajęty” + lista wolnych egzemplarzy |
| **P7** | `D1..D5=Tak` *(graniczny – 3. szt. i 7. dzień)* | Student ma **2** aktywne wypożyczenia, brak kar, `UWS-LAP-014`, `termin = dziś + 7 dni` | `201 Created`, status `OCZEKUJE_NA_ODBIOR`, wpis w `historia_wypozyczenia` i `outbox_wiadomosc` |
| **P8** | `D1..D5=Tak` *(graniczny – rola `PRACOWNIK`)* | Pracownik uczelni ma **3** aktywne wypożyczenia, brak kar, `termin = dziś + 14 dni` | `201 Created`, status `OCZEKUJE_NA_ODBIOR` (`rola != STUDENT`: limit 14 dni i brak limitu 3 szt.) |
| **P9** | `D1=Tak → D2=Nie` *(graniczny – rola `PRACOWNIK`)* | Pracownik uczelni, dostępny `UWS-LAP-014`, `terminZwrotu = dziś + 15 dni` | `400 Bad Request`, przekroczony maks. okres 14 dni |

---

### 4.7. Integracja, optymalizacja i wdrożenie (uzupełnienie)

#### Integracje zewnętrzne (zgodne z C4 Poziom 1)
| System zewnętrzny | Moduł i adapter | Protokół i uwierzytelnianie | Obsługa błędów i odporność | Tryb lokalny (`dev`) |
|---|---|---|---|---|
| **Microsoft Entra ID (SSO)** | `Użytkownicy` / `AdapterOidc` | OIDC / OAuth 2.0 (Authorization Code + PKCE) over HTTPS; weryfikacja JWT po kluczach JWKS | Cache kluczy JWKS (15 min); aktywne sesje działają do wygaśnięcia tokena; błędy logowania mapowane na czytelny ekran | Lokalny filtr `dev` z przełącznikiem ról (`Student`, `Pracownik`, `Opiekun wypożyczalni`, `Administrator`) |
| **Bramka płatności online** | `Płatności` / `AdapterBramkiPlatnosci` | REST/JSON over HTTPS (klucz API + `Idempotency-Key`) + Webhook HMAC-SHA256 | Timeout 1,5 s → status `OCZEKUJE` (`202 Accepted`); weryfikacja HMAC; reconciliation co 5 min (`ADR-0002`); awaryjne rozliczenie w kasie | Wbudowany symulator bramki: natychmiastowy webhook / opóźnienie 35 s / zgubiony webhook (`QS-2`) |
| **Serwer poczty uczelni (SMTP)** | `Powiadomienia` / `AdapterSmtp` | SMTP over TLS (STARTTLS, port 587) | Wzorzec **Transactional Outbox** (`outbox_wiadomosc`): ponawianie co 10 s z backoffem (10 s, 30 s, 2 min, 10 min; alert po 5 próbach) | Kontener **Mailpit** w Docker Compose (lokalny SMTP + panel na porcie `8025`) |

#### Kontrakty wewnętrznego REST API (OpenAPI 3.1)
| Metoda i ścieżka | Rola | Opis operacji | Kody odpowiedzi |
|---|---|---|---|
| `GET /api/sprzet` | Zalogowany | Lista modeli sprzętu z filtrami (`kategoria`, `dostepne`, `szukaj`, `page`, `size`) | `200` |
| `GET /api/egzemplarze/qr/{kodQr}` | Zalogowany | Odczyt szczegółów egzemplarza po skanie QR wraz ze statusem i punktem odbioru | `200`, `404` |
| `POST /api/wypozyczenia` | Student, Pracownik | Utworzenie rezerwacji/wypożyczenia (`kodQr`, `planowanyTerminZwrotu`) w transakcji ACID | `201`, `400`, `404`, `409`, `422` |
| `GET /api/moje-wypozyczenia` | Zalogowany | Lista własnych wypożyczeń wraz z naliczonymi karami i aktywnymi płatnościami (`WF-13`) | `200` |
| `POST /api/wypozyczenia/{id}/anuluj` | Student, Pracownik, Opiekun wypożyczalni | Anulowanie rezerwacji w statusie `OCZEKUJE_NA_ODBIOR` z zapisem powodu (`WF-04`, `WF-05`) | `200`, `400`, `404`, `409` |
| `POST /api/wypozyczenia/{id}/wydaj` | Opiekun wypożyczalni | Potwierdzenie fizycznego wydania po skanie QR (`OCZEKUJE_NA_ODBIOR` → `AKTYWNE`) | `200`, `403`, `409` |
| `POST /api/wypozyczenia/{id}/zwroc` | Opiekun wypożyczalni | Potwierdzenie fizycznego zwrotu po skanie QR (`AKTYWNE`/`PRZETERMINOWANE` → `ZWROCONE`) | `200`, `403`, `409` |
| `GET /api/wypozyczenia/eksport.csv` | Opiekun wypożyczalni | Lista wypożyczeń filtrowana (data, status, użytkownik) eksportowana do CSV (`WF-14`) | `200`, `403` |
| `POST /api/platnosci` | Student, Pracownik | Inicjacja płatności kary z kluczem idempotencji (`karaId`) | `201`, `202`, `409`, `422` |
| `GET /api/platnosci/{id}` | Właściciel | Pobranie bieżącego statusu płatności (`OCZEKUJE` / `OPLACONA` / `NIEUDANA`) | `200`, `404` |
| `POST /api/webhook/platnosci` | Bramka (HMAC) | Asynchroniczne potwierdzenie statusu płatności z weryfikacją podpisu HMAC | `200`, `401` |
| `POST /api/katalog/egzemplarze` | Opiekun wypożyczalni | Dodanie nowego egzemplarza i wygenerowanie kodu QR (`WF-11`) | `201`, `400`, `403`, `409` |
| `PUT /api/admin/konfiguracja-kar` | Administrator | Aktualizacja stawki dziennej kary i limitów wypożyczeń (`WF-12`) | `200`, `400`, `403` |
| `GET /api/admin/historia-zmian` | Administrator | Przegląd dziennika audytu zmian statusów (`WN-09`) | `200`, `403` |

#### Optymalizacja względem wymagań niefunkcjonalnych
* **Indeksy PostgreSQL:** indeksy B-Tree na `egzemplarz(kod_qr)`, `egzemplarz(sprzet_id, status)`, `wypozyczenie(uzytkownik_id, status)`, `wypozyczenie(status, planowany_termin_zwrotu)`, `historia_wypozyczenia(wypozyczenie_id, utworzono)` oraz `outbox_wiadomosc(status, nastepna_proba)` (`WN-01`, `WF-01`, `WF-07`, `WN-09`).
* **Paginacja i brak problemu N+1:** wszystkie listy stronicowane (`size <= 50`) i pobierane zapytaniami z `JOIN FETCH` / projekcjami DTO (`WN-01`).
* **Pula połączeń i krótkie transakcje:** HikariCP (maks. 20 połączeń na instancję); żadne wywołanie HTTP do bramki płatności ani SMTP nie odbywa się wewnątrz otwartej transakcji bazodanowej (`QS-1`, `QS-2`, `WN-04`).
* **Cache HTTP i zadania asynchroniczne:** zasoby statyczne PWA serwowane przez Nginx z `Cache-Control: immutable`, katalog z `ETag`; wysyłka e-maili (`outbox`) i uzgadnianie płatności (`reconciliation`) w osobnych pulach wątków (`WN-01`, `WN-07`, `WF-10`).

#### Architektura wdrożenia, bezpieczeństwo (RODO) i ciągłość działania
```mermaid
flowchart TB
    users["👤 Przeglądarki użytkowników<br/>(Desktop / Mobile PWA)"]

    subgraph campus["Infrastruktura uczelni (UE, RODO – OGR-3)"]
        nginx["Reverse Proxy Nginx<br/><i>[TLS 1.3 / Let's Encrypt]</i><br/>Routing / → frontend, /api → backend"]
        fe["Kontener: uws-frontend<br/><i>[React PWA, pliki statyczne]</i>"]
        be["Kontener: uws-backend<br/><i>[Java 21, Spring Boot 3.4]</i><br/>API + 5 modułów + Schedulery"]
        pg[("Kontener / Usługa: PostgreSQL 16<br/><i>[Wolumen trwały SSD]</i>")]
        bkp[("Kopie zapasowe<br/><i>[Codzienny pg_dump, szyfrowane, 30 dni]</i>")]
    end

    sso["Microsoft Entra ID"]
    pay["Bramka płatności"]
    smtp["Serwer SMTP uczelni"]

    users -- "HTTPS (443)" --> nginx
    nginx -- "HTTP (wew.)" --> fe
    nginx -- "HTTP (wew.)" --> be
    be -- "JDBC / TLS (5432)" --> pg
    pg -. "pg_dump 02:00" .-> bkp
    be -- "OIDC / HTTPS" --> sso
    be -- "REST + Webhook / HTTPS" --> pay
    be -- "SMTP / TLS (587)" --> smtp
```

* **Środowiska i CI/CD:** `dev` (`docker compose up` z Mailpitem i symulatorem bramki), `staging` (klaster testowy uczelni z sandboxem bramki) i `prod` (klaster uczelni z TLS 1.3 i automatycznymi migracjami Flyway); potok CI/CD uruchamia kompilację, JUnit 5, ArchUnit, Testcontainers oraz budowę obrazów Docker.
* **RODO (`WN-06`):** zasada minimalizacji danych z OIDC; miesięczne zadanie cykliczne anonimizuje dane osobowe w zakończonych i rozliczonych wypożyczeniach starszych niż **12 miesięcy**.
* **Kopie zapasowe i obserwowalność:** codzienny szyfrowany `pg_dump` o 02:00 poza host bazy (**RPO ≤ 24 h**, **RTO ≤ 2 h**); `Spring Boot Actuator` (`/actuator/health`, `/actuator/prometheus`), strukturalne logi JSON (`requestId`) oraz 3 alerty administratora (płatności `OCZEKUJE` > 15 min, wiadomości `BLAD` > 5, dysk bazy > 80% lub brak backupu > 26 h).

---

## 5. Cykl życia i analiza ekonomiczna

### 5.1. Cykl życia systemu
* **Model wytwarzania i uzasadnienie:** **Agile / Scrum wspierany praktykami DevOps (CI/CD)**. W przeciwieństwie do modelu kaskadowego (Waterfall), praca w krótkich, 2-tygodniowych sprintach pozwala co iterację dostarczać działający przyrost na środowisko `staging`, wcześnie weryfikować ergonomię skanera QR z `Opiekunami wypożyczalni` i studentami oraz szybko reagować na wymagania integracyjne z bramką płatności i uczelnianym SSO.

```mermaid
flowchart LR
    f1["1. Planowanie<br/><i>zakres, budżet,<br/>ograniczenia</i>"] --> f2["2. Wymagania<br/><i>WF, WN, ASR,<br/>przypadki użycia</i>"]
    f2 --> f3["3. Projektowanie<br/><i>C4, ADR, UML,<br/>makiety WCAG</i>"]
    f3 --> f4["4. Implementacja<br/><i>5 modułów, Flyway,<br/>PWA</i>"]
    f4 --> f5["5. Testowanie<br/><i>JUnit, ArchUnit,<br/>QS-1/QS-2, E2E</i>"]
    f5 --> f6["6. Wdrożenie<br/><i>Docker, CI/CD,<br/>pilotaż uczelnia</i>"]
    f6 --> f7["7. Utrzymanie<br/><i>monitoring, RODO,<br/>poprawki</i>"]
    f7 -. "Informacja zwrotna<br/>i kolejne przyrosty" .-> f2
```

#### Fazy cyklu życia i ich najważniejsze produkty (artefakty)
| Faza | Najważniejsze produkty (artefakty) |
|---|---|
| **1. Planowanie** | Karta projektu, określenie celu biznesowego (`+30%`), ograniczeń `OGR-1`–`OGR-6`, harmonogram 8 sprintów i budżet. |
| **2. Wymagania** | Słownik dziedziny, lista `WF-01`–`WF-14`, `WN-01`–`WN-09`, diagram przypadków użycia UML. |
| **3. Projektowanie** | Architektura C4 (L1–L3), `ADR-0001` i `ADR-0002`, diagram klas, maszyny stanów, diagramy sekwencji, makiety lo-fi zgodne z WCAG 2.2 AA, model danych ER i schemat blokowy ISO 5807. |
| **4. Implementacja** | Repozytorium kodu (`uws-backend` w 5 modułach + `uws-frontend` PWA), migracje Flyway, konfiguracja Docker Compose i potoku CI/CD. |
| **5. Testowanie** | Testy jednostkowe (`P1`–`P9`), testy ArchUnit, testy współbieżne `QS-1` i odporności `QS-2` (Testcontainers + WireMock), testy wydajnościowe (k6) i E2E + WCAG (Playwright / `axe-core`). |
| **6. Wdrożenie** | Konfiguracja środowisk `staging` i `prod` na klastrze uczelni (Nginx + TLS 1.3), pilotaż w punkcie wypożyczalni, szkolenie `Opiekunów wypożyczalni`, runbook operacyjny. |
| **7. Utrzymanie** | Działający system produkcyjny, metryki i alerty `Actuator`, codzienne kopie zapasowe `pg_dump`, raporty audytu, miesięczna anonimizacja RODO oraz kolejne przyrosty funkcji. |

#### Harmonogram wdrożenia MVP (`OGR-1`: 4 miesiące = 8 sprintów dwutygodniowych)
| Okres | Sprinty | Zakres dostarczanego przyrostu | Kamień milowy |
|---|---|---|---|
| **Miesiąc 1** | Sprint 1–2 | Konfiguracja repozytorium, CI/CD, Docker Compose, Flyway, logowanie OIDC (`Użytkownicy`) + profil `dev`, moduł `Katalog` (CRUD sprzętu i generowanie kodów QR) | Działający katalog i skan QR w środowisku `staging` |
| **Miesiąc 2** | Sprint 3–4 | Moduł `Wypożyczenia` z indeksem unikalnym (`QS-1`), wydanie/zwrot QR, limity `WF-06`, wygasanie 24 h, historia `WN-09`, eksport CSV, testy współbieżne i ArchUnit | Kompletny obieg wypożyczenia QR (0 podwójnych wypożyczeń) |
| **Miesiąc 3** | Sprint 5–6 | Moduł `Płatności` (naliczanie kar `WF-07`, blokada `WF-08`, webhooki HMAC + reconciliation `ADR-0002`) oraz moduł `Powiadomienia` (outbox + SMTP) | Pełny obieg kar, płatności online i e-maili |
| **Miesiąc 4** | Sprint 7–8 | Audyt i poprawki WCAG 2.2 AA, testy wydajnościowe (k6) i E2E (Playwright), 2-tygodniowy pilotaż w punkcie wypożyczalni, wdrożenie produkcyjne | **Start produkcyjny MVP** przed nowym semestrem |

* **Utrzymanie po wdrożeniu:** po starcie produkcyjnym system utrzymuje zespół IT uczelni (ok. 8 h/mies.): monitoring `Spring Boot Actuator` z 3 alertami (zaległe płatności `OCZEKUJE`, błędy outbox SMTP, miejsce na dysku/backup), codzienne kopie zapasowe (`RPO ≤ 24 h`, `RTO ≤ 2 h`), miesięczna automatyczna anonimizacja danych RODO po 12 miesiącach (`WN-06`), okresowe aktualizacje zależności oraz rozwój kolejnych funkcji zgłaszanych przez użytkowników.

---

### 5.2. Analiza ekonomiczna

#### Kto korzysta i kto płaci
* **Kto korzysta:** studenci i pracownicy uczelni (szybkie wypożyczanie skanem QR, przejrzysty status i płatność kary online), `Opiekunowie wypożyczalni` (skrócenie obsługi z 4 min do 30 s, brak ręcznego Excela i łatwy eksport CSV) oraz uczelnia (pełna kontrola majątku i wzrost wykorzystania sprzętu o **+30%**).
* **Kto płaci:** koszty wytworzenia i utrzymania infrastruktury pokrywa **uczelnia (budżet wydziału / działu IT)** w ramach limitu `OGR-2` (≤ 70 000 zł CAPEX i ≤ 2 000 zł/mies. OPEX), natomiast prowizje bramki płatności (ok. 120 zł/mies.) z nadwyżką finansują wpływy z automatycznie egzekwowanych kar za zwłokę.

#### 1. Koszt wytworzenia MVP (CAPEX) – limit `OGR-2` (≤ 70 000 zł)
| Pozycja kosztowa | Wariant akademicki (model uczelniany*) | Wariant porównawczy (komercyjny / rynkowy) |
|---|---|---|
| Prace projektowo-programistyczne (4 osoby × 4 mies., 1 280 rbh × 50 zł/h vs koszt rynkowy) | **64 000 zł** | **192 000 zł** |
| Etykiety z kodami QR na sprzęt (druk + naklejki termotransferowe, ok. 500 egz.) | **600 zł** | **600 zł** |
| Licencje oprogramowania (Java 21, Spring Boot, React, PostgreSQL, Docker, Nginx) | **0 zł** (open-source) | **0 zł** (open-source) |
| Szkolenie `Opiekunów wypożyczalni` i pilotaż (8 h) | **1 400 zł** | **2 400 zł** |
| **Łączny koszt wytworzenia (CAPEX)** | **66 000 zł** *(mieści się w limicie 70 000 zł)* | **195 000 zł** |

*\*W realiach projektu realizowanego w ramach zajęć akademickich faktyczny wydatek gotówkowy uczelni może ograniczyć się do etykiet QR i zasobów serwera, jednak do rzetelnej oceny opłacalności (ROI) uwzględniono pełną wycenę czasu pracy.*

#### 2. Miesięczny koszt utrzymania (OPEX) – limit `OGR-2` (≤ 2 000 zł/mies.)
| Pozycja kosztowa | Założenie | Koszt miesięczny |
|---|---|---|
| Hosting na klastrze uczelni (UE) | VM (4 vCPU, 8 GB RAM, 100 GB SSD + przestrzeń na backupy) – rozliczenie wewnętrzne IT | **450 zł** |
| Utrzymanie, aktualizacje i wsparcie (SLA) | Ok. 8 h/mies. dyżuru utrzymaniowego (aktualizacje bezpieczeństwa, monitoring alertów) | **720 zł** |
| Prowizje bramki płatności online | Ok. 60 opłaconych kar/mies. × średnio 25 zł = 1 500 zł obrotu × 1,5% + abonament | **120 zł** |
| Domena uczelniana, certyfikat TLS, SMTP, SSO | Subdomena uczelni, Let's Encrypt, istniejące Microsoft Entra ID i serwer poczty | **0 zł** |
| **Suma miesięcznego utrzymania (OPEX)** | **Zapas względem limitu OGR-2 (2 000 zł/mies.): 710 zł/mies. (35,5%)** | **1 290 zł / mies.** |

* **Całkowity koszt posiadania (TCO) w horyzoncie 3 lat (wariant akademicki):** `66 000 zł + 36 × 1 290 zł` = **112 440 zł**.

#### 3. Korzyści z realizacji celu biznesowego i rentowność
| Źródło korzyści | Szacunek roczny | Wartość roczna |
|---|---|---|
| **Oszczędność czasu obsługi wypożyczalni** | Skan QR skraca wydanie/zwrot z 4 min do 30 s (przy 3 000 wypożyczeń/rok ≈ **175 h/rok**) + eliminacja ręcznych ponagleń (≈ **125 h/rok**) = **300 h/rok** × 70 zł/h | **21 000 zł / rok** |
| **Redukcja zagubionego i nierozliczonego sprzętu** | Pełna identyfikowalność QR i blokada konta (`WF-08`) ograniczają straty o min. 2–3 urządzenia rocznie | **12 000 zł / rok** |
| **Wyższa ściągalność kar za zwłokę** | Automatyczne naliczanie (`WF-07`) i płatność online (`WF-09`) zmniejszają odsetek nieściągniętych kar z 40% poniżej 10% | **9 000 zł / rok** |
| **Łączne szacowane korzyści roczne** | *(oraz realizacja celu biznesowego **+30% wypożyczeń** i wyższe wykorzystanie majątku uczelni)* | **42 000 zł / rok** |

* **Zysk netto rocznie po pokryciu OPEX:** `42 000 zł − (12 × 1 290 zł)` = `42 000 zł − 15 480 zł` = **26 520 zł / rok**.
* **Czas zwrotu inwestycji (Payback Period):** `66 000 zł / 26 520 zł` ≈ **2,5 roku** (ok. 30 miesięcy).
* **ROI w horyzoncie 3 lat:** `((3 × 42 000 zł − 112 440 zł) / 112 440 zł) × 100%` ≈ **+12,1%**.

#### Wniosek: czy projekt się opłaca?
**Tak — projekt jest opłacalny ekonomicznie i organizacyjnie.** Inwestycja w wariancie akademickim zwraca się po ok. **2,5 roku**, przynosi dodatni zwrot **+12,1% ROI** w horyzoncie 3 lat (nawet przy wliczeniu pełnej wyceny roboczogodzin zespołu), mieści się w obu limitach budżetowych `OGR-2` (z **35,5%** zapasem na utrzymaniu) i bezpośrednio realizuje cel biznesowy **+30% wypożyczeń** przy spełnieniu wymogów RODO oraz WCAG 2.2 AA.
