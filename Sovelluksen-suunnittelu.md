_Sovelluksen suunnittelu pitää sisällään useita osa-alueita: käyttöliittymän pääpiirteiden suunnittelusta tietovarastojen ja protokollien yksityskohtaiseen tekniseen suunnitteluun. Tässä harjoituksessa edetään ns. top-down-menetelmällä. Työ aloitetaan asiakkaalta saatujen määrittelyiden, asikasvaatimusten, perusteella suunnittelemalla käyttöliittymä. Käyttöliitymän tarvitsema logiikka ja tietovarastot suunnitellaan vasta sen jälkeen, kun käyttöliittymä on saatu hiottua asiakasvaatimusten mukaiseksi._

# Design
Käyttöliittymän suunnittelusta käytetään usein termiä **UI design**. Harjoituksessa luodaan hahmotelma (mockup) ja prototyyppi, joiden avulla tulevan ohjelman käyttöliittymää ja toimintoja voidaan esitellä asiakkaalle. `Figma` on työkalu, joka on tarkoitettu käyttöliittymien suunnitteluun ja prototyyppien rakentamiseen.
## Figma
Figman käyttöliittymä näyttää seuraavalta:

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SmartHome/assets/24242044/44394fc0-cba8-44f6-aab3-c1e96a5d1cd5)

1. Painikevalikko, josta löytyvät keskeiset piirtotyökalut, 
2. Navigointi, josta valitaan muokattava piirrosobjekti, 
3. Piirtotila ja 
4. Piirrosobjetkin ominaisuudet tai prototyypin toimintojen määrittely. 
Navigointi-ikkunassa voidaan luoda sivuja, joihin voi sijoittaa erilaisia resursseja, kuten kuvakkeita tai valmiiksi rakennettuja komponentteja. Sivuja voi käyttää myös saman sovelluksen eri laitteille tarkoitettujen näkymien esittämiseen. Voit esim. luoda sivun puhelinta varten ja toisen sivun tablettitietokonetta varten. Layers-näkymässä ovat kaikki piirretyt objektit sivuittain esitettynä. Sovelluksen ikkunat luodaan kehyksinä (frame), joiden sisälle piirretään käyttöliittymän elementit . Niitä voidaan ryhmitellä omiksi kehyksikseen varsinaisen ikkunan sisälle. Piirtäminen tapahtuu painikevalikon työkalujen avulla:

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SmartHome/assets/24242044/5ee9eba5-6f09-4d4e-b533-0a4adb3e1a7c)

1. Figman valikoiden avaus, 
2. Valintatyökalut, 
3. Kehys-/osio-/viipalointityökalu, 
4. Perusmuodot, 
5. Bezier- ja vapaapiirto, 
6. Tekstitys, 
7. Resurssien lisäys, 
8. Panonrointi ja 
9. Kommentointi. 

Kun valitaan useampia piirrosobjekteja, saadaan näkyviin dynaamiset painikkeet:

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SmartHome/assets/24242044/25879243-fc20-4aaa-9430-a5be4a08506d)

1. Uuden osion luonti valinnasta,
2. Uuden komponentin tai komponenttikokoelman luonti valinnasta,
3. Valinnan käyttö maskina ja
4. Elementtien yhdistäminen ja erottaminen (Joukko-opilliset operaatiot).

Valikosta löytyvät sovelluksen pikanäppäinkomennot. `VAIHTO` + `ALT` -näppäinyhdistelmälla voi muuntaa valitut elementit kehtykseksi **Auto Layout**-ominaisuutta hyödyntäen. Muut pikatoiminnot löytyvät hiiren 2-painikkeen avulla tai valikoista. `ALT` mahdollistaa elementin kopioimisen hiirellä vetämällä. `VAIHTO` näppäin lukitsee leveys-korkeus-suhteen piirrettäessä tai elementin kokoa muutettaessa.

Yleensä sovellus suunnitellaan piirtämällä laitteen näytön kokoisia kehyksiä ja sijoittamalla niiden sisään toisia kehyksiä, osoita ja elementtejä.

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SmartHome/assets/24242044/06a69ff1-858e-462b-9d5e-f2bcc59fb3d6)

Kuvassa on iPhone-näyttö, johon on sijoitettu painike, joka koostuu suorakulmiosta, kuvakkeesta ja tekstistä. Painikkeen voi tallentaa komponenttipainikkeen avulla komponentiksi, jotka löytyvät hakemistoikkunan `Assets`-välilehdeltä.

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SmartHome/assets/24242044/a6022c5e-5034-4990-8d5e-c914b733392f)


