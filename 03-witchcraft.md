# Witchcraft

Saime JavaScripti faili spell.js, mille muutujad olid kirjutatud ruunidega.

## Lahenduskäik

1. Avame faili VS Code'is ja muudame vormistuse loetavamaks (Shift+Alt+F).
2. Proovime eraldi väikest JavaScripti näidet, et mõista, kuidas kood teksti koostab.

```bash
node -e 'console.log(![]+[])'
```

Vastus on `false`. JavaScript suudab ka ilma tavalise tekstisõneta stringi moodustada.

3. Jälgime, kuidas spell.js selliseid stringe kokku paneb. Muutujate veidrad nimed ei muuda programmi tööpõhimõtet. Tundmatut skripti ei käivita tavakeskkonnas.

Varasem flag: `KTMTY{jNCECRiNNc9OZFPg01ZZb6St}`.

Täpne viimane dekodeerimissamm ei ole säilinud.

## Lisainfo

Lisatud dokumentatsioon soovitab muuta Unicode-muutujate nimed loetavamaks, arvutada konstantsed stringid ja uurida genereeritud koodi kihtide kaupa. Vajadusel kasutame võrguühenduseta eraldatud VM-i. Täpset lõpplahendust see materjal ei kinnita.
