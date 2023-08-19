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

## Tietokantapalvelin
Asiakas käyttää ennestään PostgreSQL-palvelinta, joten sovelluksen tietokannaksi tulee PostgreSQL 14. 

| Linkki | Sisältö |
|---|---|

## Välityspalvelin
Asiakkaalla on käytössä Linux-pohjainen NGINX-palvelin, joka toimii reverse proxy -tilassa ja välittää varsinaisen web-palvelimen tiedot asiakasohjelmistoille.

| Linkki | Sisältö |
|---|---|

# Asiakasvaatimukset
Asiakas haluaa, että sovelluksella on seuraavat perusominaisuudet:
1. Sovellusta voidaan käyttää erilaisilla laitteilla. Sää- ja sähkön hintatietoja tutkitaan useimmiten älypuhelimen näytöltä. Myöhemmin on tarkoitus lanseerata tabletilta käytettävä älykotisovellus. Satunnaisesti sovellusta käytetään myös tietokoneelta. Varsinaisesta kotiautomaatiosta huolehditaan Raspberry Pi -mikro-ohjaimen avulla.
2. Sovelluksen pitää näyttää sähkön hinta seuraavalle 24 h jaksolle. Tiedot julkaistaan päivittäin klo. 12.00
3. Sovelluksen pitää näyttää paikkakunnan sääennuste seuraavalle 5:lle vuorokaudelle
4. Käyttäjän on voitava määritellä itse sähkönhinnan "kipuraja", jonka ylimenevien tuntien pitää erottua selkeästi
5. Sovelluksen pitää kerätä historiatiedot lämpötilasta, tuulesta ja sähkön tuntihinnasta ja niitä pitää voida selata.
6. Sovelluksen kohderyhmään kuuluvat eri ikäiset käyttäjät. Sitä ei ole lähtökohtaisesti suunniteltu diginatiiveille, vaan oletetaan, että käyttäjät eivät esim. tunne älylaitteissa käytettäviä eleitä. Niille voidaan rakentaa tuki, mutta sovellusta on voitava käyttää myös pelkkien painikkeiden avulla.

[Figma-luonnoksesta](https://www.figma.com/file/xLAfRpTZBvHShH7PBqFaTn/S%C3%A4hk%C3%B6vahti?type=design&node-id=12%3A12&mode=design&t=XzHCWhxpzKQfmGUY-1) ilmenee asiakkaan alustavia ajatuksia siitä, miltä käyttöliittymä näyttäisi puhelimen näytöltä.
 
# Resursseja

| Linkki | Sisältö |
|---|---|
[https://www.figma.com/](https://www.figma.com/) | Figma web-luonnosten ja prototyyppien tekemiseen tarkoitettu työkalu
[https://www.pexels.com/fi-fi/](https://www.pexels.com/fi-fi/) | Kuvapankki
[https://pixabay.com/](https://pixabay.com/) | Kuvapankki