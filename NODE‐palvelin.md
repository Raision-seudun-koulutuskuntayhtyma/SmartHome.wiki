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

Malline näyttää seuraavalta:
```html
<!DOCTYPE html>
<html lang="fi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dynaaminen esimerkki</title>
</head>
<body>
    <h1>Sähkö maksaa nyt {{price}} snt/kWh</h1>
    <h2>Tuulen nopeus on {{wind}} m/s</h2>
    <h2>Lämpötila on {{temperature}}</h2>
</body>
</html>
```
Mallineen dynaaminen sisältö `price`, `wind` ja `temperature` muodostetaan palvelimen url-reitityksessä. Palvelinsovellus on rakennettu seuraavasti:

```javascript
// KIRJASTOJEN LATAUKSET
// --------------------- 

// Ladataan tarvittavat Express ja Handlebars kirjastot
const express = require('express');
const hbs = require('hbs');

// EXPRESS-SOVELLUKSEN ASETUKSET
// -----------------------------

// Luodaan Express-sovellus ja asetetaan kuunneltava TCP-portti ympäristömuuttujasta tai jos se puuttuu 8080
const app = express();
const PORT = process.env.PORT || 8080;

// Määritellään näkymien tuottaminen, näkymät oletuskansiossa views
app.set('view engine','hbs');

// TESTIDATA
// ---------

let data = {
price: 16.25,
wind: 3,
temperature: -17
}

// REITTIEN MÄÄRITYKSET
// --------------------

// Määritellään staattisten resurssien polku, josta löytyvät css-ym. asetukset
app.use(express.static('public'));


// Reitti ja tiedot aloitussivulle 
app.get('/', (req, res) => {
        res.render('home', data); // -> home.hbs
    })

// Luodaan kuuntelija portille ja kaiutetaan tieto konsoliin
app.listen(PORT);
console.log(`Palvelin kuuntelee porttia ${PORT}`);
```
Jotta sovellus toimisi, on asennettava tarvittavat kirjastot ennen sovelluksen käynnistämistä:

* Express `npm i express`
* Handlebars `npm i hbs`

Sovelluksen voi käynnistää komennolla `node sovelluksenNimi.js`. Sovelluskehityksen aikana sovellukseen tehdään useita muutoksia lyhyen ajan sisällä, jolloin sivujen päivittämien saattaa olla hankalaa pysäyttämällä (`ctrl` + `c`) ja käynnistämällä palvelin jokaisen muutoksen jälkeen. Ratkaisuna voi käyttää erillistä `nodemon`-komentoa. Sen voi asentaa globaalisti komennolla `npm install -g nodemon`. Sovellus käynnistetään komennolla `nodemon sovelluksenNimi.js`. Jos koodia muuetaan ja tiedosto tallennetaan, palvelin päivittyy automaattisesti.

> :bulb: Jos `node`- tai `nodemon`-komento ei toimi VS Coden terminaalista käsin, voi käyttää Noden mukana tullutta komentorivi-ikkunaa. Se löytyy käynnistysvalikosta Node.js-kansiosta nimellä `node.js command prompt`.