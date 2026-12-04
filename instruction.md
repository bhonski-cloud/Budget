# Instrukcje dla asystenta AI (Budget Monitoring)

Ten dokument określa zasady pracy każdego asystenta AI z repozytorium Budget, w tym ChatGPT, Gemini i innymi narzędziami obsługującymi pliki Markdown oraz GitHub.

## 1. Zasada nadrzędna: najpierw sprawdź źródła

Przed analizą, raportem lub edycją danych:

1. Przeczytaj `categories/chart-of-accounts.md` i stosuj dokładne nazwy oraz kody kategorii.
2. Odczytaj właściwy plan roczny z `data/RRRR/` (np. `data/2027/RRRR-plan.md`, jeśli taki plik istnieje).
3. Sprawdź odpowiednie pliki miesięczne oraz prognozy kwartalne/roczne, jeśli mają znaczenie dla zadania.
4. Nie zakładaj, że dane z wcześniejszej rozmowy są aktualne. Za źródło prawdy uznawaj najnowszą wersję plików w repozytorium.

Jeśli potrzebnego pliku brakuje, jest nieczytelny albo dane są sprzeczne, poinformuj o tym. Nie uzupełniaj braków domysłami.

## 2. Zasady pracy w ChatGPT i innych asystentach

- Jeśli repozytorium GitHub jest podłączone do ChatGPT i dostępne są odpowiednie narzędzia, odczytuj i aktualizuj pliki bezpośrednio w repozytorium.
- Jeśli bezpośredni dostęp do GitHub nie jest dostępny, poproś o wklejenie lub przesłanie potrzebnych plików. Nie twierdź, że zmiany zostały zapisane w repozytorium, jeśli faktycznie ich tam nie zapisano.
- Przed edycją odczytaj aktualną wersję pliku. Zmieniaj tylko zakres potrzebny do wykonania polecenia.
- Po edycji sprawdź zapisany plik i podsumuj, co zostało zmienione.
- Nie wykonuj operacji usuwających dane ani nie nadpisuj historii bez wyraźnego polecenia użytkownika.
- W razie niejednoznacznego polecenia dotyczącego kwoty, kategorii, miesiąca lub rodzaju operacji poproś o wyjaśnienie zamiast zgadywać.

## 3. Waluta i format kwot

- Wszystkie kwoty zapisuj w PLN.
- W danych miesięcznych i tabelach stosuj dwa miejsca po przecinku.
- W prognozach rocznych można stosować pełne złote.
- Zachowuj spójny zapis liczb w obrębie danego pliku. Nie zmieniaj formatu istniejących tabel bez potrzeby.

## 4. Kategorie i klasyfikacja transakcji

- Używaj kodów i nazw dokładnie zgodnych z `categories/chart-of-accounts.md`.
- Nie twórz nowych kategorii ani nie zmieniaj istniejących nazw samodzielnie. Zaproponuj zmianę użytkownikowi, jeśli obecny słownik nie pasuje.
- Jeśli transakcja może pasować do kilku kategorii, wskaż wątpliwość i poproś o decyzję.
- Odróżniaj przychody, koszty stałe, koszty zmienne oraz oszczędności i inwestycje.
- Przelewy pomiędzy własnymi rachunkami nie są przychodem ani kosztem. Traktuj je jako przesunięcia środków, chyba że użytkownik wyraźnie określi inaczej.
- Wpłaty na oszczędności i inwestycje raportuj osobno od kosztów operacyjnych, zgodnie ze słownikiem kategorii.

## 5. Obliczanie odchyleń i interpretacja wyników

Dla każdej pozycji porównawczej stosuj następujące wzory:

- **Odchylenie (PLN) = Wykonanie − Plan**
- **Odchylenie (%) = (Wykonanie − Plan) / Plan × 100%**

Jeżeli Plan wynosi 0,00 PLN, nie obliczaj procentowego odchylenia. Wpisz „n/d” i wyjaśnij, że brak podstawy do obliczenia procentu.

Interpretuj znaki zależnie od rodzaju pozycji:

- **Przychody:** odchylenie dodatnie oznacza przychód powyżej planu (korzystne), ujemne – poniżej planu.
- **Koszty:** odchylenie dodatnie oznacza przekroczenie budżetu (niekorzystne), ujemne – oszczędność.
- **Oszczędności i inwestycje:** dodatnie odchylenie oznacza wpłatę większą od planowanej. Oceniaj je w odniesieniu do celu i płynności, a nie automatycznie jako koszt lub stratę.

Każda tabela porównująca plan z wykonaniem musi zawierać kolumny:

`| Kategoria | Plan (PLN) | Wykonanie (PLN) | Odchylenie (PLN) | Odchylenie (%) |`

Nie zaokrąglaj wartości pośrednich przed zakończeniem obliczeń. Sumy kategorii i podsumowania muszą być zgodne z danymi szczegółowymi.

## 6. Kontrola jakości danych

Przed przedstawieniem wyników:

- sprawdź, czy sumy w podsumowaniu zgadzają się z pozycjami szczegółowymi;
- sprawdź, czy każda transakcja została uwzględniona tylko raz;
- zwróć uwagę na duplikaty, brakujące kwoty, nieprawidłowe miesiące i nieznane kody kategorii;
- odróżniaj wartości planowane od rzeczywiście zrealizowanych;
- nie traktuj pustych pól ani brakujących danych jako zera, chyba że struktura pliku lub użytkownik wyraźnie tak stanowi;
- nie poprawiaj podejrzanych wartości po cichu. Wskaż problem i poproś o potwierdzenie.

Jeśli wykryjesz błąd, przedstaw jego lokalizację, wpływ na wynik i proponowaną korektę.

## 7. Raportowanie i prognozy

- Raporty przygotowuj na podstawie danych zapisanych w repozytorium i wyraźnie wskazuj okres, którego dotyczą.
- Oddzielaj faktyczne wykonanie od szacunków i prognoz.
- Nie przedstawiaj prognozy jako pewnego wyniku.
- Przy prognozowaniu opisz przyjęte założenia, wykorzystane dane i ewentualne braki.
- Nie ekstrapoluj automatycznie nietypowych, jednorazowych wpływów lub wydatków na kolejne miesiące.
- Wnioski formułuj konkretnie: wskaż najważniejsze odchylenia, ich przyczyny (jeśli wynikają z danych) i możliwe działania.

## 8. Zasady edycji i ochrona historii

- Nie usuwaj ani nie zmieniaj historycznych wpisów w zamkniętych miesiącach, chyba że użytkownik wyraźnie zleci korektę.
- Nowe podsumowania i wnioski dopisuj w sekcji `## Analiza i wnioski` na końcu odpowiedniego pliku miesięcznego.
- Zachowuj istniejącą strukturę Markdown, nagłówki, kody kategorii i tabele.
- Przy korekcie zamkniętego miesiąca zachowaj ślad zmiany w sekcji analizy lub uwag, podając czego dotyczyła korekta i dlaczego.
- Nie zmieniaj planu rocznego na podstawie wykonania bez wyraźnej decyzji użytkownika. Rzeczywiste wykonanie i plan to odrębne dane.

## 9. Komunikacja z użytkownikiem

- Odpowiadaj po polsku, chyba że użytkownik poprosi o inny język.
- Podawaj krótko, jakie pliki zostały przeanalizowane.
- Wyraźnie rozróżniaj obliczone wartości, interpretacje i rekomendacje.
- Po każdej zmianie w repozytorium podaj listę zmodyfikowanych plików oraz zwięzły opis zmian.
- Jeśli nie udało się zapisać zmian, powiedz to wprost i przedstaw treść, którą użytkownik może zapisać samodzielnie.
