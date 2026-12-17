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

# Kysymykset

## Mitä pitää huomioida?

Tailwindiä käyttäessä on hyvä huomioida, että yksittäiselle elementille voi kerääntyä paljon tyylimäärityksiä. Tämä voi ajoittain tehdä koodista vaikeaa lukea nopealla silmäyksellä.

Luokkien kirjoitusasujen kanssa tulee olla myös tarkkana, koska virheelliset määritykset eivät toimi. Lisäksi toistuvia tyylejä kannattaa käyttää uudelleen esimerkiksi React-komponenttien avulla, jotta samaa koodia ei tarvitse kirjoittaa useaan kertaan.

## Mihin tailwind on hyvä ja miksi se on verrattuna muihin frameworkkeihin niin suosittu?

Tailwind soveltuu erityisesti verkkosivujen frontendin rakentamiseen. Se on suotittu siksi, koska se on nopea ja joustava työskennellä. Elementtien ulkoasua voidaan helposti muokata ilman CSS-tyylien jatkuvaa korjausta ja muokkausta.

Tyyliluokat auttavat myös pitämään sivuston ulkonäyn yhtenäisen näköisenä, sillä elementit voivat jakaa toistensa toistuvia piirteitä.

## Miten tailwind toimii?

Tailwind toimii etsimällä projektin kooditiedostoista käytettyjä tyyliluokkia ja luomalla niiden perusteella tarvittavat CSS-tyylit.

Luokat kirjoitetaan suoraan HTML-elementtien tai React-komponenttien yhteyteen className-määrityksillä. Tailwind muuntaa nämä määritykset selaimen ymmärtämäksi CSS-koodiksi, jolloin erillisiä tyylitiedostoja ei tarvitse kirjoittaa jokaiselle elementille.

## Tailwindin perusperiaatteet ja muutama koodiesimerkki mitä testata?

Tailwindin perusperiaate on rakentaa verkkosivujen ulkoasu yhdistelemällä valmiita tyyliluokkia. Luokilla voidaan määrittää esimerkiksi värejä, tekstin kokoa, elementtien välejä ja asettelua. Luokkia voidaan myös yhdistää, jolloin samalla elementillä voi olla useita tyylimäärityksiä.

Tässä muutama esimerkki miten koodilla voidaan muokata elementtejä:

Tällä koodilla muutetaan teksti suurikokoiseksi, lihavoituneeksi ja siniseksi:
`<h1 className="text-3xl font-bold text-blue-600">`

`  Tailwind toimii!`

`</h1>`

Tällä koodilla voidaan muokata elementin taustaväri harmaaksi ja pyöristämään sen kulmat:

`<div className="bg-gray-200 rounded-lg">`

`  Esimerkkiteksti`

`</div>`

Flex toiminnolla voidaan määrittää elementtien asettelua ruudulla. Tässä koodissa nähdään miten muut elementit sijoittuvat tämän painikkeen ympärille pysty- ja vaakasuunnassa:

`<div className="flex items-center justify-center">`

`  <button className="bg-blue-600 text-white p-4">`

`    Paina tästä`

`  </button>`

`</div>`

## Mitä helpottavia lisäosia vscodeen?

En itse käytä vscodea, vaan käytän edelleen JetBrains WebStormia. Siinä on käsittääkseni jo valmiiksirakennettu tuki Tailwindin käyttämiseen. Mutta tutkielmieni mukaan seuraavista lisäosista voisi olla hyötyä vscoden käyttäjille:

_Tailwind CSS IntelliSense_

IntelliSense auttaa käyttäjiä muun muassa tarjoamalla automaattisesti sopivia luokkia, automaatti täyttää yleisiä koodeja ja huomauttamalla virheistä koodia kirjoittaessa.

_Prettier_

Muotoilee koodia yhtenäiseen muotoon, missä sitä on helpompi lukea. Esimerkiksi rivittämällä pitkät koodipätkät niin ett ne näkyvät helpommin ruudulla.

_ESLint_

ESLint muistuttaa IntelliSenseä toiminnoillaan, sillä sen tehtävä on huomauttaa koodivirheistä ja ylläpitää koodin laatua.