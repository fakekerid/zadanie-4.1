# Minutnik

Minutnik Pomodoro zbudowany w Avalonia (.NET 10). Spełnia siedem zasad jednocześnie:
1. Czas pracy: 25 minut (edytowalny)
2. Czas przerwy: 5 minut (edytowalny)
3. Jeden przycisk Start/Pauza i jeden Reset
4. Widoczny licznik ukończonych cykli
5. Przerwa startuje automatycznie po pracy
6. Czas wyświetlany w formacie `mm:ss`
7. Interfejs po polsku, nazwy w kodzie po angielsku

---

## Liczby z lekcji 3a — 26.11.2026 — Antigravity (Claude Sonnet 4.5)

### Tokeny — pierwsza wiadomość (Tokenizer Playground, Xenova/gpt-4 / cl100k_base, 26.11.2026)

- **Po polsku:** 163 tokeny (461 znaków)
- **Po angielsku:** 102 tokeny (499 znaków)

### Okno kontekstu i maksymalna długość odpowiedzi

- Model: **Claude Sonnet 4.5**
- Okno kontekstu: **200 000 tokenów** (źródło: https://platform.claude.com/docs/en/about-claude/models/overview)
- Maksymalna długość odpowiedzi: **64 000 tokenów** (źródło: https://platform.claude.com/docs/en/about-claude/models/overview)

---

## Wynik próby z polem długości (kultura systemowa: pl-PL)

**Wpisano `25,5`:** Zapis poprawny — `double.TryParse` rozpoznało przecinek jako separator dziesiętny (kultura pl-PL). Minutnik ustawił się na 25 minut 30 sekund i ruszył.

**Wpisano `25.5`:** Zapis niepoprawny — `double.TryParse` nie rozpoznało kropki jako separatora dziesiętnego w kulturze pl-PL (tam kropka to separator tysięcy). Parsowanie się nie powiodło (`ok=False, val=0`), więc minutnik cofnął się do wartości domyślnej 25 minut.

---

## Rozbiór promptu z pokazu (Zadanie 4.1)

Źródło: `prompt.txt` z lekcji [Na żywo: agent buduje aplikację](https://ttcmd.vercel.app/moduly/02-warsztat/na-zywo-agent-buduje-aplikacje).

Klasyfikacja każdej pozycji merytorycznej z `prompt.txt` (w nawiasach numery fizycznych linii w bloku `<pre>`):

1. **(linia 1)** `Build a desktop flashcard application called "Fiszki" for learning vocabulary.` → **CO** (co ma powstać)
   *(linia 3 `Stack — fixed, do not change it:` — nagłówek sekcji)*
2. **(linia 4)** `- C# on .NET 8, WPF, Windows.` → **JAK** (język, framework, system)
3. **(linie 5–6)** `- Create the project in the current directory (it is already created and empty). The project name is Fiszki.` → **JAK** (gdzie plik/projekt i jego nazwa)
4. **(linie 7–8)** `- No external NuGet packages unless you decide one is truly necessary. If you add one, record why in DECISIONS.md.` → **JAK** (ograniczenie bibliotek i zapis decyzji)
   *(linia 10 `Functional requirements:` — nagłówek sekcji)*
5. **(linie 11–13)** `1. The user can create decks (for example "Angielski — unit 3") and delete them. In the Polish UI a deck is called "zestaw" (plural "zestawy") — do not use the word "talia".` → **CO**
6. **(linie 14–15)** `2. Inside a deck the user can add, edit and delete cards. A card has a front (question) and a back (answer).` → **CO**
7. **(linie 16–23)** `3. Review mode: the app shows the front of a card and a text box where the user types the answer... Cards marked "Nie umiem" must come back sooner than cards marked "Umiem". How much sooner — you decide.` → **CO**
8. **(linie 24–25)** `4. Everything persists between runs of the application. Storage format and location — you decide.` → **CO**
9. **(linie 26–27)** `5. The list of decks shows, for each deck, how many cards are due for review today.` → **CO**
10. **(linie 28–30)** `6. On first run the app must not start empty: create three example decks, each pre-filled with a few sample cards...` → **CO**
11. **(linie 31–33)** `7. The app has an "Instrukcja" button. It shows, in Polish, a short guide...` → **CO**
12. **(linie 34–35)** `8. All UI text is in Polish, with correct diacritics (ą ć ę ł ń ó ś ź ż), wherever Polish spelling requires them.` → **CO**
   *(linia 37 `Rules:` — nagłówek sekcji)*
13. **(linie 38–40)** `- Do not ask questions. When something is unspecified, decide yourself and record the decision in DECISIONS.md in the project directory — one line per decision, each naming the alternative you rejected.` → **JAK** (sposób pracy agenta i plik `DECISIONS.md`)
14. **(linie 41–43)** `- The task is done when dotnet build finishes with no errors and dotnet run starts the application. Verify this yourself before you finish; you may close the window afterwards.` → **PO CZYM POZNAĆ, ŻE SKOŃCZONE**
15. **(linie 44–45)** `- At the end, write README.md in Polish: how to run the application, and what you did not manage to do.` → **JAK** (jak udokumentować wynik w `README.md`)

**Podsumowanie liczbowe (punkty merytoryczne / fizyczne niepuste linie bez nagłówków sekcji):**
- **Co ma powstać (`CO`):** 9 punktów (26 fizycznych linii)
- **Jak (`JAK`):** 5 punktów (10 fizycznych linii)
- **Po czym poznać, że skończone (`PO CZYM POZNAĆ`):** 1 punkt (3 fizyczne linie)

Najmniej jest zdań mówiących **po czym poznać, że skończone** — jest tylko jedno ogólne kryterium techniczne (`dotnet build` + uruchomienie przez `dotnet run`), bez żadnych kryteriów sprawdzających działanie poszczególnych wymagań z listy.

---

## Reset w środku przerwy — decyzja o liczniku cykli

- **Co program robi dzisiaj:** Sprawdzone w `MainWindow.axaml.cs` (`OnResetClick`) oraz przez uruchomienie aplikacji po ukończeniu 1 cyklu pracy (`Ukończone cykle: 1`): naciśnięcie `Reset` w trakcie fazy `Przerwa` zatrzymuje zegar, przełącza fazę z powrotem na `Praca` z pełnym czasem pracy i przyciskiem `Start`, a licznik `Ukończone cykle: 1` oraz lista `Historia cykli:` **pozostają bez zmian (nie są zerowane)**.
- **Czyja to decyzja:** **Decyzja modelu** — żadna z siedmiu zasad podanych w lekcji 3a nie określała, co ma się stać z licznikiem cykli przy resecie w trakcie przerwy, więc model w commicie `94e41a5` sam zdecydował, by w `OnResetClick` nie zerować pola `_cycles`.
- **Moja odpowiedź (jaka zasada powinna obowiązywać):** Przy resecie w środku przerwy licznik ukończonych cykli **ma zostać zachowany**, ponieważ cykl pracy przed przerwą został już w całości ukończony i przerwanie samego odpoczynku nie powinno go kasować.
