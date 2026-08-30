# 🐾 Gra ze zwierzakami

System zwierzaków to dodatkowa część ekonomii serwera. Zdobywasz pupila z jajka, dbasz o jego głód, rozwijasz go przez trening i walki, zdobywasz poziomy oraz gwiazdki, a z czasem zwiększasz jego moc bojową.

```mermaid
flowchart LR
    A[🥚 Zdobądź zwierzaka] --> B[🍖 Dbaj o głód]
    B --> C[🏋️ Trenuj]
    C --> D[⚔️ Walcz]
    D --> E[✨ Zdobywaj XP]
    E --> F[⬆️ Poziomy]
    F --> G[⭐ Gwiazdki]
    G --> H[💪 Większa moc]
    H --> D
```

## Najważniejsze zasady

- Zwierzak ma własny **tier, wariant, poziom, XP, gwiazdki, prestiż i głód**.
- Głód naturalnie spada z czasem. Przy 0 zwierzak ucieka.
- Trening daje XP, ale kosztuje monety i głód.
- Głaskanie daje monety, a nagroda rośnie wraz z siłą zwierzaka.
- Walki dobierają przeciwników o zbliżonej mocy bojowej.
- Wygrana może dać XP i monety. Przegrana kosztuje XP i nakłada cooldown.
- Gracz bez zwierzaka może w pewnych warunkach **poddać się bez walki** i stracić część majątku powyżej bezpiecznej rezerwy.
- System prowadzi historię ważnych wydarzeń związanych ze zwierzakiem.

## Gdzie zacząć?

Przejdź do [[Jak zacząć|Jak-zaczac]] albo zobacz [[Komendy]].
