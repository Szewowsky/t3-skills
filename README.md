# t3-skills

**Dwa skille do pracy wielomodelowej w T3 Code: jeden prowadzi recenzję w trzy różne modele naraz, drugi rozdaje gotowe tickety i scala kod.**

| Skill | Wywołanie | Co robi |
| --- | --- | --- |
| **`rada`** | `rada` lub `/rada` | Wysyła spec, wynik grilla, pomysł albo kod do recenzji trzem różnym rodzinom modeli naraz, weryfikuje każdą uwagę w repo, scala listę bez duplikatów i prowadzi kolejne rundy aż do czystego wyniku. |
| **`t3-tickety`** | `/t3-tickety` | Sprawdza, które gotowe tickety nie wchodzą sobie w drogę, proponuje dostawców, modele i effort, rozsyła pracę do osobnych worktree, scala commity, puszcza testy i sprząta po sobie. |

> **Rozszerzenie do paczki skilli Matta Pococka:** [mattpocock/skills](https://github.com/mattpocock/skills).
> Paczka Matta prowadzi od pomysłu przez spec do ticketów. Tutaj dokładamy warstwę wielomodelową z T3 Code: **`rada`** robi twardą recenzję przed i po implementacji, a **`t3-tickety`** rozdziela gotowe tickety między wybranych agentów. Paczka jest niezależna, nie należy do oficjalnego repo Matta i nie kopiuje z niego plików.

## Skill 1: `rada`

**Jeden model łatwo przeoczy własne ślepe plamki. Trzy różne rodziny modeli łapią inne błędy.**

Piszesz `rada` (albo `/rada`) po napisaniu specu, po grillu, przy pomyśle na ficzer albo po zmianach w kodzie. Twój agent zostaje **leadem**: pisze jeden wspólny brief, wysyła go równolegle do trzech niezależnych recenzentów, a potem sam weryfikuje w kodzie lub dokumencie każdą uwagę, którą zgłosili. Na końcu dostajesz jedną scaloną listę bez duplikatów i tabelę ocen po rundach.

### Jak to wygląda

```text
Ty      rada

Agent   Wysyłam identyczny brief do rady: Claude Opus, GPT Astra, Gemini Neon.
        (recenzja read-only, bez historii tego wątku)

        ## Rada
        Rundy: 1

        | Członek     | Runda 1 |
        | ---         | ---     |
        | Claude Opus | 7/10    |
        | GPT Astra   | 8/10    |
        | Gemini Neon | 7/10    |

        Potwierdzone uwagi - teraz:
        1. [GPT Astra, Gemini Neon] Sekcja "API koszyka": brak obsługi
           równoległego zapisu - potwierdzone w src/cart.ts, proponuję
           klucz idempotencyjny.
        2. [Claude Opus] Sekcja "Migracja": krok 3 zakłada kolumnę,
           która powstaje dopiero w kroku 5 - potwierdzone.

        Odrzucone po sprawdzeniu w repo:
        - [Gemini Neon] Brak walidacji waluty - odrzucone, walidator
          działa już w src/money.ts:42.

        Później (poza zakresem):
        - [Claude Opus] Eksport historii koszyka do CSV.

        Które z grupy "teraz" mam nanieść przed rundą 2?

Ty      1 i 2.
```

Po naniesieniu wybranych zmian lead wysyła kolejną rundę z aktualnym stanem i listą tego, co weszło, a co zostało odrzucone i dlaczego. Rundy lecą do momentu, aż nie pojawiają się nowe potwierdzone uwagi, zamkniesz radę albo padnie limit rund podany w prompcie (np. `rada na 2 rundy`).

### Skład rady (dynamiczny z sugerowanym domyślnym)

W `skills/rada/SKILL.md` wpisany jest mój domyślny skład - trzy różne rodziny modeli:

| Członek | Dostawca w T3 | Model | Effort |
| --- | --- | --- | --- |
| Claude Opus | `claudeAgent` | `claude-opus-5-5` | `xhigh` |
| GPT Astra | `codex` | `gpt-6.3-astra` | `medium` |
| Gemini Neon | `antigravity` | `gemini-4-neon` | `high` |

Jak agent dobiera skład u Ciebie:

1. Przed pierwszą delegacją wywołuje `orchestrator_capabilities` i sprawdza, jakich dostawców i modele naprawdę masz podpięte w T3 Code.
2. Jeśli masz ten sam zestaw, rusza od razu bez dodatkowych pytań.
3. Jeśli któregoś dostawcy lub modelu u Ciebie brakuje, agent **nie podmienia go po cichu** - proponuje najmocniejszy dostępny model od każdego podpiętego dostawcy (z różnych rodzin modeli) i czeka na Twoje potwierdzenie.
4. W każdej chwili możesz podać skład ręcznie w wiadomości (np. `rada: tylko Claude i Codex, max 2 rundy`) albo podmienić 3 wiersze w swoim `skills/rada/SKILL.md`.

### Jak `rada` rozstrzyga poprawki

- **Spec, grill, pomysł:** agent pokazuje najwyżej 5 potwierdzonych uwag w grupie „teraz”, resztę w grupie „później”, i czeka na Twój wybór. Nanosi tylko wybrane.
- **Kod:** potwierdzone uwagi agent nanosi sam i puszcza testy. Jeśli uwaga zmienia zachowanie produktu widoczne dla użytkownika, oddaje ją najpierw Tobie do decyzji.

## Skill 2: `t3-tickety`

**Jeden agent robi tickety po kolei. Ten skill robi z niego kierownika zespołu.**

Masz kilka gotowych ticketów. `/t3-tickety` sprawdza, które nie wchodzą sobie w drogę, proponuje dla każdego osobnego agenta z dobranym modelem i effortem, rozsyła pracę do osobnych kopii repo, a potem scala wyniki, puszcza testy i sprząta po sobie. Ty podejmujesz jedną decyzję: kto robi co.

### Jak to wygląda

```text
Ty      /t3-tickety

Agent   Z 5 ticketów 3 mogą iść równolegle. 04 i 05 czekają na API z 01.

        01  Kontrakt API koszyka       Claude   mocny model    effort high
            ustala API dla 04 i 05, błąd tutaj kosztuje najwięcej
        02  Ekran pustego koszyka      Codex    szybki model   effort low
            jeden widok, zero zależności
        03  Eksport zamówień do CSV    Gemini   średni model   effort medium
            osobny moduł, nie dotyka plików 01 i 02

        Uruchomić tę konfigurację równolegle, robić po jednym tickecie
        czy zmienić dostawców, modele lub effort?

Ty      Uruchom.
```

To przykład. Lista dostawców i modeli zależy od tego, co masz podpięte w T3 Code, a agent czyta ją na żywo, zanim cokolwiek zaproponuje.

Po Twoim „Uruchom” dzieje się reszta:

1. Każdy ticket dostaje własnego agenta i własny worktree (osobną kopię roboczą repo), więc agenci nie nadpisują sobie plików.
2. Gdy agent wraca, kierownik porównuje jego diff z kryteriami ticketu i scala commity pojedynczo do jednej gałęzi.
3. Na połączonym kodzie idzie build i testy. Jeśli coś pęka, worktree zostaje do diagnozy.
4. Po zielonych testach skill usuwa tylko te worktree, których praca jest już na gałęzi, i raportuje to, co zostało do wyjaśnienia.

### Po co dobierać wykonawcę do ticketu

- **Koszt.** Ekran z jednym przyciskiem nie potrzebuje najdroższego modelu na najwyższym efforcie.
- **Ryzyko.** Ticket, który ustala API dla trzech kolejnych, zasługuje na najmocniejszego wykonawcę, jakiego masz.
- **Czas.** Trzy niezależne tickety robią się naraz, a nie w kolejce.
- **Hamulec.** Równolegle idzie tylko to, co da się zaimplementować i przetestować osobno. Gdy jeden ticket ustala kontrakt dla drugiego, skill ustawia je po kolei.

## Cały flow: od pomysłu do scalonego kodu

Tak z tego korzystam. Kroki 1, 2, 4 i 6 to skille Matta, a oba skille z tej paczki spinają recenzję i wykonanie:

```mermaid
flowchart LR
    A["/grilling"] --> B["/to-spec"]
    B --> C["/rada<br/>recenzja specu"]
    C --> D["/to-tickets"]
    D --> E{{"audyt ticketów<br/>lub /rada"}}
    E --> F["/t3-tickety"]
    F --> G["/rada lub /code-review"]
```

| Krok | Co uruchamiam | Co z tego wychodzi |
| --- | --- | --- |
| 1 | `/grilling` | Wspólne zrozumienie, co budujemy |
| 2 | `/to-spec` | Spec zapisany w trackerze |
| 3 | `rada` | Recenzja specu w 3 modelach, zweryfikowana w repo i dopięta w rundach |
| 4 | `/to-tickets`, potem audyt ticketów | Tickety z zależnościami i granicami plików |
| 5 | `/t3-tickety` | Kod z każdego ticketu scalony na jednej gałęzi |
| 6 | `rada` albo `/code-review` | Końcowy przegląd całości przed mergem |

### 1. Grill: ustalam, co chcę zrobić

Uruchamiam `/grilling` i opisuję pomysł. Agent zadaje pytania rundami, do każdego daje swoją rekomendację, a fakty z kodu sprawdza sam. Kończymy, gdy nie zostaje żadna decyzja podjęta po cichu.

### 2. Spec: plan na bazie grilla

W tym samym wątku uruchamiam `/to-spec`. Skill nie pyta od nowa, tylko spisuje to, co ustaliliśmy: problem, rozwiązanie, historyjki użytkownika, decyzje implementacyjne, decyzje o testach i to, co jest poza zakresem.

### 3. Recenzja specu: `rada`

Wpisuję `rada`. Każdy członek rady startuje bez historii rozmowy z grilla, więc widzi tylko to, co naprawdę trafiło do specu i do repo. Wszystko, co było „oczywiste” w rozmowie, ale nie zostało zapisane, wychodzi tutaj - zanim trzy agenty zaczną pisać kod.

Jeśli wolisz lżejszy audyt jednym modelem w osobnym wątku, wystarczy ten prompt:

```text
Przeczytaj spec w <ścieżka do specu>. Nie poprawiaj go. Wypisz:
1. Luki: decyzje, których brakuje, żeby zacząć implementację.
2. Sprzeczności między sekcjami.
3. Założenia o kodzie, które nie zgadzają się z repo. Sprawdź je w plikach.
4. Rzeczy, które powinny być poza zakresem, a są w środku.
Do każdego punktu podaj cytat ze specu i propozycję poprawki.
```

### 4. Tickety i audyt zależności

Uruchamiam `/to-tickets`. Skill tnie spec na pionowe plastry: każdy ticket przechodzi przez wszystkie warstwy, da się go sprawdzić osobno i ma wpisane, które tickety go blokują.

Przed rozesłaniem pracy warto rzucić okiem na zależności innym modelem albo przez `rada`:

```text
Przeczytaj spec w <ścieżka do specu> i tickety w <katalog z ticketami>. Sprawdź:
1. Czy każda historyjka ze specu ma swój ticket.
2. Czy każdy ticket da się zrobić i przetestować bez pozostałych, poza tymi z "Blocked by".
3. Czy zależności są kompletne i nie tworzą pętli.
4. Które tickety dotykają tych samych plików, więc nie powinny iść równolegle.
Do każdej uwagi podaj numer ticketu i propozycję poprawki.
```

Punkt 4 jest tu najważniejszy, bo od niego zależy, co w następnym kroku pójdzie równolegle.

### 5. Implementacja: `/t3-tickety`

| Sytuacja | Czego użyć |
| --- | --- |
| Jeden ticket albo łańcuch, w którym każdy czeka na poprzedni | `/implement` Matta, po kolei w jednym wątku |
| Kilka niezależnych ticketów, ten sam agent i model do wszystkich | `/implement-spec` Matta, który rozdaje pracę swoim podagentom |
| Kilka niezależnych ticketów i chcesz sam dobrać wykonawcę do każdego | `/t3-tickety` |

### 6. Przegląd przed mergem

Na scalonej gałęzi odpalam `rada` (gdy zmiana jest większa i chcę trzy pary oczu z różnych rodzin modeli) albo `/code-review` (gdy wystarczy jeden model).

## Instalacja

Cała paczka (`rada` + `t3-tickety`) jedną komendą:

```bash
npx skills add Szewowsky/t3-skills
```

Tylko jeden wybrany skill:

```bash
npx skills add Szewowsky/t3-skills --skill rada
npx skills add Szewowsky/t3-skills --skill t3-tickety
```

Żeby pominąć pytania instalatora i dodać skille od razu dla wybranych agentów (dodaj `-g`, jeśli chcesz zainstalować globalnie dla wszystkich projektów):

```bash
npx skills add Szewowsky/t3-skills -a claude-code -a codex -a gemini-cli -y
```

Każdy skill to pojedynczy plik `SKILL.md` w otwartym formacie, więc wszystkie agenty czytają tę samą treść:

| Agent | Gdzie lądują skille |
| --- | --- |
| Codex | `.agents/skills/<nazwa>/` |
| Gemini CLI | `.agents/skills/<nazwa>/` |
| Claude Code | `.claude/skills/<nazwa>`, dowiązanie do katalogu wyżej |
| Inny agent | `npx skills add Szewowsky/t3-skills -a <agent>` albo ręczna kopia katalogu `skills/<nazwa>/` |

Po instalacji:
- `rada` wywołujesz wpisując `rada` lub `/rada` (skill odpala się tylko na wyraźne wywołanie, nie uruchamia się sam),
- `t3-tickety` wywołujesz jako `/t3-tickety` albo pisząc agentowi, że chcesz rozdać tickety w T3.

## Wymagania

- **T3 Code.** Oba skille korzystają z jego narzędzi `orchestrator_capabilities` (lista dostępnych dostawców, modeli i opcji effortu) oraz `delegate_task` (zlecenie recenzji albo pracy w osobnym worktree). [T3 Code](https://github.com/pingdotgg/t3code) to aplikacja do sterowania Claude Code, Codex, Gemini i innymi agentami z jednego miejsca. Skille działają u tego agenta, którego w niej uruchomisz, o ile ma dostęp do tych dwóch narzędzi.
- **Co najmniej dwóch dostawców modeli (najlepiej trzech)** dla `rada` - cała wartość rady bierze się z różnych rodzin modeli, które łapią inne klasy błędów.
- **Repo w Git** z testami pod jedną komendą dla `/t3-tickety`. Sama `rada` zadziała także na pojedynczym pliku specu albo pomyśle spisanym w rozmowie.
- **Tickety z kryteriami odbioru** (dla `/t3-tickety`). U mnie robi je paczka Matta - instalacja jest w [jego README](https://github.com/mattpocock/skills#installation-30-second-setup), w Claude Code to:

  ```bash
  claude plugin install mattpocock-skills@claude-plugins-official
  ```

  Potem raz w każdym repo uruchom `/setup-matt-pocock-skills`.

## Pytania

**Czy to działa bez T3 Code?**
Nie. Bez `delegate_task` agent nie ma jak zlecić recenzji ani ticketu innemu dostawcy modeli. Do samych ticketów w jednym dostawcy (Claude Code lub Codex) użyj `/implement-spec` Matta.

**Co, jeśli nie mam tych samych modeli, co w sugerowanym składzie `rada`?**
Nic się nie wysypie i nic nie podmieni się po cichu. Agent najpierw sprawdza `orchestrator_capabilities`, widzi dokładnie Twoje podpięte modele, proponuje najmocniejszy dostępny skład z różnych rodzin i czeka na Twoje „OK”. Jeśli chcesz zapisać swój stały zestaw, podmień 3 wiersze w `skills/rada/SKILL.md`.

**Czy `rada` działa na dwóch dostawcach albo z limitem rund?**
Tak. Możesz dopisać wymagania wprost w wiadomości, np. `rada na 2 rundy, Claude i Codex`.

**Czy `rada` sama nadpisze mój spec albo kod?**
Przy specu, grillu i pomyśle nigdy nie edytuje bez Twojego wyboru - najpierw pokazuje zweryfikowane uwagi w grupach „teraz” i „później”. Przy kodzie sama nanosi potwierdzone poprawki techniczne i puszcza testy, ale każdą zmianę widoczną dla użytkownika najpierw oddaje Tobie do decyzji. Recenzenci zawsze pracują wyłącznie w trybie tylko do odczytu.

**Czy muszę mieć paczkę Matta Pococka?**
Nie. `rada` działa na dowolnym specu, pomyśle, notatce albo diffie w kodzie. `/t3-tickety` potrzebuje ticketów, z których da się wyczytać kryteria odbioru i zależności - format z `/to-tickets` pasuje najlepiej, ale inne też przejdą.

**Mogę dać wszystkie tickety jednemu dostawcy?**
Tak. `/t3-tickety` najpierw pokazuje propozycję, a Ty możesz zmienić dostawców, modele i effort albo wybrać pracę po jednym tickecie.

## Język

Oba skille są napisane po polsku, więc agent prowadzi tę część pracy po polsku. Jeśli pracujesz po angielsku, przetłumacz `SKILL.md` - każdy plik ma po kilkadziesiąt linijek.

## Licencja

MIT, zobacz [LICENSE](LICENSE). Paczka [mattpocock/skills](https://github.com/mattpocock/skills) ma własną licencję MIT i własnego autora.
