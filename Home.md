# Dokumentacija projekta - Umetna inteligenca za zaznavanje ljudi

## 1. Specifikacije projekta 

Dokumentacija študentskega projekta se začne z opredelitvijo specifikacij projekta na naslednji način:

- **Opredelitev namena**:
    - Namen študentskega projekta je razviti sistem umne inteligence, ki je sposoben zaznavanja ljudi v bližini vozila in izdajanja opozoril vozniku v primeru, da zaznana oseba predstavlja nevarnost za vozilo. Sistem cilja na zadovoljitev varnostnih potreb voznikov in potnikov.

- **Opis rešitve**:
    - Rešitev vključuje implementacijo algoritma umne inteligence, ki je sposoben realnočasovnega zaznavanja ljudi z uporabo tehnik obdelave slik. Projekt uporablja modele strojnega učenja, izurjene na označenih naborih podatkov, za natančno identifikacijo ljudi.

- **Funkcionalne zahteve**:
    - Ključne funkcionalnosti vključujejo realnočasovno obdelavo slik za zaznavanje ljudi.
    - Sistemski zahtevi vključujejo zmogljivosti visokozmogljivega računalništva, da se zagotovi hitro obdelovanje slik, posnetih s kamero, nameščeno na vozilu.

Reference: [Kako napisati specifikacijo programske opreme (SRS) dokumenta](https://www.perforce.com/blog/alm/how-write-software-requirements-specification-srs-document)

## 2. Navodila za namestitev in prijavo v sistem 

Ta razdelek zagotavlja navodila za namestitev rešitve in prijavo v sistem. Navodila naj omogočajo novim uporabnikom iz ciljne skupine uporabnikov, da začnejo uporabljati rešitev.

- **Namestitev**:
    - Kloniranje repozitorija: `git clone https://gitlab.com/username/repository.git`
    - Sledite navodilom za namestitev, ki so navedena v datoteki README.md.

- **Prijava v sistem**:
    - Obiščite določen URL za dostop do strani za prijavo.
    - Vnesite svoje poverilnice, da se prijavite v sistem.

## 3. Ključni primeri uporabe 

Ta razdelek predstavlja pet pogostih scenarijev uporabe rešitve na podlagi določenih projektih specifikacij. Vsak scenarij je predstavljen kot navodilo, ki uporabnika vodi skozi delovni postopek od prijave v sistem do zaključka naloge.

### Scenarij 1: Zaznavanje ljudi med vožnjo

- **Cilj**:
    - Uporabnik želi zaznati ljudi med vožnjo in prejeti opozorila, če oseba predstavlja nevarnost za vozilo.
- **Koraki**:
    1. Prijavite se v sistem.
    2. Aktivirajte modul umne zaznave.
    3. Spremljajte opozorila sistema med vožnjo.
- **Rezultat**:
    - Sistem izda opozorila, če je zaznana potencialno nevarna oseba v bližini vozila.

(Ponovite podobne razdelke za dodatne scenarije.)

## 4. Dokumentacija izvedenih lastnosti 

Ta razdelek zagotavlja podrobno dokumentacijo izvedbe ključnih lastnosti ali podnalog z uporabo sistema sledenja nalogam GitLab.

- **Lastnost**: Realnočasovno zaznavanje ljudi
    - **Namen**:
        - Zaznati ljudi v realnem času z uporabo algoritmov obdelave slik.
    - **Izvedba**:
        - Uporaba konvolucijskih nevronskih mrež (CNN), izurjenih na označenih naborih slik, za natančno zaznavanje ljudi.

(Nadaljujte z dokumentiranjem izvedenih lastnosti v enakem formatu.)


