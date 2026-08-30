# 📊 Statystyki zwierzaka

| Statystyka | Znaczenie |
|---|---|
| **Tier** | Główna klasa jakości zwierzaka. Mocno wpływa na siłę. |
| **Wariant** | Odmiana danego tieru. Sam wariant nie zwiększa mocy. |
| **Poziom** | Bieżący poziom rozwoju. |
| **XP** | Postęp do kolejnego poziomu lub gwiazdki. |
| **Gwiazdki** | Wyższy etap rozwoju po osiągnięciu poziomu 10. |
| **Prestiż** | Najsilniejszy składnik progresji w formule mocy. |
| **Głód** | Kondycja zwierzaka. Spada z czasem i przez niektóre akcje. |
| **Tarcze** | Mogą zablokować atak przeciwnika. |
| **BP** | Base Power — pełna wartość siły wynikająca ze statystyk. |
| **CP** | Combat Power — uproszczona moc używana w systemie walk. |

## Base Power

```text
BP =
Prestiż × 100 000
+ Tier × 10 000
+ Gwiazdki × 1 000
+ Poziom × 100
+ XP
```

## Combat Power

```text
CP = round(BP / 100)
```

```mermaid
flowchart LR
    A[Prestiż × 100 000] --> F[Base Power]
    B[Tier × 10 000] --> F
    C[Gwiazdki × 1 000] --> F
    D[Poziom × 100] --> F
    E[XP] --> F
    F --> G[Combat Power]
```

### Przykład

Tier 3, 2 gwiazdki, poziom 7, 45 XP, 0 prestiżu:

```text
BP = 30 000 + 2 000 + 700 + 45 = 32 745
CP = round(32 745 / 100) = 327
```
