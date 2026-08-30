# 🧮 Tabele i wzory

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

## Jajko zwykłe

```text
Cena: 250 000
T1: 75%
T2: 20%
T3: 4%
T4: 1%
```

## Jajko elitarne

```text
Cena = max(5 000 000, money_snapshot_value / 4)
T2: 50%
T3: 35%
T4: 15%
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
