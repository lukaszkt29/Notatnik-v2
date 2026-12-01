# Notatnik-v2

## Plik reguł

- Metoda nie może być dłuższa niż dwadzieścia linii.
- Nie zmieniaj plików, o które nie było prośby.
- Wszystkie pliki w UTF-8.

Odpowiedź na ograniczenie liczby linii: dotyczy metody implementującej konkretną funkcję. Reguła ma obejmować samą metodę, bez liczenia oddzielnie wywoływanych pomocniczych metod.

Odpowiedź na kodowanie: zdanie dotyczy plików tekstowych projektu i danych programu, chyba że późniejsza specyfikacja jasno wskaże inny typ pliku.

## Specyfikacja

- Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny.
- Notatki sortujemy od najnowszej.
- Komunikaty o błędach są po polsku.
- Program uruchamia się w mniej niż dwie sekundy.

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
