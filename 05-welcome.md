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
