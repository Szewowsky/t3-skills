---
name: rada
description: Użyj tylko, gdy użytkownik napisze „rada” albo wywoła /rada. Trzy modele od różnych dostawców w T3 Code recenzują spec, wynik grilla, pomysł na ficzer lub kod.
---

# Rada

Rada daje **pokrycie**: różne rodziny modeli łapią różne błędy. Uwagę potwierdza sprawdzenie w kodzie lub dokumencie; liczba członków, którzy ją zgłosili, jest tylko wskazówką, gdzie patrzeć najpierw.

Ty jesteś **leadem**: piszesz brief, weryfikujesz i scalasz. Oceny i uwagi pochodzą wyłącznie od członków rady.

## Skład

Sugerowany skład domyślny (trzy różne rodziny modeli):

| Członek | Dostawca w T3 | Model | Effort |
| --- | --- | --- | --- |
| Claude Opus | `claudeAgent` | `claude-opus-5-6` | `xhigh` |
| GPT Astra | `codex` | `gpt-6.3-astra` | `medium` |
| Gemini Neon | `antigravity` | `gemini-4-neon` | `high` |

Zasady doboru składu przed pierwszą delegacją:
- Raz w wątku wywołaj `orchestrator_capabilities`, żeby sprawdzić dostępnych dostawców, modele i nazwy opcji effortu.
- Jeśli użytkownik w wiadomości wskazał własnych członków, modele lub effort, użyj jego wyboru.
- Jeśli wszyscy członkowie z sugerowanego składu są dostępni, uruchom radę od razu w tym składzie.
- Jeśli któregoś dostawcy lub modelu z tabeli brakuje, nie podmieniaj go po cichu: dobierz z `orchestrator_capabilities` propozycję zastępczą (najmocniejszy dostępny model od każdego podpiętego dostawcy, z możliwie różnych rodzin modeli i wysokim obsługiwanym effortem), pokaż ją użytkownikowi i poczekaj na potwierdzenie lub zamiennik.

## Kroki

1. **Przygotuj przedmiot.** Ustal, co rada ocenia: plik speca, notatkę z grilla, pomysł albo diff. Członek startuje bez historii tej rozmowy, więc pomysł, który istnieje tylko w rozmowie, spisz w całości do briefu. Przy kodzie najpierw napraw znane problemy i uruchom testy, żeby rada dostała aktualny stan.

2. **Napisz jeden brief dla wszystkich.** Każdy członek dostaje identyczny tekst:
   - co oceniamy i jaki cel ma to osiągnąć,
   - decyzje, które już zapadły, z dopiskiem, że rada przyjmuje je jako dane,
   - co jest poza zakresem,
   - ścieżki do pliku i repo,
   - tryb pracy: „Tylko recenzja. Czytaj repo, pliki zostaw bez zmian, pracuj sam.”,
   - format odpowiedzi: pierwsza linia `OCENA: x/10`, potem numerowane uwagi, każda z miejscem (plik lub sekcja), problemem i konkretną propozycją zmiany, albo „Brak uwag”.

3. **Uruchom radę.** Po ustaleniu składu i nazw opcji effortu z `orchestrator_capabilities`, w jednej wiadomości wyślij `delegate_task` do każdego członka z `role: "review"`, `mode: "async"` i wybranym `target`.

4. **Weryfikuj na bieżąco.** Gdy przychodzi odpowiedź, sprawdź każdą uwagę w kodzie lub dokumencie i oznacz ją jako potwierdzoną albo odrzuconą z powodem. Pliki edytujesz dopiero, gdy wszyscy członkowie skończyli czytać. Błąd, timeout lub odpowiedź bez oceny zapisz jako `brak oceny`.

5. **Scal.** Zrób jedną listę bez duplikatów. Przy każdej uwadze podaj, kto ją zgłosił i wynik weryfikacji. Dodaj tabelę ocen:

   ```markdown
   ## Rada

   Rundy: 2

   | Członek | Runda 1 | Runda 2 |
   | --- | --- | --- |
   | Claude Opus | 7/10 | 9/10 |
   | GPT Astra | 8/10 | 9/10 |
   | Gemini Neon | 6/10 | brak oceny |
   ```

6. **Rozstrzygnij poprawki.**
   - **Spec, grill, pomysł:** pokaż użytkownikowi najwyżej 5 potwierdzonych uwag w grupie „teraz”, resztę w grupie „później”, i poczekaj na jego wybór. Nanieś tylko wybrane.
   - **Kod:** potwierdzone uwagi nanieś sam i uruchom testy. Uwagę, która zmienia zachowanie produktu widoczne dla użytkownika, przekaż użytkownikowi do decyzji.

7. **Powtórz rundę.** Po naniesieniu zmian wyślij każdemu członkowi nowy `delegate_task` z aktualnym przedmiotem oraz listą: co naniesiono, co odrzucono i dlaczego. Uwagi poszerzające zakres trafiają do „później”. Prowadź kolejne rundy bez własnego limitu, dopóki runda przynosi nowe potwierdzone uwagi i nanoszone są zmiany; zakończ, gdy runda nie przynosi nowej potwierdzonej uwagi, nie naniesiono żadnych zmian, użytkownik zamyka radę albo osiągnięto limit rund (tur) podany przez użytkownika w prompcie.
