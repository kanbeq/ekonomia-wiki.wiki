# 🏋️ Trening

Trening pozwala wymienić monety i część głodu na XP.

## Domyślne parametry

| Parametr | Wartość |
|---|---:|
| Koszt | 100 000 monet |
| XP | +25 |
| Głód | -20 |
| Cooldown | 12 godzin |

## Warunki treningu

Trening nie powiedzie się, jeśli:
- nie masz aktywnego zwierzaka,
- zwierzak ma za mało głodu,
- trwa cooldown,
- zwierzak ma już maksymalny poziom i gwiazdki,
- nie masz wymaganej liczby monet.

## Ochrona przed utratą peta

Jeśli trening kosztuje 20 głodu, zwierzak musi mieć **więcej niż 20**.

```text
20 głodu → trening zablokowany
21 głodu → trening możliwy → zostaje 1
```

Po treningu system sam przelicza XP, poziom i gwiazdki. Bot nie powinien wykonywać tej samej logiki drugi raz.
