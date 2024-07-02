## Pošiljanje slik v živo
**Namen**
Cilj te funkcionalnosti je omogočiti aplikaciji, da pošilja slike cestišča in okolice v realnem času za analizo. To je ključnega pomena za pravočasno zaznavanje pešcev in kolesarjev ter opozarjanje voznika na morebitne nevarnosti.

**Način implementacije**
Slike bodo zajete s kamero pametnega telefona in poslane v realnem času s pomočjo Docker-ja na računalnik, kjer bodo obdelane s pomočjo Python skripte.
Uporabniški vmesnik aplikacije bo vključeval gumb za začetek in prekinitev pošiljanja slik v živo.

**Način uporabe**
* Uporabnik odpre aplikacijo in pritisne gumb "Start".
* Sistem bo začel zajemati slike s kamero in jih pošiljati.
* Uporabnik lahko kadarkoli prekine pošiljanje s pritiskom na gumb "Stop".

Implementacija te funkcionalnosti je povezana z [Jira Issue #9](https://student-team-dkddh8vl.atlassian.net/browse/SCRUM-9)

## Zaznavanje pešcev in kolesarjev
**Namen**
Namen te funkcionalnosti je zaznati pešce in kolesarje na slikah, ki jih aplikacija prejme v realnem času. To je ključno za identifikacijo potencialnih nevarnosti na cestišču.

**Način implementacije**
Za zaznavanje pešcev in kolesarjev se uporablja YOLOv5 model za detekcijo objektov, implementiran v Pythonu.
Detekcijski model je implementiran v datoteki _pedestrian_detection_v1.py_. Model YOLOv5 je predhodno natreniran na ustrezem naboru podatkov in se uporablja za analizo vsake prejete slike.
Slike so obdelane in rezultati detekcije so shranjeni v JSON formatu, ki vključuje koordinate zaznanih objektov.

**Način uporabe**
* Sistem prejme sliko in jo pošlje detekcijskemu modelu.
* Model analizira sliko in vrne rezultate detekcije v JSON formatu.
* Rezultati so nato posredovani skripti za zaznavanje nevarnosti.
* Uporabniku v aplikaciji zaznan objekt označi in glede na rezultat algoritma nevarnosti ustrezno opozori uporabnika glede nevarnosti.

Implementacija te funkcionalnosti je povezana z [Jira Issue #8](https://student-team-dkddh8vl.atlassian.net/browse/SCRUM-8)

## Presoja nevarnosti
**Namen**
Ta funkcionalnost presoja, ali zaznani pešci ali kolesarji predstavljajo neposredno nevarnost za voznika. Sistem glede na navidezno mejo nevarnosti oceni, ali je pešec preblizu vozila ter glede na to poda opozorilo.

**Način implementacije**
Algoritem za presojo nevarnosti je implementiran v Pythonu in temelji na matematičnih izračunih presekov zaznanih objektov (pešcev, kolesarjev) z navidezno mejo (črta okoli havbe vozila).
Algoritem je implementiran v datoteki _danger_detection_v1.py_, kjer za vsako zaznano osebo izračuna presek z mejo nevarnosti na podlagi njenih koordinat. Integriran pa je znotraj skripte _pedestrian_detection_v1.py_.
V primeru preseka, se kot rezultat pošlje boolean vrednost _true_, v nasprotnem primeru pa _false_.

**Način uporabe**
* Skripta prejme podatke o zaznanih objektih in njihove koordinate.
* Algoritem izračuna presek zaznanih koordinat in mejo nevarnosti ter vrne boolean vrednost.

Implementacija te funkcionalnosti je povezana z [Jira Issue #13](https://student-team-dkddh8vl.atlassian.net/browse/SCRUM-13)

## Zaznavanje prehodov za pešce
**Namen**
Cilj te funkcionalnosti je zaznati prehode za pešce na slikah. Voznika zvočno opozori o prehodu za pešce, da naj bo bolj pozoren.

**Način implementacije**
Za zaznavanje prehodov za pešce se pravtako uporablja model YOLOv5, skupaj z dodatnimi filtri za prepoznavanje specifičnih vzorcev prehodov.
Detekcijski model za prehode je implementiran v datoteki _crosswalk_detection.py_, ki pa je integrirana v _pedestrian_detection_v1.py_.

**Način uporabe**
* Prejete slike so analizirane z detekcijskim modelom za prehode. 
* Rezultati bodo posredovani aplikaciji.

Implementacija te funkcionalnosti je povezana z [Jira Issue #4](https://student-team-dkddh8vl.atlassian.net/browse/SCRUM-4)

## Opozarjanje voznika
**Namen**
Funckionalnost je namenjena opozarjanju voznika na zaznane nevarnosti v realnem času, kar pripomore k varnejši vožnji in zmanjšanju tveganja za nesreče.

**Način implementacije**
Še ni določeno...

**Način uporabe**
* Sistem bo dobil dve vrednosti, ena bo za nevarnost, druga pa za zaznavo prehoda za pešce.
* Glede na vrednost se bo izvedla ustrezna akcija:
> 1. NEVARNOST: Na aplikaciji bo izpisalo "PAZI PEŠEC" in predvajal se bo še neodločeno zvočno opozorilo.
> 2. PREHOD: Aplikacija bo predvajala še neodločeno (vendar milejšo) zvočno opozorilo.
* Po nekaj sekundah bodo opozorila samodejno izginila iz zaslona.

Implementacija te funkcionalnosti je povezana z [Jira Issue #14](https://student-team-dkddh8vl.atlassian.net/browse/SCRUM-14)