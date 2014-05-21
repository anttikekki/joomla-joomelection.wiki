Asennuksen onnistuinen vaatii että luvussa 3 kuvattu vaadittava tekinen ympäristö on valmiina.

## 4.1 Joomlan asennus

* Lataa Joomla! 3 -sukupolven uusin versio Joomlan [kotisivuilta](http://www.joomla.org/download.html)
    Joomla 3 [asennusoppaasta](http://docs.joomla.org/J3.x:Installing_Joomla) löydät tarkat ohjeet asentamisesta. Pääkohdiltaan asennus menee seuraavasti:
  * Luo MySQL-tietokanta valmiiksi. Ota talteen kannan nimi, käyttäjätunnus ja salasana.
  * Pura Joomlan asennuspaketti palvelimelle.
  * Ohjaa www-selain kyseiseen kansioon. Tällöin asennus käynnistyy.
  * Syötä tietokannan tiedot. Esimerkkidataa ei kannata asentaa.
  * Asennuksen jälkeen poista /install-hakemisto
  * Joomlan asennus on valmis. 
* Asenna haluamasi lisäkielet. Suomi-käännös julkiselle sivustolle ja ylläpito-osioon löytyy osoitteesta [joomla.fi](http://www.joomla.fi/tiedostot/cat_view/19-joomla-3-x-tiedostot/20-kielitiedosto-joomla-3-x)-sivustolta. Kielipaketit asennetaan Joomlaan Lisäosat->Lisäosien hallinta -valikon kautta. Haluttu kieli pitää myös muistaa ottaa käyttöön Järjestelmä->Ohjauspaneeli->Kielten hallinta -valikosta. Vain yksi kieli voi olla kerralla aktiivinen.

## 4.2 Joomlan konfgurointi

Mene Joomlan admistrator näkymään ja siellä Järjestelmä->Sivuston asetukset -valikkoon ja tee seuraavat asetukset:

* Poista Käyttäjien hallinta -osiosta käyttäjien mahdollisuus rekisteröityä sivustolle. Tätä ei tarvita koska äänestäjät syötetään järjestelmään ylläpitäjän toimesta.
* Aseta oikea aikavyöhyke (tätä käytetään vaalin aukiolon tarkastamiseen).
* Aseta Palvelin-osioon sivuston lähettämien sähköpostien lähettäjäosoite ja lähettäjän nimi. Näitä tietoja käytetään jos lähetät tunnuksia äänestäjälle sähköpostilla äänestysjärjestelmän kautta.
* Aseta Järjestelmä-kohdasta kirjautumisession elinkikä vähintään 30 minuuttiin. Muuten sessio saattaa vanhentua kesken äänestämisen jos äänestäjä haaveilee pitkään. 

## 4.3 Äänestysjärjestelmän asennus

* Asenna Äänestysjärjestelmä zip-paketista saman asennusnäkymän kautta kuin kielet osiossa 4.1. Äänestysjärjestelmäkomponentin voit ladata sen [kotisivuilta](https://github.com/anttikekki/joomla-joomelection/)
* Luo sivupalkkiin linkki äänestysjärjestelmään Valikot->Main menu -näkymässä. Linkitä se Joomelection -nimiseen näkymään.
* Varmista että Login form -moduuli näkyy sivupalkissa. Login näkymän otsikkoa, tekstiä ja kuvaa voi muuttaa Lisäosat->Moduulien hallinta -valikossa. Seuraavat asetukset kannattaa asettaa:
  * Kirjaudu-näytön uudelleenohjaus URL: minne käyttäjä ohjataan kirjautumisen jälkeen. Tähän kannattaa laittaa äänestysjärjestelmän sivupallkilinkin osoite.
  * Kirjaudu-näytön kuvausteksti: tähän kannattaa tieto siitä mistä kirjautumistunnukset löytyy ja mihin voi ottaa yhteyttä ongelmatilanteissa.