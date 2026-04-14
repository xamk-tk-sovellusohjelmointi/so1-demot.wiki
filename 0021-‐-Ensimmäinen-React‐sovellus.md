# Ensimmäisen React-sovelluksen rakentaminen

> [!IMPORTANT]
> Seuraava ohjeistus edellyttää, että olet asentanut Vite:n React/TypeScript-kehitysympäristön

## Alkusiivoukset

Ensimmäistä kertaa ohjelmoidessa voi helpottaa kokonaisuuden hahmottamista siten, että siivoaa tarpeettomat Vite:n asentamat tiedostot pois React-sovelluksen pohjasta. Alkusiivoukset voi myös halutessaan jättää tekemättä ja siirtyä suoraan seuraavaan vaiheeseen.

Ennen:
```
app/
| node_modules/
| public/
  | favicon.svg
  | icons.svg
| src/
  | assets/
    | hero.png
    | react.svg
    | vite.svg
  | App.css
  | App.tsx
  | index.css
  | main.tsx
| .gitignore
| eslint.config.js
| index.html
| package-lock.json
| package.json
| README.md
| tsconfig.app.json
| tsconfig.json
| tsconfig.node.json
| vite.config.json
```

Jälkeen:
```
app/
| node_modules/
| public/
| src/
  | App.tsx
  | main.tsx
| .gitignore
| eslint.config.js
| index.html
| package-lock.json
| package.json
| tsconfig.app.json
| tsconfig.json
| tsconfig.node.json
| vite.config.json
```