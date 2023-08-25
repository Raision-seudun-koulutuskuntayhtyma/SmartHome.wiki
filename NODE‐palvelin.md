# Node.js
Node.js on Googlen V8 Engine -moottoriin pohjautuva kokoelma javascript-kirjastoja, joiden avulla kirjoitetaan palvelinsovelluksia. Sillä on oma **npm**-pakettienhallinta, jonka avulla asennetaan tarvittavat komponentit sovellukseen. Node.js asennetaan koneeseen tai virtuaalikoneeseen osoitteesta https://nodejs.org/en/download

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