# Midnight Souffle

Saime retsepti, kus koostisosade kogused olid kahtlaselt sarnased ASCII tähekoodidega.

## Lahenduskäik

1. Proovime arvud tähtedeks muuta.

```bash
python -c "print(chr(79), chr(98), chr(125))"
```

Saame `O b }`. See näitab, et arvud võivad tähistada teksti.

2. Loeme retsepti Method osa. Chef-keeles tähendab Put väärtuse kaussi lisamist. Kauss töötab nagu virn: viimasena lisatud väärtus tuleb esimesena välja.
3. Järgime retsepti käske ja muudame lõpuks väljastatud arvud tähtedeks.

Varasem flag: `KTMTY{ObiMGfxDZjNetbgEcsg8welH}`.

Kogu retsept ei ole säilinud, seega viimast sammu ei saa täpselt korrata.

## Lisainfo: ciphertext.hex

Retseptist saadud ASCII-jada tuleb kausi tühjendamisel lugeda tagurpidi. Lisatud dokumentatsiooni järgi ei andnud ciphertext.hex (31 baiti) ja retsepti tulemuse otsene XOR loetavat teksti. Selle faili lahendus jäi lahtiseks. Retsepti flagi vastuvõtmist platvormil ei ole kinnitatud.
