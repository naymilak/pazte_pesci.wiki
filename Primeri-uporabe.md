Demo verzija projekta omogoca uporabo slik in videoposnetkov.\
Ce zelite skripto zagnati nad sliko/ videoposnetkom, jih morate prvo dodati v repozitorij, in sicer v ze obstojec direktorij **./assets/demo/**.\
Za **slike** je priporocen format .PNG.\
Za **videoposnetke** je priporocen format .MP4.\

_V ./assets/photos/ so slike in videoposnetkih na katerih je bila skripta testirana._

## Namestitev zahtev
1. V terminalu zazenite ukaz (namestile se bodo vse potrebne knjiznice in verzije)\
`pip install -r .\detections\pedestrian_detection\requirements.txt`\


## Demo nad sliko
Ce zelite zagnati skripto nad vaso sliko (shranjeno v ./assets/demo/), sledite korakom:
1. V terminalu zazenite ukaz\
`python .\detections\pedestrian_detection\pedestrian_detection_v1.py --weights .\detections\pedestrian_detection\yolov5s.pt --source .\assets\demo\<ime_slike>.PNG`
2. Ustvarila se bo nova slika, na kateri bo zaznana oseba oznacena.

## Demo nad videoposnetkom
Ce zelite zagnati skripto nad vasim videoposnetkom (shranjenim v ./assets/demo/), sledite korakom:
1. V terminalu zazenite ukaz\
`python .\detections\pedestrian_detection\pedestrian_detection_v1.py --weights .\detections\pedestrian_detection\yolov5s.pt --source .\assets\demo\<ime_videoposnetka>.mp4`
2. Pocakajte da se skripta uspesno izvrsi.
3. Za vsako sliko (frame) v videoposnetku v terminalu izpise ali je zaznalo pesca in ce predstavlja nevarnost.
4. Kot rezultat pa shrani videoposnetek z oznacbami in opozorili v detections\pedestrian_detection\runs\detect\exp<number>

Na ustvarjenem videoposnetku se pesec izrise obroba zaznane osebe in izpis ali predstavlja nevarnost (_'Ni nevarnosti'_ ali _'PAZI PESEC'_).

## Uporaba zaznave nevarnosti (demo)
1. Odprite direktorij **./detections/danger_detection/**
2. Kopirajte skripto **danger_detection_v1.py** in sliko **slika_02_27.PNG** (Ctrl + C)
3. Datoteki prilepite v poljuben direktorij na racunalniku (Ctrl + V)
4. Odprite Python aplikacijo (priporocen Spyder) in v njej odprite skripto **danger_detection_v1.py**
5. Zazenite skripto (F5 (Spyder))

Rezultat skripte bo slika na kateri bo oznacen pesec z zelenim okvirjem in meja nevarnosti (rdeca crta). V primeru, da je pesec znotraj meje nevarnosti se bo v terminalu izpisalo "PAZI PESEC!".

## Rocno premikanje meje nevarnosti (demo)
Z naslednjo skripto preiskusite rocni premik meje nevarnosti.
1. Znotraj repozitorija odprite terminal
2. Zazenite ukaz `python .\detections\danger_detection\moving_line_demo.py`
3. Odprlo se bo okno na katerem oznacite poljubno sliko (na kateri boste testirali) in pritisnite 'Odpri' (ang. 'Open')
4. Nato se bo odprlo novo okno na katerem bo vasa izbrana slika in izrisana meja nevarnosti (rdeca crta).
5. Mejo nevarnosti lahko s pomocjo miske premikate tako, da kliknete in povlecete poljubno tocko rdece crte.

Skripta je namenjena demonstraciji kako bo lahko uporabnik v aplikaciji sam prilagajal mejo nevarnosti svojim potrebam (uporabnik poravna mejo glede na havbo avtomobila).