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
