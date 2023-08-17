# Sovelluksen perusarkkitehtuuri

Sovellus koostuu Web-sivustosta, joka näyttää sähkön tuntihinnat seuraavan 24 tunnin ajaksi päivittäin kello 12.00. Lisäksi se hakee Ilmatieteen laitoksen sääennustedataa. Tavoitteena on luoda ennustemalli pidemmän aikavälin sähkön hinnan arviointiin. Sivuston palvelin tallentaa keräämänsä tiedot **SQL**-pohjaiseen tietokantapalvelimeen. Sivusto toteutetaan **MVC**-mallin mukaisesti **Node.js**-palvelimen avulla. Palvelimen hintatietojen perusteella kodin sähkölaitteita voidaan ohjata **Raspberry Pi** -mikrokontrollerin avulla.

![Palvelinarkkitehtuuri](https://github.com/Raision-seudun-koulutuskuntayhtyma/SmartHome/blob/main/docs/pictures/Arkkitehtuuri.png) 

## Web-palvelin
Palvelin toteutetaan Node.js-kirjaston toimintojen avulla. Seuraavassa taulukossa on joitakin linkkejä vanhoihin Node.js-harjoituksiin ja  Internetin tietolähteisiin.

| Linkki | Sisältö |
|---|---|
[https://github.com/MikaVainio/PostgreSQL-WEB-API/wiki](https://github.com/MikaVainio/PostgreSQL-WEB-API/wiki) | Perustietoja Node-pohjaisen API:n rakentamiseen
[https://github.com/MikaVainio/Huoltotietokanta/wiki](https://github.com/MikaVainio/Huoltotietokanta/wiki) | Wikisivuilla joitakin hyödyllisiä linkkejä tukisivuihin
[https://www.tutorialspoint.com/nodejs/nodejs_express_framework.htm](https://www.tutorialspoint.com/nodejs/nodejs_express_framework.htm) | Tutoriaali Express-kirjaston käyttämisestä Node.js-palvelimessa
[https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction) | Node.js- ja Express-kirjastojen esittely MDN:n sivustolla

