# Tailwind CSS ohjeistus käyttöönottoon.

_(Huom. monet asiat voivat olla väärässä, ja sillä viime koodaamisesta on paljon aikaa, monet vanhat asiat mitkä tiesin on nyt vanhentuneita. Ohjeet tehty nykyisellä ymmärryksellä ja internetin/AI:n tiedoilla.)_


## Vaihe 1:

Luodaan uusi React projekti Viten avulla. Aukinaisessa koodi projektissa terminaaliin syötetään seuraava koodi:

`npm create vite@latest my-project -- --template react`

## Vaihe 2:

Siirrymme projektin kansioon ja asennamme sinne tarvittavat riippuvuudet seuraavilla koodeilla:

`cd my-project
npm install`

## Vaihe 3:

Seuraavaksi asennamme itse Tailwindin ja sen Vite-lisäosan.

`npm install tailwindcss @tailwindcss/vite`

## Vaihe 4:

Seuraavaksi avaamme projektistamme tiedoston "vite.config.js". Siellä muokkaamme olemassa olevaa koodia niin, että siellä lukee nyt:

`import { defineConfig } from 'vite'`
`import react from '@vitejs/plugin-react'`
`import tailwindcss from '@tailwindcss/vite'`
``
`export default defineConfig({`
`plugins: [`
`react(),`
`tailwindcss(),`
`],`
`})`

## Vaihe 5: 

Avaamme seuraavaksi "src" kansiosta tiedoston "index.css" ja lisäämme sen koodin importtien luokse seuraavan importin:

`@import "tailwindcss";`

## Vaihe 6:

Avaamme terminaalin ja käynnistämme siellä palvelimen syöttämällä komennon:

`npm run dev`

## Vaihe 7:

Nyt localhost sivun kautta pitäisi löytää toimiva sivusto, jolla näkyy kaikki elementit mitä on laittanut "src" kansion "App.jsx" tiedostoon.

Halutessaan voi testata toimivuutta sammuttamalla palvelimen painamalla terminaalissa "ctrl ja C" ja muokkaamalla "App.jsx" tiedoston "App" funktion näyttämään seuraavalta:

`function App() {`
`return (`
`<div className="min-h-screen bg-gray-900 flex items-center justify-center">`
`<h1 className="text-4xl font-bold text-blue-400">`
`Tailwind toimii!`
`</h1>`
`</div>`
`)`
`}`

Muokkaa koodi ja käynnistää palvelin uudestaan (katso vaihe 6). Avaa localhost ja nää miten sivun tulisi sanoa suurella sinisellä tekstillä "Tailwind toimii!"