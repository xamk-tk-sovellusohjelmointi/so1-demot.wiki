# Material UI -komponenttien käytön yleisohje

Tämä on yleisohje kaikkien Material UI -komponenttien käyttöön React-sovelluksissa. Huomioi, että jokaisella komponentilla on omat käyttöohjeensa, eivätkä kaikki komponentit toimi samalla tavalla. Löydät kaikki Material UI -komponentit [täältä](https://v7.mui.com/material-ui/all-components/).

## Pika-aloitus

Kun olet asentanut Material UI -kirjaston React-projektiin, voit ottaa minkä tahansa kirjastosta löytyvän komponentin käyttöön seuraamalla TypeScript/ESM -tuontikäytäntöä:

```tsx
import Button from '@mui/material/Button';

export default function ButtonUsage() {
  return <Button variant="contained">Hello world</Button>;
}
```

## Globaalit asetukset

Material UI -komponentit on suunniteltu toimimaan sellaisenaan missä tahansa React-sovelluksessa. Seuraavat osiot käyvät lyhyesti läpi valinnaiset lisäasetukset, jotka MUI-kirjastoa käyttävissä sovelluksissa tulisi olla.

### Responsiivinen meta-tunniste

Material UI on suunniteltu ensisijaisesti mobiililaitteille, josta käyttöliittymä skaalataan muille laitteille CSS-asetuksilla. Oheinen, React-sovelluksen sisääntulopisteen (index.html) meta-tunniste, on hyvä sisällyttää selaimella käytettäviin verkkosovelluksiin näkymän oikeanlaisen skaalautumisen ja responsiivisuuden varmistamiseksi. Tämä on oletuksena asetettu Vite-React-projekteissa, eli asetusta ei tarvitse lisätä itse:

```html
<meta name="viewport" content="initial-scale=1, width=device-width" />
```

### CssBaseline

[CssBaseline](https://v7.mui.com/material-ui/react-css-baseline/)-komponentin tarkoituksena on nollata selaimien mahdolliset oletustyylit, joiden avulla MUI-kirjastoa käyttävän React-sovelluksen lähtöpiste on yhdenmukainen kaikilla alustoilla. Tämä on hyvä ottaa käyttöön jokaisessa React-sovelluksessa, eikä sitä tarjota oletuksena käyttöön:

```tsx
import * as React from 'react';
import CssBaseline from '@mui/material/CssBaseline';

export default function MyApp() {
  return (
    <React.Fragment>
      <CssBaseline />
      {/* The rest of your application */}
    </React.Fragment>
  );
}
```

### Roboto-oletusfontti

Material UI käyttää oletuksena Roboto-fonttia kaikissa käyttöliittymäkomponenteissa. Tämä asennetaan osana MUI-kirjaston käyttöönoton ohjeita.