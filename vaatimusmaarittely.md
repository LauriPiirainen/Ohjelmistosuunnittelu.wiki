# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](vaatimusmaarittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](vaatimusmaarittely#sidosryhmät-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](vaatimusmaarittely#sidosryhmäkuva-stakeholder-map)
* [Asiakaspolku](vaatimusmaarittely#asiakaspolku-customer-journey)
* [Touchpoint](vaatimusmaarittely#touchpoint)
* [Yleinen käyttötapaus](vaatimusmaarittely#yleiset-käyttötapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](vaatimusmaarittely#palveluun-liittyvät-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](vaatimusmaarittely#palveluun-liittyvät-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](vaatimusmaarittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](vaatimusmaarittely#tärkeimmät-tunnistetut-ominaisuudet-features)
* [Julkaisun suunnitelma](vaatimusmaarittely#julkaisun-suunnitelma)
* [Palvelun/ohjelmiston arkkitehtuuri](vaatimusmaarittely#palvelunohjelmiston-arkkitehtuuri)
* [Testaus ja laadunvarmistus](vaatimusmaarittely#testauksen-vaatimukset-testing-requirements)
* [Lähteet](vaatimusmaarittely#dokumentit-standardit-ja-lähteet)

## Johdatus

Tämän vaatimusmäärittely käsittää sähköisen opinnäytetyön arviointityökalun vaatimukset. Tehtävänä on määrittää tuotteen vaatimukset ja mahdolliset lähestymistavat projektiin. Työ on tarkoitettu JAMK:in opinnäyttetöitä ajatellen.


### Palvelukuvaus

* Palvelu tluee Jamk:in käyttöön ja sen tarkoituksena on helpottaa opinnäytetyön arvointiprosessia.
* Arvointiprosessi voisi toimia kätevästi sähköisessä muodossa ja se ottaisi huomioon käyttäjien eri arvomaailmat.
* Esimerkiksi yksityishenkilön yksityisyydensuoja, vapaa lähdekoodi yms.
* Palvelua käytetään selaimen kautta ja arviointi on mahdollista suorittaa ilman rekisteröitymistä

### Vaatimusmäärittelytyön tilaaja

* JAMK:in Lehtori Karo Saharinen

### Vaatimusmäärittelyn toimittaja

* Opiskelija Lauri Piirainen, JAMK, kyberturvallisuus

## Asiakastarina

* Opiskelijan palautettua opinnäytetyö ja koulutusvastaavan tarkastettua tämä, lähetetään kaikille arviointiin kuuluville osapuolille henkilökohtainen koodi, jolla pääsee arvioimaan työn.
* Arvioija antaa koodin koodikenttään jolloin hän pääsee arvioimaan työtä. Arvioinnin pystyy tarvittaessa jättämään kesken sillä tieto tallentuu automaattisesti. 


## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

* [Profiili 1 - Ossi Opiskelija](OssiOpiskelija)
* [Profiili 2 - Antero Ahertaja](AnteroAhertaja)
* [Profiili 3 - Harri Hakkeri](HarriHakkeri)
* [Profiili 4 - Heidi Hyötyjä](HeidiHyötyjä)
* [Profiili 5 - Tiina Tosikko](TiinaTosikko)


## Sidosryhmäkuva (Stakeholder map)

![](https://i.imgur.com/qAg3tis.png)

## Asiakaspolku (Customer Journey)

![](https://i.imgur.com/rHK3eyT.png)


## Touchpoint

![](http://i.imgur.com/UNwqntB.png)


## Yleiset käyttötapaukset (General Use Cases)


![](https://openclipart.org/image/800px/svg_to_png/28058/cfry-Use-Case.png&disposition=attachment)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)


| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Työtä ei voi palauttaa ilman tunnistautumista |
| REQ002 | Koulutusvastaavan täytyy tunnistautua palveluun |
| REQ003 | Kielen valitseminen (Suomi, Englanti) täytyy olla mahdollista |
| REQ004 | Arviointi pitää pystyä keskeyttämään ja jatkamaan siitä, mihin jäätiin | 
| REQ005 | Arviointi pitää pystyä suorittamaan rekistöröitymättä palveluun |
| REQ006 | Arvioijan täytyy saada ilmoitus, kun arviointi on valmis |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)


### Suorituskyky? (Performance)


| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ00x | Täytyy toimi myös joillain vanhemman mallin selaimilla |
| REQ00x | Pitää toimia suuresta viivestä huolimatta |

### Luotettavuus?


| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ00x | Opiskelijan ja koulutusvastaavan:n täytyy tunnistaututa JAMK:in tunnusten kautta palveluun | 
| REQ00x | Muu mahdollinen tunnistautuminen varmennettava sähköposti koodin kautta | 


### Tietoturva?


| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ00x | Salattuyhteys pakollinen |
| REQ00x | Datan hajottaminen eri servereille? |
| REQ00x | Varmuuskopiointi |

### Käytettävyys


| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ00x | Ei mainoksia tai muita ylimääräisiä "bannereita" |
| REQ00x | Selkeä ulkoasu, helppo suorittaa myös tietokonetta vähemmän käyttävälle |



## Palvelu MockUp-prototyyppi


![](http://i.imgur.com/iM0PXQv.jpg)

[Linkki prototyyppiin](https://www.fluidui.com/editor/live/livePreview/cF9mZmhEaVVUaGhGeVNBc21tMHZBbERtN3hsV3Z5UkFjNQ==)


## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


