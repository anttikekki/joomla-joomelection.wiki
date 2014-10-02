Kaikista äänestäjälle näkyvistä teksimuotoisista tiedoista voi tallentaa eri kieliversiot. Vaalin, ehdokaslistan ja ehdokkaan tiedoissa on jokaisen tekstikentän vieressä kielivalinta, jota vaihtamalla voi syöttää tekstit eri kielelille. Ne kaikki tallentuvat normaalin tallennuksen yhteydessä.

Käytettävissä olevien kielien valikoima riippuu Joomlaan asennetuista kielipaketeista. Ne näkee Lisäosat -> Kielten hallinta -näkymästä. JoomElectionin mukana tulee käyttöliittymän käännöstekstit vain suomeksi ja englanniksi. Muilla kielillä näytetään englanninkieliset tektit käyttöliittymän toiminnoille mutta itse vaalien ja ehdokkaiden tiedoista valitun kielen mukainen data.

## Monikielisyyden tuen aktivointi Joomlassa

### 1. Asenna käännöspaketit
Lisäosat -> Kielten hallinta -> Asenna kieli. Lataa halutut käännökset Joomlaan. Englanti on aina valmiina eli yleensä tarvitsee asentaa vain Suomi.

### 2. Lisää sisällön kielet
Lisäosat -> Kielten hallinta -> Sisällön kielet. Lisää asennettuja kielipaketteja vastaavat kielet sisällön kieliksi. Kielen tunnus pitää vastata käännöspaketin kielikoodia. Suomi on fi-FI, englanti en-GB jne.

### 3. Aktivoi kielten hallinnan lisäosat
Lisäosat -> Liitännäisten hallinta. Etsi "Järjestelmä - Kielen suodatus" ja "Järjestelmä - Kielikoodi" ja ota ne käyttöön.

### 4. Aktivoi kielen vaihtaja julkiselle sivustolle
Lisäosat -> Moduulien hallinta -> Sivusto. Lisää "Kielen vaihtaja" moduuli ja julkaise se. Moduuli pitää lisätä templaten johonkin osioon että se näkyy sivustolla.

### 5. Luo valikot
Oletuksena Joomlassa on valmiina yksi päävalikko. Monikielisyydessä tarvitaan yksi valikko per kieli ja sen lisäksi yleinen päävalikko jonka kieltä ei ole valittu. Eli jos kielinä on en-GB ja fi-FI niin valikoiksi tarvitaan:

1. Yleisvalikko (ei valittua kieltä)
2. Valikko FI (kieli fi-FI)
3. Valikko EN (kieli en-GB)

Luo uudet valikot Valikot -> Valikoiden hallinta -> Lisää uusi valikko. 

### 6. Valikoiden moduulit
Mene Valikot -> Valikoiden hallinta -sivulle ja luo valikoille moduulit valitsemalla taulukon "Linkitetyt moduulit" -sarakkeesta "Lisää moduuli tälle valikkonimikkeelle". Moduulin luonnissa sille pitää antaa kieli (Valikko FI kieli on fi-FI jne.) ja sijainti templatessa. Tähän kannattaa valita vaikka joku sivupalkin alue jotta valikot näkyvät loogisessa paikassa.

### 7. Piilota yleisvalikko
Mene Lisäosat -> Moduulien hallinta -sivulle piilota Yleisvalikko (yleensä nimeltään Main menu) näkyvistä painamalla taulukon Tila-sarakkeesta vihreää kuvaketta jolloin se muuttuu punaiseksi.

### 8. Aseta jokaiseen valikkoon oletusvalinta
Jokaisessa valikossa pitää olla oletusvalinta jotta monikielisyys toimii. Lisää linkki äänestyskomponenttiin jokaiseen valikkoon (Valikot -> Valikko FI/Valikko EN/Main menu) ja paina valikon hallinnassa Etusivu-sarakkeessa jotain riviä jotta se linkki tulee juuri sen valikon oletussivuksi.