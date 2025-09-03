# Node.js
Node.js on Googlen **V8 Engine** -moottoriin pohjautuva **JavaScript**-ajoympäristö ja kokoelma JavaScript-kirjastoja, joiden avulla kirjoitetaan palvelinsovelluksia. Normaalisti JavaScript-koodia ajetaan selaimessa, jolloin erillistä tulkkia ei tarvita. Palvelinsovelluksessa ei taas ole järkevää käyttää selaimen ympäristöä. Node.js-ajoympäristöllä on oma **npm**-pakettienhallinta, jonka avulla asennetaan tarvittavat komponentit sovellukseen. Node.js asennetaan koneeseen tai virtuaalikoneeseen osoitteesta [Nodejs.org:n lataussivulta](https://nodejs.org/en/download). Node.js:n asennuksen jälkeen asennetaan tarvittavat kirjastot `npm`-komennon avulla.

![NodeJaSelain](https://github.com/Raision-seudun-koulutuskuntayhtyma/SmartHome/assets/24242044/dbdedd35-f1ba-4503-8fe0-c36966da7b3f)

Web-pohjaisessa sovelluksessa selain lähettää **http**- tai **https**-protokollan avulla pyyntöjä palvelinsovellukselle, joka vastaa niihin lähettämällä www-sivun tai dataa. Näiden lisäksi lähetetään statustieto kertomaan pyynnön onnistumisesta tai mahdollisesta virhetilanteesta. Vastauksen otsaketiedoissa kerrotaan myös vastauksen tietotyyppi.

## Sovelluksen rakentaminen
Sovellusta varten kannattaa luoda repositorio Githubiin ja kloonata se paikalliselle koneelle. Repositorioon lisätään `.gitignore`-tiedosto estämään Node.js-kirjastojen tallentuminen etärepositorioon. Tiedoston malliksi (template) valitaan Node.  Ajoympäristön asentamisen jälkeen kannattaa tehdä **Nodemon**-laajennuksen asentaminen. Sen avulla palvelinta ei tarvitse käynnistää uudelleen koodimuutosten jälkeen, vaan palvelin käynnistyy automaattisesti uudelleen, kun kooditiedosto tallennetaan. Yleensä palvelinsovellukset luodaan käyttämällä jotakin kirjastoa, joka yksinkertaistaa ja automatisoi palvelinsovelluksen kirjoittamista. Tarvittavat kirjastot rekisteröidään repositorioon luotavan `package.json`-tiedoston avulla.

### Node.js-asennus
Ajoympäristö asennetaan osoitteesta https://nodejs.org/en löytyvän latauspainikkeen avulla. Yleensä kannattaa käyttää viimeisintä **LTS**-versiota. Asennusohjelma pyytää sulkemaan muut sovellukset ja varsinainen asennus käynnistetään komponenttien valinnan jälkeen asennusohjelman avaamasta komentoikkunasta. Asennus luo Node.js-ohjelmaryhmän käynnistysvalikkoon. Sieltä löytyy varsinaisen ajoympäristön lisäksi hallintaan tarkoitettu komentokehote sekä dokumentaatio. 

### Nodemon
Nodemon on järkevää asentaa kaikissa projekteissa käytettäväksi tekemällä ns. globaali asennus. Se tehdään komennolla `npm install nodemon -g`. Sovellus käynnisteään tämän jälkeen komennolle `nodemon app`, mikäli sovelluksen pääohjelman nimi on `app.js`, kuten se yleisesti nimetään.

### Projektiasetusten luominen
Node-projektin tarvitsemat kirjastot ja keskeiset tiedot itse sovelluksesta tallentuvat `package.json`-tiedostoon. Tarkemmat tiedot kirjastoista tallentuvat `package-lock-json` tiedostoon. Nämä tiedostot luodaan komennolla `npm init`. Komento kysyy käyttäjältä perustiedot sovelluksesta. Kysymykset voi tarvittaessa ohittaa painamalla `enter`-näppäintä. Myöhemmin, kun sovellukseen lisätään kirjastokomponentteja, niiden tiedot lisätään tidostoon `npm install` komentoa käytettäessä.

### Sovelluksen ohjelmointi
Tyypillinen sovellus luodaan **MVC**-mallin (Model-View-Controller) mukaisesti. Siinä sovellus jaetaan kolmeen päätoimintoon. **Model** huolehtii datan käsittelystä, esim. tietojen lukemisesta ja tallentamisesta tietokantaan. **View** huolehtii sivujen sisällön muodostamisesta. **Controller** puolestaan huolehtii palvelimen yleisestä toiminnasta ja tiedonsiirrosta tietovaraston (Model) ja sivujen (View) välillä. Yksinkertaisissa sovelluksissa JavaScript-koodi voidaan kirjoittaa yhteen ainoaan tiedostoon. Monimutkaisemmissa sovelluksissa koodi hajautetaan useampaan moduuliin. Sovellusten rakentamisen helpottamiseksi käytetään usein jotakin valmista kirjastoa, jotka edellyttävät tiettyä hakemisto ja tiedostorakennetta. Ne selviävät kirjaston dokumentaatiosta, joka on saatavissa **npm-sivustosta** tai kirjaston github-repositoriosta.

Yksinkertaisimmillaan palvelimen voi rakentaa muutamalla koodirivillä:

```javascript
// Otetaan käyttöön web-palvelinkirjasto http
const http = require('http');

// Määritellään palvelin joka käyttää argumentteina pyyntöä ja vastausta
http.createServer((req, res) =>{

  // Luetaan pyynnön tyyppi ja url ja näytetään ne konsolissa
  let method = req.method
  let url = req.url
  console.log('Pyytö oli ', method, 'ja url ',  url)
  // Muodostetaan HTTP-otsake
  res.writeHead(200, {'Content-Type': 'text/plain'});

  // Lähetetään sivun sisältö ja suljetaan yhteys
  res.end('Tervetuloa NODE-palvelimeen!');

// Asetetaan palvelin kuuntelemaan TCP-porttia 8080
}).listen(8080);
```
Palvelin tutkii, minkä pyynnön selain lähettää ja vastaa pyyntöön (oli se mikä tahansa) lähettämällä vastauksen muotoilemattomana tekstinä. Vastauksen mukana tulee otsake (header), jossa tilatietona virhekoodi 200 (OK) ja ilmoitus sisällön tietotyypistä (plain text). Yhteys katkaistaan `end()`-metodin avulla ja samalla lähetetään varsinainen vastaus. Sovellukseen voitaisiin rakentaa reititys eri url-osoitteisiin if- tai case-rakenteen avulla. Node.js:n peruskirjastot mahdollistaisivat myös tiedostojen, esim. html-dokumenttien lukemisen ja niiden lähettämisen vastauksena pyyntöön. Käytännössä tämä saattaisi muodostua työlääksi. Siksi todellisen web-palvelimen rakentaminen tehdään yleensä käyttämällä jotain sopivaa lisäkirjastoa. **Express** on kenties yleisin kirjasto, jonka varaan sivustoja rakennetaan. Seuraavassa esimerkissä on yksinkertaistettu dynaamisen sivun tuottava palvelin. Siinä on Express-palvelin, joka tuottaa dynaamista sisältöä. Sivuston dynaaminen sisältö luodaan käyttämällä **express-handlebars**-kirjaston mallineita (template). Sivut luodaan mallineen avulla siten, että dynaaminen sisältö sijoitetaan kaksoisaaltosulkeiden `{{}}` sisälle. Muutoin tiedostoon voidaan sijoittaa tavallisia html-elementtejä. Tiedoston tyypiksi annetaan `.handlebars`.

Palvelinsovelluksen rakentaminen vaatii tietyn hakemistorakenteen. Projektin juurihakemistoon luodaan varsinainen palvelinsovellus, jolle annetaan yleensä nimeksi `app.js`. Sivuilla käytettyjä elementtejä varten määritellään staattisten resurssien kansio, jolle annetaan yleensä nimeksi `public` sen alle luodaan yleensä tarvittavat hakemistot tyylitiedostoille, kuville, kuvakkeille ja selaimen JavaScript-tiedostoille. Yleensä niille annetaan nimiksi `css`, `images`, `icons` ja `JavaScript`. 

![Hakemistorakenne](https://github.com/Raision-seudun-koulutuskuntayhtyma/SmartHome/assets/24242044/a4d9159a-9591-45c3-b172-830a1ae8670c)


Layout-malline `main.handlebars` on määrittely siitä, mitä resursseja, esim. css-tyyljeä useamman sivun sisältö käyttää. Se näyttää seuraavalta:

```html
<!DOCTYPE html>
<html lang="fi">
<head>
    <meta charset="UTF-8">
    <title>Sähkövahti</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>

    {{{body}}}

</body>
</html>
```

Koodissa `{{{body}}}` korvautuu kunkin erillisen sivun sisällöllä. Esimerkissä `index.handlebars`-tiedoston sisältö tulee ```{{{body}}}```:n tilalle kun sivu ladataan selaimelle. Huomaa viittaus tyylisivuihin: niissä ei ole `public`-hakemistotasoa. Kotisivun `index.handlebars` sisältö on seuraava:

```html
<h1>Sähkö on nyt kallista</h1>
<h1 class="expensive">{{price}} snt/kWh</h1>
<h2>Tuuli {{wind}} m/s</h2>
<h2>Lämpötila {{temperature}} &deg; C</h2>
```
Mallineen dynaaminen sisältö `price`, `wind` ja `temperature` muodostetaan palvelimen `app.js` url-reitityksessä. 

Palvelinsovellus on rakennettu seuraavasti:

```javascript
// WEB-PALVELIN SÄHKÖN HINNAN SEURANTAAN JA ENNUSTAMISEEN
// ======================================================

// KIRJASTOJEN LATAUKSET
// ---------------------

// Ladataan tarvittavat Express kirjastot
const express = require('express');
const {engine} = require('express-handlebars');

// EXPRESS-SOVELLUKSEN ASETUKSET
// -----------------------------

// Luodaan Express-sovellus ja määritellään kuunneltava TCP-portti ympäristömuuttujasta tai 8080
const app = express();
const PORT = process.env.PORT || 8080;

// Määritellään resurssien, kuten css-tiedostojen kansioksi public
app.use(express.static('public'))

// Määritellään mallineiden käyttöasetukset
app.engine('handlebars', engine());
app.set('view engine', 'handlebars');

// Määritellään hakemisto, josta näkymät (sivut) löytyvät
app.set('views', './views');

// REITTIEN MÄÄRITYKSET
// --------------------

// Kotisivun reitti ja dynaaminen data
app.get('/', (req, res) => {

    // Testidataa dynaamisen sivun testaamiseksi
    let data = {
        'price': 32.25,
        'wind': 4,
        'temperature': 21
    }
    res.render('index', data);
});

// PALVELIMEN KÄYNNISTYS
app.listen(PORT);
console.log(`Palvelin kuuntelee porttia ${PORT}`);
```

Sivun sisältö luodaan komennolla `res.render(näkymänNimi, dynaaminenData)`. Erillistä otsaketta ei muodosteta, vaan kirjasto huolehtii sen muodostamisesta. Lisäksi kirjasto huolehtii tilatiedon välittämisestä ja virhetilanteissa se kertoo melko perusteellisesti, mikä virhe sivun muodostamisessa on tapahtunut. Kotisivun lataus Postman-sovelluksesta katsottuna näyttää seuraavalta:

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SmartHome/assets/24242044/9ceb5d15-7f7a-46cd-88f5-abbedd84f95d)

Jotta sovellus toimisi, on asennettava tarvittavat kirjastot ennen sovelluksen käynnistämistä:

* Express `npm install express`
* Handlebars `npm install express-handlebars`

Sovelluksen voi käynnistää komennolla `node sovelluksenNimi.js`. Sovelluskehityksen aikana sovellukseen tehdään useita muutoksia lyhyen ajan sisällä, jolloin sivujen päivittämien saattaa olla hankalaa pysäyttämällä (`ctrl` + `c`) ja käynnistämällä palvelin jokaisen muutoksen jälkeen. Ratkaisuna voi käyttää erillistä `nodemon`-komentoa. Sen voi asentaa globaalisti komennolla `npm install -g nodemon`. Sovellus käynnistetään komennolla `nodemon sovelluksenNimi.js`. Jos koodia muuetaan ja tiedosto tallennetaan, palvelin päivittyy automaattisesti.

Sovelluksen tyylimääritykset on tallennettu tiedostoon `styles.css`, joka on sijoitettu `public/css/`-hakemistoon. Tyylimääritykset ovat seuraavat:

```css
body {
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
}
.expensive {
    font-size: xx-large;
    color: darkred;
}
```

> :bulb: Jos `node`- tai `nodemon`-komento ei toimi VS Coden terminaalista käsin, voi käyttää Noden mukana tullutta komentorivi-ikkunaa. Se löytyy käynnistysvalikosta Node.js-kansiosta nimellä `node.js command prompt`.

> :warning: Express ja sen erilaiset template-kirjastot ovat jatkuvan kehitystyön alla. Vanhat ohjeet ja tutoriaalit eivät välttämättä toimi enää muutaman vuoden kuluttua. Tarkista kirjaston oikea käyttöönotto aina npm:n sivuilta tai tekijöiden github-repositoriosta. Toki vanhakin esimerkki saattaa toimia käyttämällä kirjaston vanhempaa versiota. Vanhoissa versioissa on kuitenkin aina haavoittuvuuksien vaara, mutta npm-asennusohjelma onneksi varoittaa niistä.

Sovelluksen kotisivu näyttää selaimesta katsottuna seuraavalta:

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SmartHome/assets/24242044/a8d4ed21-66ba-4479-aa60-9af5c7599118)


## Handlebars-tiedosto
Express-Handlebars-kirjastoa käytettäessä on hyvä pitää mielessä, että kyseessä on oma ohjelmointikieli, jolla sivut kirjoitetaan. Se ei ole puhdasta html-kieltä, vaan siinä on omat komentonsa ja rakenteensa, joita käytetään dynaamisten sivujen muodostamiseen. Tietokantoja käytettäessä dynaamisen sisällön näyttäminen saattaa jopa muuttua helpommaksi, kuin sovellukseen kirjoitettua testidataa käytettäessä. Seuraavassa esimerkissä on luotu toinen reitti, josta saadaan tuntihinnat seuraavalle kolmelle tunnille. Pääohjelmaan `app.js` kirjoitettu reitti ja testidata näyttävät seuraavilta:

```javascript
// Tuntihintasivun reitti ja dynaaminen data
app.get('/hourly', (req, res) => {

    // Testidataa dynaamisen sivun testaamiseksi
    let tableData = {hourlyPrices:[
        {hour: 8, price: 31.22},
        {hour: 9, price: 32.55},
        {hour: 10, price: 31.44}
    ]}

    res.render('hourly', tableData);
});
```
Selaimelle lähetetään `hourly.handlebars`-näkymän kautta tunti ja sen aikainen sähkön hinta. Jotta sitä voitaisiin käyttää näkymässä tarvitaan taulukkomuotoiselle datalle oma avain `hourlyPrices`, jonka arvona on lista avain-arvopareja. Tämä siksi, ettei handlebars osaa käsitellä kunnolla indeksejä, vaan se tarvitsee kaksoisaaltosulkeiden sisälle jonkin avaimen. Handlebars osaa kuitenkin iteroida avain-arvopari listaa. Handlebars-tiedosto näyttää seuraavalta:

```handlebars
<h1>Sähkön tuntihinnat</h1>
<Table>
    <tr>
        <th>Kello</th>
        <th>Hinta snt/kWh</th>
    </tr>
    {{#each hourlyPrices}}
    <tr>
        <td>{{hour}}</td>
        <td>{{price}}</td>
    </tr>
    {{/each}}
</Table>
```
Taulukkoon tallennetut tiedot ilman erillisiä css-määrityksiä näyttävät seuraavalta:

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SmartHome/assets/24242044/e1d9a4e5-e961-4462-bc17-47ca61c6b07f)

#
