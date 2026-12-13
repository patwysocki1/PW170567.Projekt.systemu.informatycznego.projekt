# Projekt systemu informatycznego – Uczelniana Wypożyczalnia Sprzętu (UWS)

* **Temat nr 2:** *Wypożyczalnia sprzętu (kody QR, płatności online, kary za zwłokę)*
* **Autor:** Patryk Wysocki, nr albumu: 170567

## Struktura repozytorium
* [`architektura.md`](architektura.md) – kompletny dokument projektu w **5 rozdziałach** zgodnie z wymaganiami przedmiotu i szablonem analitycznym (wymagania `WF`/`WN`/`OGR`, diagramy UML i C4 w notacji Mermaid, decyzje `ADR`, makiety, model danych, schemat blokowy, strategia testów, cykl życia i analiza ekonomiczna).
* [`makiety/`](makiety/) – niskopoziomowe makiety lo-fi (widok mobilny 375 px zgodny z WCAG 2.2 AA, źródła `.svg` oraz wyeksportowane obrazy `.png`):
  * [`ekran-1-skaner-wypozyczenie.png`](makiety/ekran-1-skaner-wypozyczenie.png) – skaner QR i formularz wypożyczenia,
  * [`ekran-2-blad-409-zajety.png`](makiety/ekran-2-blad-409-zajety.png) – ekran błędu `409 Conflict` z listą alternatywnych egzemplarzy,
  * [`ekran-3-moje-wypozyczenia-kara.png`](makiety/ekran-3-moje-wypozyczenia-kara.png) – lista wypożyczeń, kara za zwłokę i status płatności `OCZEKUJE` (`ADR-0002`).
* [`diagramy/`](diagramy/) – schemat blokowy operacji wypożyczenia po skanie QR (norma ISO 5807):
  * [`schemat-blokowy-wypozyczenie.mmd`](diagramy/schemat-blokowy-wypozyczenie.mmd) – źródło w notacji Mermaid,
  * [`schemat-blokowy-wypozyczenie.png`](diagramy/schemat-blokowy-wypozyczenie.png) – wyrenderowany obraz PNG (ze źródła `.svg`).
* `2.zip` – gotowa paczka do oddania na zajęcia zawierająca `architektura.md`, schemat blokowy `.mmd` oraz wszystkie obrazy `.png`.

## Status rozdziałów
- [x] **Rozdział 1: Wymagania** (problem i cel biznesowy `+30%`, słownik z przypadkami granicznymi i systemami zewnętrznymi, `WF-01`–`WF-14`, `WN-01`–`WN-09`, `OGR-1`–`OGR-6`, diagram przypadków użycia UML w Mermaid)
- [x] **Rozdział 2: Architektura** (`ASR-1`–`ASR-3`, scenariusze jakości `QS-1` i `QS-2`, taktyki, diagramy C4 L1–L3, śledzenie `ASR`, `ADR-0001` i `ADR-0002`, weryfikacja „Co jeśli…”)
- [x] **Rozdział 3: Interfejs użytkownika** (kluczowy przypadek użycia, diagram klas z enumeracjami, maszyny stanów `Wypozyczenie` i `Platnosc`, tabela stan → ekran, diagramy sekwencji z gałęziami `alt`, 3 makiety `.png`, lista kontrolna WCAG 2.2 AA, test makiety)
- [x] **Rozdział 4: Implementacja** (stos technologiczny, 5 pakietów modułów + ArchUnit, rozmieszczenie reguł, model danych ER z `HISTORIA_WYPOZYCZENIA` i `CHECK`, schemat blokowy ISO 5807 w `.mmd`/`.png`, strategia testów + `P1`–`P9`, integracje, kontrakty REST API, optymalizacja, wdrożenie i RODO)
- [x] **Rozdział 5: Cykl życia i analiza ekonomiczna** (Agile/Scrum + DevOps, fazy i produkty, harmonogram MVP, utrzymanie po wdrożeniu, kto korzysta i kto płaci, CAPEX/OPEX/TCO, korzyści, Payback ~2,5 roku, ROI `+12,1%`)
