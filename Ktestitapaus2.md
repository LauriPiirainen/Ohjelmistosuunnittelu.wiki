# Testitapaus - 2
## Testitapaus ID : TCID2345

* Testitapauksen suunnittelija: Lauri Piirainen
* Testitapauksen hyväksyjä: Lauri Piirainen
* Luontipvm : 02.04.2017

## Päivityshistoria

versio 0.1 - 28.04.2017 - Larzi - testitapaus luotu

### Testitapauksen kuvaus

Pyritään testaamaan, että arvioinnin keskeyttäminen on mahdollista. Keskeyttämisen yhteydessä tulisi saada koodi, jolla arviointia pääsee jatkamaan. Lisäksi sähköpostin kysynnän kuuluisi toimia, jotta muistutusvaihe voisi toimia.

### Alkutilanne (Pre-state):

* Valmiina tulee olla arviointipohja.

### Testiaskeleet (Test Steps)

Askel ja odotettu tulos

    1. Kirjaudu palveluun
    2. Tee 2 arviointitapausta
    3. Paina "keskeytä" painiketta
    4. Ota talteen annettu koodi
    5. Syötä sähköposti

### Huomioitava testin aikana

* Koodi tulee muistaa ottaa talteen, jos sähköpostia ei syötä.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

*   PASS: testi hyväksytty
*   FAIL: