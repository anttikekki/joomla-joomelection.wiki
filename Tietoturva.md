## 2.1 Perusteet

Ensimmäinen ja tärkein asia www-äänestysjärjestelmän tietoturvaa pohdittaessa on ettei tietoturvasta voi koskaan täysin varmistua. Rahalla ja asiantuntemuksella voidaan päästä lähelle täyttä luotettavuutta mutta koskaan ei voida olla täysin varmoja että järjestelmässä tapahtuu vain odotettuja ja tiedettyjä asioita. Tämä on perustotuus kaikissa www-palveluissa pidettävä mielessä. Äänestysjärjestelmän ja vaalien järjestämisen tämä tuottaa huomattavia uhkakuvia:

* Entä jos kaikkia ehdokkaita ei näy ehdokaslistassa?
* Entä jos äänet eivät rekisteröidy oikealle ehdokkaalle?
* Entä jos joku murtautuu järjestelmään ja poistaa/muokkaa annettuja ääniä?
* Entä jos www-palvelin ei toimi palvelunestohyökkäyksen takia?
* Entä jos järjestelmä laskee vaalin tuloksen väärin?
* Entä jos mistään edellisistä virheistä ei jää mitään todisteita? 

Kaikki nämä uhkakuvat voivat toteutua jos käyttää tätä äänestysjärjestelmää. Tämän takia suosittelen että vaalit järjestetään normaalina ei-sähköisenä vaalia aina kun se vain on mahdollista! Klassisessa vaalitavassa äänestäjä voi seurata ja valvoa äänestystapahtumaa sekä yksityisyydensuojaansa. Sähköisaessä vaalissa äänestäjän pitää vain luottaa vaalin järjestäjän väitteisiin vaalin toteutumisen oikeellisuudesta. Lisää tietoa sähköisen vaalin ongelmista voit lukea Electronic Frontier Finland ry - EFFI:n kotisivujen [Sähköäänestys-FAQ](http://www.effi.org/sahkoaanestys-faq.html) -osiosta. EFFI riippumaton asiantuntijaelin ja sillä on parhaat tiedot sähköisen äänestämisen ongelmista. Lue tuo Sähköäänestys-FAQ ennen kuin käytät tätä äänestysjärjestelmää!

Jos näistä uhkakuvista huolimatta haluat kokeilla onneasi sähköisen äänestyksen maailmassa niin lue tämä tietoturvaa käsittelevä osio kokonaisuudessaan ja seuraa annettuja ohjeita. Tietoturvakysymyksiä ei koskaan pidä ottaa leikiten, ei varsinkaan vaalien kohdalla. Tämä sivu antaa hyvät perusohjeet tietoturvan portaittaiseen rakentamiseen mutta se ei takaa vaalien tietoturvaa. Minä hetkenä hyvänsä käytetyistä tekniikoista voi löytyä tietoturva-aukko jota voidaan hyödyntää jo tuntien päästä aukomn löytymisestä. Tällöin vaalin luotettavuus on menetetty. Kuten sanottu, sähköisessä vaalissa on aina olemassa katastrofin riski.

## 2.2 Tietoturvaa kerros kerrokselta

Äänestysjärjestlmän toiminta ja äänestystapahtuman kulku koostuu monista osista ja eri tekniikoista. Minkä tajansa osan tietoturvan murtuminen tuhoaa sen myös kaikilta muilta tasoilta. Seuraavassa taulukossa on käyty läpi tapahtumaketju kun äänestäjä klikkaa sivuilla "Äänestä"-linkkiä:

Askel | Tapahtuma | Tietoturvauhka | Toteutunut tietoturvauhka
------|-----------|----------------|---------------------------
1 | Äänestäjä klikkaa Äänestä-linkkiä selaimessa | Koneessa saattaa olla vakoiluohjelmia jotka äänittävän salasanan syöttöjä ja hiiren liikkeitä | Vaalisalaisuus vaarantuu
2 | Sivukutsu siirtyy kohti palvelinta | Salaamatonta www-liikennettä on helppo salakuunnella sillä esim. www-lomakkeen tiedot näkee HTTP-paketteja salakuuntelemalla selkokielisenä | Vaalisalaisuus vaarantuu
3 | Äänestyskäskyä käsitellään palvelimella |Ohjelman lähdekoodia muokkaamalla siihen voi lisätä käskyjä jotka tallentavat annetun äänen ja äänestäjän yhteyden. Normaalisti tätä tietoa ei tallenneta mihinkään mutta jos joku murtautuu palvelimelle niin äänestysjärjestelmän lähdekoodia helppo muokata | Vaalisalaisus vaarantuu

Valitettava totuus on että vaalin järjestäjä pystyy vaikuttamaan vain kohtiin 2 ja 3. Kohtaa 1, äänestäjän koneen turvallisuutta, ei pysty varmistamaan mitenkään. Myöskään itse äänestystilanteen turvallisuutta on mahdoton varmistaa. Onko äänestäjä painostuksen alaisena? Kuka äänestää äänestäjän tunnuksilla? Näiden epävarmuustekijöiden myötä sähköisten vaalien turvallisuus on aina huonompi kuin normaalien vaalien. Äänestyskoppia voi valvoa ja henkilöllisyyden voi tarkistaa äänestyspaikalla mutta netissä tämä on mahdotonta.

Seuraavissa osioissa käydään läpi toimet joilla kohtien 2 ja 3 turvallisuuteen voidaan vaikuttaa.

## 2.3 Tietoliikenteen salaaminen

Tietoliikenteen salaaminen ehkäiseen osion 2.2 taulukossa kuvattua tietoturvauhkaa jossa joku salakuuntelee tietoliikennettä äänestäjän koneen ja äänestysjärjestelmän palvelimen välillä. Tietoliikennettä voidaan salakirjoittaa SSL-tekniikalla eli HTTPS-liikenteellä. Tällöin kaikki tietoliikenne salakirjoitetaan niin että vain palvelin osaa sen purkaa. Tällöin tietoliikennettä ei pysty salakuuntelemaan eikä näin myöskään vaalisalaisuus vaarannu.

SSL sertifikaatti pitää ostaa joltain sertifikaatteja myyvältä luotetulta taholta. Itse tekniikka onilmainen mutta luotettavuudesta joutuu maksamaan. Muutamien webbihotellitarjoajien mainosten perusteella SSL sertifikaatin vuosihinta pyörii n. 100 € paikkeilla. SSL:n käyttöönotto itse järjestelmässä on helppoa joten ainoa este hankinnalle on raha. Teknisesti sertifikaatin asentaminen palvelimelle on monimutkainen prosessi mutta jos www-tila on hankittu ulkopuoliselta palveluntarjoajalta niin ylläpitäjä asentaa sertifikaatin pulestasi. Äänestysjärjestelmä toimii ilman sertifiaattiakin mutta tällöin tietoliikenteen tietoturvasta ei ole mitään takuita.

## 2.4 Palvelintilan turvallisuus

Äänestysjärjestelmä vaatii palvelimen jossa sitä ajetaan. Äänestää voi miltä nettipäätteeltä tahansa mutta itse äänestysjärjestelmän koodia pitää ajaa palvelimella joka tukee tiettyjä www-tekniikoita (mm. PHP ja Apache www-palvelinohjelmisto). Tarvitaan myös tietokantaohjelmisto (MySQL) johon tiedot vaaleista ja äänet tallennetaan. Kaikki näistä apuohjelmista voidaan konfiguroida tietoturvallisesta tai tietoturvattomasti. Myös itse palvelimen käyttöjärjestelmän asetukset vaikuttavat tietoturvaan. Tieoturvaan vaikuttavia asetuksia on satoja ja niiden hallitsemiseen tarvitaan ammattitaiota. Suosittelenkin että äänestysjärjestelmän palvelintila ostetaan ulkopuoliselta, luotettavalta palveluntarjoajalta. Omat palvelimet voi olla täysin tietoturvattomia vaikka kaikki näyttääkin toimivan.

Ongelmana ulkoisestetussa palvelintilassa on että jollain muulla on ylläpitotunnukset järjestelmään. Palvelimen ylläpitäjä pääsee käsiksi kaikkeen tietoon ja sisältöön, ja voi muokata sitä miten tahansa. Pahinta tässä on ettei siitä jää välttämättä mitään jälkeä josta sen voisi havaita. Taas vaalien tieoturva on lupausten varassa. Entä jos palveluntarjoajan kesätyöntekijällä on huono päivä ja vähän ilkikurisuutta?

## 2.5 Äänestysjärjestelmän koodin turvallisuus

Vaikka kaikki olisi tähän saakka turvallista, huonosti koodattu ja väärin toimiva äänestyjärjestelmä voi romuttaa kaiken. Äänestysjärjestelmän koodi koostuu kahdesta osiosta; itse tekemästäni ja valmiista Joomla-julkaisujärjestelmästä.

### 2.5.1 Joomla 3

Tekemäni järjestelmä on rakennettu ilmaisen ja vapaan lähdekoodin Joomla-julkaisujärjestelmän version 3 lisäkomponentiksi. Joomlan tämänhetkisessä (21.05.2014) 3.3.0 versiossa ei ole julkisesti tiedettyjä tietoturva-aukkoja. Tämä ei kerro paljoa koska kaikki aukot eivät välttämättä ole tiedossa ja tämän lisäksi uusia saattaa löytyä milloin tahansa. Joomlalla on kyseenalainen historia kriittisten tietoturva-aukkojen määrässä. Niitä on löytynyt paljon, usein ja ne ovat olleet vakavia. Joomlan hyödyntäminen äänestysjärjestelmässä tekee siitä silti tuhat kertaa turvallisemman kuin että olisin tehnyt kaiken itse. Joomlan koodia ylläpitää asiantuntevia koodareita ja tietoturva-aukkoja etsii ja korjaa suuri käyttäjäyhteisö. Tämän takia virheitä löytyy enemmän mutta ne myös korjataan. Joomlan käyttäminen vaatii tietoturvatilanteen jatkuvaa seuraamista. Palvleuntarjoaja valvoo kyllä laitteiston ja ohjelmiston turvallisuutta mutta Joomlan tietoturvaa pitää seurata itse. Ellet pysty/ymmärrä www-palvelimen sielunelämästä sitä vertaa ettet tiedä mitä kansioiden käyttöoikeudet tarkoittavat ja et hallitse Joomlan päivittämistä zip-paketista niin älä yritä asentaa tai ylläpitää Joomla-järjestelmää. Muuten se johtaa vain vaarantuneeseen tieturvaan ja katastrofiin vaaleissa.

### 2.5.2 Oma koodi

Joomlan lisäksi tarvitaan myös itse vaalien logiikka joka on täytynyt koodata itse. Olisi hienoa väittää että olen super osaava ja kaiken hallitseva guru-koodari jonka koodista virheitä tai tietoturvauhkia löydy. Asia ei kuitenkaan ole näin. Minulla on tietojenkäsittelyn tradenomin Ammattikorkeakoulutukinto joten sitä kautta minulla on peruspätevyys väittää osaavani ohjelmoida. Tämä ei kuitenkaan todista mitään. Oikea ohjelmistokehittäminen vaatii hyvät suunnitelmat (määritykset) ja ohjelmisto laajan, suunnitellun testauksen. Kumpikaan ei ole toteutunut äänestysjärjestelmäkkomponentin kohdalla. Se on pikku hiljaa rakennettu kokonaisuus jota on testattu hyvin rajatusti. Sitä on käytetty kaksissa vaaleissa ja se on niissä toiminut odotetusti mutta se ei todista etteikö se heti seuraavissa vaaleissa voisi rekisteröidä vääriä ääniä tai päästää jonkun äänestämään kahdesti. Ainoa keino varmistua siitä että äänestysjärjestelmä tekee mitä väittää on testaaminen. Jokaisen vaalin järjestäjän on järjestettävä testivaali ja testattava tarkasti että annetut äänet vataavat vaalitulosta. Minä en ota minäänlaista vastuuta järjestelmän toimivuudesta! Tekemäni koodi on avointa lähdekoodia joten jokainen voi lukea sitä selkokielisenä ja katsoa miten se toimii.

## 2.6 Äänestämistapahtuman turvallisuus

Teknisen taustajärjestelmän lisäksi itse äänestysjärjestelmän logiikka ja käyttö vaikuttaa vaalin turvallisuuten.

**Kirjautumistunnukset**

Erittäin tärkeä asia on äänestäjän kirjautumistunnusten turvallisuus. Vaikka järjestelmä itsestään olisi turvallinen mutta äänestäjien kirjautumistunnukset on valittu niin että ne on helppo arvata, on koko vaalin tietoturva uhattu. Vähintään salasanan tulee olla sellainen että sitä on mahdoton tietää tai arvata. Seuraavassa on lista äänestäjän tiedossa olevien tietojen turvallisuusuhista joita tulee miettiä Ammattikorkeakoulun opiskelijakunnan vaaleissa:

Tieto | Turvallisuus 
------|-------------
Opiskelijanumero | Suhteellisen heikko turvallisuus. Opiskelijanumeroa ja nimeähän ei saisi esittää samassa paikassa mutta joskus tällaisia tenttituloslistoja näkee
Syntymäaika | Heikko turvallisuus. Tämänhän saa monen kohdalta selville jo Facebook-profiilista.
Henkilötunnus | Hyvä turvallisuus. Tätä on vaikeampi saada selville mutta tämän tallentamiseen liittyy yksityisyysriskejä. Onko vaalin järjestäjällä edes lupaa säilyttää henkilötunnuksia rweksisterissä? Entä jos joku murtautuu järjestelmään ja varastaa näm ätiedot?
Opiskelijakortin numero | Suhteellisen hyvä turvallisuus. Tätä numeroa käytetään harvoin muisaa järjestelmissä tai lomakkeissa kuin opiskelijakunnan omissa.
Satunnainen tieto | Satunnaisesti generoitu tieto on turvallisuudeltaan paras. Äänestysjärjestelmää voi pyytä generoimaan satunnaisen salasanan jolloin se on tyyliä Hd6b9Hjr, eli mahdoton arvata. Tämä on suositeltu tapa!

Valitse siis äänestäjän tunnukset niin ettei niitä voi arvata. Suositeltu tapa on käyttää äänestysjärjestelmän toimintoa avuksi generoida satunnaisen salasanan ja lähewttämän sen sähköpostilla äänestäjälle.

**Äänestyspäätös**

Äänestyspäätös kerrotaan järjestelmälle klikkaamalla linkkiä valitun ehdokkaan kohdalla. Tämä linkki siis pitää sisällään äänestyspäätöksen. Linkin parametrina oleva tieto on sekoitettu niin että se on luku johon on laskettu yhteen ehdokkaan id-numero ja äänestäjän id-numero. Nämä kummatkin tiedot ovat vain äänestysjärjestelmän tiedossa eikä niitä saa selville äänestyskäyttöliittymän kautta. Tämä laskettu summa saattaa olla esim 405. Järjestelmä tietää äänestettäessä äänestäjän id-numeron (tässä tapauksessa 381) jolloin vähennyslaskussa jää jäljelle luku 24. Tämä on ehdokkaan id-numero. tämä sekoitustapa ei ole aito salakirjoitus mutta se estää silti äänestyspäätöksen selvillesaannin koska jokaisella äänestäjällä on yksilöllinen id-numero.

## 2.7 Loppupäätelmä

Lue tämä sivu vielä uudestaan ja jos silti haluat järjestää sähköiset vaalit juuri tällä järjestelmällä niin siirry osioon [[Tekniset vaatimukset]] ja sen jälkeen osioon [[Asennus]]. 