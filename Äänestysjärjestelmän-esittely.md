Tämä www-äänestysjärjestelmä mahdollistaa pienimuotoisten vaalien järjestämisen Internetissä jolloin äänestys tapahtuu WWW-selaimella. Tämä äänestysjärjestelmäohjelmisto käyttämiseen tarvitaan www-palvelin jolla ohjelmaa suoritetaan. Vaalin järjestäjän on itse hankittava tarvittava palvelintila. Palvelintilan vaatimuksista lisää äänestysjärjestelmän dokumentaation osiossa [[Tekniset vaatimukset]]

Tämä vaalijärjestelmä on tarkoitettu pienimuotoisten vaalien järjestämiseen (muutama tuhat äänestäjää). Kohderyhmänä ovat lähinnä järjestöt joissa tarvitaan apua valtuuston, edustajiston tai muun vastaavan toimielimen valintaan.

Vaalin peruskäsitteet ovat samat sähköisessä vaalissa kuin perinteisessäkin vaalissa. Kaikki vaalin järjestämiseen tarvittavat tiedot syötetään järjestelmään www-käyttöliittymän kautta. Tähän käyttöliittymään on pääsy vain vaalin järjestäjällä. Vaalin järjestämistä varten tarvitaan siis seuraavat tiedot:

* Tiedot vaalin aukioloajasta
* Lista ehdokkaista ja mieluiten ehdokaskuvat
* Lista äänestäjistä. Tässä äänestysjärjestelmässä äänestäjistä tarvitaan nimen lisäksi sopivat tiedot kirjautumiseen käytettäväksi käyttäjätunnukseksi ja salasanaksi. Myös sähköpostisoite tarvitaan. 

Käyttäjätununkseksi ja salasanaksi kelpaa mikä tahansa merkkijono seuraavilla rajoituksilla:

* Käyttäjätunnus ja salasana tulee olla yli kahdeksan merkkiä pitkiä
* Käyttäjätunnuksessa ei saa olla erikoismerkkejä (mm. /%&#"=?)
* Käyttäjätunnus tulee olla yksilöllinen 

Kirjautumistunnuksina voidaan käyttää olemassaolevia, jos äänestäjän tiedossa olevia tietoja tai sitten osittain generoituja tietoja, jotka on lähetettävä äänestäjälle. Olemassaolevia tietoja voisi opiskelijakunnan vaaleissa olla esimerkiksi opiskelijan nimi, opiskelijanumero, opiskelijakortin numero ja syntymäaika. Käyttäjätunnus ja salana tulisi valita niin ettei niitä kumopaakin saa selville yhdestä paikasta (esim. opiskelijakortista). Äänestysjärjestelmä voi myös arpoa käyttäjälle sattumanvaraisen salasanan. Järjestelmää voi myös lähettää sen sähköpostilla äänestäjälle. Tässäkin vaihtoehdossa järjestelmään pitää syöttää äänestäjän nimi, käyttäjätunnus ja sähköpostisoite.

Tuetut vaalitavat:

* **Suora henkilövaali**: Äänestäjä äänestää suoraan ehdokasta ja äänet lasketaan ehdokaskohtaisesti. Valitut ehdokkaat valitaan äänimäärän mukaisessa järjestyksessä. Tämä äänestysjärjestelmä antaa vaalin tulokset ehdokkaiden äänimäärän mukaisessa järjestyksessä joten järjestelmän antama tulos vastaa suoraan vaalin tulosta.
* **Avoin listavaali**: Äänestäjä äänestää suoraan ehdokasta ja äänet lasketaan sekä ehdokaskohtaisesti että listakohtaisesti. Tämä äänestysjärjestelmä ei laske ehdokkaiden valintajärjestystä suhteellisessa vaalitavassa vaan vaalin lopullisen tuloksen laskeminen esim. d'Hondt menetelmällä on vaalin järjestäjän tehtävä. 

Vaalin tietojen järjestelmään syöttämisen jälkeen varsinainen äänestystapahtuma ei vaadi vaalin järjestäjän valvontaa. Äänestysjärjestelmä osaa automaattisesti valvoa seuraavia vaalin sääntöjä:

* Vain valtuutettu äänestäjä saa äänestää. Valtuutus tarkistetaan syöttämällä käyttäjätunnus ja salasana. Jos vastaavat tiedot on syötetty äänestysjärjestelmään, äänestäjällä on lupa äänestää.
* Äänestää voi vain vaalin aukioloaikoina. Vaalille voidaan määritellä aukeutumis ja sulkeutumispäivämäärä joita järjestelmä vahtii automaattisesti avaten ja sulkien vaalin määrättyinä ajanhetkinä.
* Jokainen äänestäjä saa äänestää vain kerran. Äänestysjärjestelmä estää automaattisesti äänestäjää äänestämästä useampaan kertaan.
* Äänestäjää ja annettua ääntä ei voi yhdistää toisiinsa. Annetusta äänestä tallentuu vain tieto siitä, kenelle ehdokkaalle se on annettu. 

Lisää tietoa äänestysjärjestelmän tietoturvasta, käytöstä, teknisista vaatimuksista, lisenssistä löydät tämän dokumentaation tulevista kappaleista. 