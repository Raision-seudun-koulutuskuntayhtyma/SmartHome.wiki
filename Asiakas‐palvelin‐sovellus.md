# Kuormituksen järkevä jakaminen
Sovelluksessa, jolla on suuri määrä käyttäjiä on tärkeää suunnitella huolellisesti, mitä asioita on järkevää hoitaa keskitetysti palvelimella ja mitkä tehtävät voidaan antaa asiakasohjelmiston, web-sovelluksen tapauksessa selaimen, tehtäväksi. Sovelluksen tarkoituksena on kertoa käyttäjälle, milloin sähkö on halpaa ja ohjata erilaisia laitteita kytkeytymään päälle halvan sähkön aikana. Tämä tieto saadaan **porssisahko.net**-palvelusta API-kutusun avulla. Selain voisi hakea tiedon suoraan palvelusta, mutta tilastointi ja pidemmän aikavälin hinnan ennustaminen kannattaa tehdä keskitetysti palvelinohjelmistojen avulla.  Tietokantapalvelin pystyy tehokkaimmin suorittamaan tiedon tallentamisen ja tarvittavien tilastollisten tunnuslukujen laskemisen. Erillinen ohjelmistokomponentti tarvitaan ennusteen laatimiseen, koska yksinkertaista matemaattista mallia hinnan luotettavaan ennustamiseen ei välttämättä ole käytettävissä, vaan ennuste joudutaan luomaan tekoälyä hyödyntämällä. Tarkoitukseen voidaan rakentaa erillinen sovellus, joka tuottaa ennusteen säätietojen ja vuorokauden aikojen perusteella. Laskettu ennuste voidaan julkaista mikropalvelun avulla ja määrittelemällä sille oma API, joka tuottaa tarvittavan datan. Vaihtoehtoisesti se voidaan sisällyttää osaksi web-palvelinta. Yleisesti käyttöliittymän renderöintiin liittyvät asiat pyritään jättämään selaimen hoidettavaksi, jolloin käyttöliittymän piirtämisestä aiheutuvat toiminnot kuormittavat käyttäjän tietokonetta tai älylaitetta. 

Web-palvelimelle kuuluvia tehtäviä projektissa ovat:
* Hintatietojen hakeminen porssisahko.net-palvelusta API-kustun avulla
* Hintatietojen lähettäminen tietokantapalvelimelle
* Aktiivisten hintatietojen hakeminen palvelimelta
* Tilastollisten tunnuslukujen hakeminen palvelimelta
* Ennusteiden haku tai rajapinnan välittäminen selaimelle
* Sivujen ja sivupohjien rakenteiden tallentaminen 
* Sivujen ja sivupohjien tyylien tallentaminen
* Sivujen ja sivupohjien selaimessa suoritettavan JavaScript-koodi tallentaminen
* URL-reitityksestä huolehtiminen
* Hintatietojen, tilastojen ja ennusteiden muuntaminen sivuille sopivaan muotoon
* Virheilmoitusten ja virhesivujen lähettäminen selaimelle