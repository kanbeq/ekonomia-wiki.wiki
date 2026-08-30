# ✨ Rozwój zwierzaka

Zwierzak rozwija się dzięki XP.

## Poziomy

Po zdobyciu 100 XP zwierzak awansuje o poziom. Nadwyżka XP nie przepada.

Przykład:

```text
Poziom 4, 85 XP
+25 XP
= Poziom 5, 10 XP
```

## Gwiazdki

Gdy zwierzak jest na poziomie 10, kolejne 100 XP daje gwiazdkę, a poziom wraca do 1.

```mermaid
flowchart TD
    A[Zdobywasz XP] --> B{Masz 100 XP?}
    B -- Nie --> Z[Grasz dalej]
    B -- Tak --> C{Poziom poniżej 10?}
    C -- Tak --> D[⬆️ +1 poziom]
    C -- Nie --> E[⭐ +1 gwiazdka<br/>Poziom wraca do 1]
```

## Maksimum

Zwierzak może osiągnąć poziom 10 i 5 gwiazdek.
