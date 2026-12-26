# App Sole

Dove sarà il sole a una certa ora e in un certo giorno dell'anno: ombre di palazzi e rilievi su una mappa 3D, ora dorata, ora blu, stima della luce e previsioni di nuvolosità.

Eclissi di Sole e di Luna visibili dal luogo scelto nei prossimi 10 anni: orari, mappa di visibilità su palazzi e rilievi, ricerca dei punti con l'orizzonte libero o sul mare nei dintorni, promemoria per il calendario.

All'apertura: fino a che ora il punto resta al sole o in ombra, il panorama dei palazzi e dei rilievi attorno con il percorso del sole (gira con la bussola) e la prossima luce buona per fotografare.

Quattro tavole: Sole (apertura, orari, anno della luce, volta del cielo), Mappa (ombre, ultimo sole, eclissi), Atmosfera (sezione del cielo e condizioni per la fotografia), Eclissi.

All'apertura l'app chiede la posizione precisa del telefono e parte da lì. Con la bussola il cielo e la mappa si orientano nella direzione in cui è puntato il telefono; la declinazione magnetica è corretta con il World Magnetic Model 2025. Posizione e direzione restano sul telefono, tranne le coordinate necessarie a chiedere mappa e meteo della zona. I link `#luogo=lat,lon` aprono un punto preciso.

Se l'app è già stata usata, si apre subito sulla zona dell'ultima posizione e si corregge quando arriva il GPS. La mappa 3D viene preparata solo quando la si apre; le tessere dei rilievi restano nella memoria del browser.

L'app è un solo file, `index.html`, e gira interamente nel browser.

## Dati usati

- Palazzi e strade: © OpenStreetMap contributors (ODbL), tramite OpenFreeMap (OpenMapTiles) oppure Overpass API
- Rilievi: Terrain Tiles (Mapzen su AWS); in Europa dati Copernicus EU-DEM
- Meteo e ricerca dei luoghi: Open-Meteo.com (CC BY 4.0); nomi dei luoghi da GeoNames
- Eclissi: [Astronomy Engine](https://github.com/cosinekitty/astronomy) di Don Cross, licenza MIT, incluso nel file
- Coste del globo: Natural Earth, pubblico dominio
- Correzione della bussola: World Magnetic Model 2025, NOAA/NCEI e BGS
