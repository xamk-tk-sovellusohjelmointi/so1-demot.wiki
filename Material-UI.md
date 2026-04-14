# Material UI - Avoin komponenttikirjasto React-sovellusten toteuttamiseen

Material UI (MUI) on avoimen lähdekoodin React-komponenttikirjasto, joka perustuu Googlen Material Design -periaatteisiin. MUI tarjoaa kattavan valikoiman valmiita, sellaisenaan käytettäviä komponentteja, joiden avulla voi rakentaa monipuolisesti erilaisia React-sovelluksia. MUI:n käyttö on täysin vapaata ja maksutonta.

> [!IMPORTANT]
> Huomioi, että MUI ei tuo Reactin päälle korvaavaa toiminnallisuutta. MUI hyödyntää Reactin toiminnallisuutta tuoden vain komponenttien päälle Material Design -sääntöjen mukaisen ulkoasun. React-sovelluksen toiminta ja tietojen käsittely tapahtuu edelleen taustalla JavaScriptia/TypeScriptia hyödyntäen. MUI on vain kosmeettinen kirjasto käyttöliittymien toteuttamiseen.

## Asentaminen

Ohjeet Material UI -kirjaston asentamisesta perustuu [viralliseen dokumentaatioon](https://v7.mui.com/material-ui/getting-started/installation/). Asennusohjeet perustuvat oletukseen, että kehitysympäristössä on käytössä Node.js LTS -versio (kirjoittamisen aikaan v22/24).

### Perusasennus

Asenna Material UI osaksi Node-projektia suorittamalla komento:

```bash
npm install @mui/material@^7.0.0 @emotion/react @emotion/styled
```

Material UI on riippuvainen react ja react-dom Node-paketeista. Nämä ovat oletuksena asennettu osana Vite-kehitystyökalujen React/TypeScript-kehitysympäristöä.

### Roboto-fontin asentaminen

Material UI käyttää oletuksena Roboto-fonttia. Roboto-fontin voi asentaa suoraan osaksi projektin riippuvuuksia suorittamalla komennon:

```bash
npm install @fontsource/roboto
```

Asennuksen jälkeen fontit otetaan käyttöön lisäämällä niiden importit React-sovelluksen aloituspisteeseen (`main.tsx`):

```tsx
import '@fontsource/roboto/300.css';
import '@fontsource/roboto/400.css';
import '@fontsource/roboto/500.css';
import '@fontsource/roboto/700.css';
```

### Material Icons -asennus

Jos käytät React-sovelluksessa Material Icons -kuvakkeita, asenna ne suorittamalla komento:

```bash
npm install @mui/icons-material
```