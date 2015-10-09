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

* Aseta oikea aikavyöhyke Palvelin-välilehdellä: Helsinki (tätä käytetään vaalin aukiolon tarkastamiseen).
* Aseta Palvelin-välilehdellä sivuston lähettämien sähköpostien lähettäjäosoite. Näitä tietoja käytetään jos lähetät tunnuksia äänestäjälle sähköpostilla äänestysjärjestelmän kautta.
* Aseta Järjestelmä-välilehdeltä kirjautumisession elinkikä vähintään 30 minuuttiin. Muuten sessio saattaa vanhentua kesken äänestämisen jos äänestäjä haaveilee pitkään.

Mene Käyttäjät -> Käyttäjien hallinta -> Asetukset ja poista käyttäjien mahdollisuus rekisteröityä sivustolle. Tätä ei tarvita koska äänestäjät syötetään järjestelmään ylläpitäjän toimesta.

## 4.3 Äänestysjärjestelmän asennus

* Asenna Äänestysjärjestelmä menemällä Lisäosat -> Lisäosien hallinta -> Asenna URL-osoitteesta. Syötä kenttään uusimman version latasulinkki äänestysjärjestelmän [kotisivuilta](https://github.com/anttikekki/joomla-joomelection/), esim. _https://github.com/anttikekki/joomla-joomelection/archive/2.1.4.zip_
* Luo sivupalkkiin linkki äänestysjärjestelmään Valikot->Main menu -näkymässä. Linkitä se Joomelection -nimiseen näkymään. Lue myös ohjeet moniekielisyyden tuen lisäämiseen sivustolle: [[Monikielisyyden tuki]].
* Varmista että Login form -moduuli näkyy sivupalkissa (oletus Joomlassa). Login lomakkeen asetuksia voi muuttaa Lisäosat -> Moduulien hallinta -valikossa.