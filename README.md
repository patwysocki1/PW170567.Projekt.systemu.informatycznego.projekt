# Projekt systemu informatycznego – Uczelniana Wypożyczalnia Sprzętu (UWS)

Repozytorium zawiera kompletną dokumentację projektową przygotowaną na przedmiot **Projekt systemu informatycznego** (temat: *Uczelniana Wypożyczalnia Sprzętu – kody QR, płatności online, kary za zwłokę*).

## Struktura repozytorium
* [`architektura.md`](architektura.md) – główny dokument projektu (wszystkie 4 rozdziały, wymagania WF/WN/OGR, diagramy UML i C4 w notacji Mermaid, decyzje ADR, strategia testów, wdrożenie, cykl życia i analiza ekonomiczna).
* [`makiety/`](makiety/) – niskopoziomowe makiety lo-fi (SVG, widok mobilny 375 px zgodny z WCAG 2.2 AA):
  * [`ekran-1-skaner-wypozyczenie.svg`](makiety/ekran-1-skaner-wypozyczenie.svg) – skaner QR i formularz wypożyczenia,
  * [`ekran-2-blad-409-zajety.svg`](makiety/ekran-2-blad-409-zajety.svg) – ekran błędu `409 Conflict` z listą alternatywnych egzemplarzy,
  * [`ekran-3-moje-wypozyczenia-kara.svg`](makiety/ekran-3-moje-wypozyczenia-kara.svg) – lista wypożyczeń, kara za zwłokę i status płatności `OCZEKUJE` (ADR-0002).
* [`diagramy/`](diagramy/) – dodatkowe diagramy graficzne:
  * [`schemat-blokowy-wypozyczenie.svg`](diagramy/schemat-blokowy-wypozyczenie.svg) – schemat blokowy operacji wypożyczenia po skanie QR w normie ISO 5807.

## Status rozdziałów
- [x] **Rozdział 1:** Architektura systemu (wymagania WF/WN, przypadki użycia, słownik, motory, ASR, scenariusze jakości, C4 L1–L3, ADR-0001, ADR-0002, weryfikacja „Co jeśli…”)
- [x] **Rozdział 2:** Interfejs użytkownika (diagram klas, maszyna stanów, diagramy sekwencji z gałęziami `alt`, makiety lo-fi, lista kontrolna WCAG 2.2 AA)
- [x] **Rozdział 3:** Implementacja i testowanie (stos technologiczny, pakiety modułów, rozmieszczenie reguł, model danych ER z `CHECK` i indeksami, schemat blokowy ISO 5807, strategia testów, przypadki testowe `P1`–`P9`)
- [x] **Rozdział 4:** Integracja, optymalizacja, wdrożenie, cykl życia i analiza ekonomiczna (integracje, kontrakty REST API, optymalizacja, diagram wdrożenia, RODO, harmonogram MVP, CAPEX/OPEX/ROI)
