# Testitapaus - 1
## Testitapaus ID : TCID1234

* Testitapauksen suunnittelija: Lauri Piirainen
* Testitapauksen hyväksyjä: Lauri Piirainen
* Luontipvm : 02.04.2017

## Päivityshistoria

versio 0.1 - 28.04.2017 - Larzi - testitapaus luotu

### Testitapauksen kuvaus

Pyritään testaamaan, että muistutus ominaisuus toimii. Muistutuksen pitäisi tulla sähköpostiin viikon päästä arvioinnin keskeyttämisestä

### Alkutilanne (Pre-state):

* Valmiina tulee olla arviointipohja ja tunnus palveluun

### Testiaskeleet (Test Steps)

Askel ja odotettu tulos

    1. kirjaudu palveluun
    2. Tee 2 arviointitapausta
    3. Paina "keskeytä" painiketta
    4. Syötä sähköpostiosoite
    5. Odota yksi viikko
    6. tarkista antamasi sähköposti

### Huomioitava testin aikana

* Sähköposti on syötettävä oikein

### Testin "tuomio"/tulos (Pass/Fail Criteria):

*   PASS: testi hyväksytty
*   FAIL: