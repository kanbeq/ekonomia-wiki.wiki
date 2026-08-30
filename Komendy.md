# 🎮 Komendy

## `/zwierzak`

Główne menu zarządzania pupilem. Służy m.in. do podglądu statystyk, karmienia, treningu, głaskania i przeglądania historii wydarzeń.

Jeżeli zwierzak uciekł, menu powinno poinformować o utracie pupila. Po zmaterializowaniu ucieczki kolejne odczyty traktują gracza jako osobę bez zwierzaka.

## `/kup`

Sklep. To tutaj zdobywasz m.in. jajka. Samo losowanie i aktualizacja statystyk odbywa się po stronie systemu, więc bot nie powinien ręcznie przeliczać poziomów czy gwiazdek po otwarciu jajka.

Zobacz: [[Jajka]].

## `/walcz [cel]`

Bez `cel` pokazuje radar dostępnych przeciwników.

Z `cel` próbuje rozpocząć walkę. System może ją zablokować m.in. przez brak aktywnego zwierzaka, zbyt niski głód, cooldown po przegranej, niedawny atak na tę samą osobę, przeciwnika poza zakresem mocy albo stan `escaped` przeciwnika.

Gracz bez zwierzaka i z odpowiednio dużym majątkiem może zostać potraktowany jako **poddający się bez walki**.

Zobacz: [[Walka]] i [[Poddanie bez walki|Poddanie-bez-walki]].

## `/zrealizuj kod`

Służy do odbierania nagród z kodów promocyjnych. W kodach mogą występować nagrody powiązane ze zwierzakiem, np. XP, punkty głodu lub jajka.

Darmowe jajko może być otwierane przez ten sam mechanizm co zwykłe jajko, ale z ceną `0`, dzięki czemu zasady losowania i aktualizowania zwierzaka pozostają wspólne.
