# Dokumentacja projektu: Uczelniana Wypożyczalnia Sprzętu (UWS)

**Zespół:** Patryk Wysocki 170567  
**Temat projektu:** Uczelniana Wypożyczalnia Sprzętu (kody QR, płatności online, kary za zwłokę)

---

## 1. Architektura systemu

### 1.1. Kontekst i cel biznesowy
System obsługuje wypożyczanie sprzętu uczelnianego (np. laptopy, projektory, aparaty fotograficzne, zestawy audio) studentom i pracownikom. Zastępuje ręczne prowadzenie ewidencji papierowej/arkuszowej, eliminując rozbieżności między stanem fizycznym a ewidencją oraz automatyzując rozliczanie kar za zwłokę.

* **Cel biznesowy:** zwiększenie liczby wypożyczeń o **30%** w ciągu 12 miesięcy od wdrożenia przy zachowaniu pełnej kontroli nad stanem fizycznym sprzętu i terminowością zwrotów.

#### Słownik dziedziny
* **Sprzęt (model):** typ urządzenia w katalogu (np. *Laptop Dell Latitude 5440*, *Projektor Epson EB-FH06*) przypisany do kategorii.
* **Egzemplarz:** pojedynczy fizyczny przedmiot oznaczony unikalnym **kodem QR** (np. `UWS-LAP-014`), posiadający własny stan (`DOSTEPNY`, `ZAREZERWOWANY`, `WYPOZYCZONY`, `SERWIS`).
* **Wypożyczenie:** powiązanie użytkownika z konkretnym egzemplarzem w określonym czasie – od rezerwacji/skanu QR, przez fizyczne wydanie w punkcie, aż do zwrotu.
* **Kara za zwłokę:** opłata naliczana automatycznie za każdy rozpoczęty dzień przekroczenia planowanej daty zwrotu (stawka dzienna konfigurowana przez Administratora, domyślnie 10 zł/dzień).
* **Płatność:** transakcja online inicjowana przez użytkownika w zewnętrznej bramce płatności w celu uregulowania naliczonej kary.

#### Wymagania funkcjonalne (WF) i niefunkcjonalne (WN)
| ID | Wymaganie funkcjonalne |
|---|---|
| **WF-01** | Student i pracownik mogą przeglądać katalog sprzętu z filtrami (kategoria, dostępność, wyszukiwanie po nazwie lub kodzie). |
| **WF-02** | Użytkownik inicjuje wypożyczenie przez zeskanowanie kodu QR na egzemplarzu (lub ręczne wpisanie kodu) i wskazanie planowanej daty zwrotu (maks. 7 dni dla studenta, 14 dni dla pracownika). |
| **WF-03** | System blokuje równoczesne wypożyczenie tego samego egzemplarza sprzętu (0 podwójnych wypożyczeń). |
| **WF-04** | Pracownik wypożyczalni potwierdza fizyczne wydanie sprzętu (skan QR → `AKTYWNE`) oraz przyjęcie zwrotu (skan QR → `ZWROCONE`). |
| **WF-05** | Użytkownik może anulować własne wypożyczenie w statusie `OCZEKUJE_NA_ODBIOR` przed wydaniem; nieodebrana rezerwacja wygasa automatycznie po 24 godzinach. |
| **WF-06** | Student może mieć jednocześnie maksymalnie **3** aktywne lub oczekujące na odbiór wypożyczenia (limit nie dotyczy pracowników uczelni). |
| **WF-07** | System codziennie wykrywa przeterminowane wypożyczenia (`AKTYWNE` → `PRZETERMINOWANE`) i automatycznie nalicza karę za zwłokę według aktualnej stawki dziennej. |
| **WF-08** | Użytkownik z nieopłaconą karą za zwłokę ma zablokowaną możliwość wypożyczenia kolejnego sprzętu do czasu jej uregulowania. |
| **WF-09** | Użytkownik opłaca naliczoną karę online przez zewnętrzną bramkę płatności z widocznym statusem (`OCZEKUJE`, `OPLACONA`, `NIEUDANA`). |
| **WF-10** | System wysyła powiadomienia e-mail (potwierdzenie wypożyczenia/zwrotu, przypomnienie 24 h przed terminem, wezwanie do zapłaty kary, potwierdzenie wpłaty) w ciągu 60 s od zdarzenia. |
| **WF-11** | Pracownik wypożyczalni zarządza katalogiem (dodaje/edytuje egzemplarze, generuje kody QR, oznacza egzemplarz jako `SERWIS`). |
| **WF-12** | Administrator konfiguruje stawki kar za zwłokę, limity wypożyczeń oraz przegląda alerty systemowe i dziennik audytu. |

| ID | Wymaganie niefunkcjonalne |
|---|---|
| **WN-01** | Czas odpowiedzi katalogu oraz weryfikacji egzemplarza po skanie QR **< 1 s dla 95%** żądań. |
| **WN-02** | **0** podwójnych wypożyczeń tego samego egzemplarza przy równoczesnych żądaniach (20 równoczesnych prób w szczycie). |
| **WN-03** | Odpowiedź API przy inicjacji płatności **< 2 s** mimo opóźnień bramki (> 30 s); **0** utraconych wpłat i **0** podwójnych obciążeń; uzgodnienie statusu **≤ 15 min**. |
| **WN-04** | Dostępność systemu **99,5%** w godzinach pracy uczelni (7:00–20:00 w dni robocze). |
| **WN-05** | Logowanie wyłącznie przez uczelniane SSO (Microsoft Entra ID / OIDC), transmisja HTTPS (TLS 1.3), kontrola dostępu RBAC. |
| **WN-06** | Zgodność z RODO: hosting w UE na infrastrukturze uczelni, anonimizacja danych osobowych rozliczonych wypożyczeń po 12 miesiącach. |
| **WN-07** | Responsywna aplikacja webowa (PWA) działająca w przeglądarce desktop i mobile z dostępem do aparatu (skaner QR) oraz ręcznym wpisem kodu. |
| **WN-08** | Zgodność interfejsu z **WCAG 2.2 na poziomie AA** (wymóg ustawy z 4 kwietnia 2019 r. o dostępności cyfrowej dla uczelni publicznych). |

#### Diagram przypadków użycia (UML)
```mermaid
flowchart LR
    student(("👤 Student /<br/>Pracownik"))
    staff(("👤 Pracownik<br/>wypożyczalni"))
    admin(("👤 Administrator"))
    cron(("⏱ Harmonogram<br/>«czas»"))
    pay(("💳 Bramka<br/>płatności<br/>«system»"))

    subgraph uws["Uczelniana Wypożyczalnia Sprzętu (UWS)"]
        uc1(["UC-01 Przeglądaj katalog<br/>i dostępność (WF-01)"])
        uc2(["UC-02 Wypożycz sprzęt<br/>przez kod QR (WF-02, WF-03)"])
        uc3(["UC-03 Anuluj własną<br/>rezerwację (WF-05)"])
        uc4(["UC-04 Opłać karę<br/>online (WF-09)"])
        uc5(["UC-05 Wydaj i przyjmij<br/>zwrot przez QR (WF-04)"])
        uc6(["UC-06 Zarządzaj katalogiem<br/>i kodami QR (WF-11)"])
        uc7(["UC-07 Konfiguruj stawki kar<br/>i przeglądaj alerty (WF-12)"])
        uc8(["UC-08 Nalicz kary i wygaś<br/>nieodebrane (WF-05, WF-07)"])
        uc9(["UC-09 Sprawdź limity<br/>i zaległe kary (WF-06, WF-08)"])
        uc10(["UC-10 Wyślij powiadomienie<br/>e-mail (WF-10)"])
    end

    student --> uc1
    student --> uc2
    student --> uc3
    student --> uc4

    staff --> uc1
    staff --> uc5
    staff --> uc6

    admin --> uc7

    cron --> uc8

    uc2 -. "«include»" .-> uc9
    uc2 -. "«include»" .-> uc10
    uc4 -. "«include»" .-> uc10
    uc4 --- pay
    uc5 -. "«include»" .-> uc10
    uc8 -. "«include»" .-> uc10
```

---

### 1.2. Motory architektury

#### Wymagania architektonicznie znaczące (ASR)
| ID | Wymaganie (ASR) | Dlaczego zmienia architekturę? (Kryterium) |
|---|---|---|
| **ASR-1** | **Spójność stanu fizycznego i w systemie (QR) oraz brak podwójnych wypożyczeń** – wydanie i zwrot sprzętu odbywa się przez skanowanie kodu QR na egzemplarzu; system gwarantuje 0 podwójnych wypożyczeń tego samego egzemplarza przy równoczesnych żądaniach. | Stawia twardy próg spójności danych (transakcje ACID, ograniczenia w bazie danych, obsługa aparatu/QR w interfejsie). |
| **ASR-2** | **Niezawodna obsługa płatności online (opłaty i kary za zwłokę)** – integracja z zewnętrzną bramką płatności odporna na opóźnienia odpowiedzi i czasową niedostępność bramki. | Wymusza integrację z zewnętrznym systemem bez wpływu na jego dostępność (adapter, asynchroniczne webhooki, idempotencja, uzgadnianie statusów). |
| **ASR-3** | **Automatyczne naliczanie kar za zwłokę, powiadomienia i bezpieczeństwo dostępu** – cykliczne wykrywanie przeterminowanych wypożyczeń, wysyłka powiadomień e-mail oraz logowanie wyłącznie przez uczelniane SSO (HTTPS, RODO). | Wymusza zadania w tle (scheduler), asynchroniczną kolejkę powiadomień (tabela outbox) oraz delegowane uwierzytelnianie OIDC. |

#### Ograniczenia (założenia domyślne)
| ID | Rodzaj | Ograniczenie |
|---|---|---|
| **OGR-1** | Zespół i czas | Zespół 4 osoby, ok. 4 miesiące do pierwszego wdrożenia produkcyjnego (MVP). |
| **OGR-2** | Budżet | Maksymalnie **2 000 zł miesięcznie** na utrzymanie infrastruktury. |
| **OGR-3** | Infrastruktura i prawo | Hosting wyłącznie na infrastrukturze uczelni w Unii Europejskiej (przetwarzanie danych osobowych zgodnie z RODO). |
| **OGR-4** | Technologia | Wykorzystanie technologii, które zespół już zna: **Java 21 (Spring Boot)**, **TypeScript (React)**, **PostgreSQL 16**. |
| **OGR-5** | Bezpieczeństwo | Logowanie użytkowników wyłącznie przez uczelniane SSO (**Microsoft Entra ID / OIDC**). |

---

### 1.3. Scenariusze jakości

| Element | QS-1: Równoczesne wypożyczenie tego samego egzemplarza (ASR-1) | QS-2: Opóźnienie lub chwilowa awaria bramki płatności (ASR-2) |
|---|---|---|
| **Źródło** | 20 studentów / pracowników wypożyczalni | Zewnętrzna bramka płatności online |
| **Bodziec** | Równocześnie próbują zarezerwować lub zatwierdzić skanem QR ten sam egzemplarz sprzętu | Odpowiada z opóźnieniem > 30 s lub nie dostarcza webhooka przez 15 minut podczas opłacania kary za zwłokę |
| **Środowisko** | Szczyt obciążenia (początek semestru / sesja projektowa), normalna praca systemu | Normalna praca systemu, degradacja systemu zewnętrznego |
| **Artefakt** | Moduł Wypożyczeń + Baza danych (PostgreSQL) | Moduł Płatności + Adapter bramki płatności |
| **Reakcja** | Dokładnie 1 operacja kończy się sukcesem (`201 Created`), pozostałe 19 zostają odrzucone z komunikatem „Sprzęt niedostępny” (`409 Conflict`) | Płatność otrzymuje status `OCZEKUJE`, użytkownik dostaje natychmiastową informację zwrotną; zadanie w tle cyklicznie odpytuje bramkę i idempotentnie księguje ostateczny status |
| **Miara** | **0** podwójnych wypożyczeń tego samego egzemplarza; czas odpowiedzi **< 1 s dla 95%** żądań | **0** podwójnych obciążeń i **0** utraconych wpłat; odpowiedź API dla użytkownika **< 2 s**; uzgodnienie statusu w ciągu **<= 15 min** od powrotu bramki |

#### Taktyki architektoniczne
| Scenariusz / ASR | Wybrane taktyki | Komentarz |
|---|---|---|
| **QS-1 (ASR-1)** | Transakcje ACID + ograniczenie unikalności / blokada optymistyczna w bazie danych (PostgreSQL) | Baza pilnuje spójności stanu egzemplarza niezależnie od liczby replik aplikacji. |
| **QS-2 (ASR-2)** | Adapter na system zewnętrzny + asynchroniczne webhooki + klucz idempotencji + cykliczne uzgadnianie statusu (polling / reconciliation) | Aplikacja nie blokuje wątków w oczekiwaniu na bramkę i nie gubi płatności przy utracie webhooka. |
| **ASR-3** | Delegowane uwierzytelnianie (SSO/OIDC), tabela `outbox` dla e-maili, zadanie cykliczne (scheduler) naliczające kary | Separuje wysyłkę poczty od transakcji biznesowych i gwarantuje spójność z uczelnianym katalogiem użytkowników. |

---

### 1.4. Dekompozycja systemu (C4)

#### Poziom 1: Kontekst systemu
```mermaid
flowchart TB
    student["👤 Student / Pracownik<br/><i>[Osoba]</i><br/>Przegląda sprzęt, skanuje QR,<br/>wypożycza i opłaca kary"]
    staff["👤 Pracownik wypożyczalni<br/><i>[Osoba]</i><br/>Wydaje i przyjmuje sprzęt (QR),<br/>zarządza katalogiem"]
    admin["👤 Administrator<br/><i>[Osoba]</i><br/>Monitoruje system i konfiguruje<br/>stawki kar"]

    uws["Uczelniana Wypożyczalnia Sprzętu<br/><i>[System]</i><br/>Zarządza katalogiem, wypożyczeniami QR,<br/>karami za zwłokę i płatnościami"]

    sso["Microsoft Entra ID<br/><i>[System zewnętrzny]</i><br/>Uczelniane SSO"]
    pay["Bramka płatności online<br/><i>[System zewnętrzny]</i><br/>Obsługa płatności i kar"]
    smtp["Serwer poczty uczelni<br/><i>[System zewnętrzny]</i><br/>Wysyłka powiadomień e-mail"]

    student -- "Wypożycza sprzęt, skanuje QR, płaci<br/>[HTTPS]" --> uws
    staff -- "Potwierdza wydania/zwroty QR, zarządza sprzętem<br/>[HTTPS]" --> uws
    admin -- "Konfiguruje cenniki, przegląda alerty<br/>[HTTPS]" --> uws

    uws -- "Uwierzytelnia użytkowników<br/>[OIDC / HTTPS]" --> sso
    uws -- "Inicjuje płatność i sprawdza status<br/>[REST/JSON over HTTPS]" --> pay
    pay -- "Przesyła potwierdzenie płatności<br/>[Webhook / HTTPS]" --> uws
    uws -- "Wysyła potwierdzenia i wezwania do zapłaty<br/>[SMTP / TLS]" --> smtp
```

#### Poziom 2: Kontenery
```mermaid
flowchart TB
    users["👤 Użytkownicy<br/>(Student, Pracownik, Administrator)"]

    subgraph uws["Uczelniana Wypożyczalnia Sprzętu (Klaster uczelni, UE)"]
        web["Aplikacja webowa (PWA)<br/><i>[TypeScript, React]</i><br/>Udostępnia interfejs dla przeglądarek desktop i mobile, w tym skaner kodów QR przez aparat telefonu."]
        api["Aplikacja serwerowa<br/><i>[Java 21, Spring Boot]</i><br/>Realizuje logikę wypożyczeń, naliczania kar, obsługę zadań w tle (scheduler, outbox) oraz integracje z systemami zewnętrznymi."]
        db[("Baza danych<br/><i>[PostgreSQL 16]</i><br/>Przechowuje dane o sprzęcie, wypożyczeniach, karach, płatnościach i tabeli outbox z gwarancją transakcji ACID.")]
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
Kontener `Aplikacja serwerowa` podzielony jest na warstwę wejściową `API REST` oraz **5 acyklicznych modułów dziedzinowych** zgodnych z ADR-0001. Każda tabela w bazie ma dokładnie jednego moduł-właściciela, a systemy zewnętrzne obsługują dedykowane adaptery wewnątrz właściwych modułów.

```mermaid
flowchart TB
    web["Aplikacja webowa (PWA)<br/><i>[TypeScript, React]</i>"]

    subgraph app["Aplikacja serwerowa [Java 21, Spring Boot]"]
        api["API REST<br/><i>[Komponent]</i><br/>Uwierzytelnianie, walidacja DTO,<br/>mapowanie błędów na 4xx"]
        users["Moduł Użytkownicy<br/><i>[Komponent]</i><br/>Profile, role, limity + Adapter OIDC<br/><i>właściciel: uzytkownik</i>"]
        cat["Moduł Katalog<br/><i>[Komponent]</i><br/>Sprzęt, egzemplarze, kody QR<br/><i>właściciel: sprzet, egzemplarz</i>"]
        loans["Moduł Wypożyczenia<br/><i>[Komponent]</i><br/>Cykl życia wypożyczeń, reguły WF-03..08<br/><i>właściciel: wypozyczenie</i>"]
        paymod["Moduł Płatności i Kary<br/><i>[Komponent]</i><br/>Kary, płatności, webhooki, reconciliation<br/>+ Adapter Bramki<br/><i>właściciel: kara, platnosc, konfiguracja_kar</i>"]
        notif["Moduł Powiadomienia<br/><i>[Komponent]</i><br/>Szablony, outbox + Adapter SMTP<br/><i>właściciel: outbox_wiadomosc</i>"]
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
  1. `PWA` → `API REST`: 20 równoległych żądań `POST /api/wypozyczenia` z tym samym `kodQr`.
  2. `API REST` → `Wypożyczenia`: wywołanie publicznego `WypozyczeniaApi.utworzWypozyczenie(...)`.
  3. `Wypożyczenia` → `Katalog` i `Płatności`: weryfikacja istnienia egzemplarza (nie w `SERWIS`), limitu 3 wypożyczeń (WF-06) oraz braku nieopłaconych kar (WF-08).
  4. `Wypożyczenia` → `PostgreSQL`: zapis w transakcji ACID. **Częściowy indeks unikalny** w bazie (`uq_aktywne_wypozyczenie_egzemplarza`) przepuszcza dokładnie **1** zapis, a dla pozostałych 19 zwraca naruszenie unikalności (`23505`).
  5. Dla zwycięskiego żądania `Wypożyczenia` → `Powiadomienia`: wpis do `outbox_wiadomosc` w tej samej transakcji.
  6. `API REST` zwraca `1 × 201 Created` oraz `19 × 409 Conflict` z listą alternatywnych wolnych egzemplarzy. ✔ **Miara spełniona: 0 podwójnych wypożyczeń.**
* **QS-2 (Opóźnienie bramki płatności > 30 s lub utrata webhooka przez 15 min):**
  1. `PWA` → `API REST` → `Płatności`: `POST /api/platnosci` tworzy rekord w `platnosc` ze statusem `OCZEKUJE` i unikalnym `klucz_idempotencji`.
  2. `Adapter Bramki` inicjuje sesję z krótkim timeoutem (1,5 s) i zwraca link przekierowania lub natychmiast informuje o statusie `OCZEKUJE` (odpowiedź API < 2 s).
  3. Jeśli webhook nie dotrze, zadanie cykliczne w `Płatności` co 5 min odpytuje API bramki o płatności w statusie `OCZEKUJE` starsze niż 2 min i idempotentnie domyka stan (`OPLACONA` / `NIEUDANA`), odblokowując konto studenta i dodając potwierdzenie do `outbox_wiadomosc`. ✔ **Miara spełniona: 0 utraconych wpłat, uzgodnienie ≤ 15 min.**

#### Śledzenie (ASR -> elementy architektury)
| Motor / Ograniczenie | Element architektury, na który wpłynął |
|---|---|
| **ASR-1** (QR + brak podwójnych wypożyczeń) | `Aplikacja webowa (PWA)` ze skanerem QR + `PostgreSQL 16` z transakcjami ACID i blokadą równoczesnych wypożyczeń tego samego egzemplarza. |
| **ASR-2** (Płatności online i opóźnienia bramki) | Dedykowany adapter płatności w `Aplikacji serwerowej`, obsługa webhooków, zapis statusu `OCZEKUJE` w `PostgreSQL` i zadanie cykliczne uzgadniające statusy. |
| **ASR-3** (Kary za zwłokę, e-maile, SSO) | Scheduler w `Aplikacji serwerowej` (naliczanie kar), tabela `outbox` w `PostgreSQL` (powiadomienia SMTP) oraz integracja OIDC z `Microsoft Entra ID`. |
| **OGR-1, OGR-2, OGR-3, OGR-4** | Wybór modularnego monolitu w `Java/Spring Boot + React + PostgreSQL` hostowanego na klastrze uczelni (UE) zamiast kosztownych mikroserwisów lub chmury publicznej. |

---

### 1.5. Rejestr decyzji architektonicznych (ADR)

#### ADR-0001: Zastosuj styl modularnego monolitu z jedną bazą PostgreSQL
* **Status:** przyjęta
* **Powiązane wymagania:** QS-1, QS-2, OGR-1, OGR-2, OGR-3, OGR-4

##### Kontekst
Zespół 4 osób ma 4 miesiące na zbudowanie systemu wypożyczalni sprzętu działającego na infrastrukturze uczelni w budżecie do 2 000 zł/mies. System wymaga silnej spójności danych (stan egzemplarza QR, powiązane wypożyczenia, naliczane kary i płatności) oraz łatwego utrzymania po wdrożeniu.

##### Alternatywy
| Kryterium | Monolit warstwowy | Modularny monolit | Mikroserwisy | Serverless |
|---|---|---|---|---|
| **QS-1** (spójność wypożyczeń) | ✔ jedna transakcja | ✔ jedna transakcja | ⚠ transakcje rozproszone | ⚠ zależy od bazy, zimny start |
| **OGR-1** (4 osoby, 4 mies.) | ✔ niski narzut | ✔ niski narzut | ✘ wysoki koszt operacyjny | ⚠ nowa technologia dla zespołu |
| **OGR-2** (budżet <= 2 000 zł/mies.) | ✔ 1 aplikacja + 1 baza | ✔ 1 aplikacja + 1 baza | ✘ wiele kontenerów i brokerów | ⚠ zmienne koszty chmury |
| **OGR-3** (hosting na klastrze uczelni UE) | ✔ pełna kontrola | ✔ pełna kontrola | ✔ możliwe, ale złożone | ✘ wymaga chmury publicznej |
| **Utrzymywalność po 2 latach** | ⚠ ryzyko „kuli błota” | ✔ wyraźne granice modułów | ✔ niezależne wdrożenia | ⚠ rozproszona logika |

*Legenda: ✔ spełnia · ⚠ spełnia z kosztem/ryzykiem · ✘ nie spełnia (twarde ograniczenie odrzuca opcję).*

##### Decyzja
Wybieramy **modularny monolit** w Java 21 (Spring Boot) z podziałem na moduły dziedzinowe (*Katalog i QR*, *Wypożyczenia*, *Kary i Płatności*, *Powiadomienia*, *Użytkownicy*) oraz jedną relacyjną bazę danych **PostgreSQL 16**. Zapewnia to silną spójność transakcyjną (QS-1), mieści się w budżecie (OGR-2) i harmonogramie (OGR-1), wykorzystuje znany stack (OGR-4) i działa na klastrze uczelni (OGR-3).

##### Konsekwencje
* ✔ **Zyski:** Proste wdrożenie (jeden pipeline CI/CD), brak kosztów sieciowych między modułami, natywne transakcje ACID między wypożyczeniem, karą a tabelą outbox.
* ⚠ **Koszty i ryzyka:** Cała aplikacja skaluje się jako całość; dyscypliny granic modułów trzeba pilnować (np. testami architektury ArchUnit), aby projekt nie zdegradował się do monolitu warstwowego.
* ↻ **Warunek powrotu do decyzji:** Wracamy do decyzji i rozważamy wydzielenie osobnych usług, gdy liczba aktywnych użytkowników przekroczy **15 000** (np. wdrożenie międzyuczelniane) lub moduł płatności będzie wymagał niezależnego cyklu wydań i certyfikacji bezpieczeństwa.

---

#### ADR-0002: Obsługuj płatności asynchronicznie przez webhooki z idempotencją i okresowym uzgadnianiem statusów
* **Status:** przyjęta
* **Powiązane wymagania:** ASR-2, QS-2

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
Wybieramy **model hybrydowy (webhooki + idempotencja + okresowe uzgadnianie statusów)**. Inicjacja płatności tworzy rekord w bazie ze statusem `OCZEKUJE` i unikalnym kluczem idempotencji, a następnie zwraca link do bramki. Potwierdzenie przychodzi asynchronicznie webhookiem (weryfikowanym podpisem kryptograficznym). Dodatkowo co **5 minut** zadanie w tle (scheduler) odpytuje API bramki o wszystkie płatności pozostające w statusie `OCZEKUJE` dłużej niż 2 minuty i idempotentnie aktualizuje ich stan.

##### Konsekwencje
* ✔ **Zyski:** Interfejs użytkownika nie zawiesza się przy spowolnieniu bramki, a system samoczynnie naprawia skutki utraconych webhooków bez ręcznej interwencji pracownika wypożyczalni.
* ⚠ **Koszty i ryzyka:** Przejściowy stan `OCZEKUJE` musi być jasno zakomunikowany użytkownikowi w UI (w rozdziale „Interfejs użytkownika”); konieczne jest monitorowanie liczby zaległych płatności i limitów zapytań (rate limit) API bramki.
* ↻ **Warunek powrotu do decyzji:** Wracamy do decyzji, jeśli liczba równoczesnych nieuzgodnionych płatności przekroczy **1 000 na minutę** (wtedy zastąpimy prosty scheduler dedykowaną kolejką komunikatów, np. RabbitMQ).

---

### 1.6. Weryfikacja architektury (test zmiany „Co jeśli…”)
W ramach weryfikacji odporności architektury na zmiany (zgodnie z kartami testowymi z zajęć) przeanalizowano scenariusz **K3 – Nowy klient** (*inny zespół buduje natywną aplikację mobilną i chce korzystać z naszego API*) oraz **K2 – Awaria** (*bramka płatności nie działa przez 2 dni*):

| Pytanie weryfikacyjne | K3: Nowy klient mobilny | K2: Awaria bramki płatności przez 2 dni |
|---|---|---|
| **Czy zmiana dotyka ASR, czy jednego modułu?** | Nie zmienia żadnego ASR – zmiana dotyczy wyłącznie konfiguracji OIDC/CORS w warstwie `API REST`. | Dotyka **ASR-2 / QS-2**, ale jest już zaadresowana przez izolację w module `Płatności`. |
| **Które elementy architektury się zmieniają?** | Żaden moduł dziedzinowy ani baza nie ulega zmianie; dodajemy klienta mobilnego w Microsoft Entra ID i wykorzystujemy istniejące kontrakty `REST / JSON`. | Wypożyczanie i zwroty QR działają bez przerw; jedynie opłacanie kar przechodzi w tryb `OCZEKUJE` (albo ręczne zaksięgowanie przez pracownika w panelu awaryjnym po wpłacie w kasie uczelni). |
| **Czy ADR-0001 nadal obowiązuje?** | **Tak** – modularny monolit z jawnym REST API naturalnie obsługuje wielu klientów (PWA + mobile). | **Tak** – nadal obowiązuje również ADR-0002 (zadanie reconciliation domknie płatności po powrocie bramki). |

* **Zidentyfikowane ryzyko architektoniczne:** przy 2-dniowej awarii bramki płatności studenci z naliczoną karą nie mogliby jej opłacić online i mieliby zablokowane wypożyczenia (WF-08). **Mitygacja:** dodać w panelu pracownika możliwość awaryjnego oznaczenia kary jako uregulowanej w kasie uczelni z zapisem w dzienniku audytu.


---

## 2. Interfejs użytkownika

### 2.1. Kluczowy przypadek użycia
* **Aktor i cel:** Student skanuje kod QR na egzemplarzu sprzętu w aplikacji webowej (PWA), aby zarezerwować i wypożyczyć sprzęt bez ryzyka konfliktu z innymi osobami, a w razie przekroczenia terminu zwrotu opłaca naliczoną karę online.
* **Główny obiekt dziedziny:** `Wypozyczenie` (powiązany z obiektami `Egzemplarz`, `Uzytkownik`, `Kara` oraz `Platnosc`).
* **Realizowane wymagania:** `WF-02`, `WF-03`, `WF-04`, `WF-05`, `WF-06`, `WF-07`, `WF-08`, `WF-09`, `WF-10`, `WN-01`, `WN-02`, `WN-03`, `WN-07`, `WN-08`.

---

### 2.2. Model dziedziny (diagram klas)
Model przedstawia pojęcia dziedziny niezależnie od technologii (bez kluczy technicznych, kontrolerów ani repozytoriów). Operacje w klasach `Wypozyczenie` oraz `Platnosc` odpowiadają dokładnie przejściom z maszyny stanów w sekcji 2.3.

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
        +anuluj()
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

    Wypozyczenie ..> StatusWypozyczenia
    Egzemplarz ..> StatusEgzemplarza
    Platnosc ..> StatusPlatnosci
```

---

### 2.3. Maszyna stanów głównego obiektu

#### Maszyna stanów obiektu `Wypozyczenie`
Każde przejście posiada zdarzenie oraz warunek w nawiasie kwadratowym. Stany końcowe to `ZWROCONE` i `ANULOWANE` – każdy pozostały stan posiada co najmniej jedno wyjście.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> OCZEKUJE_NA_ODBIOR : utworz [egzemplarz DOSTEPNY, brak kar, w limicie]
    OCZEKUJE_NA_ODBIOR --> AKTYWNE : potwierdzWydanie [skan QR pracownika, czas <= 24 h]
    OCZEKUJE_NA_ODBIOR --> ANULOWANE : anuluj [przed wydaniem]
    OCZEKUJE_NA_ODBIOR --> ANULOWANE : wygas [minęło > 24 h bez odbioru]
    AKTYWNE --> ZWROCONE : potwierdzZwrot [skan QR pracownika, w terminie]
    AKTYWNE --> PRZETERMINOWANE : oznaczPrzeterminowane [data > planowanyTerminZwrotu]
    PRZETERMINOWANE --> ZWROCONE : potwierdzZwrot [skan QR pracownika, kara zapisana]
    ZWROCONE --> [*]
    ANULOWANE --> [*]
```

#### Maszyna stanów obiektu `Platnosc` (realizacja ADR-0002)
Zgodnie z konsekwencją zapisaną w **ADR-0002**, przejściowy stan `OCZEKUJE` ma bezpośrednie odwzorowanie w interfejsie użytkownika, aby zapobiec ponownemu klikaniu płatności podczas opóźnień bramki.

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
| Obiekt / Stan | Co widzi Student / Pracownik uczelni | Dostępne akcje (przyciski) | Akcje Pracownika wypożyczalni |
|---|---|---|---|
| `Wypozyczenie`: **OCZEKUJE_NA_ODBIOR** | Etykieta „OCZEKUJE NA ODBIÓR”, kod QR/odbioru, punkt odbioru i czas pozostały z 24 h | **Pokaż kod odbioru**, **Anuluj rezerwację** | **Potwierdź wydanie (skan QR)** |
| `Wypozyczenie`: **AKTYWNE** | Etykieta „AKTYWNE”, data zwrotu i przypomnienie o punkcie zwrotu | Brak anulowania (wyjaśnienie tekstowe: „Sprzęt wydany fizycznie – zwrot w punkcie”) | **Potwierdź zwrot (skan QR)** |
| `Wypozyczenie`: **PRZETERMINOWANE** | Alert „⚠ PRZETERMINOWANE (X dni)”, aktualna kwota kary i komunikat o blokadzie nowych wypożyczeń | **Opłać karę online** (aktywny, gdy brak płatności w statusie `OCZEKUJE`; zablokowany z opisem, gdy płatność w toku) | **Potwierdź zwrot (skan QR)**, awaryjne rozliczenie kary |
| `Wypozyczenie`: **ZWROCONE** | Etykieta „ZWRÓCONE”, data zwrotu; jeśli kara nieopłacona – kwota do uregulowania | **Wypożycz ponownie** (lub **Opłać karę online**, jeśli pozostała kara) | Podgląd historii |
| `Wypozyczenie`: **ANULOWANE** | Etykieta „ANULOWANE” z powodem (anulowanie własne / przekroczono 24 h na odbiór) | **Wypożycz ponownie** | Podgląd historii |
| `Platnosc`: **OCZEKUJE** | Baner ostrzegawczy „⏳ Płatność w trakcie weryfikacji – nie płać ponownie” | **Odśwież status** (przycisk ponownej płatności nieaktywny) | Podgląd statusu |
| `Platnosc`: **OPLACONA** | Komunikat „✓ Kara opłacona – konto odblokowane” | **Pobierz potwierdzenie**, powrót do katalogu | Podgląd historii wpłat |
| `Platnosc`: **NIEUDANA** | Alert „⚠ Płatność nie powiodła się” + powód | **Spróbuj zapłacić ponownie** (nowy klucz idempotencji) | Podgląd statusu |

---

### 2.4. Diagram sekwencji kluczowego przypadku użycia

#### Przepływ 1: Wypożyczenie egzemplarza po skanie QR (z gałęziami błędów 409 i 422)
Uczestnicy odpowiadają elementom z diagramów C4 (poziom 2 i 3). Każda gałąź `alt` ma swój stan/komunikat na makietach w sekcji 2.5.

```mermaid
sequenceDiagram
    autonumber
    actor S as Student
    participant W as Aplikacja webowa (PWA)
    participant API as API REST
    participant L as Moduł Wypożyczenia
    participant K as Moduł Katalog
    participant P as Moduł Płatności
    participant DB as PostgreSQL 16
    participant N as Moduł Powiadomienia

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
    API->>L: utworzWypozyczenie(uzytkownikId, kodQr, data)
    L->>P: czyMaNieoplaconeKary(uzytkownikId)
    P-->>L: false / true

    alt Przekroczony limit 3 wypożyczeń (WF-06) lub nieopłacona kara (WF-08)
        L-->>API: Wyjątek biznesowy (RegulaZlamana)
        API-->>W: 422 Unprocessable Entity (szczegóły powodu)
        W-->>S: Alert: „Nie możesz wypożyczyć – [opłać karę / osiągnięto limit 3 szt.]”
    else Reguły spełnione – próba zapisu w transakcji ACID
        L->>DB: Transakcja ACID: INSERT wypozyczenie (OCZEKUJE_NA_ODBIOR) + UPDATE egzemplarz
        alt Konflikt równoczesnego wypożyczenia (QS-1 / indeks unikalny)
            DB-->>L: Błąd 23505 (naruszenie uq_aktywne_wypozyczenie_egzemplarza)
            L->>K: znajdzWolneEgzemplarzeModelu(sprzetId)
            K-->>L: lista innych wolnych egzemplarzy
            L-->>API: Wyjątek KonfliktEgzemplarza + alternatywy
            API-->>W: 409 Conflict {komunikat, alternatywneEgzemplarze}
            W-->>S: Ekran błędu 409: „Sprzęt niedostępny” + wolne egzemplarze do wyboru
        else Zapis udany (happy path)
            L->>N: dodajDoOutbox(POTWIERDZENIE_REZERWACJI)
            N->>DB: INSERT outbox_wiadomosc (w tej samej transakcji)
            DB-->>L: COMMIT OK
            L-->>API: WypozyczenieDto (OCZEKUJE_NA_ODBIOR)
            API-->>W: 201 Created
            W-->>S: Komunikat: „Zarezerwowano. Odbierz sprzęt w punkcie B-104 w ciągu 24 h”
        end
    end
```

#### Przepływ 2: Opłacenie kary online przy opóźnieniu bramki (QS-2 / ADR-0002)
```mermaid
sequenceDiagram
    autonumber
    actor S as Student
    participant W as Aplikacja webowa (PWA)
    participant API as API REST
    participant P as Moduł Płatności
    participant DB as PostgreSQL 16
    participant GW as Bramka płatności
    participant N as Moduł Powiadomienia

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
    P->>DB: UPDATE platnosc=OPLACONA, kara.czy_oplacona=true + INSERT outbox
    P->>N: Potwierdzenie wpłaty (e-mail przez outbox)
```

#### Mapowanie odpowiedzi API na komunikaty dla użytkownika
| Sytuacja | Kod HTTP | Co widzi użytkownik (komunikat + akcja naprawcza) |
|---|---|---|
| Rezerwacja/wypożyczenie udane | `201 Created` | „✓ Zarezerwowano egzemplarz. Odbierz sprzęt w punkcie B-104 w ciągu 24 h. Potwierdzenie wysłaliśmy e-mailem.” |
| Egzemplarz zajęty przez inną osobę (QS-1) | `409 Conflict` | „⚠ Sprzęt jest już niedostępny – został właśnie zarezerwowany przez inną osobę.” + lista wolnych egzemplarzy tego modelu z przyciskiem „Wybierz” |
| Limit 3 wypożyczeń (WF-06) | `422 Unprocessable Entity` | „⚠ Osiągnąłeś limit 3 aktywnych wypożyczeń. Zwróć jeden ze sprzętów lub anuluj nieodebraną rezerwację.” + link do „Moje wypożyczenia” |
| Nieopłacona kara (WF-08) | `422 Unprocessable Entity` | „⚠ Masz nieopłaconą karę za zwłokę (20,00 zł). Opłać ją, aby odblokować wypożyczanie.” + przycisk „Przejdź do płatności” |
| Niepoprawna data zwrotu | `400 Bad Request` | „⚠ Wybierz datę zwrotu od jutra do maksymalnie 7 dni od dziś.” (pole pozostaje podświetlone z opisem) |
| Opóźnienie bramki płatności (QS-2) | `202 Accepted` | „⏳ Płatność jest w trakcie weryfikacji (OCZEKUJE). Nie opłacaj ponownie – system zaktualizuje status w ciągu 15 min.” + „Odśwież status” |
| Brak połączenia z siecią | brak odpowiedzi | „⚠ Brak połączenia z serwerem. Wybrana data i kod QR zostały zachowane.” + przycisk „Spróbuj ponownie” |

---

### 2.5. Makiety ekranów (lo-fi)
Makiety przygotowano w wersji mobilnej (szerokość 375 px, brak przewijania w poziomie – WN-07, WCAG 1.4.10) jako niskopoziomowe szkice struktury ekranu bez ozdobników graficznych.

#### Ekran 1: Skaner QR i formularz wypożyczenia (stan domyślny / zapobieganie błędom)
![Makieta Ekran 1: Skaner QR i formularz wypożyczenia](makiety/ekran-1-skaner-wypozyczenie.svg)

* **Realizowane stany i akcje z tabeli (2.3):** inicjacja przejścia `[*] → OCZEKUJE_NA_ODBIOR` przez przycisk **„Zarezerwuj do odbioru (QR)”**; alternatywne pole ręcznego wpisania kodu QR dla urządzeń bez kamery oraz użytkowników klawiatury.
* **Heurystyki Nielsena:** *Zapobieganie błędom* (pasek limitu „1 / 3 aktywne wypożyczenia” i status kar widoczne **przed** kliknięciem), *Rozpoznawanie zamiast przypominania* (wyświetlona pełna nazwa modelu, punkt odbioru i stawka kary).

#### Ekran 2: Stan błędu `409 Conflict` – „Sprzęt jest już niedostępny” (QS-1)
![Makieta Ekran 2: Błąd 409 Sprzęt niedostępny](makiety/ekran-2-blad-409-zajety.svg)

* **Realizowane stany i akcje:** obsługa gałęzi błędu `409 Conflict` z diagramu sekwencji (równoczesny skan QR tego samego egzemplarza).
* **Heurystyki Nielsena:** *Pomoc w rozpoznawaniu i naprawie błędów* (komunikat mówi, co się stało, i od razu podaje inne wolne egzemplarze tego samego modelu z przyciskiem **„Wybierz UWS-LAP-019”**, zachowując wybraną wcześniej datę zwrotu).

#### Ekran 3: Moje wypożyczenia, kara za zwłokę i status płatności `OCZEKUJE` (ADR-0002)
![Makieta Ekran 3: Moje wypożyczenia, kara i status płatności OCZEKUJE](makiety/ekran-3-moje-wypozyczenia-kara.svg)

* **Realizowane stany i akcje z tabeli (2.3):** prezentacja wszystkich kluczowych stanów obiektu `Wypozyczenie` (`PRZETERMINOWANE`, `OCZEKUJE_NA_ODBIOR`, `AKTYWNE`) oraz przejściowego stanu `Platnosc = OCZEKUJE`.
  * W stanie `OCZEKUJE_NA_ODBIOR` aktywne są przyciski **„Pokaż kod odbioru”** i **„Anuluj rezerwację”**.
  * W stanie `AKTYWNE` anulowanie jest ukryte z jasnym wyjaśnieniem tekstowym.
  * W stanie `PRZETERMINOWANE` przy trwającej płatności `OCZEKUJE` przycisk **„Opłać karę online”** jest zablokowany z opisem, a baner u góry udostępnia akcję **„Odśwież status”**.
* **Heurystyki Nielsena:** *Widoczność stanu systemu* (czytelne etykiety statusów z ikonami) oraz *Spójność i standardy* (stała dolna nawigacja 3-zakładkowa na wszystkich ekranach).

---

### 2.6. Dostępność cyfrowa (WCAG 2.2, poziom AA)
Każdy ekran makiety zweryfikowano według listy kontrolnej `lista-kontrolna-wcag.md` (zgodność z ustawą z 4 kwietnia 2019 r. o dostępności cyfrowej podmiotów publicznych).

| # | Pytanie z listy kontrolnej | Kryterium WCAG 2.2 | Ekran 1 | Ekran 2 | Ekran 3 | Wprowadzone poprawki / uzasadnienie |
|---|---|---|---|---|---|---|
| 1 | Czy każde pole formularza ma widoczną etykietę (a nie tylko tekst zastępczy w polu)? | 3.3.2 Etykiety lub instrukcje | **Tak** | **Tak** | **Tak** | Na Ekranie 1 zrezygnowano z samych placeholderów (`#999999`) – nad polem kodu QR i daty zwrotu umieszczono stałe etykiety tekstowe z oznaczeniem wymagalności `*`. |
| 2 | Czy błąd jest opisany tekstem i ikoną, a nie tylko kolorem? Czy komunikat mówi, jak go naprawić? | 1.4.1, 3.3.1, 3.3.3 | **Tak** | **Tak** | **Tak** | Na Ekranie 2 błąd 409 ma ikonę `⚠`, ciemną czerwień `#C62828` i listę wolnych egzemplarzy do wyboru. Na Ekranie 3 statusy mają ikony (`⚠`, `⏳`, `●`) i jasny opis dalszego działania. |
| 3 | Czy tekst ma kontrast ≥ 4,5:1 (duży tekst i ramki pól ≥ 3:1)? | 1.4.3, 1.4.11 | **Tak** | **Tak** | **Tak** | Poprawiono domyślne ramki pól z `#CCCCCC` (1,61:1 – niespełniające) na `#767676` (4,54:1) oraz czerwień błędu z `#FF0000` (4,00:1) na `#C62828` (5,62:1). |
| 4 | Czy wszystko da się zrobić samą klawiaturą, w sensownej kolejności, z widocznym fokusem? | 2.1.1, 2.4.3, 2.4.7 | **Tak** | **Tak** | **Tak** | Z uwagi na brak możliwości użycia kamery klawiaturą dodano pole ręcznego wpisu kodu QR. Zdefiniowano wymaganą kolejność `Tab`: pasek górny → formularz/alert (góra-dół) → przycisk główny → dolna nawigacja; ramka fokusu `outline: 3px solid #1A365D`. |
| 5 | Czy przyciski i linki mają rozmiar ≥ 24 × 24 px (na telefonie zalecane ≥ 44 × 44 px)? | 2.5.8 Rozmiar celu | **Tak** | **Tak** | **Tak** | Pola tekstowe i główne przyciski zaprojektowano o wysokości **44–48 px** i pełnej szerokości na ekranie mobilnym (powiększono pierwotnie zbyt niskie przyciski w kartach). |
| 6 | Czy ekran działa na szerokości telefonu bez przewijania w poziomie? | 1.4.10 Dopasowanie | **Tak** | **Tak** | **Tak** | Wszystkie 3 makiety zaprojektowano w układzie jednokolumnowym dla szerokości **375 px** bez poziomych tabel. |

#### Weryfikacja kontrastu użytej palety (obliczenia wg wzoru WCAG 2.2 / `kontrast.py`)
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

### 2.7. Test makiety
Zgodnie z ustaleniami z zajęć formalny test makiety w parach z sąsiednim zespołem został pominięty. W ramach wewnętrznego przeglądu heurystycznego (5 heurystyk Nielsena) wykryto i naprawiono dwa problemy projektowe przed fazą implementacji:
1. **Brak alternatywy dla aparatu QR:** dodano pole ręcznego wpisania kodu egzemplarza (`UWS-LAP-014`), co rozwiązuje zarówno problem laptopów bez kamery/odmowy uprawnień przeglądarki, jak i wymaganie dostępności klawiaturowej (WCAG 2.1.1).
2. **Ryzyko podwójnego kliknięcia „Opłać karę”:** na Ekranie 3 zablokowano przycisk ponownej płatności podczas trwania statusu `OCZEKUJE` i dodano wyraźny baner informacyjny wynikający z **ADR-0002**.


---

## 3. Implementacja i testowanie

Rozdział opisuje decyzje implementacyjne i testowe stanowiące bezpośrednią specyfikację do budowy działającej aplikacji.

### 3.1. Stos technologiczny
Każdy kontener z diagramu C4 (poziom 2) ma dobraną technologię i wersję wynikającą wprost z wymagań, ograniczeń lub podjętych decyzji ADR.

| Kontener / element (C4) | Technologia i wersja | Dlaczego (powiązanie z WF, WN, OGR, ADR) |
|---|---|---|
| **Aplikacja webowa (PWA)** | **TypeScript 5.x, React 19, Vite 6**, biblioteka `html5-qrcode`, `vite-plugin-pwa` | Zespół zna TypeScript i React (**OGR-4**); działanie w przeglądarce desktop i mobile bez instalacji natywnej aplikacji (**WN-07**); natywny dostęp do aparatu telefonu dla skanera QR (**ASR-1, WF-02**). |
| **Aplikacja serwerowa** | **Java 21 LTS, Spring Boot 3.4** (Web, Security OAuth2/OIDC, Data JPA, Validation, Actuator), **Flyway**, **Maven** | Zespół zna Javę (**OGR-4**); lekkie wsparcie dla modularnego monolitu (**ADR-0001**), wbudowany `@Scheduled` dla kar, outbox i uzgadniania płatności (**ASR-2, ASR-3**); migracje schematu Flyway gwarantują powtarzalność bazy. |
| **Baza danych** | **PostgreSQL 16** | Zespół zna PostgreSQL (**OGR-4**); transakcje ACID, ograniczenia `CHECK` i **częściowe indeksy unikalne** gwarantujące 0 podwójnych wypożyczeń niezależnie od liczby replik (**QS-1, WN-02**); brak kosztów licencji (**OGR-2**). |
| **Uwierzytelnianie** | **Microsoft Entra ID (OIDC)** (produkcja) + profil `dev` z lokalną atrapą SSO | Wymóg logowania wyłącznie przez SSO uczelni (**OGR-5, WN-05**). Profil `dev` (przełącznik ról Student / Pracownik / Administrator) pozwala uruchomić i przetestować pełną aplikację lokalnie bez produkcyjnych kluczy uczelni. |
| **Środowisko uruchomieniowe i lokalne atrapy** | **Docker + Docker Compose**, **Mailpit** (lokalny SMTP w `dev`), wbudowany symulator bramki płatności (w `dev`) | Powtarzalne wdrożenie na klastrze uczelni w UE (**OGR-3**) w niskim budżecie (**OGR-2**) oraz możliwość lokalnego uruchomienia całego systemu jedną komendą na etapie implementacji studenckiej (wraz z symulacją opóźnienia bramki z **QS-2**). |

---

### 3.2. Struktura implementacji
Moduły z diagramu **C4 poziom 3** odwzorowano 1:1 na pakiety kodu w aplikacji serwerowej (`uws-backend`). Każdy moduł udostępnia na zewnątrz **wyłącznie publiczny interfejs (`*Api`), niemutowalne DTO oraz wyjątki domenowe**. Encje JPA, repozytoria, reguły biznesowe, zadania cykliczne i adaptery systemów zewnętrznych znajdują się w pakiecie `wewnetrzne/`.

#### Struktura backendu (`uws-backend`, Java 21 / Spring Boot)
```text
pl/uws/
├── UwsAplikacja.java
├── api/                                   # Warstwa REST, mapowanie błędów (400/404/409/422), OpenAPI
│   ├── KatalogKontroler.java
│   ├── WypozyczeniaKontroler.java
│   ├── PlatnosciKontroler.java
│   ├── AdminKontroler.java
│   └── GlobalnyObslugiwaczBledow.java
├── uzytkownicy/                           # Właściciel tabeli: uzytkownik
│   ├── UzytkownicyApi.java                # Publiczny interfejs (rola, limit, dane użytkownika)
│   ├── UzytkownikDto.java
│   └── wewnetrzne/
│       ├── Uzytkownik.java
│       ├── UzytkownikRepozytorium.java
│       ├── AdapterOidc.java               # Integracja z Microsoft Entra ID (prod)
│       └── LokalnyFiltrDevAuth.java       # Atrapa SSO (tylko profil dev)
├── katalog/                               # Właściciel tabel: sprzet, egzemplarz
│   ├── KatalogApi.java                    # Publiczny interfejs (odczyt QR, wolne egzemplarze, zmiana stanu)
│   ├── EgzemplarzDto.java
│   └── wewnetrzne/
│       ├── Sprzet.java
│       ├── Egzemplarz.java
│       ├── StatusEgzemplarza.java
│       ├── SprzetRepozytorium.java
│       └── EgzemplarzRepozytorium.java
├── wypozyczenia/                          # Właściciel tabeli: wypozyczenie
│   ├── WypozyczeniaApi.java               # Publiczny interfejs (utworz, wydaj, zwroc, anuluj)
│   ├── WypozyczenieDto.java
│   ├── KonfliktEgzemplarzaWyjatek.java    # Mapowany na 409 Conflict
│   └── wewnetrzne/
│       ├── Wypozyczenie.java
│       ├── StatusWypozyczenia.java
│       ├── RegulyWypozyczen.java          # Walidacja WF-02, WF-05, WF-06, WF-08
│       ├── WygasanieRezerwacjiZadanie.java # Scheduler co 15 min (WF-05: 24 h)
│       ├── WykrywaniePrzeterminowanZadanie.java # Scheduler 01:00 (WF-07)
│       └── WypozyczenieRepozytorium.java
├── platnosci/                             # Właściciel tabel: kara, platnosc, konfiguracja_kar
│   ├── PlatnosciApi.java                  # Publiczny interfejs (kary, płatność, webhook)
│   ├── KaraDto.java
│   ├── PlatnoscDto.java
│   └── wewnetrzne/
│       ├── Kara.java
│       ├── Platnosc.java
│       ├── StatusPlatnosci.java
│       ├── KonfiguracjaKar.java
│       ├── AdapterBramkiPlatnosci.java    # REST + weryfikacja podpisu HMAC (prod/dev)
│       ├── UzgadnianiePlatnosciZadanie.java # Scheduler co 5 min (ADR-0002 / QS-2)
│       └── PlatnoscRepozytorium.java
└── powiadomienia/                         # Właściciel tabeli: outbox_wiadomosc
    ├── PowiadomieniaApi.java              # Publiczny interfejs: dodajDoOutbox(...)
    └── wewnetrzne/
        ├── OutboxWiadomosc.java
        ├── WysylkaOutboxZadanie.java      # Scheduler co 10 s (WF-10)
        ├── AdapterSmtp.java               # Wysyłka SMTP/TLS (prod) lub Mailpit (dev)
        └── OutboxRepozytorium.java
```

#### Struktura frontendu (`uws-frontend`, TypeScript / React PWA)
```text
src/
├── api/              # Klient HTTP (fetch) + typy DTO zgodne z kontraktem OpenAPI
├── auth/             # Obsługa sesji OIDC (prod) i przełącznika ról (dev)
├── components/       # Komponenty UI (SkanerQr, KartaEgzemplarza, BanerPlatnosci, AlertWCAG)
├── pages/            # Widoki: KatalogPage, SkanerWypozyczeniaPage, MojeWypozyczeniaPage,
│                     #         PanelPracownikaPage, PanelAdminaPage
└── App.tsx           # Routing i stała dolna nawigacja mobilna
```

#### Pilnowanie granic modułów (ADR-0001)
Aby modularny monolit nie zdegradował się w monolit warstwowy, w zestawie testów automatycznych działa test architektury **ArchUnit**, który **zatrzymuje build Maven**, jeśli:
1. którykolwiek pakiet sięga do klas z pakietu `..wewnetrzne..` innego modułu,
2. powstanie cykl zależności między modułami (`slices().matching("pl.uws.(*)..").should().beFreeOfCycles()`),
3. kontroler w `api` bezpośrednio wstrzykuje repozytorium JPA z pominięciem `*Api`.

---

### 3.3. Gdzie mieszkają reguły
Zgodnie z zasadą projektową: reguły krytyczne dla spójności trafiają do **bazy danych**, reguły biznesowe do **kodu modułu**, a reguły oparte na upływie czasu do **zadań cyklicznych**.

| Reguła (WF / WN) | Moduł-właściciel | Gdzie mieszka | Mechanizm |
|---|---|---|---|
| **WF-03, WN-02:** 0 podwójnych wypożyczeń tego samego egzemplarza | `wypozyczenia` | **Baza danych (PostgreSQL)** | Częściowy indeks unikalny `uq_aktywne_wypozyczenie_egzemplarza` na `wypozyczenie(egzemplarz_id)` dla statusów `OCZEKUJE_NA_ODBIOR`, `AKTYWNE`, `PRZETERMINOWANE` w transakcji ACID. |
| **WF-06:** Limit maks. 3 aktywnych wypożyczeń dla studenta | `wypozyczenia` | **Kod modułu** | `RegulyWypozyczen` zlicza aktywne/oczekujące wypożyczenia użytkownika w transakcji przed zapisem (z pominięciem roli `PRACOWNIK`); przy przekroczeniu rzuca wyjątek `422`. |
| **WF-08:** Blokada wypożyczania przy nieopłaconej karze | `wypozyczenia` (pyta `platnosci`) | **Kod modułu** | Wywołanie `PlatnosciApi.czyMaNieoplaconeKary(uzytkownikId)` przed zapisem wypożyczenia; obecność kary zwraca `422`. |
| **WF-05:** Wygaśnięcie nieodebranej rezerwacji po 24 h | `wypozyczenia` | **Zadanie cykliczne** | `WygasanieRezerwacjiZadanie` co **15 min** przełącza rekordy z `OCZEKUJE_NA_ODBIOR` i `termin_odbioru < NOW()` na `ANULOWANE` i zwalnia egzemplarz (`DOSTEPNY`). |
| **WF-07:** Wykrywanie przeterminowań i naliczanie kar | `wypozyczenia` + `platnosci` | **Zadanie cykliczne** | `WykrywaniePrzeterminowanZadanie` codziennie o **01:00** zmienia przeterminowane `AKTYWNE` na `PRZETERMINOWANE`, wywołuje `PlatnosciApi.naliczLubZaktualizujKare(...)` i zleca e-mail w `outbox`. |
| **WF-09, WN-03 (ADR-0002):** Brak podwójnych obciążeń i uzgadnianie płatności | `platnosci` | **Baza danych + zadanie cykliczne** | `UNIQUE(klucz_idempotencji)` i `UNIQUE(kara_id) WHERE status='OCZEKUJE'` w PostgreSQL + `UzgadnianiePlatnosciZadanie` co **5 min** odpytuje bramkę dla płatności `OCZEKUJE` > 2 min. |
| **WF-10:** Wysyłka e-maili w ciągu 60 s bez utraty wiadomości | `powiadomienia` | **Kod modułu + zadanie cykliczne** | Zapis do `outbox_wiadomosc` w jednej transakcji z operacją biznesową; `WysylkaOutboxZadanie` co **10 s** wysyła oczekujące wiadomości przez SMTP z ponawianiem (exponential backoff). |

---

### 3.4. Model danych
Klasy dziedziny z Rozdziału 2 przełożono na tabele PostgreSQL 16 z zachowaniem jednoznacznej własności (jeden moduł zapisuje do danej tabeli) oraz walidacji statusów na poziomie bazy (`CHECK`).

```mermaid
erDiagram
    UZYTKOWNIK ||--o{ WYPOZYCZENIE : "sklada"
    SPRZET ||--|{ EGZEMPLARZ : "posiada"
    EGZEMPLARZ ||--o{ WYPOZYCZENIE : "dotyczy"
    WYPOZYCZENIE ||--o| KARA : "generuje"
    KARA ||--o{ PLATNOSC : "oplacana_przez"

    UZYTKOWNIK {
        uuid id PK
        text oidc_subject UK
        text email UK
        text imie_nazwisko
        text rola "CHECK: STUDENT, PRACOWNIK, ADMINISTRATOR"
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
| `uzytkownik` | `uzytkownicy` | `UNIQUE(oidc_subject)`, `UNIQUE(email)`, `CHECK (rola IN ('STUDENT','PRACOWNIK','ADMINISTRATOR'))` |
| `sprzet`, `egzemplarz` | `katalog` | `UNIQUE(kod_qr)`, `UNIQUE(numer_seryjny)`, `CHECK (status IN ('DOSTEPNY','ZAREZERWOWANY','WYPOZYCZONY','SERWIS'))` |
| `wypozyczenie` | `wypozyczenia` | `CHECK (status IN ('OCZEKUJE_NA_ODBIOR','AKTYWNE','PRZETERMINOWANE','ZWROCONE','ANULOWANE'))` oraz **częściowy indeks unikalny (QS-1)**: `CREATE UNIQUE INDEX uq_aktywne_wypozyczenie_egzemplarza ON wypozyczenie (egzemplarz_id) WHERE status IN ('OCZEKUJE_NA_ODBIOR', 'AKTYWNE', 'PRZETERMINOWANE');` |
| `kara`, `platnosc`, `konfiguracja_kar` | `platnosci` | `UNIQUE(wypozyczenie_id)` na `kara`; `UNIQUE(klucz_idempotencji)` i `CHECK (status IN ('OCZEKUJE','OPLACONA','NIEUDANA'))` na `platnosc`; częściowy indeks unikalny dla maks. jednej aktywnej płatności `OCZEKUJE` na karę (`WHERE status = 'OCZEKUJE'`) |
| `outbox_wiadomosc` | `powiadomienia` | `CHECK (status IN ('NOWA','WYSLANA','BLAD'))`, indeks na `(status, nastepna_proba)` dla szybkiego odpytywania przez scheduler |

---

### 3.5. Schemat blokowy kluczowej operacji (ISO 5807)
Poniższy schemat przedstawia algorytm kluczowej operacji **„Zarezerwuj / wypożycz egzemplarz po skanie QR”** (`POST /api/wypozyczenia`) zgodnie z normą ISO 5807 (jeden blok *Początek*, decyzje zamknięte z wyjściami *Tak/Nie*, operacje od czasownika, każda ścieżka zakończona odpowiedzią HTTP i blokiem *Koniec*).

* **Wersja graficzna (ISO 5807, gotowa do odwzorowania w MS Visio jako `.vsdx`):**
  ![Schemat blokowy ISO 5807: Wypożyczenie egzemplarza po skanie QR](diagramy/schemat-blokowy-wypozyczenie.svg)
* **Wersja źródłowa w notacji Mermaid (dopuszczona w dokumentacji na zajęciach):**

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

    d3 -- "Tak" --> d4{"D4: Aktywne wypożyczenia < 3 lub rola = PRACOWNIK?"}
    d4 -- "Nie" --> out422b[/"Odpowiedź 422: Przekroczony limit 3 wypożyczeń"/]
    out422b --> end4(["Koniec"])

    d4 -- "Tak" --> op1["Zapisz wypożyczenie (OCZEKUJE_NA_ODBIOR) i ustaw egzemplarz = ZAREZERWOWANY (ACID)"]
    op1 --> d5{"D5: Zapis bez konfliktu indeksu unikalności (QS-1)?"}

    d5 -- "Nie" --> out409[/"Odpowiedź 409 Conflict: Sprzęt zajęty + lista wolnych egzemplarzy"/]
    out409 --> end5(["Koniec"])

    d5 -- "Tak" --> op2["Dodaj powiadomienie potwierdzające do tabeli outbox"]
    op2 --> out201[/"Odpowiedź 201 Created: Zarezerwowano (kod odbioru)"/]
    out201 --> end6(["Koniec"])
```

---

### 3.6. Strategia testów
Każdy scenariusz jakości (QS), decyzja architektoniczna (ADR) oraz kluczowa reguła biznesowa (WF) posiadają przypisany test z mierzalnym kryterium zaliczenia.

| Co sprawdzamy (QS, WF, ADR) | Test (co robi) | Poziom | Kryterium zaliczenia |
|---|---|---|---|
| **WF-02, WF-05, WF-06, WF-08** (reguły wypożyczeń) | Zestaw testów przypadków `P1`–`P9` z sekcji 3.7 (JUnit 5, bez bazy i sieci) | Jednostkowy | 100% ścieżek schematu blokowego i wartości granicznych przechodzi. |
| **WF-07** (naliczanie kar) | Obliczenie kwoty kary dla 0, 1 i 10 dni zwłoki przy różnych stawkach dziennych | Jednostkowy | Dokładna kwota co do grosza; 0 zł dla zwrotu w terminie. |
| **QS-1 / WN-02** (0 podwójnych wypożyczeń) | 20 wątków równocześnie (bariera `CountDownLatch`) wysyła `POST /api/wypozyczenia` dla tego samego `kodQr` na prawdziwym PostgreSQL 16 (Testcontainers) | Integracyjny (współbieżny) | Dokładnie **1** odpowiedź `201 Created`, **19** odpowiedzi `409 Conflict`, dokładnie **1** aktywny rekord w tabeli `wypozyczenie`, czas < 1 s dla 95%. |
| **QS-2 / WN-03 / ADR-0002** (opóźnienie bramki i utrata webhooka) | Atrapa bramki (WireMock) odpowiada po 35 s lub nie wysyła webhooka; uruchomienie `UzgadnianiePlatnosciZadanie` i ponowienie tego samego webhooka 3 razy | Integracyjny | Odpowiedź inicjacji `< 2 s`; po reconciliation status `OPLACONA`; 3× webhook nie tworzy duplikatu wpłaty (**0** podwójnych obciążeń). |
| **WF-10** (wysyłka e-maili przez outbox) | Utworzenie wypożyczenia z podpiętą atrapą SMTP (Mailpit / GreenMail) | Integracyjny | Wpis w `outbox_wiadomosc` powstaje w tej samej transakcji; wiadomość dociera w **< 60 s**; przy awarii SMTP jest ponawiana bez utraty. |
| **ADR-0001** (granice modularnego monolitu) | Testy **ArchUnit** weryfikujące brak cykli między modułami i zakaz odwołań do `..wewnetrzne..` | Architektury | **0** naruszeń granic modułów; build Maven przerywany przy naruszeniu. |
| **WN-01** (wydajność katalogu i skanu QR) | Test obciążeniowy (k6): 200 jednoczesnych użytkowników przegląda katalog i skanuje QR przez 5 min | Wydajnościowy | 95. percentyl czasu odpowiedzi **< 1 s**, 0% błędów `5xx`. |
| **WN-07, WN-08** (przepływ PWA + WCAG) | Testy **Playwright** na widoku mobilnym (375 px) + automatyczny audyt `axe-core`: skan QR (ręczny wpis) → 201, próba kolizji → 409, płatność kary → `OCZEKUJE` | E2E + dostępność | Wszystkie ścieżki przechodzą na mobile bez przewijania w poziomie; **0** krytycznych błędów WCAG 2.2 AA. |

---

### 3.7. Przypadki testowe ze schematu blokowego
Zestaw 9 przypadków testowych pokrywa **każde wyjście (Tak / Nie) każdej decyzji (`D1`–`D5`)** ze schematu blokowego (sekcja 3.5) oraz kluczowe **wartości graniczne**.

| Nr | Ścieżka (decyzje) | Dane wejściowe | Oczekiwany wynik |
|---|---|---|---|
| **P1** | `D1=Nie` | Student, `kodQr = "UWS-NIEISTNIEJE"` (lub egzemplarz w statusie `SERWIS`) | `404` / `422`, brak zapisu w bazie |
| **P2** | `D1=Tak → D2=Nie` | Student, dostępny `UWS-LAP-014`, `terminZwrotu = wczoraj` | `400 Bad Request`, niepoprawny termin |
| **P3** | `D1=Tak → D2=Nie` *(graniczny)* | Student, dostępny `UWS-LAP-014`, `terminZwrotu = dziś + 8 dni` (limit studenta: 7 dni) | `400 Bad Request`, przekroczony maks. okres 7 dni |
| **P4** | `D1=Tak → D2=Tak → D3=Nie` | Student z nieopłaconą karą 20,00 zł, dostępny `UWS-LAP-014`, `termin = dziś + 3 dni` | `422 Unprocessable Entity`, blokada za nieopłaconą karę |
| **P5** | `D1..D3=Tak → D4=Nie` | Student ma już **3** aktywne wypożyczenia, brak kar, dostępny `UWS-LAP-014` | `422 Unprocessable Entity`, osiągnięty limit 3 wypożyczeń |
| **P6** | `D1..D4=Tak → D5=Nie` | 2 równoczesne żądania na ten sam `UWS-LAP-014` (drugie trafia na konflikt indeksu) | `409 Conflict`, komunikat „Sprzęt zajęty” + lista wolnych egzemplarzy |
| **P7** | `D1..D5=Tak` *(graniczny – 3. szt. i 7. dzień)* | Student ma **2** aktywne wypożyczenia, brak kar, `UWS-LAP-014`, `termin = dziś + 7 dni` | `201 Created`, status `OCZEKUJE_NA_ODBIOR`, wpis w `outbox_wiadomosc` |
| **P8** | `D1..D5=Tak` *(graniczny – rola Pracownik)* | Pracownik uczelni ma **3** aktywne wypożyczenia, brak kar, `termin = dziś + 14 dni` | `201 Created`, status `OCZEKUJE_NA_ODBIOR` (pracownik ma limit 14 dni i brak limitu 3 szt.) |
| **P9** | `D1=Tak → D2=Nie` *(graniczny – pracownik)* | Pracownik uczelni, dostępny `UWS-LAP-014`, `terminZwrotu = dziś + 15 dni` | `400 Bad Request`, przekroczony maks. okres 14 dni |

---

### 3.8. Uwagi z przeglądu
W trakcie weryfikacji spójności między diagramem stanów (Rozdział 2) a schematem blokowym (Rozdział 3) doprecyzowano, że stan egzemplarza `SERWIS` odrzucany jest już w decyzji `D1` (przed sprawdzeniem limitów studenta), dzięki czemu użytkownik od razu otrzymuje właściwy komunikat o wyłączeniu sprzętu z obiegu zamiast mylącego błędu limitu.


---

## 4. Integracja, optymalizacja, wdrożenie, cykl życia i analiza ekonomiczna

### 4.1. Integracja z systemami zewnętrznymi i kontrakty API

#### Integracje zewnętrzne (zgodne z C4 Poziom 1)
| System zewnętrzny | Moduł i adapter | Protokół i uwierzytelnianie | Obsługa błędów i odporność | Tryb lokalny (`dev`) do implementacji i testów |
|---|---|---|---|---|
| **Microsoft Entra ID (SSO)** | `uzytkownicy` / `AdapterOidc` | OIDC / OAuth 2.0 (Authorization Code + PKCE) over HTTPS; weryfikacja podpisu JWT po kluczach JWKS | Cache kluczy JWKS (15 min); aktywne sesje działają do wygaśnięcia tokena; błędy przekierowania logowane i mapowane na czytelny ekran logowania | Lokalny filtr `dev` z przełącznikiem kont testowych (`Student`, `Pracownik`, `Administrator`) bez zewnętrznego konta uczelni |
| **Bramka płatności online** | `platnosci` / `AdapterBramkiPlatnosci` | REST/JSON over HTTPS (klucz API + nagłówek `Idempotency-Key`) + asynchroniczny Webhook podpisany HMAC-SHA256 | Timeout żądania 1,5 s → status `OCZEKUJE` (`202 Accepted`); weryfikacja podpisu HMAC; ponawianie zapytań reconciliation co 5 min (ADR-0002); awaryjne rozliczenie w kasie przez pracownika | Wbudowany lekki symulator bramki z przełącznikiem trybu: natychmiastowy webhook / opóźnienie 35 s / zgubiony webhook (do demonstracji QS-2) |
| **Serwer poczty uczelni (SMTP)** | `powiadomienia` / `AdapterSmtp` | SMTP over TLS (STARTTLS, port 587) | Wzorzec **Transactional Outbox** (`outbox_wiadomosc`): awaria SMTP nie cofa wypożyczenia; ponawianie co 10 s z rosnącym odstępem (backoff: 10 s, 30 s, 2 min, 10 min; alert po 5 nieudanych próbach) | Kontener **Mailpit** w Docker Compose (lokalny serwer SMTP + panel webowy na porcie `8025` do podglądu wysłanych wiadomości) |

#### Kontrakty wewnętrznego REST API (specyfikacja dla frontendu PWA i przyszłych klientów)
Wszystkie endpointy działają pod prefiksem `/api`, wymieniają dane w formacie `application/json` (UTF-8) i są udokumentowane automatycznie w **OpenAPI 3.1 (Swagger UI)**.

| Metoda i ścieżka | Rola | Opis operacji | Kody odpowiedzi |
|---|---|---|---|
| `GET /api/sprzet` | Zalogowany | Lista modeli sprzętu z filtrami (`kategoria`, `dostepne`, `szukaj`, `page`, `size`) | `200` |
| `GET /api/egzemplarze/qr/{kodQr}` | Zalogowany | Odczyt szczegółów egzemplarza po skanie QR wraz ze statusem i punktem odbioru | `200`, `404` |
| `POST /api/wypozyczenia` | Student, Pracownik | Utworzenie rezerwacji/wypożyczenia (`kodQr`, `planowanyTerminZwrotu`) w transakcji ACID | `201`, `400`, `404`, `409`, `422` |
| `GET /api/moje-wypozyczenia` | Zalogowany | Lista wypożyczeń użytkownika wraz z naliczonymi karami i aktywnymi płatnościami | `200` |
| `POST /api/wypozyczenia/{id}/anuluj` | Student, Pracownik | Anulowanie własnej rezerwacji w statusie `OCZEKUJE_NA_ODBIOR` (WF-05) | `200`, `404`, `409` |
| `POST /api/wypozyczenia/{id}/wydaj` | Pracownik wypoż. | Potwierdzenie fizycznego wydania po skanie QR (`OCZEKUJE_NA_ODBIOR` → `AKTYWNE`) | `200`, `403`, `409` |
| `POST /api/wypozyczenia/{id}/zwroc` | Pracownik wypoż. | Potwierdzenie fizycznego zwrotu po skanie QR (`AKTYWNE`/`PRZETERMINOWANE` → `ZWROCONE`) | `200`, `403`, `409` |
| `POST /api/platnosci` | Student, Pracownik | Inicjacja płatności kary z kluczem idempotencji (`karaId`) | `201`, `202`, `409`, `422` |
| `GET /api/platnosci/{id}` | Właściciel | Pobranie bieżącego statusu płatności (`OCZEKUJE` / `OPLACONA` / `NIEUDANA`) | `200`, `404` |
| `POST /api/webhook/platnosci` | Bramka (HMAC) | Asynchroniczne potwierdzenie statusu płatności z weryfikacją podpisu HMAC | `200`, `401` |
| `POST /api/katalog/egzemplarze` | Pracownik wypoż. | Dodanie nowego egzemplarza i wygenerowanie kodu QR (WF-11) | `201`, `400`, `403`, `409` |
| `PUT /api/admin/konfiguracja-kar` | Administrator | Aktualizacja stawki dziennej kary i limitów wypożyczeń (WF-12) | `200`, `400`, `403` |

---

### 4.2. Optymalizacja względem wymagań niefunkcjonalnych
Aby spełnić mierzalne progi wydajności (**WN-01: < 1 s dla 95% żądań**) i dostępności (**WN-04: 99,5%**) bez przekraczania budżetu (**OGR-2**), przewidziano następujące lekkie mechanizmy:

| Obszar | Mechanizm optymalizacji | Realizowane wymaganie |
|---|---|---|
| **Indeksy PostgreSQL** | Indeksy B-Tree na: `egzemplarz(kod_qr)`, `egzemplarz(sprzet_id, status)`, `wypozyczenie(uzytkownik_id, status)`, `wypozyczenie(status, planowany_termin_zwrotu)` (dla schedulera kar) oraz `outbox_wiadomosc(status, nastepna_proba)`. | WN-01, WF-01, WF-07 |
| **Paginacja i brak problemu N+1** | Wszystkie listy (`GET /api/sprzet`, `GET /api/moje-wypozyczenia`) są stronicowane (`size <= 50`) i pobierane zapytaniami z `JOIN FETCH` / projekcjami DTO. | WN-01 |
| **Pula połączeń i krótkie transakcje** | Pula połączeń **HikariCP** (domyślnie maks. 20 połączeń na instancję); żadne wywołanie HTTP do bramki płatności ani SMTP nie odbywa się wewnątrz otwartej transakcji bazodanowej. | QS-1, QS-2, WN-04 |
| **Cache po stronie przeglądarki / HTTP** | Zasoby statyczne PWA (JS/CSS/ikony) serwowane przez Nginx z długim `Cache-Control: immutable`; opisy katalogu z nagłówkiem `ETag`. Stan dostępności przy zapisie zawsze weryfikowany w bazie. | WN-01, WN-07 |
| **Asynchroniczność zadań w tle** | Wysyłka e-maili (`outbox`) i uzgadnianie płatności (`reconciliation`) działają w oddzielnych pulach wątków schedulera, nie obciążając obsługi żądań użytkowników. | QS-2, WF-10 |

---

### 4.3. Wdrożenie, eksploatacja, bezpieczeństwo (RODO) i dokumentacja

#### Architektura wdrożenia (Klaster uczelni w UE – OGR-3)
System wdrażany jest w postaci kontenerów **Docker** na maszynie wirtualnej / klastrze uczelni zlokalizowanym w Unii Europejskiej.

```mermaid
flowchart TB
    users["👤 Przeglądarki użytkowników<br/>(Desktop / Mobile PWA)"]

    subgraph campus["Infrastruktura uczelni (UE, RODO – OGR-3)"]
        nginx["Reverse Proxy Nginx<br/><i>[TLS 1.3 / Let's Encrypt]</i><br/>Routing / → frontend, /api → backend"]
        fe["Kontener: uws-frontend<br/><i>[React PWA, pliki statyczne]</i>"]
        be["Kontener: uws-backend<br/><i>[Java 21, Spring Boot 3.4]</i><br/>API + Moduły + Schedulery"]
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

#### Środowiska i potok CI/CD
* **Środowiska:**
  1. **Lokalne (`dev`):** uruchamiane jedną komendą (`docker compose up`) – zawiera `PostgreSQL 16`, `Mailpit`, `uws-backend` (profil `dev` z atrapą SSO i symulatorem bramki) oraz `uws-frontend`.
  2. **Testowe (`staging`):** serwer testowy na uczelni z konfiguracją testową OIDC i sandboxem bramki płatności.
  3. **Produkcyjne (`prod`):** klaster uczelni z certyfikatem TLS 1.3, automatycznymi migracjami **Flyway** przy starcie aplikacji i kopią zapasową przed wdrożeniem.
* **Potok CI/CD (GitHub Actions / GitLab CI):** każdy `push` / Pull Request uruchamia: kompilację Maven + TypeScript → testy jednostkowe (JUnit 5) → testy granic architektury (**ArchUnit**) → testy integracyjne (Testcontainers + PostgreSQL 16) → budowanie obrazów Docker → wdrożenie na `staging`, a po akceptacji na `prod`.

#### Bezpieczeństwo, RODO i obserwowalność
* **RODO (WN-06):** przetwarzanie wyłącznie niezbędnych danych z uczelnianego SSO (imię, nazwisko, e-mail, rola – zasada minimalizacji). Zadanie cykliczne raz w miesiącu anonimizuje dane osobowe w zakończonych i opłaconych wypożyczeniach starszych niż **12 miesięcy** (pozostawiając wyłącznie anonimowe statystyki wypożyczeń do raportów KPI).
* **Kopie zapasowe i ciągłość działania:** codzienny automatyczny backup `pg_dump` (godz. 02:00) kopiowany poza host bazy danych; docelowe parametry **RPO ≤ 24 h**, **RTO ≤ 2 h**.
* **Obserwowalność i alerty:** endpointy `Spring Boot Actuator` (`/actuator/health`, `/actuator/prometheus`), strukturalne logi JSON z identyfikatorem korelacji (`requestId`) oraz 3 kluczowe alerty dla administratora:
  1. liczba płatności w statusie `OCZEKUJE` starszych niż 15 min > 0 (degradacja bramki),
  2. liczba wiadomości w `outbox_wiadomosc` ze statusem `BLAD` > 5 (problem z SMTP),
  3. zajętość dysku bazy danych > 80% lub brak udanego backupu > 26 h.
* **Dokumentacja utrzymaniowa systemu:** w repozytorium utrzymywane są 4 żywe dokumenty: (1) specyfikacja **OpenAPI / Swagger** generowana z kodu, (2) niniejsza dokumentacja architektury i rejestr **ADR**, (3) `README.md` z instrukcją lokalnego uruchomienia krok po kroku, (4) krótki **Runbook operacyjny** (odtwarzanie z backupu, ręczne rozliczenie kary przy awarii bramki, rotacja kluczy OIDC/HMAC).

---

### 4.4. Cykl życia systemu i harmonogram MVP
Projekt realizowany jest w podejściu zwinnym **Agile / Scrum wspieranym praktykami DevOps (CI/CD)**, co umożliwia wczesne testowanie funkcji ze studentami i pracownikami wypożyczalni oraz minimalizuje ryzyko wykrycia błędów wymagań na produkcji.

```mermaid
flowchart LR
    f1["1. Planowanie<br/><i>zakres, budżet,<br/>ograniczenia</i>"] --> f2["2. Wymagania<br/><i>WF, WN, ASR,<br/>przypadki użycia</i>"]
    f2 --> f3["3. Projektowanie<br/><i>C4, ADR, UML,<br/>makiety WCAG</i>"]
    f3 --> f4["4. Implementacja<br/><i>pakiety modułów,<br/>Flyway, PWA</i>"]
    f4 --> f5["5. Testowanie<br/><i>JUnit, ArchUnit,<br/>QS-1/QS-2, E2E</i>"]
    f5 --> f6["6. Wdrożenie<br/><i>Docker, CI/CD,<br/>pilotaż uczelnia</i>"]
    f6 --> f7["7. Utrzymanie<br/><i>monitoring, RODO,<br/>poprawki</i>"]
    f7 -. "Informacja zwrotna<br/>i kolejne przyrosty" .-> f2
```

#### Harmonogram wdrożenia MVP (OGR-1: 4 miesiące = 8 sprintów dwutygodniowych)
| Okres | Sprinty | Zakres dostarczanego przyrostu | Kamień milowy |
|---|---|---|---|
| **Miesiąc 1** | Sprint 1–2 | Konfiguracja repozytorium, CI/CD, Docker Compose, migracje Flyway, logowanie OIDC + profil `dev`, moduł `katalog` (CRUD sprzętu i generowanie kodów QR) | Działający katalog i skan QR w środowisku `staging` |
| **Miesiąc 2** | Sprint 3–4 | Moduł `wypozyczenia` z indeksem unikalnym (QS-1), wydanie i zwrot QR przez pracownika, limity WF-06, automatyczne wygasanie 24 h, testy współbieżne i ArchUnit | Kompletny obieg wypożyczenia QR (0 podwójnych wypożyczeń) |
| **Miesiąc 3** | Sprint 5–6 | Moduł `platnosci` (naliczanie kar WF-07, blokada WF-08, webhooki HMAC + reconciliation z ADR-0002) oraz moduł `powiadomienia` (outbox + SMTP) | Pełny obieg kar, płatności online i e-maili |
| **Miesiąc 4** | Sprint 7–8 | Audyt i poprawki WCAG 2.2 AA, testy wydajnościowe (k6) i E2E (Playwright), 2-tygodniowy pilotaż w punkcie wypożyczalni, poprawki i uruchomienie produkcyjne | **Start produkcyjny MVP** przed nowym semestrem |

---

### 4.5. Analiza ekonomiczna

#### 1. Szacowany koszt wytworzenia MVP (CAPEX)
Zgodnie z ograniczeniem **OGR-1** (zespół 4 osób, 4 miesiące) oraz **OGR-4** (wyłącznie otwarte technologie open-source: Java, Spring Boot, React, PostgreSQL, Docker – koszt licencji oprogramowania = **0 zł**):

| Pozycja kosztowa | Założenie (model akademicki / zespół studencki*) | Wariant porównawczy (komercyjny / rynkowy) |
|---|---|---|
| Zespół wytwórczy (4 osoby × 4 mies.) | Praca własna zespołu projektowego / grant uczelniany (np. 4 × 20 h/tydz. ≈ 1 280 roboczogodzin; wycena projektowa 50 zł/h) = **64 000 zł** | 4 × 12 000 zł/mies. (koszt rynkowy junior/mid) = **192 000 zł** |
| Etykiety z kodami QR na sprzęt (druk + naklejki termotransferowe, ok. 500 egz.) | **600 zł** | **600 zł** |
| Licencje oprogramowania (Java 21, Spring Boot, React, PostgreSQL, Docker, Nginx) | **0 zł** (open-source) | **0 zł** (open-source) |
| Szkolenie pracowników wypożyczalni i pilotaż (8 h) | **1 400 zł** | **2 400 zł** |
| **Łączny koszt wytworzenia (CAPEX)** | **66 000 zł** | **195 000 zł** |

*\*W realiach projektu realizowanego na uczelni przez zespół studencki faktyczny wydatek gotówkowy uczelni może ograniczyć się do etykiet QR i zasobów infrastruktury, jednak do rzetelnej oceny opłacalności (ROI) uwzględniono pełną wycenę czasu pracy.*

#### 2. Miesięczny koszt utrzymania (OPEX) – weryfikacja limitu OGR-2 (≤ 2 000 zł/mies.)
| Pozycja kosztowa | Opis / założenie | Koszt miesięczny |
|---|---|---|
| Hosting na klastrze uczelni (UE) | Alokacja VM (4 vCPU, 8 GB RAM, 100 GB SSD + przestrzeń na backupy) – rozliczenie wewnętrzne IT | **450 zł** |
| Utrzymanie, aktualizacje i wsparcie (SLA) | Ok. 8 h/mies. dyżuru utrzymaniowego (aktualizacje bezpieczeństwa, monitoring alertów) | **720 zł** |
| Prowizje bramki płatności online | Założenie: ok. 60 opłaconych kar/mies. × średnio 25 zł = 1 500 zł obrotu × 1,5% prowizji + ew. abonament konta | **120 zł** |
| Domena uczelniana, certyfikat TLS, SMTP, SSO | Subdomena uczelni, Let's Encrypt, istniejące Entra ID i serwer poczty uczelni | **0 zł** |
| **Suma miesięcznego utrzymania (OPEX)** | **Zapas względem limitu OGR-2 (2 000 zł/mies.): 710 zł/mies. (35,5%)** | **1 290 zł / mies.** |

* **Całkowity koszt posiadania (TCO) w horyzoncie 3 lat (wariant akademicki):** `66 000 zł + 36 × 1 290 zł` = **112 440 zł**.

#### 3. Analiza korzyści i zwrotu z inwestycji (ROI)
Wprowadzenie systemu UWS eliminuje ręczną ewidencję papierową/Excel i generuje mierzalne oszczędności operacyjne dla uczelni:

| Źródło korzyści | Szacunek roczny | Wartość roczna (szacunkowa) |
|---|---|---|
| **Oszczędność czasu pracowników wypożyczalni** | Skan QR skraca obsługę wydania/zwrotu z ok. 4 min do 30 s; przy 3 000 wypożyczeń/rok oszczędność ≈ **175 h/rok** + brak ręcznego sprawdzania terminów i pisania ponagleń (≈ **125 h/rok**) = **300 h/rok** × 70 zł/h | **21 000 zł / rok** |
| **Redukcja zagubionego i nierozliczonego sprzętu** | Pełna identyfikowalność egzemplarzy QR i blokada konta (WF-08) ograniczają straty o min. 2–3 urządzenia rocznie (np. laptop/projektor/zestaw audio) | **12 000 zł / rok** |
| **Wyższa ściągalność kar za zwłokę** | Automatyczne naliczanie (WF-07) i płatność 1 kliknięciem online (WF-09) zwiększają terminową ściągalność kar i rotację sprzętu | **9 000 zł / rok** |
| **Łączne szacowane korzyści roczne** | *(dodatkowo korzyść niematerialna: realizacja celu biznesowego **+30% wypożyczeń** i lepsze wykorzystanie majątku uczelni)* | **42 000 zł / rok** |

* **Zysk netto rocznie po pokryciu OPEX:** `42 000 zł − (12 × 1 290 zł)` = `42 000 zł − 15 480 zł` = **26 520 zł / rok**.
* **Szacowany czas zwrotu inwestycji (Payback Period):** `66 000 zł / 26 520 zł` ≈ **2,5 roku** (ok. 30 miesięcy).
* **ROI w horyzoncie 3 lat:** `((3 × 42 000 zł − 112 440 zł) / 112 440 zł) × 100%` ≈ **+12,1%** (projekt osiąga dodatni zwrot finansowy już w 3. roku eksploatacji, przy jednoczesnym spełnieniu rygorystycznego budżetu utrzymania OGR-2 i wymogów prawnych RODO oraz WCAG 2.2 AA).
