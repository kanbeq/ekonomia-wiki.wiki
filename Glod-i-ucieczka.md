# 🍖 Głód i ucieczka

## Naturalny spadek głodu

Zwierzak traci **1 punkt głodu za każdą pełną godzinę**. System oblicza liczbę pełnych godzin od ostatniego znacznika czasu i aktualizuje wartość przy odczycie.

## Akcje zużywające głód

- normalny atak: **-15**,
- atak zakończony poddaniem przeciwnika: **-15**,
- trening: domyślnie **-20**,
- naturalny upływ czasu: **-1 / godzinę**.

Obrońca nie traci głodu za to, że ktoś go zaatakował.

## Ochrona przed zejściem do 0 przez akcję

Walka jest blokowana przy głodzie `<= 15`, więc najniższy możliwy stan po legalnym ataku to 1.

Trening jest blokowany, jeśli po odjęciu kosztu głodu nie zostałby co najmniej 1 punkt.

## Ucieczka

Gdy efektywny głód osiąga `0` lub mniej, zwierzak jest traktowany jako `escaped`.

```mermaid
flowchart TD
    A[Głód spada do 0] --> B{Kto odczytuje stan?}
    B -- Inny gracz / walka --> C[Status escaped bez usunięcia]
    B -- Właściciel / normalny odczyt --> D[Usunięcie peta]
    D --> E[Log PetEscaped]
    E --> F[Właściciel widzi informację]
    F --> G[Kolejne odczyty: none]
```

Takie zachowanie chroni nieaktywnych graczy przed natychmiastowym potraktowaniem ich jak bezbronny cel do grabieży.
