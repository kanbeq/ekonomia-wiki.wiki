# ✨ XP, poziomy i gwiazdki

## 100 XP = awans

```mermaid
flowchart TD
    A[Zdobycie XP] --> B{XP >= 100?}
    B -- Nie --> Z[Koniec]
    B -- Tak --> C{Poziom < 10?}
    C -- Tak --> D[+1 poziom i -100 XP]
    D --> B
    C -- Nie --> E{Gwiazdki < 5?}
    E -- Tak --> F[+1 gwiazdka, poziom = 1, -100 XP]
    F --> B
    E -- Nie --> G[Zwierzak wymaksowany]
```

## Awans poziomu

Jeśli poziom jest mniejszy niż 10, każde pełne 100 XP daje +1 poziom. Nadwyżka XP nie przepada.

## Zdobywanie gwiazdki

Na poziomie 10 przekroczenie kolejnego progu 100 XP daje +1 gwiazdkę, a poziom wraca do 1.

## Maksymalny rozwój

Obecna granica to poziom 10 i 5 gwiazdek. Po osiągnięciu maksimum dalszy rozwój XP jest ograniczony.
