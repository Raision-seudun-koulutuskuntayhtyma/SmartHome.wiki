# Määrittely ja analyysit
Perinteisessä systeemityön ns. **vaihejakomallissa** uuden tietojärjestelmän rakentaminen on jaettu peräkkäisiin vaiheisiin. Nykyisin käytetään pääasiassa ketteriä menetelmiä, mutta perinteinen ajattelutapa helpottaa työn aloittamista myös nykyaikaisia menetelmiä käytettäessa. Vaihejakomallin ensimmäinen vaihe on **määrittely**. Siinä päätetään, mitä ominaisuuksia järjestelmässä pitää olla. Ne selvitetään ns. analyysien perusteella. Tärkein analyysi on **tietotarveanalyysi**, jossa selvitetään, mitä tietoja sovellukseen syötetään joko käsin tai automaattisesti. Niitä kutsutaan **lähdetiedoiksi**. Yleensä sovellus luo niiden perusteella yhteenvetoja tai raportteja eli jalostaa tietoa. Syntyneistä lopputukoksista käytetään nimitystä **tulostiedot**. Tiedon kulkua sovelluksessa ja sen käyttäjien välillä tutkitaan puolestaan **tietovuoanalyysissä**. Perinteisessä ajattelussa tiedot luokitellaan **raportoivaksi tiedoksi** silloin, kun se liikkuu alaisilta esimiehille. Toisin päin liikkuvaa tietoa kutsutaan **ohjaavaksi tiedoksi**. Samalla organisaatiotasolla toimivien käyttäjien välillä liikkuvaa tietoa kutsutaan **rutiinitiedoksi**. Tietojen tallennustarpeiden kartoitusta kutsutaan **tietovarastoanalyysiksi**. Siinä mietitään mitä tietoja tallennetaan ja tapahtuuko tallennus paikallisesti, palvelimelle tai mahdollisesti johonkin pilvipalveluun. Määrittelyyn kuuluva olennaisesti tietojen **käytettävyyden** (availability) määrittely, jonka tarkoituksena on määritellä tietojen merkitys organisaation tai sovelluksen käyttäjän kannalta. Se ratkaisee järjestemätasolla varajärjestelmien, varmuuskopioiden ym. tarpeen.

# Suunnittelu
Kun määrittely on tehty, voidaan lähteä suunnittelemaan, millä eri tekniikoilla ja arkkitehtuureilla määrittelyssä asetettuihin tavoitteiin eli ns. **vaatimuksiin** päästään. Suunnitteluun kuuluu olennaisena osana tarvittavien rajapintojen, esim. **API**-kutsujen rakenteesta päättäminen.

# Toteutus
Kun suunnitelmat on tehty, niitä ruvetaan toteuttamaan. Luodaan tietovarastot ja kirjoitetaan tarvittava ohjelmakoodi. 

# Testaus
Kun sovellusta rakennetaan, sitä testataan. Nykyisin testauta tehdään jatkuvasti eikä vasta toteutuksen jälkeen, kuten perinteisessä mallissa yleensä tehtiin. Testausta kannattaa tehdä esim. **V-mallin** mukaisesti.

![V-mallin mukainen testausstrategia](https://github.com/MikaVainio/hirvigui/wiki/09.-Vianhaku-ja-yksikk%C3%B6testaus#v-mallin-sovelluskehitys)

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