Vaalit-osion päänäkymässä näkyy lista kaikista luoduista vaaleista. Listan sarakkeissa näkyy seuraavat tiedot:

* **Vaalin nimi**
* **Aukeutumispäivämäärä**
* **Aukeutumisaika**
* **Sulkeutumispäivämäärä**
* **Sulkeutumisaika**
* **Vaali avoinna**: Onko vaali avoinna? Tämän tiedon määrittää aukeutumis- ja sulkeutumisajat.
* **Tulokset**: Linkki vaalien tulossivulle.
* **Julkaistu**: Näkyykö vaali julkisella sivustolla? 

Tässä näkymässä on vasemmassa yläreunassa vaalien hallintapainikkeet:

* **Poista**: poistaa valitun vaalin tai vaalit. Vaalin valinta tehdään listauksen vasemman reunan boxeilla.
* **Muokkaa**: Avaa valitun vaalin muokkausnäkymän. Sama näkymä avautuu myös klikkaamalla listasta vaalin nimeä.
* **Uusi**: Avaa tyhjän vaalin muokkausnäkymän. 

### 6.2.1 Vaalin muokkausnäkymä

Vaalin muokkausnäkymässä on syötettävä seuraavat pakolliset tiedot vaalista:

* **Vaalin nimi**: Nimi näkyy äänestäjälle äänestysnäkymän vaalin otsikkona.
* **Vaalin tyyppi**: Onko vaali suora henkilövaali vai avoin listavaali.
* **Vaalin kuvaus**: Kuvaus näkyy äänestäjälle vaalin nimen alapuolella. Tähän tekstilaatikkoon voi tehdä helposti tekstimuotoiluja kirjoituspohjan yläreunassa näkyvistä muotoiluvalinnoista. Tähän voi myös liittää kuvia kirjoitualustan alarunan Kuva-painikkeesta.
* **Aukeutumispäivämäärä**: Päivämäärä jolloin äänestäjä voi alkaa äänestää. Päivämäärävalinnan voi tehdä helposti päivämäärän oikean puolen painikkeesta avautuvasta kalenterista.
* **Aukeutumisaika**: Kellonaika jolloin äänestäjä voi alkaa äänestämään aukeutumispäivänä.Kellonaika pitää syöttää aina muodossa tt:mm:ss, eli tunnit, minuutit ja sekunnit kahdella numerolla. Täten klo 9 on 09 jne.
* **Sulkeutumispäivämäärä**: Päivämäärä jolloin vaali sulkeutuu.
* **Sulkeutumisaika**: Kellonaika jolloin äänestys sulkeutumispäivänä loppuu.
* **Julkaistu**: Tällä valinnalla hallitaan vaalin näkyvyyttä äänestäjälle. Vaalin tiedot ja ehdokkaat näkyvät kaikille avoimessa listauksessa julkisessa osiossa heti kun tiedot vaalista on tallennettu ja tämä valinta on Kyllä. Tämän valinnan avulla vaalin tiedot ja ehdokkaat voi luoda jo ennen kuin haluaa vaalin näkyvän kenellekään. Valinta on oletuksena Ei. 

Vapaaehtoisten valintojen avulla pystyy tarkemmin säätelemään vaalijärjestelmän toimintaa:

* **Äänestäjän on varmennettava äänestyspäätöksensä?**: Äänestäminen tapahtuu etusivun Vaalit-näkymässä painalla Äänestä-linkkiä halutun ehdokkaan kohdalla. Jos tämä valinta on kohdassa Kyllä, äänestyspäätöksen jälkeen äänestäjälle avautuu varmistusnäkymä, jossa näkyy valitun ehdokkaan tiedot. Tällöin on mahdollisuus painaa Äänestä tai Peruuta. Varmistuksen hyötynä on että äänestäjä voi varmistaa äänestyspäätöksensä. Tällöin ei voi tapahtua vahinkoklikkauksista johtuvia sattumaäänestyksiä. Toisaalta taas jos äänestys tehdään tilassa jossa on muitakin ihmisiä, muut saattavat nähdä äänestäjän äänestyspäätöksen. Valinta on oletuksena Kyllä-asennossa.
* **Äänestäjän on allekirjoitettava varmennus?**: Tämä valinta pakottaa äänestäjän allekirjoittamaan varmistuksen, jonka voi määritellä kohdassa Varmennusviesti. Allekirjoitus tapahtuu laittamalla rasti ruutuun samassa näkymässä kuin edellisen kohdan äänestyspäätöksen varmistaminen. Jos äänestyksen varmennus ei ole päällä, tulee tämä allekirjoitusnäkymä äänestäjälle äänestyspäätöksen jälkeen. Allekirjoituksen kautta voi esimerkiksi pyytää äänestäjältä allekirjoitus että hän äänestää varmasti omilla tunnuksillaan tai että häntä ei ole painostettu äänestystilanteessa. Lähinnä kuriositeetti mutta jos joku saadaan kiinni laittomasta äänestämisestä jonkun muun tunnuksilla niin tämä käynee allekirjoituksesta ja täten todisteena petoksesta (lainvoima on asia erikseen).
* **Varmennusviesti ja Varmennuksen virheviesti**: Näissä kahdessa valinnassa voidaan määrittää kohdassa Äänestäjän on allekirjoitettava varmennus? määritelty allekirjoitusviesti ja sen allekirjoittamatta jättämisen virheviesti.
* **Äänestyksen onnistumisen viesti**: Tämä viesti näytetään onnistuneen äänestämisen jälkeen. Vakiona siinä kehotetaan tyhjentämään selaimen välimuisti. Tekstiksi voi laittaa esim. Tiedon tulosten julkaisuaikataulusta jne.
* **Äänestäjälle lähetettävä sähköpostiviesti**: Äänestäjät-näkymässä voidaan kaikille syötetyille äänestäjille lähettää sähköpostin jossa on heidän kirjautumistunnuksensa. Tässä valinnassa voi muokata sähköpostin tekstiasua ja otsikkoa. Järjestelmä personoi lähetysvaiheessa sähköpostiviestin syöttämällä siihen äänestäjän tunnukset ja muut halutut tiedot asettamalla ennalta määrätyn merkin. Eli esim. Hei [name], tervetuloa äänestämään -teksti näkyy sähköpostissa esim. muodossa hei Anna, tervetuloa äänestämään. Merkit ovat seuraavat:
  [name] : käyttäjän nimi
  [username] : käyttäjätunnus
  [password] : salasana
  [election_name] : vaalin nimi
  [www] : vaalisivuston osoite 

### 6.2.2 Vaalin tulokset

Vaalin tuloksiin pääsee vaalin muokkausnäkymässä oikean yläreunan Tulokset-valinnasta tai vaalien listausnäkymässä klikkaamalla Tulokset-linkkiä vaalin rivillä. Tulokset sivulla näkyy äänioikeutettujen lukumäärä, äänestäneiden lukumäärä ja äänestysprosentti. Lisäksi näiden alla on listaus ehdokkaista. Sarakkeissa on ehdokasnumero, ehdokkaan nimi, ehdokkaan saamat äänet sekä listavaalin kohdalla tässä näkymässä näkyy myös lisäsarakkeina ehdokaslistan nimi sekä ehdokaslistan yhteenlasketut äänet.

Näkymän oikeassa yläreunassa on mahdollisuus ladata sama näkymä CVS-tiedostona jonka saa auki Excelissä tai OpenOffice.org Calc-ohjelmassa. 