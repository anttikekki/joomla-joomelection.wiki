Äänestyskäyttöliittymään pääsee Joomla sivuston julkisesta osuudesta kunhan siihen on lisätty linkki sivupalkkiin. Tämän jälkeen äänestysjärjestelmän käyttöliittymän näkee kaikki sivuilla vierailijat.

Äänestäjän näkymässä näkyvät vai tiedot jotka on julkaistu. Tätä julkaisutietoa kontrolloidaan ylläpitokäyttöliittymässä vaalin, ehdokaslistan ja ehdokkaan muokkausnäkymien Julkaistu-valinnalla.

## 7.1 Vaalin tiedot

Äänestäjän käyttöliittymässä näkyvät kaikki julkaistut vaalit allekkain. Jokaisesta vaalista on listattu seuraavat tiedot:

* **Vaalin nimi**: Ylläpitokäyttöliittymässä syötetty vaalin nimi
* **Äänestysaika**: Mistä-mihin vaali on avoinna. Määritellään vaalin ominaisuuksissa ylläpitokäyttöliittymässä.
* **Vaalin tila**: Tässä näkyy vihreä Avoinna-teksti jos ajankohta sillä hetkellä osuu vaalin aukioloajan sisään. Jos ei osu, tässä näkyy punainen Suljettu-teksti.
* **Tilasi**: Tässä näkyy käyttäjän tila. Jos käyttäjä ei ole kirjautunut, tässä näkyy Et ole kirjautunut järjestelmään. Sinun pitää kirjautua voidaksesi äänestää.. Jos äänestäjä on kirjautunut, tässä näkyy voiko hän äänestää tässä vaalissa vai onko hän jo äänestänyt. Jos äänestäjä on kirjautunut ja vaali on suljettu niin tässä lukee tieto myös siitä.
* **Vaalin kuvaus**: Ylläpidossa syötetty vaalin kuvaus. 

## 7.2 Ehdokkaiden tiedot

Vaalin tietojen alla on lista julkaistuista ehdokkaista. Osion välilehdillä on eri järjestysmahdollisuuksia ehdokkaille. Oletuksena ehdokkaat on listattu ehdokasnumeron mukaan. Ehdokkaat on mahdollista järjestää myös nimen mukaan. Jos vaali on avoin listavaali on valintana myös järjestää ehdokkaat ehdokaslistan nimen mukaan.

Ehdokkaista näytetään listassa ehdokasnumero, nimi ja ylläpitokäyytöliittymässä syötetty kuvausteksti. Kuvaus voi myös sisältää kuvia. Jos vaali on avoin listavaali, näyetään myös ehdokaslista johon ehdokas kuuluu.

Ehdokkaan tietojen oikealla puolella näkyy Äänestä linkki ja kuva jos äänestäjä on kirjautunut sisään ja hän saa äänestää.

## 7.3 Ehdokaslistojen tiedot

Jos vaalin tyyppi on avoin listavaali, ehdokkaiden listausjärjestyksen määrävien välilehtien yläpuolella näkyy kaksi uutta välilehteä joista voi valita listaako ehdokkaat vai ehdokaslistat. Ehdokaslistat-näkymässä listataan ehdokaslistojen nimet ja kuvaukset.

## 7.4 Äänestäminen

Äänestäminen tapahtuu klikkaamalla Äänestä linkkiä tai kuvaa ehdokaslistauksessa, ehdokkaan oikealta puolelta. Nämä valinnat näkyvät vain silloin kun äänestäjä saa äänestää tässä vaalissa. Äänestämisen onnistumiseksi seuraavat ehdot on toteuduttava:

* Vaali pitää olla julkaistu
* Vaalilla pitää olla ainakin yksi ehdokas ja tämä ehdokas on oltava julkaistu
* Vaalin aukeutumisaika pitää olla ennen äänestyshetkeä ja vaalin sulkeutumisajan äänestyshetken jälkeen.
* Äänestäjän on otava kirjautuneena järjestelmään. Kirjautuminen tapahtuu Joomlan kirjautumislomakkeen kautta, johon pitää lisätä linkki sivupalkkiin. Tietoa tämän linkin lisäämisestä löydät dokumentaation osiosta [[Asennus]].
* Äänestäjä ei saa vielä olla äänestänyt tässä vaalissa. Jokainen äänestäjä saa tietenkin äänestää vain kerran. 

Äänestä-linkin klikkaamisen jälkeen tulee äänestyspäätöksen varmistussivu jos vaalin asetus Äänestäjän on varmennettava äänestyspäätöksensä? on päällä tai asetus Äänestäjän on allekirjoitettava varmennus? on päällä. Tästä varmennusnäkymästä pääsee takaisin ehdkaslistaukseen omasta linkistään tai suoraan selaimen Back-painikkeella.

Varmistuksen jälkeen (jos sellainen on siis kytketty päälle) ääni rekisteröityy niin ettei sitä pysty yhdistämään äänestäjään. Tämän jälkeen äänestäjä ei voi enää äänestää. Selainen Back-napin painaminen ei muuta asiaa. Äänestyksen jälkeen äänestäjälle näytetään vaalin asetuksessa Äänestyksen onnistumisen viesti määritelty onnistumisviesti. 