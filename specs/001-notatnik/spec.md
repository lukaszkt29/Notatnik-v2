# 001 - Notatnik: zapis i przegląd notatek

## Cel

Jedna osoba może szybko zapisywać krótkie notatki i wracać do nich po ponownym uruchomieniu programu. Notatnik musi zachować dane w czytelnym formacie i niczym nie wymagać od użytkownika poza lokalnym komputerem.

## Dla kogo

Dla jednej osoby zapisującej kilka krótkich notatek dziennie po polsku na jednym komputerze.

## Co robi

1. Pokazuje pole na tytuł, pole na treść i przycisk zapisu.
2. Pokazuje zapisane notatki od najnowszej.
3. Zapisuje nową notatkę do `notatki.md` w folderze programu, zgodnie z decyzją 0001.
4. Po ponownym uruchomieniu wczytuje wszystkie notatki z pliku.
5. Po wyborze notatki na liście pokazuje jej treść.

## Czego nie robi

- Nie wyszukuje ani nie filtruje notatek.
- Nie edytuje ani nie usuwa zapisanych notatek.
- Nie synchronizuje danych ani nie korzysta z internetu.
- Nie dodaje ustawień ani motywów.

## Kryteria akceptacji

K1. Kiedy zapiszę notatkę z tytułem "Zakupy" i treścią "mleko", to wpis w `notatki.md` ma nagłówek `## <data> <godzina> — Zakupy`, a pod nim znajduje się linia `mleko`. Sprawdzenie: otworzyć `notatki.md` w edytorze.

K2. Kiedy zapiszę pięć notatek, to `notatki.md` ma pięć wpisów, a pierwszy wpis od góry jest najnowszą notatką. Sprawdzenie: policzyć nagłówki `##` i porównać kolejność z czasem zapisu.

K3. Kiedy zapiszę notatkę z tytułem "Żółć", to tytuł jest widoczny bez krzaczków zarówno w `notatki.md`, jak i na liście programu. Sprawdzenie: otworzyć plik i spojrzeć na listę.

K4. Kiedy zapiszę notatkę, zamknę program i uruchomię go ponownie, to lista pokazuje tę samą notatkę z tą samą treścią. Sprawdzenie: porównać listę i zawartość przed zamknięciem oraz po ponownym uruchomieniu.

K5. Kiedy tytuł notatki jest pusty, to przycisk zapisu jest nieaktywny i treść notatki nie jest dodawana do pliku. Sprawdzenie: kliknąć przycisk, a potem porównać zawartość i datę modyfikacji `notatki.md`.

K6. Kiedy `notatki.md` nie istnieje, to program uruchamia się z pustą listą i tworzy plik dopiero przy pierwszym zapisie. Sprawdzenie: usunąć plik, uruchomić program i dokonać jednego zapisu.

K7. Kiedy uruchomię `dotnet build`, to polecenie kończy się bez błędów. Sprawdzenie: wynik polecenia `dotnet build`.

## Do ustalenia

- [DO USTALENIA] Jak ma się zachować zapis, gdy `notatki.md` jest w chwili zapisu otwarty lub zablokowany przez inny program? Czy program ma ponowić zapis, zgłosić błąd po polsku, czy zostawić plik bez zmian?
