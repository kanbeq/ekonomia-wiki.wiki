# 🍖 Karmienie

Karmienie przywraca głód zwierzaka do **100/100**.

## Warunki

Karmienie jest blokowane, gdy:

- gracz nie ma aktywnego zwierzaka,
- zwierzak jest już w pełni syty,
- gracza nie stać na karmę,
- zwierzak pozostaje pod wpływem adrenaliny po walce.

## Adrenalina

Po aktywności bojowej zwierzak nie może jeść przez **1 godzinę**.

Do aktywności uruchamiających adrenalinę zaliczają się:
- atak odbity tarczą,
- wygrany atak,
- przegrany atak,
- wygrana przez poddanie przeciwnika.

```mermaid
flowchart TD
    A[🍖 Próba karmienia] --> B{Aktywny zwierzak?}
    B -- Nie --> X[❌ Brak zwierzaka]
    B -- Tak --> C{Walka w ostatniej godzinie?}
    C -- Tak --> Y[❌ Adrenalina]
    C -- Nie --> D{Głód < 100?}
    D -- Nie --> Z[❌ Zwierzak jest syty]
    D -- Tak --> E{Wystarczająco monet?}
    E -- Nie --> W[❌ Brak pieniędzy]
    E -- Tak --> F[💰 Pobranie kosztu]
    F --> G[🍖 Głód = 100]
```

Cena może być przekazana przez klienta gry. Pozwala to obsłużyć również specjalne lub promocyjne warianty karmienia tym samym endpointem.
