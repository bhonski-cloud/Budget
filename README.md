# Budget Monitoring

Repozytorium do śledzenia, planowania i analizy budżetu w formacie Markdown. Jest przeznaczone do współpracy z asystentami AI, w tym ChatGPT, Gemini i Gemini CLI.

## Struktura projektu

- `instruction.md` – główne zasady pracy asystenta AI, analizy danych, formatowania i edycji plików.
- `data/RRRR/` – pliki miesięczne (`RRRR-MM.md`) oraz prognozy kwartalne i roczne.
- `categories/chart-of-accounts.md` – słownik kategorii przychodów, kosztów stałych i zmiennych oraz oszczędności i inwestycji.
- `templates/monthly-template.md` – szablon do tworzenia nowego miesiąca rozliczeniowego.

## Rozpoczęcie pracy

1. Zapoznaj się z plikiem `instruction.md` oraz słownikiem `categories/chart-of-accounts.md`.
2. Na początku miesiąca skopiuj `templates/monthly-template.md` do katalogu odpowiedniego roku, nadając plikowi nazwę `RRRR-MM.md` (np. `2027-01.md`).
3. Uzupełniaj wartości planowane (`Plan`) oraz rzeczywiste (`Wykonanie`) zgodnie ze strukturą szablonu.
4. Przechowuj prognozy kwartalne i roczne w katalogu odpowiedniego roku.

## Praca z asystentem AI

### ChatGPT

Jeśli repozytorium GitHub jest podłączone do ChatGPT i dostępne są narzędzia umożliwiające odczyt i zapis plików:

1. Poproś ChatGPT o analizę, podsumowanie, prognozę lub aktualizację wskazanego okresu.
2. ChatGPT powinien przed rozpoczęciem pracy sprawdzić aktualne pliki w repozytorium, w szczególności `instruction.md`, słownik kategorii oraz właściwe pliki planu i wykonania.
3. Możesz zlecać aktualizację danych i analiz bezpośrednio w repozytorium. Po wykonaniu zmian poproś o wskazanie zmodyfikowanych plików i podsumowanie zmian.
4. Przed zatwierdzeniem istotnych zmian sprawdź ich treść w GitHub.

Jeśli repozytorium nie jest dostępne w danej rozmowie, prześlij odpowiednie pliki lub wklej ich treść. Asystent nie powinien deklarować zapisania zmian, jeśli faktycznie ich nie wykonał.

### Gemini i Gemini CLI

Możesz korzystać z Gemini lub Gemini CLI, przekazując `instruction.md` jako kontekst pracy. W terminalu uruchamiaj Gemini CLI w katalogu repozytorium, aby asystent mógł analizować pliki budżetowe i – zależnie od konfiguracji narzędzia – proponować lub wykonywać ich aktualizacje.

## Zasady prowadzenia budżetu

- Wszystkie kwoty zapisuj w PLN.
- Zachowuj kody i nazwy kategorii zgodne z `categories/chart-of-accounts.md`.
- Rozróżniaj plan od rzeczywistego wykonania.
- Nie traktuj przelewów między własnymi rachunkami jako przychodów ani kosztów.
- Oszczędności i inwestycje raportuj oddzielnie od kosztów operacyjnych.
- Nie zmieniaj danych historycznych ani planu rocznego bez wyraźnego polecenia.
- Szczegółowe reguły obliczeń, kontroli jakości, raportowania i edycji znajdują się w `instruction.md`.
