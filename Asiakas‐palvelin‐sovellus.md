# Kuormituksen järkevä jakaminen
Sovelluksessa, jolla on suuri määrä käyttäjiä on tärkeää suunnitella huolellisesti, mitä asioita on järkevää hoitaa keskitetysti palvelimella ja mitkä tehtävät voidaan antaa asiakasohjelmiston, web-sovelluksen tapauksessa selaimen, tehtäväksi. Sovelluksen tarkoituksena on kertoa käyttäjälle, milloin sähkö on halpaa ja ohjata erilaisia laitteita kytkeytymään päälle halvan sähkön aikana. Tämä tieto saadaan **porssisahko.net**-palvelusta sovellusrajapinnan (Application Interface) avulla. Selain voisi hakea tiedon suoraan palvelusta, mutta tilastointi ja pidemmän aikavälin hinnan ennustaminen kannattaa tehdä keskitetysti palvelinohjelmistojen avulla.  Tietokantapalvelin pystyy tehokkaimmin suorittamaan tiedon tallentamisen ja tarvittavien tilastollisten tunnuslukujen laskemisen. Erillinen ohjelmistokomponentti tarvitaan ennusteen laatimiseen, koska yksinkertaista matemaattista mallia hinnan luotettavaan ennustamiseen ei välttämättä ole käytettävissä, vaan ennuste joudutaan luomaan tekoälyä hyödyntämällä. Tarkoitukseen voidaan rakentaa erillinen sovellus, joka tuottaa ennusteen säätietojen ja vuorokauden aikojen perusteella. Laskettu ennuste voidaan julkaista mikropalvelun (micro service) avulla ja määrittelemällä sille oma API, joka tuottaa tarvittavan datan. Vaihtoehtoisesti se voidaan sisällyttää osaksi web-palvelinta. Yleisesti käyttöliittymän renderöintiin liittyvät asiat pyritään jättämään selaimen hoidettavaksi, jolloin käyttöliittymän piirtämisestä aiheutuvat toiminnot kuormittavat käyttäjän tietokonetta tai älylaitetta. 

Web-palvelimelle kuuluvia tehtäviä projektissa ovat:
* Hintatietojen hakeminen porssisahko.net-palvelusta API-kustun avulla
* Säätietojen hakeminen ilmatieteenlaitoksen palvelusta
* Hintatietojen lähettäminen tietokantapalvelimelle
* Säätietojen lähettäminen tietokantapalvelimelle
* Käyttäjäasetusten lähettäminen tietokantapalvelimelle
* Aktiivisten hintatietojen hakeminen palvelimelta
* Tilastollisten tunnuslukujen hakeminen palvelimelta
* Ennusteiden haku tai rajapinnan välittäminen selaimelle
* Sivujen ja sivupohjien rakenteiden tallentaminen 
* Sivujen ja sivupohjien tyylien tallentaminen
* Sivujen ja sivupohjien selaimessa suoritettavan JavaScript-koodi tallentaminen
* URL-reitityksestä huolehtiminen
* Hintatietojen, tilastojen ja ennusteiden muuntaminen sivuille sopivaan muotoon
* Virheilmoitusten ja virhesivujen lähettäminen selaimelle


Tietokantapalvelimelle kuuluvia tehtäviä ovat:
* Sovelluksen käyttöoikeuksien rajoittaminen vain välttämättömiin operaatioihin
* Hintatiedon tallennus aikasarjoina SQL-tauluun
* Säätietojen tallennus aikasarjoina SQL-tauluun
* Sääennustetietojen tallennus SQL-tauluun
* Tilastollisten tunnuslukujen laskenta hintatiedoista eri aikaväleiltä SQL-näkyminä
* Tilastollisten tunnuslukujen laskenta säätiedoista eri aikaväleiltä SQL-näkyminä
* Käyttäjäkohtaisten asetusten tallentaminen SQL-tauluun

Ennustemallin tehtävät:
* Lukea sääennustetiedot tietokantapalvelimelta
* Ennustaa lähivuorokausien päiväsähkön keskihinta
* Ennustaa lähivuorokausien yösähkön keskihinta
* Tarjota rajapinta ennusteen lukemiseksi

Selaimen tehtävät:
* Sivujen renderöinti
* Kalenteri- ja kellotoimintojen ylläpito
* Grafiikan muodostaminen hintatiedoista
* Grafiikan muodostamine säätiedoista
* Lomaketoiminnot käyttäjäkohtaisten asetusten lähettämiseksi web-palvelimelle

## Yksi palvelin vs. useita mikropalveluita
Joitakin vuosia sitten vallitsevaksi tavaksi tuli hajauttaa palvelinsovellus useaksi erilliseksi mikropalveluksi. Tämä yksinkertaistaa sovelluksen suunnittelua ja toteuttamista. Jokainen mikropalvelu huolehtii yhden rajatun tehtävän hoitamisesta, jolloin tarvetta säikeistämiseen (multi-threading) ei ole. Vanhat Node.js-versiot eivät sisältäneet lainkaan säikeistystä, jolloin sovellusten pitkäkestoiset operaatiot, kuten tallentaminen tai monimutkaiset laskentaoperaatiot yleensä hidastivat koko sovelluksen toimintaa. Säikeiden puuttuessa keinovalikoimasta päädyttiin usein käyttämään lukuisia sisäkkäisiä **call back** -funktioita, joiden seurauksena koodista tuli erittäin vaikeasti luettavaa. Tilanteelle oli (ja on) kuvaava nimitys: **call back hell**. Mikäli mikropalvelut rakennetaan täysin itsenäisiksi, jokaiselle palvelulle on kuitenkin määriteltävä oma TCP-portti. Useiden porttien ongelma voidaan kuitenkin piilottaa sovelluksen käyttäjiltä rakentamalla sovellus siten, että API-kutsut (joilla palveluita käytetään) kiertävät yhtä porttia käyttävän välityspalvelimen kautta. Tässä projektissa **NGINX**-palvelimelle on ajateltu tällaista roolia. Lopullinen sovellus pakataan **Docker**-kontteihin, jolloin asentaminen ja käyttöönotto helpottuu, eikä ylläpitäjän tarvitse tehdä laajoja ja monimutkaisia konfiguraatioita palvelimiinsa.

## Asynkroninen koodi
Nykyisessä Node.js-versiossa on osittainen säikeistyksen tuki **worker threads** paljon prosessoritehoa vaativien tehtävien hoitamiseen. Säikeistystavasta ei juurikaan ole apua aikaa vievissä I/O operaatioissa, kuten tietovarastojen lukemisessa. Tästä syystä sovellukseen ei ole tarkoitus rakentaa säikeistystä, vaan käytämme perinteistä asynkronisia operaatioita I/O-toiminnoissa.

### Callback-funktiot
Nimensä mukaisesti kysymyksessä on funktio, joka argumentikseen toisen funktion. Tämä on perinteinen (vanhakantainen tapa), seuraavassa esimerkissä määritellään kaksi funktiota, joista ensimmäistä käytetään toisen funktion argumenttina:
### Promise

### Async - Await
