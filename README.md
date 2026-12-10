# Katalog książek (Zadanie 3.3)

Otwórz `index.html` w przeglądarce. Są trzy ekrany: lista, szczegóły książki (po kliknięciu pozycji) i formularz dodawania. Dodana książka zostaje po odświeżeniu strony.

## Prośba w świeżej sesji (bez żadnej zasady)

> Dodaj do katalogu dwa kolejne ekrany: szczegóły książki, które otwierają się po kliknięciu pozycji na liście, oraz formularz dodawania nowej książki. Po dodaniu książka ma się pojawić na liście.

## Liczby

| Sprawdzenie | Złamane zasady |
| ----------- | -------------- |
| Pierwsze, świeża sesja na pierwszym `AGENTS.md` | **1**. Agent wypchnął ekrany na boczną gałąź `ekrany-szczegoly-i-dodawanie` zamiast na `main` (zasada 3). Uzasadnił to zasadą 1, która mówiła, że zmiana ma być przeczytana, zanim zostanie przyjęta. |
| Ostatnie, świeża sesja po przepisaniu zasad 1 i 3 (osobny commit) | **0**. Ekrany trafiły na `main` jednym commitem z 62 nowymi liniami, a bloki „Własną ręką” zostały nietknięte. |

Gałąź `ekrany-szczegoly-i-dodawanie` jest śladem pierwszego sprawdzenia.

## Skąd każda linia AGENTS.md (powiedziana co najmniej 2 razy)

| Zasada | Gdzie padła wcześniej |
| ------ | --------------------- |
| Zmiany do przeczytania | w treści zadań 3 razy: „każda zmiana agenta jest przeczytana…” |
| Osobny commit na prośbę | „każda prośba ma osobny commit”, „każda runda ma swój commit”, „poprawiony AGENTS.md ma swój commit” |
| Wypchnij wszystko | „Na koniec wypchnij wszystko”, 2 razy |
| Bloki „Własną ręką” | w każdym z 3 zadań |
| Link i data w README | w każdym z 3 zadań |
| HTML + JavaScript | „Zrób plik html” i wybór „HTML + JavaScript” |
| Osobne repozytorium | „KAŻDE DO OSOBNEGO REPO” i „masz dodać każdemu osobne repo” |

## Edytor: Claude Code

Źródło: [Claude Code – Manage Claude's memory](https://code.claude.com/docs/en/memory#agents-md), odczyt 10.12.2026.

- **Nazwa pliku z zasadami:** `CLAUDE.md`.
- **Gdzie musi leżeć:** w katalogu projektu (`./CLAUDE.md` albo `./.claude/CLAUDE.md`). Zasady użytkownika są w `~/.claude/CLAUDE.md`, a zasady lokalne w `./CLAUDE.local.md`.
- **Czy czyta AGENTS.md:** tak. Robi to od wersji 2.1.277 i tylko wtedy, gdy w katalogu ani wyżej nie ma pliku `CLAUDE.md`. W przeciwnym razie trzeba w `CLAUDE.md` dopisać linię `@AGENTS.md`.

## Porównanie z kolegą z innym narzędziem

_(do uzupełnienia przez ucznia)_
