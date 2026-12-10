# KüberNaaskel 2026 – lihtne lahendusjuhend

Gabriel Hännikäinen

Juhendis on 12 ülesannet. Varasem juhend on ühendatud lisatud dokumentatsiooniga (Pasted text(3).txt). Kattuvad ülesanded on täiendatud, mitte dubleeritud. Käsud on osaliselt rekonstrueeritud; uusi tulemusi ei kontrollitud algsete võistlusfailidega. Kasuta käske ainult võistluse failidega või lubatud laboris.

---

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
---

# ECDSA

Saime faili evidence.json, milles olid digiallkirjad ja krüpteeritud raport.

## Lahenduskäik

1. Avame faili ja otsime allkirjade r-väärtusi.

```bash
cat evidence.json
```

2. Märkame, et allkirjadel DISPATCH-1042 ja DISPATCH-1045 on sama r. See viitab sellele, et allkirjastamisel võidi kasutada sama juhuslikku arvu (nonce).
3. ECDSA puhul võib selline viga võimaldada privaatvõtme taastamist. Ülesandes oli raport krüpteeritud sellest võtmest tuletatud AES-võtmega. Raporti avamisel tuleb kontrollida ka GCM autentimistagi.

Varasem flag: `KTMTY{AUJ8TV6g758ousprCvVLj4U1}`.

Korduv r on failist kinnitatud. Algne arvutusskript ei ole säilinud.

## Täiendav selgitus

Lisatud dokumentatsiooni järgi kasutati P-256 kõverat ja kuut allkirja. Korduva r tõttu saab arvutada nonce'i k ja privaatvõtme d moodularvutustega:

```text
k = (z1 - z2) / (s1 - s2) mod n
d = (s1*k - z1) / r mod n
```

z1 ja z2 on sõnumite SHA-256 räsid; n on kõvera järk. Pythonis kasutatakse jagamise asemel moodulpöördväärtust `pow(x, -1, n)`. Taastatud võtit kontrollitakse avaliku võtmega. AES-võti on d 32-baidise esituse SHA-256 räsi. Raporti avamiseks kasutatakse IV-d, ciphertext'i ja tag'i:

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
plaintext = AESGCM(key).decrypt(iv, ciphertext + tag, None)
print(plaintext.decode())
```

See on viimane samm, mitte täielik iseseisev skript. Lisatud dokumentatsioon märgib flagi kontrollituks.
---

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
---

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
---

# Welcome

Saime e-kirja `welcome.eml`, mille manus oli Good Luck pilt `gl.png`.

## Lahenduskäik

1. Eraldame manuse.

```bash
munpack welcome.eml
```

2. Kontrollime, kas pildis on lisatud andmeid.

```bash
file gl.png
binwalk gl.png
strings -a gl.png | grep 'KTMTY{'
unzip -l gl.png
```

PNG lõppmarker on `IEND`. Pärast pilti oli ZIP-arhiiv, milles leidus `flag.txt`.

3. Loeme flagi otse arhiivist.

```bash
unzip -p gl.png flag.txt
```

Flag: `KTMTY{pNgZ1pH1dd3nD4ta7xQ9mR2s}` (lisatud dokumentatsiooni järgi).
---

# Cache

Saime programmi cache-service ja selle mälutõmmise cache.core.

## Lahenduskäik

1. Kontrollime failide tüüpi.

```bash
file cache-service cache.core
```

2. Otsime mälutõmmisest flagi algust.

```bash
strings cache.core | grep KTMTY
```

3. Kui see ei anna tulemust, avame mälutõmmise GDB-s (programmi ennast ei käivita).

```bash
gdb -nx -nh -iex 'set auto-load off' cache-service cache.core
```

GDB sees kirjutame `info files` ja `bt`, et näha mälusegmente ning funktsioonide kutseahelat.

Varasem flag: `KTMTY{vMiXum7H0r6cuHQmtK7Tdoba}`.

Täpne flagi asukoht mälus ei ole säilinud.

## Lisainfo failide kohta

```bash
readelf -h -S -s cache-service
strings -a cache-service
strings -a cache.core
```

Lisatud dokumentatsiooni järgi leiti markerid NBRPART2 ja NBRCACH2 ning viide sealed-input.bin failile. Transport kasutab AES-256-GCM-i, 32-baidist võtit, 12-baidist nonce'i ja 16-baidist tag'i. Edasi tuleb uurida konteineri päiseid ja mälutõmmist. Võtme taastamine ja dekrüpteerimine ei ole lisatud materjalis kinnitatud; varasem flag on seetõttu kontrollimata.
---

# Repeat

Saime pika hex-teksti. Ülesande nimi vihjas, et võti kordub.

## Lahenduskäik

1. Teame, et flag algab KTMTY{. Proovime XOR-i abil leida võtme. Salvestame koodi faili repeat.py.

```python
cipher = bytes.fromhex("071b02040a37247e091725157d1c6a797e7c063225377e1b65340d05140031")
print(bytes(a ^ b for a, b in zip(cipher, b"KTMTY{")))
```

Käivitame `python repeat.py`. Saame `b'LOOPSL'`. Viimane L kordab esimest, seega proovime võtit LOOPS.

2. Lisame samasse faili järgmise koodi ja käivitame uuesti.

```python
key = b"LOOPS"
print(bytes(c ^ key[i % 5] for i, c in enumerate(cipher)).decode())
```

Saame flagi `KTMTY{k1YDiZ2L9513Vaix1K6xBJDS}`.

XOR töötab mõlemas suunas. `% 5` alustab võtme kasutamist iga viie märgi järel otsast. See lahendus on uuesti kontrollitud.
---

# OSINT

Ülesandes oli vaja leida fiktiivse võistluskonto avalikest materjalidest vihjeid.

## Lahenduskäik

1. Varasematel kuvatõmmistel leidsime GitHubi repo giro-notes.
2. Vaatasime README faili, commit'e ning Issues vahekaarti. Seal olid Issue #1 ja #2 ning vihje Friday handover.
3. Kui repo kohalik koopia on olemas, saab ajalugu vaadata käsuga:

```bash
git log --all --oneline
git show HEAD
```

Git log näitab muudatuste ajalugu, git show kuvab viimase commit'i sisu. Issues tuleb vaadata GitHubis või säilinud kuvatõmmistel.

Lõplik flag ei ole säilinud.
---

# Acting director

Saime ZIP-faili, milles olid audiitori sertifikaat ja API juhend.

## Lahenduskäik

1. Vaatame ZIP-faili sisu ja pakime selle eraldi kausta lahti.

```bash
unzip -l certs.zip
unzip certs.zip -d certs
cd certs
```

2. Loeme API kirjeldust ning uurime sertifikaati.

```bash
cat API.txt
openssl x509 -in auditor.crt -noout -subject -issuer -dates
openssl verify -CAfile ca.pem auditor.crt
```

3. Sertifikaat tõendab kliendi identiteeti, kuid ei tähenda automaatselt direktori õigusi. Ülesande eesmärk oli mõista, kuidas teenus neid õigusi kontrollib.

Täpne lahendus ja flag ei ole säilinud. Need on kohalikud analüüsisammud, mitte kinnitatud lõpplahendus.

## Lisainfo API kohta

API.txt kirjeldab HTTP/1.1 ja TLS 1.2 kasutamist. Audiitori identiteedi kontrollimiseks võistluse serveris kasutatakse mTLS-i:

```bash
curl --http1.1 --tlsv1.2 --tls-max 1.2 --cert auditor.crt --key auditor.key --cacert ca.pem https://HOST:PORT/api/whoami
```

HOST ja PORT tuleb võtta ülesandekirjeldusest. Juhendis nimetati ka `/api/staff`, `/api/staff/<id>` ja `/api/export/sealed`. Lõplikku serverivastust ei ole kinnitatud.
---

# Foto 1_1.jpg

Saime JPEG-pildi, mille lõpus oli peidetud lisainfo.

## Lahenduskäik

1. Kontrollime failitüüpi ja metaandmeid.

```bash
file 1_1.jpg
exiftool -a -u -g1 1_1.jpg
```

EXIF näitab HTC One M8 telefoni ja kuupäeva 23.04.2019.

2. Uurime faili lõppu.

```bash
binwalk 1_1.jpg
tail -c 64 1_1.jpg | xxd
```

JPEG lõpeb markeriga `FF D9`. Selle järel oli veel 28 baiti ja korduv marker `UFCS`.

3. Edasi oleks vaja leida UFCS-vormingu kirjeldus või dekooder ning uurida lisabaite eraldi.

Tulemus: lisainfo leiti, flag jäi kinnitamata.
---

# Dispatch – võrguliikluse analüüs

Saime faili `dispatch.pcap`.

## Lahenduskäik

1. Avame faili Wiresharkis ja sisestame filtri `http.request`.
2. Otsime `POST /api/dispatch` päringuid. Liiklus toimus aadresside 192.0.2.25 ja 192.0.2.80 vahel pordil 80.
3. Vajutame päringul parema hiireklahviga ja valime Follow > TCP Stream. Otsime viidet `DEL-1043` ja saajat `operations`.

Sama saab vaadata terminalis:

```bash
tshark -r dispatch.pcap -Y 'http.request.method == "POST"' -T fields -e tcp.stream -e http.request.uri -e http.file_data
```

Päringu JSON-sõnumist leitud flag: `KTMTY{jWI2IlINgANeHfLXmnbaJpaA}` (lisatud dokumentatsiooni järgi).
---

# Workstation – kettapildi analüüs

Saime 32 MiB faili `workstation.img`, milles oli ext-failisüsteem ilma MBR-partitsioonitabelita.

## Lahenduskäik

1. Kontrollime failitüüpi ja failisüsteemi.

```bash
file workstation.img
mmls workstation.img
fsstat workstation.img
```

2. Loetleme failid ja kaustad.

```bash
fls -r -p workstation.img
```

Leidsime `home/morgan`, `Documents`, `Downloads`, `handover.zip`, `meeting-notes.txt` ja `session.log`.

3. Faili sisu vaatamiseks kasutame selle inode'i numbrit, mille saime fls käsust.

```bash
icat workstation.img INODE
```

Asendame INODE tegeliku numbriga. Uurime eelkõige märkmeid, logi ja arhiivi. Algset kettapilti ei muuda.

Tulemus: failisüsteem ja failinimed on teada, flag jäi kinnitamata.


---

# Üldine CTF-õppimisjuhend järgmiseks KüberNaaskliks

See osa ei ole vana võistluse lahenduste kordus. Siin on üldised meetodid ja väljamõeldud harjutused, mis aitavad lahendada ka teistsuguseid ülesandeid. Uue võistluse täpsed ülesanded ei ole teada. Kõik katsed tee võistluse lubatud keskkonnas või enda laboris.

## 1. Kuidas alustada täiesti tundmatut ülesannet?

Loe pealkirja ja kirjeldust. Pealkiri võib vihjata meetodile (Repeat = kordus). Laadi failid eraldi kausta. Ära käivita tundmatut programmi oma põhiarvutis.

```bash
ls -lah
file *
sha256sum -c SHA256SUMS.txt
```

Viimane käsk on vajalik ainult siis, kui kontrollsummade fail on kaasas. OK tähendab, et fail vastab kontrollsummale, mitte et see on ohutu.

| Mida antakse? | Millest alustada? |
|---|---|
| Veider tekst või arvud | CyberChef, ASCII, hex, Base64 |
| JPG, PNG, WAV | file, exiftool, strings, binwalk |
| PCAP | Wireshark, Follow TCP Stream |
| IMG | Sleuth Kit, Autopsy |
| EML | MIME, manused, päised |
| ELF, EXE, JAR | strings, Ghidra, Java puhul JD-GUI |
| JS või Python | VS Code, koodi lugemine |
| JSON allkirjadega | Korduvad väärtused, algoritmi kirjeldus |
| Core dump | GDB, strings, readelf |
| Git-repo | Git log, git show |
| Veebileht või API | DevTools, Network, dokumentatsioon |

## 2. Teksti kodeeringud ja šifrid (Repeat, Midnight Souffle)

### Kuidas ära tunda?

- Hex: ainult 0–9 ja a–f, tavaliselt paarisarv märke.
- Base64: tähed, numbrid, + ja /, vahel lõpus =. URL-safe variant kasutab - ja _.
- ASCII: arvud näiteks 65, 66, 67.
- Caesar/ROT13: tekst on tähtedest, kuid ei ole loetav.
- XOR: ülesanne võib anda võtme, korduse vihje või näidisteksti.
- Morse: punktid ja kriipsud.

### Mida proovida?

Ava CyberChef (https://gchq.github.io/CyberChef/) ja kleebi sinna ülesande tekst. Proovi sobivat teisendust: From Hex, From Base64, From Decimal, ROT13, Reverse. Magic aitab pakkuda kodeeringuid, kuid ei pruugi õiget vastust leida. Tundlikke andmeid kasuta ainult kohalikus tööriistas.

Terminalis:

```bash
printf '48656c6c6f' | xxd -r -p
printf 'SGVsbG8=' | base64 -d
printf 'Uryyb' | tr 'A-Za-z' 'N-ZA-Mn-za-m'
python3 -c 'print("".join(chr(n) for n in [72,101,108,108,111]))'
```

Kõik näited annavad Hello. Kui väljund on jälle kodeeritud, proovi järgmist kihti.

### XOR-i harjutus

```python
cipher = bytes.fromhex('030e070704')
key = 75
print(bytes(b ^ key for b in cipher).decode())
```

Tulemus HELLO. XOR-i saab sama võtmega tagasi pöörata. Kui ülesande võti on mitmebaidine, kordub see sageli üle kogu teksti. Kodeering ei ole sama mis krüpteerimine. SHA-256 räsi ei saa lihtsalt dekodeerida.

### Retsept või ebatavaline programmeerimiskeel

Kui tekst näeb välja nagu retsept, võib see olla Chef. Kui näed ainult märke + - < > [ ] . , võib see olla Brainfuck. Uuri keele käske, seejärel jälgi, kuidas väärtused mällu pannakse ja väljastatakse. Ära eelda, et kõiki koostisosi tuleb kasutada algses järjekorras.

## 3. Pildid ja peidetud failid (Foto, Welcome)

Alusta alati neist käskudest:

```bash
file image.png
exiftool image.png
strings -a image.png | head -80
binwalk image.png
xxd -l 64 image.png
tail -c 128 image.png | xxd
```

EXIF näitab metaandmeid. Binwalk otsib failis teiste failivormingute signatuure. Xxd näitab tegelikke baite.

| Fail | Tavaline signatuur |
|---|---|
| PNG | 89 50 4E 47 0D 0A 1A 0A |
| JPEG | FF D8 FF (algus), FF D9 (lõpp) |
| ZIP | 50 4B 03 04 (tavaline failipäis) |
| PDF | 25 50 44 46 |
| ELF | 7F 45 4C 46 |

Kui binwalk leiab arhiivi, vaata esmalt selle sisu nimekirja. Kui pilt sisaldab ZIP-i, võib unzip seda otse lugeda:

```bash
unzip -l image.png
```

Kui teada on lisafaili algusoffset, saab selle eraldi salvestada:

```bash
dd if=image.png of=extra.bin bs=1 skip=OFFSET status=none
file extra.bin
```

Asenda OFFSET tegeliku kümnendsüsteemis baidioffsetiga. Kontrolli, et leitud signatuur ei ole juhuslik kokkulangevus.

Kui metadata ja lisafailid midagi ei anna, vaata PNG puhul värvikanaleid ja LSB-d (StegSolve või zsteg). JPEG puhul võib olla kasutatud steghide'i. WAV puhul ava Audacity ja vaata spektrogrammi. QR-koodide puhul proovi zbarimg. Need on võimalikud meetodid, mitte tõend, et konkreetne fail neid kasutab.

## 4. E-kirjade analüüs

EML on salvestatud e-kiri. Vaata saatja, Reply-To, Received, Subject ja Content-Type välju. From üksi ei tõesta saatja identiteeti.

```bash
mkdir mail-analysis
cd mail-analysis
munpack ../welcome.eml
file *
```

Kui munpack puudub, saab kasutada Python email moodulit. Pärast manuste eraldamist analüüsi iga faili eraldi. Ära ava aktiivseid manuseid ega vajuta tundmatuid linke.

## 5. Võrguliiklus (Dispatch)

1. Ava PCAP Wiresharkis.
2. Statistics > Protocol Hierarchy näitab kasutatud protokolle.
3. Statistics > Conversations näitab omavahel suhelnud seadmeid.
4. Filtreeri huvitavad paketid.
5. Follow > TCP Stream näitab ühe ühenduse terviklikku sisu.

| Filter | Mida näitab |
|---|---|
| http.request | HTTP päringud |
| http.request.method == "POST" | POST päringud |
| dns | DNS päringud ja vastused |
| ftp | FTP juhtliiklus |
| icmp | Ping ja muud ICMP paketid |
| tcp.stream eq 0 | Esimene TCP ühendus |
| ip.addr == 192.0.2.25 | Ühe näidisaadressi liiklus |
| tcp.port == 80 | TCP port 80 |
| frame contains "KTMTY" | Paketis esinev otsitav tekst |

```bash
tshark -r capture.pcap -q -z io,phs
tshark -r capture.pcap -Y dns -T fields -e dns.qry.name
tshark -r capture.pcap -q -z follow,tcp,ascii,0
```

Kui HTTP kaudu liikus fail, proovi File > Export Objects > HTTP. DNS-i puhul vaata ebatavaliselt pikki alamdomeene ja korduvat mustrit. TLS-i puhul ei ole sisu tavaliselt loetav; ülesandega kaasa antud TLS key log võib aidata lubatud salvestise analüüsil. Üksik pakett ei pruugi sisaldada kogu sõnumit.

## 6. Kettapilt (Workstation)

```bash
file disk.img
mmls disk.img
fsstat disk.img
fls -r -p disk.img
```

Kui mmls näitab partitsiooni algussektorit, lisa fsstat, fls ja icat käskudele -o SEKTOR. Kui failisüsteem algab kohe pildi algusest, pole seda vaja.

```bash
fls -r -d -p disk.img
icat disk.img INODE > recovered.txt
file recovered.txt
```

INODE tuleb fls väljundist. -d näitab kustutatud kirjeid; kustutatud faili andmed ei pruugi enam alles olla. Autopsy võimaldab sama analüüsi graafiliselt. Otsi dokumente, logisid, arhiive, ajatempleid ja faili nimega sobimatut sisu. Hoia originaal muutmata.

## 7. Programmi analüüs (Witchcraft, Activation pending)

Reverse engineering tähendab programmi tööpõhimõtte uurimist ilma algse lähtekoodita.

```bash
file program
strings -a program | head -100
readelf -h program
objdump -d -M intel program | less
```

Ghidras: New Project > Import File > Analyze > Symbol Tree > Functions. Vaata main-funktsiooni ja Search > For Strings. Tekstile viitavad kohad (XREF) aitavad leida, milline funktsioon seda kasutab. Decompiler kuvab C-laadset pseudokoodi; see ei ole originaalne lähtekood.

Java JAR-i puhul vaata `unzip -l sample.jar`, seejärel ava JD-GUI või Recaf. JavaScripti puhul vorminda kood VS Code'is ja otsi stringide moodustamist, kodeeringuid ning dünaamilist koodi. Muutujate ümbernimetamine ei muuda programmi loogikat. Tundmatut koodi analüüsi staatiliselt või eraldatud VM-is.

### Väike JavaScripti harjutus

```javascript
const a = [72, 101, 108, 108, 111];
console.log(String.fromCharCode(...a));
```

Vastus on Hello. Kui programmis peidetakse stringid arvude või avaldiste sisse, aitab nende eraldi arvutamine koodi mõista.

## 8. Mälutõmmis (Cache)

```bash
file cache-service cache.core
strings -a cache.core | grep -i flag
readelf -n cache.core
gdb -nx -nh -iex 'set auto-load off' cache-service cache.core
```

GDB sees:

```text
info files
info threads
bt
info registers
quit
```

Core dump on protsessi mälu seis kindlal hetkel. Seal võib olla diagnostika, muutujad ja osa programmis töödeldud andmetest. GDB backtrace näitab funktsioonikutsete ahelat. Kui antakse terve süsteemi mälupilt, võib sobida Volatility 3; protsessi core dump ja kogu RAM-i tõmmis on erinevad asjad. Krüpteeritud konteinerite puhul kontrolli formaadi kirjeldust ja autentimistagi, mitte ainult seda, kas väljund näeb loetav välja.

## 9. Krüptograafia (ECDSA)

Tee kindlaks, mida fail sisaldab: algoritm, võtme suurus, nonce/IV, ciphertext, tag, avalik võti või allkiri. Ära aja segi räsimist, krüpteerimist ja digiallkirjastamist.

```bash
python3 -m json.tool evidence.json
sha256sum evidence.json
```

Korduvad ECDSA r-väärtused võivad viidata nonce'i korduskasutusele, nagu vanas ülesandes. AES-GCM vajab õiget võtit, nonce'i ja autentimistagi. RSA puhul vaata, kas ülesandes on ebaharilikult väikesed näidisarvud; harjuta väikeste arvude tegurdamist.

```python
from math import gcd
print(gcd(77, 91))  # 7
print(pow(3, -1, 11))  # 4, sest 3*4 mod 11 = 1
```

Need on väikesed matemaatikaharjutused. Päris võtmete turvalisust hinnatakse teisiti. Kui ülesanne annab täpse krüptoformaadi, järgi seda bait-baidilt. Hex-tekst ja hexist dekodeeritud baidid annavad erineva räsi.

## 10. Veeb, API ja sertifikaadid (Acting director)

Võistlusel ette antud veebilehe puhul vaata kõigepealt lehe lähtekoodi (Ctrl+U), DevTools > Network ja Console. Uuri dokumenteeritud API päringute meetodit, päiseid, vastuse formaati ning HTTP staatust.

| Kood | Tähendus |
|---|---|
| 200 | Päring õnnestus |
| 400 | Vigane päring |
| 401 | Autentimine puudub või ei sobi |
| 403 | Ligipääs keelatud |
| 404 | Ressurssi ei leitud |
| 500 | Serveri viga |

Harjuta esmalt enda kohaliku veebiserveriga. Tee tühja kausta fail index.html ja käivita seal `python3 -m http.server 8000 --bind 127.0.0.1`. Teises terminalis:

```bash
curl -i http://127.0.0.1:8000/
```

Sertifikaadi vaatamine:

```bash
openssl x509 -in auditor.crt -noout -subject -issuer -dates
openssl verify -CAfile ca.pem auditor.crt
```

mTLS puhul kontrollib ka server kliendi sertifikaati. See kinnitab identiteeti, kuid ei tähenda automaatselt kõigi toimingute õigust. Kasuta ainult ülesandes lubatud identiteete ja marsruute. Kui uus ülesanne käsitleb SQL injection'it, XSS-i või ligipääsukontrolli, õpi nende tööpõhimõtteid näiteks PortSwigger Web Security Academy eraldatud harjutustes.

## 11. OSINT ja Git

OSINT tähendab avalikest allikatest info leidmist. CTF-is võivad vihjed olla väljamõeldud konto avalikes postitustes, repodes, commit'ides või piltidel. Hoia otsing ülesande ulatuses.

```bash
git log --all --oneline
git log --all --stat
git show COMMIT
git branch -a
git tag
```

COMMIT asenda tegeliku commit'i ID-ga. Kontrolli README-d, issue'sid ja faili varasemaid versioone. GitHubi veebis saab vaadata History ja Commits. Kui fail kustutati uuemas commit'is, võib see varasemas versioonis alles olla. Kontrolli, et allikas on õige ja kuupäev sobib ülesandega.

## 12. Veel võimalikke uue võistluse ülesandeid

| Ülesanne | Esimene samm |
|---|---|
| Vigane faililaiend | file ja xxd |
| Mitmeosaline arhiiv | failide nimed, arhiivi nimekiri, juhend |
| Logianalüüs | grep, sort, uniq, ajajoon |
| QR-kood | zbarimg, pildi pööramine |
| Helifail | Audacity spektrogramm |
| PDF | pdfinfo, pdftotext, manuste loend |
| Linuxi õigused | ls -l, stat, id enda laboris |
| Programmeerimisülesanne | väike Python skript, testi näidissisendiga |
| Hashi tuvastamine | räsi pikkus ja ülesande kirjeldus |

Logide harjutus:

```bash
grep -in 'error' session.log
sort session.log | uniq -c | sort -nr | head
```

PDF-i puhul:

```bash
pdfinfo document.pdf
pdftotext document.pdf - | head -80
pdfdetach -list document.pdf
```

## 13. Tööriistad, mis enne võistlust valmis panna

Ubuntu/Debian või Kali VM, Python 3, VS Code, Wireshark, CyberChef, Ghidra, GDB, Java analüüsiks JD-GUI, Autopsy. Kali puhul on osa tööriistu juba olemas. Debian/Ubuntu näidiskäsk:

```bash
sudo apt update
sudo apt install file binutils xxd libimage-exiftool-perl binwalk unzip tshark sleuthkit gdb git curl openssl nodejs python3 python3-venv mpack poppler-utils zbar-tools
```

Pakettide saadavus sõltub distributsioonist. Pythonile tee vajadusel virtuaalkeskkond (`python3 -m venv .venv`, `source .venv/bin/activate`). Kontrolli tööriistade olemasolu enne võistlust; ära kuluta võistlusaega paigaldamisele.

## 14. Võistluse ajal

- Vaata alguses kõik ülesanded üle ning lahenda kõigepealt need, mille failitüüpi ja meetodit tunned.
- Kui 10–15 minutiga pole uut infot, pane leiud kirja ja liigu järgmise juurde. Hiljem tule tagasi.
- Otsi flagi vormingut, kuid ära eelda, et uuel võistlusel on sama prefiks KTMTY.
- Pane iga käsu tulemus ja huvitavad failinimed kirja. Nii saad jätkata ka pärast pausi.
- Kui tööriist ei leia midagi, ei tähenda see, et failis pole peidetud infot. Proovi teist meetodit ja loe vihjet uuesti.

Kõige olulisem on õppida ära tundma ülesande tüüpi. Ei pea kõiki käske ega krüptograafia valemeid peast teadma, kuid peab teadma, mida otsida ja kuidas tulemust kontrollida.

## 15. Harjutamise kohad

- picoCTF / picoGym: https://picoctf.org/
- OverTheWire Bandit: https://overthewire.org/wargames/bandit/
- Cryptohack: https://cryptohack.org/
- PortSwigger Web Security Academy: https://portswigger.net/web-security
- CyberChef: https://gchq.github.io/CyberChef/

Need on üldised soovitused, mitte uue KüberNaaskli ülesannete nimekiri. Harjutuste ja tööriistade praegust saadavust ei ole eraldi kontrollitud.
