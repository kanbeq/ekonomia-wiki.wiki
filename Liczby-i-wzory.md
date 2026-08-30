# 🧮 Dokładne liczby i wzory

Ta strona jest dla graczy, którzy lubią znać dokładną matematykę. Do normalnej gry nie trzeba niczego liczyć ręcznie.

## Moc zwierzaka

```text
BP = Prestiż × 100 000 + Tier × 10 000 + Gwiazdki × 1 000 + Poziom × 100 + XP
CP = round(BP / 100)
```

## Zakres przeciwników

```text
80%–125% CP
```

## Szansa na zwycięstwo

```text
AttackerCP / (AttackerCP + DefenderCP)
```

## Głaskanie

```text
nagroda = round(8990 + BP / 10)
```

## Poddanie

Chroniona rezerwa: `1 000 000` monet.

Bazowo losowane jest `5%–15%` nadwyżki ponad rezerwę, a nagroda jest dodatkowo zmniejszana wraz z majątkiem atakującego.

```text
multiplier = max(0,01, 1 / (1 + majątek / 5 000 000)^2)
```
