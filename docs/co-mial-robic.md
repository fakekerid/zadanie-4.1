# Co miał robić minutnik (spisane po fakcie z uruchomionej aplikacji)

## Co robi

1. Program pokazuje aktualną fazę (`Praca` albo `Przerwa`) oraz pozostały czas w formacie `mm:ss` (domyślnie `25:00`).
2. Program pozwala wpisać długość czasu pracy (domyślnie `25` min) i długość przerwy (domyślnie `5` min) w polach tekstowych przed startem fazy (z przecinkiem jako separatorem dziesiętnym w kulturze `pl-PL`, np. `0,05`).
3. Program pozwala rozpocząć odliczanie przyciskiem `Start`, zatrzymać je przyciskiem `Pauza` oraz wznowić przyciskiem `Wznów`.
4. Program pozwala przerwać bieżącą sesję i wrócić do początku fazy `Praca` przyciskiem `Reset`.
5. Program pokazuje licznik ukończonych cykli (`Ukończone cykle: N`) oraz listę `Historia cykli:` z godziną zakończenia i numerem cyklu (`HH:mm — cykl N`).
6. Program automatycznie przełącza się po zakończeniu fazy `Praca` w fazę `Przerwa`, zwiększając licznik cykli o 1 i dopisując wpis do historii.
7. Program zatrzymuje odliczanie po zakończeniu fazy `Przerwa` i ustawia gotową fazę `Praca` z przyciskiem `Start`.

## Czego nie robi

- Program nie odtwarza dźwięku ani powiadomienia systemowego po zakończeniu pracy lub przerwy.
- Program nie zapisuje historii cykli ani ustawionych czasów na dysk po zamknięciu okna.
- Program nie uruchamia kolejnego cyklu `Praca` automatycznie po zakończeniu przerwy.
- Program nie zeruje licznika `Ukończone cykle:` ani listy `Historia cykli:` po naciśnięciu przycisku `Reset`.
- Program nie pozwala edytować ani usuwać pojedynczych wpisów z listy `Historia cykli:`.

## Po czym poznam

1. Kiedy uruchomię program bez zmieniania pól, to na ekranie widać fazę `Praca`, czas `25:00`, `Ukończone cykle: 0`, pustą listę `Historia cykli:` i przycisk `Start`.
2. Kiedy wpiszę w pole czasu pracy `0,05`, nacisnę `Reset` i potem `Start`, to zegar ustawia się na `00:03`, przycisk zmienia napis na `Pauza`, a czas odlicza się co sekundę w dół.
3. Kiedy w trakcie odliczania nacisnę `Pauza`, to odliczanie zatrzymuje się, przycisk zmienia napis na `Wznów`, a po jego ponownym kliknięciu odliczanie idzie dalej od zatrzymanej sekundy.
4. Kiedy skończy się dwadzieścia pięć minut pracy, to przerwa zaczyna się bez klikania, licznik `Ukończone cykle:` rośnie o 1 i w `Historia cykli:` pojawia się wpis `HH:mm — cykl 1`.
5. Kiedy w środku przerwy nacisnę `Reset`, to odliczanie zatrzymuje się, wraca faza `Praca` z czasem pracy i przyciskiem `Start`, a licznik `Ukończone cykle:` zachowuje dotychczasową wartość.

## Do ustalenia

- Co ma się stać z licznikiem ukończonych cykli (i historią), kiedy użytkownik naciśnie `Reset` w środku przerwy — czy ma zostać, czy się wyzerować?
- Czy zmiana liczby w polach `Czas pracy (min):` lub `Czas przerwy (min):` przed kliknięciem `Start` ma od razu odświeżać wyświetlany czas bez konieczności klikania `Reset`?
- Jak program powinien reagować na błędny wpis w polu długości (np. kropkę zamiast przecinka `25.5`, zero lub tekst) — czy ma cicho wracać do `25`/`5`, czy pokazywać komunikat?
- Czy po zakończeniu przerwy następny cykl `Praca` powinien zaczynać się automatycznie, czy czekać na kliknięcie `Start`?
- Czy historia ukończonych cykli ma przetrwać zamknięcie aplikacji (zapis do pliku), czy obowiązywać tylko w jednej sesji?
