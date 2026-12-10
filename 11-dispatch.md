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
