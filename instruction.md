# Instrukcje dla asystenta AI (Budget Monitoring)

Podczas analizy i edycji plików w tym repozytorium stosuj poniższe zasady:

1. **Kontekst nadrzędny:** Przed wygenerowaniem raportu lub aktualizacją liczb sprawdź słownik kategorii w `categories/chart-of-accounts.md` oraz bieżący plan roczny w `data/`.
2. **Jednostki i waluta:** Wszystkie kwoty podawaj w **PLN** z dokładnością do dwóch miejsc po przecinku (lub pełnych złotych, jeśli tabela dotyczy prognoz rocznych).
3. **Format raportowania odchyleń:** Każda tabela porównawcza musi zawierać kolumny:
   `| Kategoria | Plan (PLN) | Wykonanie (PLN) | Odchylenie (PLN) | Odchylenie (%) |`
4. **Interpretacja znaków:**
   - Dla **przychodów**: wynik dodatni (`+`) oznacza nadwyżkę ponad plan (korzystne).
   - Dla **kosztów**: wynik dodatni (`+`) oznacza przekroczenie budżetu (niekorzystne), wynik ujemny (`-`) oznacza oszczędność.
5. **Zasady edycji plików (Gemini CLI):** Nie usuwaj historycznych wpisów z zamkniętych miesięcy. Nowe podsumowania dopisuj w sekcji `## Analiza i wnioski` na dole odpowiedniego pliku miesięcznego.
