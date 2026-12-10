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
