# Node.js
Node.js on Googlen **V8 Engine** -moottoriin pohjautuva kokoelma **javascript**-kirjastoja, joiden avulla kirjoitetaan palvelinsovelluksia. Sillä on oma **npm**-pakettienhallinta, jonka avulla asennetaan tarvittavat komponentit sovellukseen. Node.js asennetaan koneeseen tai virtuaalikoneeseen osoitteesta [Nodejs.org:n lataussivulta](https://nodejs.org/en/download). 

Yksinkertaisimmillaan palvelimen voi rakentaa muutamalla koodirivillä:

```javascript
// Otetaan käyttöön web-palvelinkirjasto
const http = require('http');

// Määritellään palvelin joka käyttää argumentteina pyyntöä ja vastausta
http.createServer(function (req, res) {

  // Muodostetaan HTTP-otsake
  res.writeHead(200, {'Content-Type': 'text/html'});

  // Lähetetään sivun sisältö ja suljetaan yhteys
  res.end('Tervetuloa NODE-palvelimeen!');

// Asetetaan palvelin kuuntelemaan TCP-porttia 8080
}).listen(8080);
```
Todellisen web-palvelimen rakentaminen tehdään yleensä käyttämällä jotain sopivaa lisäkirjastoa. **Express** on kenties yleisin kirjasto, jonka varaan sivustoja rakennetaan. Seuraavssa esimerkissä on yksinkertaistettu dynaamisen sivun tuottava palvelin. Seuraavassa esimerkissä on Express-palvelin, joka tuottaa dynaamista sisältöä:

```javascript
// KIRJASTOJEN LATAUKSET
// --------------------- 

// Ladataan tarvittavat Express kirjastot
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
        res.render('home', data); // -> home.handlebars
    })

// Luodaan kuuntelija portille ja kaiutetaan tieto konsoliin
app.listen(PORT);
console.log(`Palvelin kuuntelee porttia ${PORT}`);
```