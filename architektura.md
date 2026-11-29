# Dokumentacja projektu: Uczelniana Wypożyczalnia Sprzętu (UWS)

**Zespół:** *(uzupełnijcie imiona i nazwiska członków zespołu)*  
**Temat projektu:** Uczelniana Wypożyczalnia Sprzętu (kody QR, płatności online, kary za zwłokę)

---

## 1. Architektura systemu

### 1.1. Kontekst i cel biznesowy
System obsługuje wypożyczanie sprzętu uczelnianego (np. laptopy, projektory, aparaty fotograficzne, zestawy audio) studentom i pracownikom. Zastępuje ręczne prowadzenie ewidencji papierowej/arkuszowej, eliminując rozbieżności między stanem fizycznym a ewidencją oraz automatyzując rozliczanie kar za zwłokę.

* **Cel biznesowy:** zwiększenie liczby wypożyczeń o **30%** w ciągu 12 miesięcy od wdrożenia przy zachowaniu pełnej kontroli nad stanem fizycznym sprzętu i terminowością zwrotów.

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