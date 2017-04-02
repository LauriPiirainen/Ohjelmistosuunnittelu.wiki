# Käyttäjätunnuksen luonti
Käyttäjä pystyy kirjautumaan palveluun saamallaan tunnuksella ja nimellään

## Kuva
![](http://i.imgur.com/5x0JcsR.png)

### Laatija Lauri Piirainen

* 01.04.2017 / V 1.01.1
* Prosessi: Järjestelmään kirjautuminen

### Käyttäjäroolit Kuvataan käyttötapauksen käyttäjäroolit Roolin oikeudet

* Arvioinnin suorittaja: Luku- ja kirjoitusoikeudet
* pääkäyttäjä: Kaikki oikeudet

### Esitiedot/ehdot

* Järjestelmän etusivulta pääsee kirjautumaan järjestelmään annetulla tunnuksella, joka on tullut sähköpostiin. Järjestelmään pystyy myös antamaan nimen, joka helpottaa myöhempää tunnistamista(ei ole pakollinen).Tunnistautumisen jälkeen järjestelmä avaa arviointilomakkeen tietokannasta.

### Käyttötapauksen kuvaus

* 1. Käyttäjä syöttää Tunnusluvun jonka hän on saanut sähköpostissa.
* 2. Järjestelmä avaa tunnuslukua vastaavan lomakkeen tietokannasta.
* 3. Lomake avautuu käyttäjälle.
* 4. Käyttäjä lähettää arviointilomakkeen "lähetä" painikkeella.
* 5. Järjestelmä tallentaa lähetetyn arviointilomakkeen tietokantaan.

### Poikkeukset

* Käyttäjä haluaa keskeyttää arviointiprosessin, joten hän painaa "keskeytä" painiketta ja arviointipohja tallentuu tietokantaan, mutta sitä ei merkata valmiiksi vaan se jää "kesken" olevaan tilaan.

### Lopputulos

Käyttäjä saa tehtyä arvioinnin ja arviointilomake tallentuu tietokantaan.

v1. Käyttäjän pitää pystyä keskeyttämään palvelu.
v2. Käyttäjän pitää pystyä jatkamaan arviointia myöhemmin.