# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

<<<<<<< HEAD
Siirrymme projektin kansioon ja asennamme sinne tarvittavat riippuvuudet seuraavilla koodeilla:

`cd my-project
npm install`

## Vaihe 3:

Seuraavaksi asennamme itse Tailwindin ja sen Vite-lisäosan.

`npm install tailwindcss @tailwindcss/vite`

## Vaihe 4:

Seuraavaksi avaamme projektistamme tiedoston "vite.config.js". Siellä muokkaamme olemassa olevaa koodia niin, että siellä lukee nyt:

`import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
plugins: [
react(),
tailwindcss(),
],
})`

## Vaihe 5: 

Avaamme seuraavaksi "src" kansiosta tiedoston "index.css" ja lisäämme sen koodin importtien luokse seuraavan importin:

`@import "tailwindcss";`

## Vaihe 6:

Avaamme terminaalin ja käynnistämme siellä palvelimen syöttämällä komennon:

`npm run dev`

## Vaihe 7:

Nyt localhost sivun kautta pitäisi löytää toimiva sivusto, jolla näkyy kaikki elementit mitä on laittanut "src" kansion "App.jsx" tiedostoon.

Halutessaan voi testata toimivuutta sammuttamalla palvelimen painamalla terminaalissa "ctrl ja C" ja muokkaamalla "App.jsx" tiedoston "App" funktion näyttämään seuraavalta:

`function App() {
return (
<div className="min-h-screen bg-gray-900 flex items-center justify-center">
<h1 className="text-4xl font-bold text-blue-400">
Tailwind toimii!
</h1>
</div>
)
}`

Muokkaa koodi ja käynnistää palvelin uudestaan (katso vaihe 6). Avaa localhost ja nää miten sivun tulisi sanoa suurella sinisellä tekstillä "Tailwind toimii!"
