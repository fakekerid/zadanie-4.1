# Dziennik weryfikacji — minutnik

## 2026-12-17 — weryfikacja wsteczna (Zadanie 4.1)
- Sprawdzone: `dotnet build` (`Minutnik.csproj`) → `0 błędów`, `0 ostrzeżeń`.
- Sprawdzone: uruchomienie `Minutnik.exe` — początkowy stan pokazuje fazę `Praca`, `25:00`, `Ukończone cykle: 0`, pustą listę `Historia cykli:` i przycisk `Start`.
- Sprawdzone: po wpisaniu `0,05` (3 s) i kliknięciu `Reset`, następnie `Start` i `Pauza`, zegar odlicza co sekundę w dół, przełącza etykiety `Start` → `Pauza` → `Wznów`, a po zakończeniu fazy `Praca` licznik rośnie do `Ukończone cykle: 1`, dopisuje `10:17 — cykl 1` do historii i automatycznie uruchamia fazę `Przerwa`.
- Sprawdzone: naciśnięcie `Reset` w środku fazy `Przerwa` zatrzymuje zegar, przywraca fazę `Praca` (`00:03`, przycisk `Start`) i pozostawia `Ukończone cykle: 1` bez zerowania.
- Sprawdzenie pięciu zdań „Kiedy …, to …” z [docs/co-mial-robic.md](docs/co-mial-robic.md): **3 z 5 zdań** (zdania 1, 2 i 3) dało się sprawdzić od razu przez zwykłe uruchomienie programu, natomiast **2 z 5 zdań** (zdanie 4 o końcu 25 minut pracy oraz zdanie 5 o resecie w środku przerwy) nie dało się sprawdzić od razu na domyślnych ustawieniach bez odczekania 25 minut i wymagały skrócenia czasu pracy w polu wejściowym do `0,05` min (3 s).
- Nie wiadomo: co się stanie z zegarem po zakończeniu pełnych 5 minut przerwy w działającej aplikacji (w kodzie `OnTimerTick` zatrzymuje timer i wraca do `Praca`, ale w teście GUI zatrzymaliśmy przerwę przed końcem przyciskiem `Reset`).
