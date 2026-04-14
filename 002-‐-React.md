# React - JavaScript-kirjasto käyttöliittymien toteuttamiseen

[React](https://react.dev/) on Metan (ent. Facebook) kehittämä JavaScript-kirjasto verkkosovellusten ja natiivien mobiilisovellusten käyttöliittymien (User Interfaces, UI) toteuttamiseen. Käyttöliittymillä tarkoitetaan ihmiskäyttäjille tarkoitettuja tietokonesovellusten hallintatyökaluja, kuten esimerkiksi tällä sivulla näkyvät elementit, tekstikentät, painikkeet, syöttökentät, jne.

Reactin avulla kehittäjät voivat keskittyä sovelluksensa ohjelmointiin huolehtimatta sovelluksen näkymien ja taustatoimintojen hallinnasta. Perinteisissä HTML/CSS/JavaScript -verkkosovelluksissa kehittäjä on itse vastuussa ohjelmoimaan jokaiseen käyttöliittymän elementtiin liittyvät toiminnallisuudet ja niistä seuraavat mahdolliset näkymien muutokset käsin. React on siis tarkoitettu aputyökaluksi kehittäjille hoitamaan tietyt sovelluksen taustalla toimivat perusrutiinit ja visuaalisten elementtien päivittämisen automaattisesti.

React-sovellukset koostuvat komponenteista, jotka ovat käyttöliittymän osia. Komponenteilla voidaan toteuttaa esimerkiksi yksittäinen elementti kuten nappi (button) tai vaikkapa isompi käyttöliittymäelementtien kokonaisuus kuten alasvetovalikko (dropdown/select). Jos perinteisessä HTML/JavaScript -sovelluksessa HTML kuvaa verkkosivun sisältöä ja rakennetta, ja JavaScript toteuttaa verkkosivulla olevat toiminnot, niin React yhdistää nämä kaksi käsitettä yhden toteutuksen alle. Erillisten HTML- ja JS-koodien sijasta React-sovelluksia toteutetaan niiden omalla JSX-syntaksilla, joka yhdistää HTML-merkintäkieleen perustuvan verkkosivun dokumenttirakenteen ja JavaScriptin toiminnallisuuden samaan tiedostoon.

> [!IMPORTANT]
> Materiaaleissa opiskellaan React-sovellusten toteutusta TypeScript-ohjelmointikielellä JavaScriptin sijaan. Vaikka suurin osa Reactiin liittyvistä materiaaleista ja sisällöstä onkin toteutettu ensisijaisesti JavaScript-koodin esimerkein, niin nämä ovat suoraan rinnastettavissa TypeScript-kielelle, koska TypeScript on JavaScript-kieleen pohjautuva ylijoukko.

# Reactin asentaminen ja käyttöönotto

React-sovellusten rakentamiseen suositellaan jonkin sovelluskehyksen (framework) käyttöä. Toinen vaihtoehto on käyttää kehittäjätyökaluja kuten [Vite](https://vite.dev/). Vite on verkkosovellusten kehittämiseen suunniteltu Node.js-pohjainen kehtystyökalu, jolla voidaan rakentaa hyvin yksinkertaisesti ja nopeasti täysi React/TypeScript-kehitysympäristö verkkosovellusten toteuttamiseen. Sinulla tulee vain olla asennettuna [Node.js](https://nodejs.org/en/download), joka on JavaScript-suoritusympäristö ja jokin ohjelmointiin soveltuva tekstieditori kuten [Visual Studio Code](https://code.visualstudio.com/download).

> [!TIP]
> Vaikka Node.js onkin JavaScript-suoritusympäristö, sillä voidaan myös suorittaa TypeScript-ohjelmia, kunhan tarpeelliset aputyökalut on asennettu. Vite hoitaa nämä asennukset kehittäjän puolesta.

## React/TypeScript-kehitysympäristön asentaminen Vite-kehitystyökaluilla

1. Avaa VS Code uudessa tyhjässä kansiossa (projektikansio) tai GitHubista kloonatussa paikallisessa repositoriossa (oppimistehtävät).
2. Avaa komentokehote (Terminal) ja suorita komento:
    - `npm create vite@latest . -- --template react-ts`
    - Tämä komento asentaa Vite:n uusimman version nykyiseen kansioon käyttäen React/TypeScript -verkkosovelluksen mallipohjaa. Kyseessä on siis täysin valmis ja toimiva React-sovellus jo sellaisenaan, ja React-ohjelmointi voidaan aloittaa tekemällä muutoksia tähän valmiiseen sovellukseen.
3. Seuraa asennusohjeita oletusasetuksilla. Asenna ja käynnistä Vite-kehitysympäristö.
    - Kehitysympäristön asentaminen `npm install`
    - Kehityspalvelimen käynnistäminen `npm run dev`
4. Voit avata Vite:n mallipohjasta luodun React-sovelluksen painamalla komentokehotteeseen ilmestyvää kehityspalvelimen osoitteen linkkiä
    - [`http://localhost:5137/`](http://localhost:5137)

Vite:n React/TypeScript-mallipohja näyttää tältä:

<img width="1714" height="1464" alt="vite_template" src="https://github.com/user-attachments/assets/0e2526a2-48fb-4a36-bb66-5956fc2cd030" />

