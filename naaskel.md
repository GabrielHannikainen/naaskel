# KüberNaaskel 2026 – ülesannete lahendamise dokumentatsioon

Gabriel Hännikäinen | Eelvoor 5.–9. oktoober 2026 | 16 ülesannet, 3 tundi

Dokumentatsioon on rekonstrueeritud varasemast vestlusest ja säilinud failide väljavõtetest. Flagid pärinevad varasemast lahenduste nimekirjast, mitte uuest võistlusserveri kontrollist. Ülesannete numeratsioon siin ei ole ametlik. Kõik käsud on mõeldud kohalikele CTF-failidele või lubatud laborile.

## Sisukord

1. [Midnight Souffle](01-midnight-souffle.md)
2. [ECDSA](02-ecdsa.md)
3. [Witchcraft](03-witchcraft.md)
4. [Activation pending](04-activation-pending.md)
5. [E-kirja analüüs](05-welcome.md)
6. [Mälutõmmis](06-cache.md)
7. [Repeat](07-repeat.md)
8. [OSINT – lupo357](08-osint.md)
9. [Acting director](09-acting-director.md)
10. [Täiendav õppematerjal](10-oppimine.md)

Üheksa ülesannet on tuvastatud; ülejäänud seitsme täpsed kirjeldused ei ole taastatud. IPsec ja HTTP on õppematerjalis, mitte kinnitatud eraldi ülesannetena.

## Alustamine

Linuxis või WSL-is: `file fail`, `sha256sum -c SHA256SUMS.txt`, `strings -a fail`, `xxd -l 128 fail`. Windowsis: `Get-FileHash .\fail -Algorithm SHA256`. Räsi kontrollib faili terviklust, mitte selle ohutust. Tundmatuid programme analüüsi isoleeritud virtuaalmasinas, ilma isiklike failide ja võrguta.

## Juhendi täpsus
Käsud on taastatud või samaväärsed õppenäited, mitte täielik ajalooline terminalilogi. Repeat on uuesti arvutatud.


---

# Midnight Souffle – Chef / esoteeriline programmeerimine

**Staatus:** varasem flag taastatud; kogu retsept puudub.

Retsept sisaldas ebatavalisi grammides koguseid ja juhiseid, mis viitasid Chef-programmeerimiskeelele. Koostisosade arvud olid ASCII tähemärkide koodid, kuid nende algne järjestus ei andnud vastust.

## Lahenduskäik
1. Tuvasta Chef: Ingredients, Method, mixing bowl ja serving dish on keele konstruktsioonid.
2. Seo koostisosade nimed arvväärtustega, näiteks flour=79, sugar=98, butter=116, cloves=125.
3. Jälgi retsepti Method osa: `Put` lisab väärtuse kaussi (pinu), `Fold` võtab selle välja, teised käsud võivad väärtusi muuta või ümber järjestada.
4. Jälgi väljastusjärjekorda. Pinu puhul eemaldatakse viimasena lisatud element esimesena (LIFO). Vedelaks märgitud väärtused väljastatakse tähemärkidena.
5. Teisenda saadud arvud ASCII tekstiks. Ära eelda, et lihtsalt koostisosade järjekord on õige.

```python
# ASCII näide, mitte kogu retsepti lahendus
print(''.join(chr(x) for x in [79, 98, 105]))  # Obi
bowl = []
bowl.append(65)
bowl.append(66)
print(chr(bowl.pop()))  # B
```

Varasem flag: `KTMTY{ObiMGfxDZjNetbgEcsg8welH}`.

Õppetund: erista andmete kodeeringut ja programmi täitmisjärjekorda. ASCII ei ole krüpteerimine.

## Praktiline samm-sammuline juhend
**1.** Loe retsepti ja märka, et kogused 79, 98, 116 jne jäävad ASCII vahemikku.
**2.** Kontrolli hüpoteesi terminalis:
```bash
python -c "print(chr(79), chr(98), chr(116), chr(125))"
```
Väljund: `O b t }`. See näitab, et kogused võivad olla tähemärgid.
**3.** Retsepti esimene käsk `Put cloves into the 1st mixing bowl` lisab väärtuse 125; järgmine `Put hazelnuts` lisab 72. Pane kirja kogu Method osa järjest, mitte Ingredients järjekord.
**4.** Modelleeri kauss Pythonis:
```python
bowl = []
bowl.append(125)
bowl.append(72)
print(chr(bowl.pop())) # H
print(chr(bowl.pop())) # }
```
**5.** Rakenda ülejäänud retseptikäsud ja teisenda väljastatavad väärtused tähtedeks. Täielik Method puudub, seega näide ei taasta tervet flagi.


---

# ECDSA – korduv nonce

**Staatus:** mehhanism kinnitatud säilinud evidence.json väljavõtte põhjal; flag varasemast vestlusest.

Failid: evidence.json ja SHA256SUMS.txt. Kõver secp256r1, SHA-256, kuus allkirja, AES-256-GCM krüpteeritud raport. Allkirjadel DISPATCH-1042 ja DISPATCH-1045 on identne r: `a2b128163132d933b9da7d6db56e6020d1c7985e85f3455011468a1eeed592b7`.

## Miks see on viga?
ECDSA allkirjas on r ja s. Iga allkirja jaoks peab kasutama turvalist nonce'i k. Korduv k võib anda korduva r-i. Sama r võib tekkida ka vastandmärgiga nonce'i korral. Kui sama privaatvõti d ja sama k allkirjastavad eri sõnumeid, kehtib s = k^-1(z + rd) mod n, kus z on sõnumi räsi.

Kahe võrrandi lahutamisel saab k = (z1-z2)/(s1-s2) mod n ning d = (s1*k-z1)/r mod n. Jagamine tähendab modulaarse pöördelemendiga korrutamist. Võimaliku märgierinevuse korral tuleb kandidaati võrrelda avaliku võtmega.

## Lahendamise plaan
1. Kontrolli SHA256SUMS faili.
2. Loe JSON ja rühmitada allkirjad r väärtuse järgi.
3. Arvuta korduvate allkirjade sõnumite SHA-256 väärtused täpsest tekstist.
4. Rakenda ülaltoodud matemaatikat CTF-andmetele ja kontrolli tulemust avaliku võtme vastu.
5. Fail kirjeldab AES-võtme tuletust: SHA-256(d täpselt 32 märgita big-endian baidina). GCM kasutab IV-d, ciphertexti ja tagi; autentimistagi peab valideeruma.

```python
import json
from collections import defaultdict
with open('evidence.json', encoding='utf-8') as f:
    data = json.load(f)
groups = defaultdict(list)
for sig in data['signatures']:
    groups[sig['r']].append(sig['message'])
for r, messages in groups.items():
    if len(messages) > 1:
        print(r, messages)
```

Varasem flag: `KTMTY{AUJ8TV6g758ousprCvVLj4U1}`.

Õppetund: nonce'i korduvkasutus võib rikkuda terve allkirjasüsteemi turvalisuse; GCM tag kaitseb raporti terviklust.

## Praktiline samm-sammuline juhend
**1.** Ava terminal ülesandefailide kaustas.
```bash
sha256sum -c SHA256SUMS.txt
python -m json.tool evidence.json
```
**2.** Käivita eespool toodud Python-kood failina `find_repeat.py`:
```bash
python find_repeat.py
```
Oodatav leid: DISPATCH-1042 ja DISPATCH-1045 kasutavad sama r-i.
**3.** Vaata JSON-is välju `n`, `message`, `s` ja `sealed_report`. Need annavad matemaatika sisendi ning raporti krüpteerimisparameetrid.
**4.** Rakenda eespool kirjeldatud modulaarset arvutust ainult võistluse näidisandmetele; kontrolli tuletatud võtit avaliku võtmega. AES-GCM puhul kontrolli autentimistagi, mitte üksnes loetavat teksti.
**5.** Võrdle dekrüpteeritud raportit varasema flagiga. Täpne ajalooline skript pole säilinud.


---

# Witchcraft – JavaScripti obfuscation (100 punkti)

**Staatus:** spell.js olemas varasemate failide väljavõtetes; täielikku dekodeerimist ei korratud.

Ülesanne kirjeldas ruunides kirjutatud nõidust. Failis spell.js olid ruunidest muutujanimed, liitmised, indeksid ja funktsioonikutsed.

## Lahenduskäik
1. Ava fail tekstiredaktoris. Ruunid võivad olla JavaScripti Unicode-identifikaatorid, mitte krüpteeritud tähed.
2. Vorminda kood loetavaks, näiteks VS Code Format Document.
3. Nimeta muutujad ümber vastavalt nende funktsioonile. Jälgi algväärtusi ning indeksite ja liitmise tulemusi.
4. Uuri tüübi teisendusi. Näiteks `![] + []` annab stringi `false`, millest `[0]` annab `f`.
5. Otsi dünaamiliselt moodustatud funktsioonide sisu. Vaata genereeritud stringe enne nende käivitamist. Ära käivita tundmatut skripti tavakeskkonnas.

```javascript
const word = ![] + [];
console.log(word);     // false
console.log(word[0]);  // f
```

Varasem flag: `KTMTY{jNCECRiNNc9OZFPg01ZZb6St}`.

Õppetund: obfuscation muudab koodi raskesti loetavaks, kuid JavaScripti semantika jääb samaks. Täpne viimane dekodeerimissamm ei ole taastatud.

## Praktiline samm-sammuline juhend
**1.** Kontrolli faili ja ava see tekstina:
```bash
file spell.js
head -c 1000 spell.js
```
**2.** VS Code: ava spell.js, vajuta Shift+Alt+F. Otsi funktsioonikutsed ja muutujate omistused.
**3.** Kontrolli JavaScripti tüübi teisendust eraldi ohutus näites:
```bash
node -e 'console.log(![]+[]); console.log((![]+[])[0])'
```
Väljund: `false` ja `f`.
**4.** Asenda ruunidest nimed loetavate nimedega, jälgi stringide koostamist ja dünaamiliselt genereeritud koodi. Ära käivita originaali tavakeskkonnas.
**5.** Võrdle dekodeeritud teksti flagiga. Lõplik algne dekodeerimiskäsk ei ole taastatud.


---

# Activation pending – reverse engineering (300 punkti)

**Staatus:** ülesande kirjeldus ja flag taastatud; binaari täielik analüüs puudub.

Fiktiivse HexVault Pro prooviperiood oli lõppenud, ülesandega anti offline activation utility, README.txt ja kontrollsummad. Eesmärk oli CTF-litsentsi ja receipt'i leidmine.

## Lahendamise plaan
1. Loe README ja kontrolli räsi.
2. Tuvasta binaari formaat käsuga `file <fail>`.
3. Otsi loetavaid sõnesid käsuga `strings -a <fail>`.
4. Ava CTF-binaar Ghidras, loo projekt, impordi fail ning käivita Analyze.
5. Uuri Symbol Tree, Strings ja Decompiler vaateid. Leia sisendi lugemise, valideerimise ja väljundi kuvamise funktsioonid ning jälgi nende andmevoogu.
6. Kirjelda leitud kontrollalgoritm ja testi seda ainult võistluse näidisandmetel isoleeritud laboris.

Varasem flag: `KTMTY{Dr4uZykAY8E0uXMsSNervgjr}`.

Õppetund: dekompileeritud C-laadne kood on hinnang algsele programmile. Täpset litsentsialgoritmi ega sisendit ei õnnestunud taastada.

## Praktiline samm-sammuline juhend
**1.** Leia utiliidi täpne nimi ja loe juhend.
```bash
ls -lah
cat README.txt
file license-*
strings -a license-* | head -80
```
**2.** Ghidra: File > New Project > Non-Shared Project > Import File. Vali võistluse binaar ja ava CodeBrowser. Nõustu automaatanalüüsiga.
**3.** Window > Defined Strings. Leia litsentsi või veateadetega seotud stringid. Vaata nende viiteid ning Decompiler aknas sisendi kontrollimise funktsiooni.
**4.** Kirjuta üles funktsiooni sisendid, väljundid ja võrdlused. Kontrolli ainult fiktiivset CTF-utiliiti isoleeritud laboris. Täpne kontrollalgoritm ja kasutatud litsents puuduvad.


---

# welcome.eml / gl.png – e-kirja forensics

**Staatus:** failinimed ja flag taastatud, PNG peitmisviis kinnitamata.

EML on toore e-kirja formaat. MIME osad võivad sisaldada Base64-kodeeritud manuseid.

## Lahenduskäik
1. Ava kiri tekstina, uuri päiseid Content-Type, Content-Disposition ja Content-Transfer-Encoding.
2. Eralda manused ilma neid avamata. Python dekodeerib MIME Base64 automaatselt.

```python
from email import policy
from email.parser import BytesParser
from pathlib import Path
with open('welcome.eml', 'rb') as f:
    msg = BytesParser(policy=policy.default).parse(f)
for i, part in enumerate(msg.walk()):
    name = part.get_filename()
    if name and part.get_payload(decode=True) is not None:
        safe = Path(name).name
        Path(f'{i}-{safe}').write_bytes(part.get_payload(decode=True))
        print(safe)
```

3. Uuri eraldatud gl.png faili: `file gl.png`, `exiftool gl.png`, `strings -a gl.png`, `binwalk gl.png` (vajadusel kohanda failinime).
4. Kontrolli PNG tekstiplokke, faililõppu ja võimalikke lisatud andmeid; vajadusel kasuta zsteg'i. Need on võimalikud kontrollid, mitte kinnitatud algne lahendus.

Varasem flag: `KTMTY{pNgZ1pH1dd3nD4ta7xQ9mR2s}`.

Õppetund: Base64 on kodeering; manuseid saab analüüsida ilma e-kirja kliendis avamata.

## Praktiline samm-sammuline juhend
**1.** Vaata MIME päiseid:
```bash
grep -inE 'Content-Type:|Content-Disposition:|Content-Transfer-Encoding:' welcome.eml
```
**2.** Salvesta eespool toodud Python-kood nimega extract.py ja käivita:
```bash
python extract.py
ls -lah
```
**3.** Leia gl.png (skript lisab failinime ette numbri) ja kontrolli:
```bash
file *gl.png
exiftool *gl.png
strings -a *gl.png | grep -iE 'KTMTY|flag'
binwalk *gl.png
```
**4.** Kui midagi ei leidu, kontrolli PNG struktuuri ja pikslitesse peidetud andmeid:
```bash
pngcheck -v *gl.png
zsteg *gl.png
```
Need on taastatud kontrollsammud; tegelik peitmisviis ei ole kinnitatud.


---

# cache.core / cache-service – mäluforensics

**Staatus:** failide kontrollsummad ja varasem flag taastatud; täpne mäluaadress ja käsk puuduvad.

Core dump võib sisaldada protsessi mälu, registreid, pinusid ja jooksvalt kasutatud andmeid. Kaasas oli cache-service ning cache.core.

## Lahenduskäik
```bash
sha256sum -c SHA256SUMS.txt
file cache-service cache.core
strings -a cache.core | grep -F 'KTMTY{'
readelf -h cache.core
```

Kui need on sobivad ELF-failid, saab GDB abil uurida core dump'i ilma programmi käivitamata:

```bash
gdb -nx -nh -iex 'set auto-load off' ./cache-service ./cache.core
```

GDB sees: `info files`, `info registers`, `bt`, `info proc mappings` (viimane sõltub core'i sisust). Uuri vajadusel konkreetset mäluvahemikku `x/s AADRESS` käsuga.

Varasem flag: `KTMTY{vMiXum7H0r6cuHQmtK7Tdoba}`.

Õppetund: kettal krüpteeritud või peidetud info võib töö ajal olla mälus loetaval kujul. Ei ole kinnitatud, kas just strings andis algse flagi.

## Praktiline samm-sammuline juhend
**1.** Kontrolli, et mõlemad failid on samas kaustas:
```bash
ls -lh cache-service cache.core
file cache-service cache.core
```
**2.** Otsi flagi mälutõmmise tekstist ja näita faili nihet:
```bash
strings -a -t x cache.core | grep -F 'KTMTY{'
```
**3.** Kui otsing ei anna tulemust, ava core GDB-s eespool toodud käsuga. Sisesta ükshaaval `info files`, `bt`, `info registers`. Väljund näitab mälusegmente, kutseahelat ja registreid.
**4.** Kui oled tuvastanud sobiva virtuaalmäluaadressi, vaata seda `x/s AADRESS` käsuga. Strings faili nihe ei ole automaatselt virtuaalmäluaadress. Algne flagi asukoht pole teada.


---

# Repeat – korduv XOR

Staatus: algne hex-sisend ja varasem võti taastatud; lõpptulemus uuesti arvutatud.

## Samm 1. Tuvasta kodeering
Algne sisend:
```
071b02040a37247e091725157d1c6a797e7c063225377e1b65340d05140031
```
See sisaldab ainult hex-märke ning iga kaks märki tähistavad ühte baiti.

## Samm 2. Kasuta teadaolevat flagi algust
Flag algab `KTMTY{`. XOR on pööratav: ciphertext XOR plaintext annab võtme. Salvesta järgmine kood faili `repeat.py`.
```python
cipher = bytes.fromhex('071b02040a37247e091725157d1c6a797e7c063225377e1b65340d05140031')
prefix = b'KTMTY{'
known = bytes(a ^ b for a,b in zip(cipher,prefix))
print(known)
key = known[:5]
print(key)
plain = bytes(c ^ key[i % len(key)] for i,c in enumerate(cipher))
print(plain.decode())
```
## Samm 3. Käivita
```bash
python repeat.py
```
Väljund:
```
b'LOOPSL'
b'LOOPS'
KTMTY{k1YDiZ2L9513Vaix1K6xBJDS}
```
Kuues võtmest tuletatud täht L kordab esimest. `i % len(key)` viib võtme indeksi iga viie baidi järel algusesse. Loetav flag kinnitab hüpoteesi.


---

# OSINT – lupo357

**Staatus:** varasem otsing ja GitHubi repo tuvastatud; flag teadmata.

Võistlusel otsiti fiktiivse CTF-kasutaja avalikku tegevust. Säilinud kuvatõmmistel on GitHubi konto lupo357 ja repo giro-notes ning viited Issue #1 ja #2.

## Lahenduskäik
1. Otsi täpset kasutajanime avalikest allikatest, näiteks GitHubi otsingust või otsingumootorist jutumärkides.
2. Varasemas lahenduses kasutati ka Sherlocki: `sherlock lupo357`.
3. Vaata repo README-d, commit history't, Issues ja kommentaare. Kontrolli, kas vihjed viitavad järgmisele artefaktile.
4. Erista samanimelisi kontosid; kasutajanimi üksi ei tõesta identiteeti.
5. Dokumenteeri tõend, kust CTF-vihje leiti. Ära kogu kõrvaliste pärisinimeste isikuandmeid.

Õppetund: OSINT tähendab avaliku info otsimist ja seostamist, mitte kontodele sissemurdmist. Täpne lõpptulemus puudub.

## Praktiline samm-sammuline juhend
**1.** Säilinud kuvatõmmis näitab GitHubi kontot ja repot `giro-notes`.
**2.** Vaata võistluse jaoks salvestatud repo koopias ajalugu:
```bash
git log --all --oneline
git log --all --stat
git show HEAD
```
**3.** Varasema kuvatõmmise põhjal vaadati Issue #1 ja #2 ning Friday handover vihjet. GitHub Issues ei sisaldu tavaliselt git clone koopias; neid tuleb vaadata eraldi säilinud kuvatõmmistelt või võistluse avalikust materjalist.
**4.** Kirjuta üles iga vihje allikas. Lõplik flag puudub.


---

# Acting director – TLS ja autoriseerimine (500 punkti)

**Staatus:** kuvatõmmise põhjal tuvastatud; lahendus ja flag puuduvad.

Ülesanne kirjeldas records gateway'd ja audiitori sertifikaati. Failid: certs.zip, SHA256SUMS ning varasema kuvatõmmise järgi API.txt, auditor.crt, auditor.key, ca.pem.

## Lahendamise plaan
1. Kontrolli ZIP-i räsi ja loe API kirjeldus.
2. Uuri sertifikaate kohalikult:

```bash
openssl x509 -in auditor.crt -noout -subject -issuer -dates
openssl x509 -in auditor.crt -noout -text
openssl verify -CAfile ca.pem auditor.crt
```

3. Tee selgeks TLS-i ja mTLS-i erinevus: mTLS-is esitab ka klient sertifikaadi. Sertifikaat võib tõendada identiteeti, kuid ei anna automaatselt kõiki õigusi.
4. Analüüsi dokumenteeritud API rollimudelit ning erista autentimise ja autoriseerimise kontrollid. Testi ainult selleks lubatud CTF-keskkonnas. Ära avalda privaatvõtmeid.

Tegelikku nõrkust ei ole kinnitatud; seetõttu ei esitata oletatavat ekspluateerimist algse lahendusena.

## Praktiline samm-sammuline juhend
**1.** Kontrolli ZIP-i sisu enne lahtipakkimist:
```bash
unzip -l certs.zip
sha256sum certs.zip
```
**2.** Loe väljavõetud API.txt ning kontrolli sertifikaati eespool toodud OpenSSL käskudega. Väljundis vaata subject, issuer ja kehtivuskuupäevi.
**3.** Selgita API dokumentatsioonist audiitori ja direktori õiguste erinevust. Sertifikaadi kontrollimine üksi ei tõenda ligipääsu ekspordile.
**4.** Täpset API päringut, nõrkust ega flagi ei ole taastatud; seda ei esitata lahendatud ülesandena.


---

# Täiendav õppematerjal – kuus võistlusteemat

## OSINT
Avalikud allikad, metaandmed, kasutajanimed, Git-ajalugu. Harjuta oma näidisfailiga: `exiftool pilt.jpg` ja `strings pilt.jpg`.

## Web
HTTP request/response, meetodid GET/POST, küpsised, sessioonid, autentimine ja autoriseerimine. Brauseri DevTools Network ja Burp Suite aitavad liiklust vaadelda lubatud laboris. `curl -I http://localhost:8000` näitab vastuse päiseid.

## Cryptography
ASCII, hex ja Base64 on kodeeringud; SHA-256 on räsi; AES on sümmeetriline krüpteerimine; ECDSA on digitaalallkiri. Harjuta Pythonis `bytes.fromhex('4869')`, `base64.b64decode('SGk=')`, `hashlib.sha256(b'Hi').hexdigest()` (impordi moodulid).

## Forensics
Failisignatuurid, metadata, manused, PCAP ja core dump. Wiresharki filtrid: `http`, `dns`, `tls`, `esp`, `udp.port == 500 || udp.port == 4500`. Follow TCP Stream aitab kokku panna loetava TCP-liikluse; krüpteeritud liiklus ei muutu selle käsuga loetavaks. IPsec ESP kaitseb andmeid, IKE korraldab võtmevahetust. Algne IPsec/HTTP ülesanne ei ole taastatud.

## Reverse engineering
Ghidra (native binaarid), Java dekompilaatorid (JAR), JS beautifier (JavaScript), GDB (silumine). Alusta staatilisest analüüsist, seejärel vajadusel isoleeritud dünaamiline analüüs.

## Exploitation
Õpi haavatavuse põhjust ja mõju oma laboris: sisendite valideerimine, ligipääsukontroll, mäluturvalisus. Kasuta tahtlikult haavatavaid õppekeskkondi, mitte päris teenuseid ilma loata.

## Ajaplaneerimine
16 ülesannet / 180 minutit = keskmiselt 11 minutit ja 15 sekundit ülesande kohta. Tee esmalt kiired failitüübi, metaandmete ja kodeeringute kontrollid. Kui jääd kinni, dokumenteeri vahepealne leid ja liigu järgmise juurde. Hiljem tule raskemate juurde tagasi.

## Writeup mall
- Ülesande nimi, kategooria ja punktid
- Algne kirjeldus ja failid
- Esmane vaatlus ja hüpotees
- Käsud, nende eesmärk ning tegelik väljund
- Miks meetod töötas
- Flag ja kontrolli staatus
- Mida sellest õppida
