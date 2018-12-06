# Grunnlegende oppsett for widget

Det er hundrevis av måter å gjøre dette på, alle med fordeler og ulemper. Jeg tenker vi bør gjøre det enkelt og brukervenlig uten noen innsats i å lage gui for en embed script generator, og da er kanskje det følgende en god ide.

Et sted på siden (fortrinsvis sist i `<body>`) må følgend script inkluderes
```html
<script src="//udir.ivarne.com/udir_sammenlign_widget.js" async></script>
```

For å markere hvor, og hvilke widgets som skal tegnes foreslår jeg et `<div>` element med `data-` attributter eg:
```html
<div
      class="sammenligning-widget"
      data-widget-name="sektor"
      data-uno-id="y_sykepleier"
      data-config="{sektor: 'K', kjønn: 'KM'}"
      lang="nb"
    ></div>
```

