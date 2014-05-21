Äänestäjät-osiossa näkyy lista kaikisa äänestäjistä. Listassa on seuraavat tiedot äämestäjästä:

* **Nimi**
* **Käyttäjätunnus**: tunnus jolla kirjaudutaan äänestysnäkymään
* **Sähköposti**: äänestäjän sähköpostisoite johon käyttäjätunnuksen ja salanan voi lähettää
* **Tunnukset lähetetty sähköpostiin?**: onko äänestäjälle lähetetty äänestystunnuksia tämän järjestelmän kautta?
* **Äänestänyt**: onko äänewstäjä äänestänyt tässä vaalissa? Näytettävä vaali valitaan listausnäkymän oikean yläreunan Valitse vaali jonka äänestysstatus äänestäjälle näytetään-alasvetovalikosta. 

Jokaisella äänestäjällä on oikeus äänestää jokaisessa syötetyssä vaalissa. Äänestäjät ovat siis järjestelmäkohtaisia, ei vaalikohtaisia.

### 6.5.1 Äänestäjien lisääminen

Äänestäjiä voi lisätä äänestysjärjestelmään joko yksitellen käsin syöttämällä tai sitten CSV-listasta monta kerrallaan.

### 6.5.1.1 Äänestäjien lisääminen yksitellen

Äänestäjät-osion listausnäkymän oikeassa yläreunassa Uusi-painike josta pääsee äänestäjän lisäysnäkymään. Aukeutuvassa näkymässä syötetään seuraavat tiedot:

* **Nimi**: Äänestäjän nimi joka näkyy sähköpostiviestissä sekä sivustolle kirjautumisen yhteydessä. Ei tarvitse olla yksilöllinen, eli monta Matti Virtasta voi olla samaan aikaan.
* **Käyttäjätunnus**: Käyttäjätunnus syötetään äänestyssivulle kirjautuessa. Täytyy olla yksilöllinen jokaisella äänestäjällä.
* **Sähköposti**: Äänestäjän sähköpostiosoite. Täytyy olla yksiöllinen jokaisella äänestäjällä. Sähköpostiosoite on syötettävä vaikka sitä ei käytettäisikään. Jos et aio lähettää postia äänestäjille, voi keksiä sähköpostisoitteet kunhan ne ovat oikean muotoisia: esimerkiksi testi1@testi.tt, testi2@testi.tt jne.
* **Salasana**: Salasana syötetään äänestyssivulle kirjautuessa. Ei tarvitse olla yksilöllinen.
* **Lähetä käyttäjätunnukset käyttäjän sähköpostiin?**: Jos haluat niin äänestäjän tiedot voidaan lähettää tämän sähköpostiin tallennettaessa. Käytettävä vaali pitää valita sen takia että lähetettävän sähköpostin tekstisisältö päätetään vaalin muokkausnäkymässä kohdassa Äänestäjälle lähetettävä sähköpostiviesti. 

HUOM! Äänestäjän salasanaa ei tallenneta tietokantaa selkokielisena vaan salattuna niin ettei sitä enää koskaan saa selville. Tämä on tietoturvaominaisuus jolla varmistetaan ettei kukaan saa tietomurrossakaan tunnuksia selville. Jos haluat lähettää sähköpostilla tunnukset äänestäjälle, sinun on aina syötettävä äänestäjälle uusi salasana. Muuten sähköpostissa näkyy käyttökelvoton salakirjoitusasu salasanasta.

### 6.5.1.2 Äänestäjien lisääminen ryhmässä

Äänestäjiä pystyy lisäämään ryhmässä lataamalla valmiiksi luodun listan vaalijärjestelmään. Tiedosto pitää olla CSV-muodossa.

Excelin .xls-muotoa ei tueta koska PHP-ohjelmoinympäristössä ei ole tarpeeksi luotettavaa tekniikkaa lukea Excelin omaa .xls-tiedostomuotoa. Tämä johtuu siitä että CSV on tekstimuotoinen formaatti, eli .csv-tiedoston voi avata tekstieditoriin. Excelin .xls-tiedosto taas on binäärimuotoista dataa jolloin sen lukeminen paljon hankalampaa. Lisäksi .xls on suljettu formaatti jonka rakenteen saa selville vain maksalla tiedosta Microsoftille tai itse tutkimalla. Tämän takia tässä ohjelmassa on vain CSV-tuki. Tämä ei muuta ohjeelman käyttöä koska Excelistä pystyy tallentamaan tiedot CSV-muodossa valitsemalla tiedostomuodoksi CSV tallennusikkunassa.

CVS-tiedotossa pitää olla äänestäjän tiedot peräkkäisissä sarakkeissa seuraavassa järjestyksessä (sarakenimiä ei saa olla tiedostossa):

Äänestäjän nimi | Käyttäjätunnus | Salasana | Sähköpostiosoite
----------------|----------------|----------|------------------
Matti Meikäläinen | mattimeikalainen | salasana1 | matti@meikalainen.fi

Muista että käyttäjänimi ja sähköposti täytyy olla yksilöllisiä.

Äänestäjien ryhmälisäykseen pääsee valitsemalla äänestäjien listausnäkymässä oikeasta yläpalkista valinnan Tuo äänestäjiä. Aukeutuvassa näkymässä syötetään seuraavat tiedot:

* **Tiedostonimi**: Hae CSV-tiedosto koneen kovalevyltä.
* **CSV-tiedoston sarake-erotinmerkki**: CSV-tiedosto on tallennettu muodossa sarake1;sarake2:sarake3 jne. Sarakkeita erottava erotinmerkki on joko pilkku (,) tai puolipiste (;). Excelissä tallennettaessa erotinmerkki on aina puolipiste. Oikean erotinmerkin voi tarkistaa CSV-tiedostosta avaamalla sen esim. tekstieditoriin.
* **Luo satunnainen salasana äänestäjille?**: Järjestelmä voi automaattisesti keksiä äänestäjille salasanan tuontivaiheessa. Tämä on kätevä tapa luoda turvalliset salasanat äänestäjille. Haittapuolena on että tunnukset pitää lähettää sähköpostilla äänestäjille.
* **Lähetä käyttäjätunnukset käyttäjän sähköpostiin?** : Tämän toiminnon avulla voit lähettää tunnukset suoraan äänestäjän sähköpostiin kaikkien tiedostosta tuotavien äänestäjien kohdalla. Toiminto on identtinen kuin yksittäistä äänestäjää luodessa. 

Tiedosto lähetetään palvelimelle valitsemalla oikeasta yläreunasta Lataa.

**HUOM!** Tässä toiminnossa pätee sama sääntö salasanoihin kuin äänestäjiä yksittäin luodessa: äänestäjän salasanaa ei tallenneta tietokantaa selkokielisena vaan salattuna niin ettei sitä enää koskaan saa selville. Tämä on tietoturvaominaisuus jolla varmistetaan ettei kukaan saa tietomurrossakaan tunnuksia selville. Jos haluat lähettää sähköpostilla tunnukset äänestäjille, sinun terhtävä se CSV-tiedoston lataamisen yhteydessä. Tämän jälkeen salasanoja ei enää saa selville eikä niitä voi enää lähettää äänestäjälle. Jos haluat luoda uudet salasanat myohemmin, käytä kohdan 6.5.2 salasanojen genroimista.

Jos CSV-tiedostossa on epäkelpoja tietoja (dublikaatteja käyttäjänimissä tai sähköpostiosoitteissa, tai tyhjiä kenttiä) niin ohjelma antaa virheilmoituksen eikä yhtään äänestäjää tallenneta tai sähköpostia lähetetä. Toiminto menee siis läpi vasta silloin kun kaikki CSV-tiedoston tiedot ovat kelvollisia.

Järjestelmä osaa käsitellä dataa joka on normaalissa Excelin "koodauksessa" (encoding) sekä UTF-8 -muodossa. Jos tiedostoja tallentaa OpenOfficella, on oikea koodisivu joko ISO 8895-1 tai UTF-8.

### 6.5.2 Äänestäjien salasanojen generoiminen ja postittaminen

Äänestäjille voi generoida salasanoja ja lähettää niitä äänestäjille myös äänestäjien lisäämisen jälkeen. Tämä tapahtuu Generoi salasanoja valinnan kautta. Siihen pääsee äänestäjät-osion listausnäkymän oikeasta yläreunasta.

Toimintoa voi käyttää genroimaan salasana ja lähettämään se sähköpostilla kaikille äänestäjille tai sitten haulutuille äänestäjille. Halutut äänestäjät merkataan rastilla listasta ennen Generoi salasanoja-valinnan klikkaamista. Valinta näiden kahden toimintavan välillä valitaan Valitse äänestäjät-valinnassa.

Generoi salasanoja-näkymän valinnat:

* **Valitse äänestäjät**: generoidanko uudet salasanat ja lähetetään ne sähköpostilla kaikille äänestäjhille vai listasta erikseen valituille.
* **Valitse vaali jonka sähköpostimallia käytetään** 

Painamalla oikean yläreunan Generoi ja lähetä -painiketta toiminto suoritetaan. Tämän seurauksena saatetaan lähettää siis jopa tuhansia sähköposteja. Ole varma mitä teet!

**HUOM!** Sähköpostin lähettämisessä saattaa tulla vastaan palveluntarjoajan asettamat rajat lähtevät postin määrälle. Se voi olla esim. 200 viestiä tunnissa. Tällöin tuhansien tunnusten lähettäminen kestää todella pitkään.