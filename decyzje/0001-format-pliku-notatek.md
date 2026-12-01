# 0001 - Format pliku z notatkami

## Kontekst

Notatki muszą pozostać czytelne i możliwe do poprawienia w dowolnym edytorze, zgodnie z konstytucją. Poprzednia wersja notatnika zapisywała wpisy w jednym pliku `notatki.md`; każdy wpis miał nagłówek `## RRRR-MM-DD HH:mm — tytuł`, a treść znajdowała się pod nim. Nowy wpis był dopisywany na początku pliku, więc najnowsza notatka była widoczna jako pierwsza.

## Decyzja

Utrzymujemy jeden plik `notatki.md`. Każda notatka ma nagłówek `##` z datą, godziną i tytułem, treść pod nagłówkiem i jest umieszczana na górze pliku przed istniejącymi wpisami. Za brak tytułu używamy tekstu „Bez tytułu”. Plik zapisujemy bez znacznika BOM w kodowaniu UTF-8.

## Odrzucone

Odrzuciliśmy JSON, ponieważ jako główny format danych byłby mniej czytelny w zwykłym edytorze. Odrzuciliśmy jeden plik na notatkę, ponieważ po kilkunastu wpisach byłby trudniejszy do przeglądania i tworzyłby rozproszony katalog zamiast jednego prostego dokumentu.

## Skutki

Format można sprawdzać i poprawiać gołym okiem. Wpisy są uporządkowane chronologicznie malejąco i bez osobnej bazodanowej składni. Zapis nowej notatki wymaga odczytu całego istniejącego pliku i zapisania jego nowej zawartości z dodatkiem na początku. Przy dużej liczbie wpisów może to spowalniać kolejne zapisy i zwiększać ryzyko utraty treści, gdy zapis nie zostanie wykonany atomowo. Brak tytułu trzeba konsekwentnie zamieniać na „Bez tytułu”, aby nagłówek zachował przewidywalny format.
