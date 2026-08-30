# 📜 Historia zwierzaka

System zapisuje ważne wydarzenia związane ze zwierzakiem.

## Typy wydarzeń

- 🛡️ atak zablokowany tarczą,
- 🛡️ obrona zakończona blokadą tarczy,
- 🎉 wygrany atak,
- 😵 przegrany atak,
- 🥳 wygrana obrona,
- 😵 przegrana obrona,
- 🥚 otwarcie jajka,
- 💨 ucieczka zwierzaka,
- 🍖 karmienie,
- ❤️ głaskanie,
- 🏋️ trening,
- 🏳️ zwycięstwo przez poddanie przeciwnika,
- 🏳️ poddanie się bez walki,
- 📋 bezpośrednia zmiana wartości.

## Wartości w logach

W zależności od wydarzenia log może pokazać kilka zmian w jednej linii, np.:

```text
Monety: +125 000 | XP: +15 | Lvl: +1 | Gwiazdki: +1 | Głód: -20
```

Powinny być pokazane wszystkie wartości, które faktycznie wystąpiły w danym evencie.

## Jajka

Dla otwarcia jajka historia może pokazać tier, wariant, monety, XP, poziom i gwiazdki.

Dodatkowo wpis może opisywać relację:
- wylosowano pierwszego zwierzaka,
- wylosowano lepszego,
- wylosowano takiego samego,
- wylosowano gorszego.

Oraz skutek:
- dodano nowego zwierzaka,
- dodano XP,
- zastąpiono zwierzaka,
- przyznano rekompensatę,
- nie przyznano rekompensaty przy wymaksowanym zwierzaku.

Dla `egg_type = 2` wpis może być opisany jako **„Otwarto jajko elitarne”**.
