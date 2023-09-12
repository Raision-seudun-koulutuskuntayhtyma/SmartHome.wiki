# Non blocking code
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
Nimensä mukaisesti kysymyksessä on funktio, joka argumentikseen toisen funktion. Tämä on perinteinen (vanhakantainen tapa), seuraavassa esimerkissä on kaksi erilaista tapaa lukea tiedosto levyltä. Synkronisessa tiedoston luvussa ohjelman suoritus ei etene ennen kuin I/O-operaatio on päättynyt. Callback-funktion avulla toteutetussa asynkronisessa luvussa ohjelman suoritus jatkuu ja tiedoston tiedot näkyvät myöhemmin.

```javascript
// CALLBACK-ESIMERKKI

// Käytetään File System -kirjastoa I/O-operaatiohin
const fs = require('fs');

// Synkroninen tiedoston luku, vaihe 1
const dataA = fs.readFileSync('asyncEsim.txt');
//
console.log(dataA.toString());

// Vaihe 2 tehdään kun edellien vaihe on päättynyt
console.log('Tämä on vaihe 2');

// Asynkroninen tiedoston luku, vaihe 3
fs.readFile('asyncEsim.txt', function (err, data) {
    if (err) { 
        console.error(err) }
    else {
        console.log(data.toString())
    } 
})

// Vaihe 4 tehdään ennen kuin vaihe 3 on valmistunut
console.log('Tämä on vaihe 4')

```

Callback-funktioita voi käyttää myös selaimen JavaScript-koodissa. Seuraavassa esimerkissä sivun dynaamisen sisällön muodostamisessa käytetään funktiota, joka saa argumentikseen toisen funktion:

```handlebars
<h1>Kuluttajahinta euroina</h1>
<h2>Tukkuhinta on nyt {{retailPrice}} euroa.</h2>

<p>Kuluttajahinta lasketaan tukkuhinnasta ja siihen lisätään ALV:</p>
<h2 id="cPrice"></h2>

{{!-- Seuraava skritpit päivittää cPrice-elementin callback funktiota käyttämällä --}}
<script>

// Tämä funktio muuttaa cPrice-elementin tekstiä 
function showPrice(calculatedPrice) {
  document.getElementById("cPrice").innerHTML = calculatedPrice;
}

/* Tämä funktio laskee tukkuhinnasta kuluttajahinnan (ei sisällä sähkönmyyjän palkkiota)
funktio saa argumentikseen toisen funktion (cbfuction) jota se käyttää tuloksen esittämiseen */

function calculateConsumerPrice(retailPrice, tax, cbfunction) {
  let price = retailPrice*tax
  cbfunction(price);
}

// Varsinaisessa funktiokutsussa ei käytetä callback-funktion showPrice sulkeita!
calculateConsumerPrice({{retailPrice}}, {{taxMultiplier}}, showPrice);
</script>
```
Kun käytetään paljon callback-funktioita ja erityisesti sisäkkäisiä callback-funktioita, koodin luettavuus kärsii. Tästä syystä luotiin **Promise**-rakenne helpottamaan koodin kirjoittamista helposti luettavaan muotoon.

### Promise
Promise on olio, joka sisältää koodin halutulle operaatiolle ja mahdolliselle virhetilanteelle. Nimensä mukaisesti kyseessä on lupaus tehdä joitain, mikäli pystytään. Annetaan lupaus, joka on alussa kesken (pending), ja jos se pystytään täyttämään (fullfill) siirrytään settled-tilaan ja sen jälkeen suoritetaan halutut toiminnot. Jos pyyntöä ei voi täyttää (rejected-tila), tehdään virheenkäsittelyyn liittyvät rutiinit.

Seuraavassa esimerkissä on toteutettu edellisen esimerkin tiedoston luku node.js-palvelimessa promise:n avulla.

```javascript
// PROMISE-ESIMERKKI
 
// Käytetään File System kirjastoa ja sen promise-työkaluja
// const fs = require('fs'); // Koko kirjastoa ei tarvita, mikäli käytetään pelkästään promise-metodeja
const fsPromises = require('fs').promises; // 
 
// Käytetään fsPromises modulin funktiota tiedoston lukemiseen
fsPromises.readFile("asyncEsim.txt")
    .then(function (result) {
        console.log(result.toString());
    })
    .catch(function (error) {
        console.error(error);
    })
```
`.then(function (result)` määrittelee toiminnon onnistuneen tiedoston luvun jälkeen. `catch(function (error)` puolestaan määrittelee toiminnot, jos pyyntöä ei voitu täyttää.

Omia promise-olioita voi luoda tarvittaessa ja niitä voi käyttää myös selaimessa.

```javascript

// Koodi aikaa vievän toiminnon suorittamiseen
let takesLong = new Promise(function(success, failure) {
  success(); // toiminnot, kun toiminto onnistuu
  failure();  // toiminnot virheen sattuessa
});

// Koodi, joka suoritetaan toiminnon tai virheen jälkeen
takesLong.then(
  function(value) { 
  // Koodi, jolla käsitellään dataa
 },
  function(error) {
 // Koodi, joka suoritetaan virhetilanteessa
});

```
### Async - Await
JavaScriptin koodin kirjoittamista on pyritty parantamaan uusien versioiden myötä. Seuraavassa esimerkissä on aikaisempi tiedoston lukuoperaatio:

```javascript
// ASYNC-AWAIT ESIMERKKI

// Käytetään fsPromises modulin funktiota tiedoston lukemiseen
const fsPromises = require('fs').promises;

// Määritellään asynkroninen funktio
async function readText() {

    // Odotetaan tiedoston lukemisen päättymistä ja tallennetaan tulos
    const data = await fsPromises.readFile("asyncEsim.txt", "utf8");

    // Tulostetaan teksti konsolille
    console.log(data);
};

// Kutsutaan asynkronista funktiota
readText()
```

Esimerkin koodi on jo erittäin tiivistä ja aiempaa helppolukuisempaa. Silloin, kun aikaa vieviä operaatioita on useampia, hyöty tulee selvästi näkyviin. Pörssisähkön hintatietojen lukemisessa tehdään kaksi asynkronista operaatiota:

```javascript
// Set the URL for API endpoint: latest prices at 14.00 EET
const LATEST_PRICES_ENDPOINT = 'https://api.porssisahko.net/v1/latest-prices.json';

/* Create a promise for reading data from the API in the background
 and return it as json when ready */
async function fetchLatestPriceData() {
    
    // To get the response it may take a while, so lets wait until all data has arrived
    const response = await fetch(LATEST_PRICES_ENDPOINT);

    // It may take time to convert it to JSON
    const json = await response.json()
    
    // Return JSON object when all is done
    return json;
};

// When promise has been fullfilled log results or when rejected log the error
fetchLatestPriceData()
    .then((json) => console.log(json))
    .catch((err) => console.log(err))
```
Jos asynkroninen funktio palauttaa dataa, sitä voidaan käyttää `.then`-metodin avulla. Vastaavasti `fetch()` ja  `.json()` saattavat aiheuttaa virheen, jonka tietoihin päästään `catch(err)`metodin avulla.

# Clean code
Hyvä ohjelmointitapa edellyttää yhtenäistä tyyliä ja riittävää koodin kommentointia. JavaScriptin tai oikeammin **ECMA Scriptin** (ES) eri versioissa käytetään toisistaan poikkeavaa kirjoitustapaa. Nykyiset versiot pyrkivät lyhentämään koodia jopa luettavuuden kustannuksella. Visual Studio Code pyrkii ehdottamaan uudempien kirjoitustapojen käyttöä ja on myös olemassa laajennuksia, jotka osaavat muuttaa koodia ES:n vanhoilta sukupolvilta uudempaan kirjoitusasuun.

> :warning: Ulkoisia kirjastoja ja toisten tekemää koodia käytettäessä on tärkeää muistaa yhtenäinen kirjoitusasu ennen koodin luovuttamista asiakkaalle. Esim. nuolifunktioiden ja perinteisen funktiomäärityksen sekakäyttöä kannattaa välttää:

```javascript

function echo2console(text) {
    console.log(text);
};

echo2console('Tarttis varmaan mennä syömään');

const error2console =  (text) => {
    console.error(text);
};

error2console('Toisaalta paasto tekee hyvää')
```
> :warning: Kaikkien kirjastojen ja node.js versioiden kanssa ei välttämättä voi käyttää uusinta koodia. Internetistä löytyvissä esimerkeissä saattaa myös olla vaatimuksia ulkoisten kirjastojen lataamisesta, vaikka ne saattavat olla sisäänrakennettuja uusimmissa node.js-versioissa. Selainpään koodia kirjoitettaessa kannattaa selvittää, missä selaimissa on tuki halutun kirjaston toiminnoille.

## ESM
ES-moduulien käyttäminen on yleistynyt huomattavasti. Monissa esimerkeissä `require`-komennon tilalla on muista ohjelmointikielistä tuttu `import`. Sen käyttäminen vaatii kuitenkin, että ESM-tyyppi on määritelty. 

### ES-moduuli sovelluksessa
Selaimen JavaScript-tulkille on kerrottava, että kyseessä on ES-moduuli. `.html`- tai `.handlebar`-tiedostossa se tehdään seuraavasti:

```html
  <script type="module">
    import { moduleA } from "https://jsmodules.raseko.fi/moduleA";
    import { moduleB} from "./moduleB";
  </script>
```
Lataus voidaan myös tehdä välillisesti JavaScript-tiedoston kautta siten, että sivulla viitataan ensin `.js`-tiedostoon:

```html
<script type="module" src="main.js"></script>
```
`main.js` tiedosto sijoitetaan palvelimen `public`-hakemistoon ja sen sisältö on seuraava:

```javascript
import { moduleA } from "https://jsmodules.raseko.fi/moduleA";
import { moduleB} from "./moduleB";
```

Node.js-sovelluksessa `package.json`-tiedostoon lisätään
```json
{
    "type": "module"
}
```

## DocString
Luokkien ja funktioiden toiminnan kuvaaminen on laajemmissa ohjelmistoissa erityisen tärkeää, kun ohjelmointitiimin muut jäsenet käyttävät tekemääsi koodia. **JavaScript Docstrings** on laajennus, jonka avulla voi luoda kuvaukset suhteellisen helposti. Se luo seuraavan pohjan dokumentaatiolle:
```javascript
/** 
* Brief description of the function here.
* @summary If the description is long, write your summary here. Otherwise, feel free to remove this.
* @param {ParamDataTypeHere} parameterNameHere - Brief description of the parameter here. Note: For other notations of data types, please refer to JSDocs: DataTypes command.
* @return {ReturnValueDataTypeHere} Brief description of the returning value here.
*/
function name(params) {

}
```
![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SmartHome/assets/24242044/0553e617-4363-404e-8d18-694a85c6ff00)




