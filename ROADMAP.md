# ROADMAP

Zakres: pierwsze stabilne wydanie. Zadania i błędy: GitHub Issues; grupy wydań: Milestones. Nie twórz BACKLOG.md ani TODO.md. SemVer jest niezależny od dojrzałości.

Zaznacz `[x]` wyłącznie po potwierdzeniu kryterium, dodając na końcu ` | evidence: https://github.com/OWNER/REPO/pull/123` (również issue, commit lub actions/runs). Dowód musi potwierdzać kryterium; sam link nie jest dowodem. Cofnij zaznaczenie, jeśli dowód utracił ważność. Szablon nie jest dowodem działania pakietu.

`python scripts/roadmap_progress.py` oblicza postęp jako udział spełnionych kryteriów oraz najwyższy kolejny w pełni ukończony etap od M0. Jest to miara realizacji kryteriów, nie nakładu pracy ani jakości. M8 oznacza utrzymanie po M7; dalsze wydania planuj w Issues/Milestones.

## M0 Koncepcja

- [ ] M0.1 Uzgodniono cel, odbiorców i zakres
- [ ] M0.2 Uzgodniono kryteria akceptacji MVP

## M1 Architektura

- [ ] M1.1 Walidacja struktury przechodzi
- [ ] M1.2 Uzgodniono rzeczywiste interfejsy i zależności

## M2 MVP

- [ ] M2.1 Działa minimalny przepływ użytkownika
- [ ] M2.2 Test dymny rzeczywistego MVP przechodzi

## M3 Implementacja

- [ ] M3.1 Zaimplementowano funkcje zakresu wydania
- [ ] M3.2 Testy jednostkowe i przypadki brzegowe przechodzą

## M4 Walidacja

- [ ] M4.1 Testy integracyjne i regresyjne na platformach docelowych przechodzą
- [ ] M4.2 Zweryfikowano bezpieczeństwo, licencje i zależności

## M5 Użyteczność

- [ ] M5.1 Instalacja i przykład działają w czystym środowisku
- [ ] M5.2 Dokumentacja odpowiada rzeczywistemu API lub interfejsowi

## M6 Stabilizacja

- [ ] M6.1 Zweryfikowano kontrakt, SemVer i migracje
- [ ] M6.2 Bramki wydania oraz niezależny review zakończone

## M7 Wydanie stabilne

- [ ] M7.1 Autoryzowane stabilne wydanie z identyfikowalnym artefaktem jest dostępne
- [ ] M7.2 Instalacja wydanego artefaktu i test odbiorcy przechodzą

## Najbliższe pakiety prac

**Wersja planu:** 1.0.0 · **Data:** 2026-12-03 · **Priorytet:** SZABLON (standard po pilotażu)
**Szacunek:** 1–2 po pilotażu PR do odbioru zaplanowanego zakresu. To liczba pakietów pracy, nie procent gotowości ani gwarancja wydania.

### Punkt wyjścia

Repozytorium wzorcowe, nie biblioteka. Ma `ROADMAP.md`, walidator postępu i walidatory szkieletu/dokumentacji.

Wersja źródłowa zapisana w metadanych: `0.1.0`.

Źródła: [main a4882dba19](https://github.com/MatPomGit/repo-template-lib/commit/a4882dba1962048b4664127dc4010d2d58a918e3) · [README](https://github.com/MatPomGit/repo-template-lib/blob/a4882dba1962048b4664127dc4010d2d58a918e3/README.md) · [PROJECT_STATE.yaml](https://github.com/MatPomGit/repo-template-lib/blob/a4882dba1962048b4664127dc4010d2d58a918e3/PROJECT_STATE.yaml).

### Kolejność realizacji

1. **Rola wzorcowa.** Po pilotażu na dwóch bibliotekach porównać, które kroki rzeczywiście się powtarzają. Ujednolicić tylko wypełnianie metadanych i kryteria odbioru.
2. **Weryfikacja.** Przetestować na dwóch tymczasowych instancjach: pusty szkielet i instalowalna biblioteka. Walidator nie może traktować placeholderów ani zielonego scaffold CI jako gotowego pakietu.
3. **Odbiór i dalszy zakres.** Aktualizować inne repozytoria przy ich najbliższym zadaniu. Bez masowej migracji i bez przymusowego przenoszenia istniejących `docs/roadmap.md`.

### Kryterium zamknięcia

Walidatory obu instancji przechodzą i rozróżniają szkielet od działającego pakietu. Brak masowych zmian w istniejących repozytoriach.
