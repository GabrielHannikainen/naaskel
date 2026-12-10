# Activation pending

Saime fiktiivse HexVault Pro aktiveerimisprogrammi ja README faili.

## Lahenduskäik

1. Loeme juhendit ning vaatame, mis tüüpi programmiga on tegemist.

```bash
cat README.txt
file license-*
strings -a license-*
```

Strings näitab programmis sisalduvaid loetavaid sõnu ja veateateid.

2. Avame programmi Ghidras: New Project > Import File > Analyze.
3. Vaatame Defined Strings ja Decompiler aknast, kuidas programm sisendit kontrollib ja tulemust kuvab.

Varasem flag: `KTMTY{Dr4uZykAY8E0uXMsSNervgjr}`.

Täpne litsents ja kontrollalgoritm ei ole säilinud.

## Lisainfo

```bash
readelf -h -d -s license-checker
objdump -d -M intel license-checker
```

Lisatud dokumentatsiooni järgi on programm Linuxi x86-64 ELF ja tõstutundliku võtme vorming on `XXXXXX-XXXXXX-XXXXXX-XXXXXX`. Ghidras otsime sisendi kontrolli ja teadet Activation failed. Kehtiv võti ning registreerimistšekk ei ole lisatud materjalis kinnitatud.
