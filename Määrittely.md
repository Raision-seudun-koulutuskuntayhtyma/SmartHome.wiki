# Määrittely ja analyysit
Perinteisessä systeemityön ns. **vaihejakomallissa** uuden tietojärjestelmän rakentaminen on jaettu peräkkäisiin vaiheisiin. Nykyisin käytetään pääasiassa ketteriä menetelmiä, mutta perinteinen ajattelutapa helpottaa työn aloittamista myös nykyaikaisia menetelmiä käytettäessa. Vaihejakomallin ensimmäinen vaihe on **määrittely**. Siinä päätetään, mitä ominaisuuksia järjestelmässä pitää olla. Ne selvitetään ns. analyysien perusteella. Tärkein analyysi on **tietotarveanalyysi**, jossa selvitetään, mitä tietoja sovellukseen syötetään joko käsin tai automaattisesti. Niitä kutsutaan **lähdetiedoiksi**. Yleensä sovellus luo niiden perusteella yhteenvetoja tai raportteja eli jalostaa tietoa. Syntyneistä lopputukoksista käytetään nimitystä **tulostiedot**. Tiedon kulkua sovelluksessa ja sen käyttäjien välillä tutkitaan puolestaan **tietovuoanalyysissä**. Perinteisessä ajattelussa tiedot luokitellaan **raportoivaksi tiedoksi** silloin, kun se liikkuu alaisilta esimiehille. Toisin päin liikkuvaa tietoa kutsutaan **ohjaavaksi tiedoksi**. Samalla organisaatiotasolla toimivien käyttäjien välillä liikkuvaa tietoa kutsutaan **rutiinitiedoksi**. Tietojen tallennustarpeiden kartoitusta kutsutaan **tietovarastoanalyysiksi**. Siinä mietitään mitä tietoja tallennetaan ja tapahtuuko tallennus paikallisesti, palvelimelle tai mahdollisesti johonkin pilvipalveluun. Määrittelyyn kuuluu olennaisesti tietojen **käytettävyyden** (availability) määrittely, jonka tarkoituksena on määritellä tietojen merkitys ja arvo organisaation tai sovelluksen käyttäjän kannalta. Se ratkaisee järjestemätasolla varajärjestelmien, varmuuskopioiden ym. tarpeen.

# Suunnittelu
Kun määrittely on tehty, voidaan lähteä suunnittelemaan, millä eri tekniikoilla ja arkkitehtuureilla määrittelyssä asetettuihin tavoitteiin eli ns. **vaatimuksiin** päästään. Suunnitteluun kuuluu olennaisena osana tarvittavien rajapintojen, esim. **API**-kutsujen rakenteesta päättäminen toteutuksessa käytettävien ohjelmointikielten ja kirjastojen valinta.

# Toteutus
Kun suunnitelmat on tehty, niitä ruvetaan toteuttamaan. Luodaan tietovarastot ja kirjoitetaan tarvittava ohjelmakoodi. 

# Testaus
Kun sovellusta rakennetaan, sitä on myös testattava. Nykyisin testauta tehdään jatkuvasti eikä vasta toteutuksen jälkeen, kuten perinteisessä mallissa yleensä tehtiin. Testausta kannattaa tehdä esim. **V-mallin** mukaisesti.

![testaus-V-malli](https://github.com/Raision-seudun-koulutuskuntayhtyma/SmartHome/assets/24242044/bfe1bc1f-e0ca-46b1-86a5-360d7cb7d986)

Koodausvaiheessa tehdään automatisoituja **yksikkötestejä**, joiden tarkoituksena on huomata koodin päivityksistä aiheutuvat virheet, jotka ilman automatisoituja testejä saattaisivat jäädä huomaamatta. **Integraatiotestauksessa** testataan, että ohjelmamoduulit tai kirjastot toimivat saumattomasti yhdessä. **Järjestelmätestauksessa** katsotaan, että tietovarastoyhteydet ja rajapinnat muihin sovelluksiin toimivat suunnitellulla tavalla. **Hyväksymistestauksessa**, jota toisinaan kutsutaan myös **vaatimuksenmukaisuustestaukseksi** varmistetaan, että sovellus täyttää asiakasvaatimukset. V-mallilla halutaan kuvata, että testaus on järjestelmällistä. Samalla, kun kirjataan asiakasvaatimukset tehdään suunnitelma siitä, miten niiden täyttyminen testataan. Vastaavasti arkkitehtuuria suunniteltaessa laaditaan suunnitelma siitä, miten siihen kuuluvat osat, kuten API:t pitäisi testata. Kun suunnitellaan ohjelmien moduleita tai käytettäviä valmiita kirjastoja, suunnitellaan samalla miten niiden yhteistoiminta testataan. Lopuksi koodattaessa suunnitellaan, miten kirjoitettujen luokkien, funktioiden tai algoritmien oikea toiminta testataan yksikkötestien avulla.

# Käyttöönotto
Perinteisessä systeemityössä sovellus tai järjestelmä otettiin tuotantoon erillisen ns. **käyttöönottovaiheen** aikana. Nykyisin suositaan jatkuvan käyttöönoton mallia **CI/CD** (Continuous Integration and Continuous Development). Tässä harjoituksessa yhdistetään perinteisen ja ketterän kehittämisen työtapoja.

# Tietotarpeet ja tietovarastot
Tietotarveanalyysin tekemiseksi voi hyödyntää esim. seuraavaa lähtötietotaulukkoa.

| Tietokokonaisuus | Syöttötapa | Lähde |
| --- | --- | --- |
Pörssisähkön tuntihinta | Automaattinen, HTTP-API | https://porssisahko.net
Lämpötila-aikasarja | Automaattinen, HTTP-API | https://www.fmi.fi
Halvan sähkön yläraja | Manuaalinen, web-lomake | manuaalinen tai lasketaan tietokannan historiatietojen perusteella
Kalliin sähkön alaraja | Manuaalinen, web-lomake | manuaalinen tai lasketaan tietokannan historiatietojen perusteella

> :bulb: porssisahko.net -palvelun api palauttaa aikatiedot ISO-standardin mukaisessa muodossa `VVVV-KK-PPTHH:MM:SS.tttZ` Z kertoo, että aikavyöhyke on 0-meridiaanin aika (Lontoong Greenwich). Nykyisin vyöhykkeestä käytetään nimitystä UTC (Universal Time Coordinated). Aiemmin käytettiin termiä GMT (Greenwich Mean Time). Suomen aika on talvella 2 tuntia edellä ja kesäaikaa käytettäessä 3 tuntia edellä. Suomen aikavyöhykkeesstä käytetään lyhennettä EET (East European Standard Time). Käyttöjärjestelmissä viitataan usein pääkaupunkeihin tyyliin Helsinki, Vilna, Tallinna, Kiova jne.

Vastaavasti voidaan määritellä tulostiedot:

| Tietokokonaisuus | Esitystapa | Muodostaminen
| --- | --- | --- |
Sähkön nykyinen tuntihinta | HTML-tekstikenttä | Poiminta pörssisähkön tuntihinnasta
Sähkön kehitystrendi 4 h | Symboli: nouseva, laskeva, muuttumaton | Lasketaan 4 seuraavan tunnin hinnoista
Vuorokauden tuntihinnat | HTML-taulukko ja pylväskaavio | Suoraan pörssisähkön tuntihinta-datasta
Ennuste 5 vrk | Pylväskaavio 2 pylvästä / vrk. | Tekoälymallilla tietokannan historiatiedoista

Tietovarastoanalyysin tuloksia voi tallentaa esmin. seuraavasti:
| Tietokokonaisuus | Tallennuspaikka | Muoto
| --- | --- | --- |
Pörssisähkön tuntihinta | Relaatiotietokanta | Aikasarjataulu
Lämpötila-aikasarja | Relaatiotietokanta | aikasarjataulu
Pörssisähkön keskihinta | Relaatiotietokanta | Näkymä aikasarjasta aikaväleittäin (edell. pvä, viikko, kk ja vuosi)