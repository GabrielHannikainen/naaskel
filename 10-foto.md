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
