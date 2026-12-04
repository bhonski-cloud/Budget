# Budget Monitoring

Repozytorium do śledzenia, planowania i analizy budżetu w formacie Markdown, zoptymalizowane pod kątem współpracy z asystentami AI (Gemini / Gemini CLI).

## Struktura projektu

- `instruction.md` – zestaw reguł analitycznych, formatowania tabel oraz wytycznych dla AI.
- `data/RRRR/` – pliki miesięczne (`RRRR-MM.md`) oraz prognozy kwartalne/roczne.
- `categories/chart-of-accounts.md` – słownik kategorii przychodów, kosztów stałych i zmiennych.
- `templates/monthly-template.md` – czysty szablon do tworzenia nowego miesiąca rozliczeniowego.

## Sposób pracy (Workflow)

1. Na początku miesiąca skopiuj `templates/monthly-template.md` do `data/RRRR/RRRR-MM.md`.
2. Uzupełniaj wartości planowane (`Plan`) oraz rzeczywiste (`Wykonanie`).
3. W lokalnym terminalu uruchamiaj **Gemini CLI**, wskazując `instruction.md` jako kontekst do automatycznego przeliczania odchyleń i aktualizacji prognoz.
