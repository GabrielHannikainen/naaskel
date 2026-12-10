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
