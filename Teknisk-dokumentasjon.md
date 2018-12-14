Vi har brukt et forholdsvis standard oppsett med [create-react-app](https://github.com/facebook/create-react-app) versjon 2 med typescript støtte

## Create React app:
* Typescript
* CSS modules med SCSS (for å sørge for at alle css klassenavn blir unike og ikke kræsjer med eventuelle klassenavn når det inkluderes som en widget)
* SVG ikoner fra FontAwesome importert som react komponenter (svgr, import{ReactComponent as Icon} from './Icon.svg')
* react-app-polyfill for å støtte IE 11 (kan fjernes når det ikke er interresant lenger)

## Ekstra biblioteker fra npm
* react-router-dom v4
* react-modal
* d3
* react-plotly

## Visualiseringer/grafer
Vi har valgt ulike teknologier til ulike visualiseringer. De enkleste har vi laget i ren html og css, de som enkelt tegnes ut på et koordinatsystem har vi generert svg i react, mens de mer avanserte har blitt laget i 3. parts løsninger som d3 og plotly.

## Widgets
Create react app oppsettet har ikke noe standard widget funksjonalitet, og gjør det knotete å lage en egen bundle for widget bruk. Siden mesteparten av koden som bundles fra dette prosjektet er plotly/d3 (som stort sett trengs i widget) er det en minimal besparelse å ha sparate bundler for widgets og hovedsiden, så har vi valgt å ikke kjøre eject, men heller scripte oss rundt et standard oppsett.

Løsningen vi valgte å gå for er scriptet `/src/scripts/widget_generator.js` som leser `/build/asset_manifest.json` og genererer `/build/udir_sammenlign_widget.js`. Når `udir_sammenlign_widget.js` blir inkludert på en tredjepart side, vil den legge til script tags på body, og style sheet tags på head slik at all koden for widget blir lastet og kjørt.

PS: på grunn av [create-react-app#5513](https://github.com/facebook/create-react-app/issues/5513) laster `udir_sammenlign_widget.js` foreløpig alle script filene, også de som vi lazy loader på sammenligningsiden (eg plotly.js). Antakelig har ikke det all verden å bety, siden dette uansett vil trengs, og vil laste etter hovedinnholdet på siden widgeten er inkludert på.

## Viktige filer/mapper
* `/index.tsx` - entry point for webpack. Her rendrer react `<App/>` på `<div id="udir_sammenligning_root_8rBHo7hGy"/>` og `<Widget/>` på <div class="widget".../>
* `/App.tsx` - entry point for applikasjonen. Her konfigureres routing og vi initialiser `appContext`, `lang`
* `/Widget.tsx` - entry point hvordan applikasjonen skal rendres når den inkluderes som en widget.
* `/src/components/comparisonsConfig/` Konfigurering og oppsett av de enkle widgetene for `Utdanning.tsx` og `Yrke.tsx` 
* `/src/components/visualizations/` Komponenter som brukes for å bygge opp visualiseringene.

### Oversettelse
Selve oversettelsene er basert på at bokmål (`nb`) ligg lagret i koden og hvis språket endres til nynorsk (`nb`) hentes oversettelsene fra `/src/translations/nn.json`. Oversettelsesfila kan oppdateres med nye bokmålssettninger med å kjøre `npm run translate`. I enkelte tilfeller er det tall og lignende i settningene der vi bruker erstattningssettninger, typisk på formatet `%max_compare%`. Disse bitene av settningene må ikke oversettes.

Siden alle api requests må sendes på nytt når språket endres, lagrer vi språk i en global variabel som er gjemt i `/src/components/app/Translate.tsx` og kun brukes i den fila som eksporterer funksjonalitet som brukes ellers. Eksportene er:
* `getLang()/setLang()` som brukes i `LanguagePicker` for at brukeren skal kunne se og endre språk.
* `<Translate nb="Du har %number% valgte utdanninger" replacements={{"%number%": 6}}/>` Som brukes alle steder der en tekst som bør oversettes (eventuelt med erstattninger)
* `TranslateString("Du har %number% valgte utdanninger", {"%number%": 6})`, for de få stedene der man trenger en funksjon og ikke en komponent (eg, `aria-` properties)
* `TranslateRoot` komponent som sørger for at hele siden rendres på nytt (med alle `componentDidMount` og `fetch` kall når språket endres)

### Beta server konfigurasjon
Etter ønske fra udir ble bakend url gjordt konfigurerbar ved å sette `window.sammenlignBackendURL` før hovedkoden laster. I bygg steget blir det også generert en `build/config.js` fil som blir inkludert både i index.html og widget.js, slik at `window.sammenlignBackendURL` lett kan konfigureres på en server uten å endre koden og kjøre `npm run build`

