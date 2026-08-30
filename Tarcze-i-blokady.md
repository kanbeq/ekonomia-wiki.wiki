# 🛡️ Tarcze i blokady

## Tarcze

Jeśli obrońca ma tarczę, atak zostaje zablokowany.

```mermaid
flowchart LR
    A[⚔️ Atak] --> B{Tarcza obrońcy?}
    B -- Tak --> C[🛡️ Atak zablokowany]
    C --> D[-1 tarcza]
    B -- Nie --> E[🎲 Normalna walka]
```

Trafienie w tarczę nadal kosztuje atakującego 15 głodu.

Rozpoczęcie własnego ataku usuwa aktywną tarczę atakującego.

Po przegranej obrońca normalnej walki otrzymuje **3 tarcze**.

## Najważniejsze blokady walki

| Blokada | Znaczenie |
|---|---|
| `self_attack` | Próba ataku samego siebie |
| `attacker_inactive` | Brak aktywnego zwierzaka atakującego |
| `defender_inactive` | Zwierzak celu nie jest zdolny do walki, np. `escaped` |
| `defender_protected` | Cel bez peta ma za mały majątek, aby wymusić poddanie |
| `hunger` | Za mało głodu |
| `cooldown` | Godzina odpoczynku po przegranej |
| `recent_target` | Ten sam cel był niedawno atakowany |
| `power_range` | CP przeciwnika jest poza zakresem 80–125% |
