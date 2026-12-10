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
