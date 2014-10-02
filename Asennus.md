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
* Asenna haluamasi lisäkielet jos haluat että vaalijärjestelmä näkyy useammalla kielellä. Lue ohjeet moniekielisyyden tuen lisäämiseen sivustolle: [[Monikielisyyden tuki]].

## 4.2 Joomlan konfgurointi

Mene Joomlan admistrator näkymään ja siellä Järjestelmä->Sivuston asetukset -valikkoon ja tee seuraavat asetukset:

* Poista Käyttäjien hallinta -osiosta käyttäjien mahdollisuus rekisteröityä sivustolle. Tätä ei tarvita koska äänestäjät syötetään järjestelmään ylläpitäjän toimesta.
* Aseta oikea aikavyöhyke (tätä käytetään vaalin aukiolon tarkastamiseen).
* Aseta Palvelin-osioon sivuston lähettämien sähköpostien lähettäjäosoite ja lähettäjän nimi. Näitä tietoja käytetään jos lähetät tunnuksia äänestäjälle sähköpostilla äänestysjärjestelmän kautta.
* Aseta Järjestelmä-kohdasta kirjautumisession elinkikä vähintään 30 minuuttiin. Muuten sessio saattaa vanhentua kesken äänestämisen jos äänestäjä haaveilee pitkään. 

## 4.3 Äänestysjärjestelmän asennus

* Asenna Äänestysjärjestelmä zip-paketista saman asennusnäkymän kautta kuin kielet osiossa 4.1. Äänestysjärjestelmäkomponentin voit ladata sen [kotisivuilta](https://github.com/anttikekki/joomla-joomelection/)
* Luo sivupalkkiin linkki äänestysjärjestelmään Valikot->Main menu -näkymässä. Linkitä se Joomelection -nimiseen näkymään. Lue myös ohjeet moniekielisyyden tuen lisäämiseen sivustolle: [[Monikielisyyden tuki]].
* Varmista että Login form -moduuli näkyy sivupalkissa (oletus Joomlassa). Login näkymän otsikkoa, tekstiä ja kuvaa voi muuttaa Lisäosat -> Moduulien hallinta -valikossa.