# 🧮 Tabele i wzory

## Zwierzaki
| Tier | Zwierzaki | Szansa: Jajko Zwykłe (250k) | Szansa: Jajko Elitarne max(5 000 000, money_snapshot_value / 4) | Podstawa CP |
| --- | :---: | :---: | :---: | :---: |
| 1. Zwykły | SILoMYSZ <br> <img src=https://sil.kanbeq.me/bot/1.0.webp width=100px> | 75% | N/D | 100 |
| 2. Rzadki | SILoPIES <br> <img src=https://sil.kanbeq.me/bot/2.0.webp width=100px> | 20% | 50% | 200 |
| 3. Epicki | SILoKOT, SILoPAPUGA <br> <img src=https://sil.kanbeq.me/bot/3.0.webp width=100px> <img src=https://sil.kanbeq.me/bot/3.1.webp width=100px> | 5% | 35% | 300 |
| 4. Legendarny | YoungSILoCAT <br> <img src=https://sil.kanbeq.me/bot/4.0.webp width=100px> | 1% | 15% | 400 |

## Moc

```text
BP = Prestiż×100 000 + Tier×10 000 + Gwiazdki×1 000 + Poziom×100 + XP
CP = round(BP / 100)
```

## Zakres przeciwników

```text
minimum = round(CP × 0,8)
maksimum = round(CP × 1,25)
```

## Szansa wygranej

```text
P = AttackerCP / (AttackerCP + DefenderCP)
```

## Walka

```text
Koszt ataku: 15 głodu
Cooldown po przegranej: 1 h
Ponowny atak na ten sam cel: 1 h
```

## Trening

```text
Koszt: 100 000
XP: +25
Głód: -20
Cooldown: 12 h
```

## Głaskanie

```text
Nagroda = round(8990 + BP / 10)
Cooldown: 6 h
```

## Duplikaty

```text
ten sam tier → +15 XP
gorszy tier → +5 XP
```

## Normalny łup z walki

```text
ratio = DefenderCP / AttackerCP
min% = min(10, max(1, 5 × ratio))
max% = min(25, max(5, 20 × ratio))
```

## Poddanie bez walki

```text
reserve = 250 000 + 30 × 25 000 = 1 000 000
available = defenderMoney - reserve
bazowy łup = 5–15% available
multiplier = max(0,01, 1 / (1 + attackerWealth / 5 000 000)²)
```
