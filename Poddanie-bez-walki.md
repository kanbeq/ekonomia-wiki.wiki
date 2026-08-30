# 🏳️ Poddanie bez walki

Mechanika ma zniechęcać do pozostawania z dużym majątkiem bez zwierzaka, ale jednocześnie nie może zablokować graczowi możliwości powrotu do gry.

## Kiedy poddanie jest możliwe?

Cel:
- nie ma zwierzaka,
- ma więcej pieniędzy niż bezpieczna rezerwa.

## Bezpieczna rezerwa

```text
cena podstawowego jajka + 30 × koszt karmienia
```

Obecnie:

```text
250 000 + 30 × 25 000 = 1 000 000 monet
```

Tej części majątku nie wolno zabrać przez poddanie.

## Bazowy łup

```text
available = pieniądze obrońcy - 1 000 000
bazowy łup = losowo 5–15% available
```

## Kara za wybór bezbronnego celu

Docelowy mnożnik zależy od majątku atakującego:

```text
multiplier = max(
  1%,
  1 / (1 + attackerWealth / 5 000 000)²
)
```

Do `attackerWealth` najlepiej przyjmować większą z wartości bieżącego salda i zapamiętanej wartości majątku, aby chwilowe obniżenie salda nie poprawiało opłacalności ataku.

| Majątek atakującego | Przybliżony mnożnik |
|---:|---:|
| 1 mln | ~69% |
| 5 mln | 25% |
| 10 mln | ~11% |
| 25 mln | ~2,8% |
| 50 mln | 1% minimum |
| 100 mln | 1% minimum |

Dla bogatego gracza poddanie ma być symbolicznym zyskiem. Normalna walka powinna być wyraźnie bardziej atrakcyjna.

## Efekty

Atakujący:
- dostaje monety,
- nie dostaje XP,
- nadal płaci 15 głodu.

Obrońca:
- traci wyłącznie wylosowaną kwotę monet ponad bezpieczną rezerwę,
- nie traci XP ani głodu.

## Uwaga przed publikacją

W aktualnym pliku API funkcja `calculateSurrenderLoot()` przyjmuje dwa argumenty (`defMoney`, `attWealth`). Przed publikacją tej mechaniki upewnij się, że `attackPet()` również przekazuje drugi argument.
