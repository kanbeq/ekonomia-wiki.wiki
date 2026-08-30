# Pet Game Wiki

Gotowy zestaw stron Markdown pod GitHub Wiki.

## Wrzucenie na GitHub Wiki

1. Włącz Wiki w repozytorium.
2. Utwórz pierwszą stronę Wiki.
3. Sklonuj repozytorium `<repo>.wiki.git` albo skopiuj strony ręcznie.
4. Dodaj wszystkie pliki `.md`.
5. `Home.md` będzie stroną główną.
6. `_Sidebar.md` utworzy boczne menu.

## Uwaga przed publikacją mechaniki surrender

W aktualnym API `calculateSurrenderLoot()` oczekuje dwóch argumentów: `defMoney` i `attWealth`. Upewnij się, że `attackPet()` przekazuje oba przed opublikowaniem wzoru jako aktywnej mechaniki.
