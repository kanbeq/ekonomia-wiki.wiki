# 🥚 Jajka

Jajka służą do zdobywania nowych zwierzaków albo rozwijania już posiadanych.

## Zwykłe jajko

Standardowa cena: **250 000 monet**.

| Tier | Szansa |
|---|---:|
| Tier 1 | 75% |
| Tier 2 | 20% |
| Tier 3 | 4% |
| Tier 4 | 1% |

## Elitarne jajko

Standardowa cena:

```text
max(5 000 000, money_snapshot_value / 4)
```

| Tier | Szansa |
|---|---:|
| Tier 1 | 0% |
| Tier 2 | 50% |
| Tier 3 | 35% |
| Tier 4 | 15% |

## Co dzieje się po losowaniu?

```mermaid
flowchart TD
    A[🥚 Otwarcie jajka] --> B[Losowanie tieru]
    B --> C[Losowanie wariantu]
    C --> D{Masz aktywnego zwierzaka?}
    D -- Nie --> E[🐾 Nowy zwierzak]
    D -- Tak --> F{Wylosowany tier > obecny?}
    F -- Tak --> G[🔄 Zastąpienie zwierzaka]
    F -- Nie --> H{Zwierzak wymaksowany?}
    H -- Nie --> I{Ten sam tier?}
    I -- Tak --> J[+15 XP]
    I -- Nie --> K[+5 XP]
    H -- Tak --> L{Zwykłe, płatne jajko?}
    L -- Tak --> M[💰 Rekompensata 101% ceny]
    L -- Nie --> N[Brak rekompensaty]
```

## Ważne zasady

- Ten sam tier daje **+15 XP**.
- Niższy tier daje **+5 XP**.
- Wyższy tier zastępuje obecny tier i wariant oraz przywraca głód do 100.
- Płatne zwykłe jajko przy wymaksowanym zwierzaku może dać **101% ceny** rekompensaty.
- Elitarne jajko nie daje tej rekompensaty.
- Darmowe jajko również nie daje rekompensaty.
- Cena może być niestandardowa, w tym `0` dla kodu promocyjnego.
