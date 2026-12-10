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
