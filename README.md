# Notatnik-v2

## Plik reguł

- Metoda nie może być dłuższa niż dwadzieścia linii.
- Nie zmieniaj plików, o które nie było prośby.
- Wszystkie pliki w UTF-8.

Odpowiedź na ograniczenie liczby linii: dotyczy metody implementującej konkretną funkcję. Reguła ma obejmować samą metodę, bez liczenia oddzielnie wywoływanych pomocniczych metod.

Odpowiedź na kodowanie: zdanie dotyczy plików tekstowych projektu i danych programu, chyba że późniejsza specyfikacja jasno wskaże inny typ pliku.

## Specyfikacja

- Kiedy zapiszę notatkę z tytułem "Żółć", to tytuł jest widoczny bez krzaczków w pliku i na liście. Sprawdzenie: otworzyć plik i obejrzeć listę.
- Kiedy zapiszę kilka notatek, to lista pokazuje je od najnowszej i odświeża się po każdym zapisie. Sprawdzenie: zapisać trzy notatki i porównać kolejność z czasem zapisu.
- Kiedy zapisanie notatki zakończy się pomyślnie, to dotychczasowe wpisy pozostają nietknięte, a nowa notatka trafia na początek pliku. Sprawdzenie: zapisać notatkę i porównać stare wpisy oraz kolejność w `notatki.md`.
- Kiedy tytuł notatki jest pusty, to przycisk zapisu jest nieaktywny i plik nie zmienia treści ani czasu modyfikacji po próbie zapisu. Sprawdzenie: kliknąć przycisk i porównać plik przed i po próbie.
- Kiedy zapiszę notatkę, zamknę program i uruchomię go ponownie, to ta sama notatka nadal znajduje się na liście wraz z treścią. Sprawdzenie: porównać listę i treść przed zamknięciem oraz po ponownym uruchomieniu.

## Prompt do czterech plików

```text
Opracuj notatnik według konstytucji projektu i formatu pliku z notatek.

1. Konstytucja - wypisz stałe zasady projektu i zaznacz, co jest zawsze obowiązkowe.
2. Specyfikacja - opisuje cel, użytkownika, zakres, co nie wchodzi w zakres, kryteria akceptacji i [DO USTALENIA].
   Nie podawaj nazw plików z kodem, klas, bibliotek ani sposobu implementacji.
3. Plan - po utworzeniu specyfikacji wskaż pliki z kodem, kolejność ich powstania i punkty zgodności z konstytucją.
4. Zadania - rozbij plan na małe commity, każdy z polem "Gotowe, gdy" opisującym sprawdzalne zakończenie.

Pomiń odpowiedź na jedno zdanie zmiany. Nie używaj dodatkowych bibliotek.
Nie podejmuj pytań i niejasności przyjętej przez implementację - zapisz je jako [DO USTALENIA].
```

Pierwsza wersja promptu z pokazu nie zawierała osobnego pliku zadań ani reguły "gotowe, gdy". Bez `tasks.md` agent porządkował pracę we własnych rozmowach i w trzech różnych przypadkach zostawiał rozstrzygnięcia w `DECISIONS.md`; brak wspólnej listy sprawdzalnych commitów utrudniał cofanie i sprawdzanie pracy.

## Konstytucja

- Program nie wymaga połączenia z internetem.
- Program jest dla jednej osoby na jednym komputerze.
- Dane nigdy nie opuszczają komputera użytkownika.

## Zapis decyzji

- Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze.
- Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby tydzień o drugi.

## Zasada przyjęta ze Spec Kit

Zgodnie z wzorcem GitHub Spec Kit z dnia odczytania 1 grudnia 2026 roku przyjmujemy zasadę, że konstytucja projektu ma pierwszeństwo przed specyfikacją i że zmiany konstytucji wymagają osobnej, zapisanej decyzji.

Taka dziewięcioartykułowa konstytucja byłaby dla notatnika bez sensu, ponieważ ten mało złożony, lokalny program potrzebuje kilku podstawowych zasad zamiast formalnego systemu zarządzania dla zespołu.
