# ⚔️ Walka

Walki pozwalają zdobywać XP i monety kosztem ryzyka, głodu i cooldownów.

## Koszt rozpoczęcia ataku

Każdy atak kosztuje **15 punktów głodu**. Atak jest blokowany przy głodzie `<= 15`.

## Szansa na zwycięstwo

```text
P(wygranej) = AttackerCP / (AttackerCP + DefenderCP)
```

Wynik jest przeliczany na procent i porównywany z losowaniem `1–100`.

Przykład dla 400 CP przeciwko 500 CP daje około 44% szansy.

## Przebieg

```mermaid
flowchart TD
    A[⚔️ Atak] --> B{Wszystkie blokady spełnione?}
    B -- Nie --> X[⚠️ Warning]
    B -- Tak --> C[-15 głodu atakującego]
    C --> D{Obrońca ma tarczę?}
    D -- Tak --> E[🛡️ Atak zablokowany]
    D -- Nie --> F[🎲 Losowanie wyniku]
    F --> G{Wygrana?}
    G -- Tak --> H[+10–20 XP i monety]
    G -- Nie --> I[-10–15 XP]
    I --> J[Obrońca +5–15 XP]
```

## Po przegranej

Atakujący ma **1 godzinę cooldownu** przed kolejną walką.

## Głód obrońcy

Obrońca nie traci głodu za sam fakt bycia zaatakowanym.
