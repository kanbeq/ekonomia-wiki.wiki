# 💰 Nagrody i łup

## Wygrana normalnej walki

Atakujący otrzymuje **+10–20 XP** oraz łup w monetach.

## Przegrana normalnej walki

Atakujący traci **10–15 XP**, a obrońca otrzymuje **+5–15 XP**.

## Łup z normalnej walki

Najpierw liczona jest relacja:

```text
ratio = DefenderCP / AttackerCP
```

Minimalny procent:

```text
min(10%, max(1%, 5% × ratio))
```

Maksymalny procent:

```text
min(25%, max(5%, 20% × ratio))
```

Następnie system losuje kwotę z tego przedziału majątku obrońcy.

Mocniejszy przeciwnik może więc dawać lepszy potencjalny łup, ale jednocześnie zmniejsza szansę na zwycięstwo.

## Poddanie bez walki

Poddanie korzysta z osobnego, znacznie bardziej zachowawczego systemu łupu. Zobacz [[Poddanie bez walki|Poddanie-bez-walki]].
