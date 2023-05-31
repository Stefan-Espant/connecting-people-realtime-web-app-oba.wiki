## Analyseren

Aan het begin van het project starten we met ideegeneratie om zoveel mogelijk ideeën te verzinnen voor een realtime applicatie voor de oba site. Daarvoor maakten wij (Arexan, Jalal en ik) eerst een morfologische kaart op waarop we op een visuele manier de noodzakelijke productfunctionaliteit vast te leggen en combinaties te verkennen.

![Schermafbeelding 2023-05-29 om 17 40 40](https://github.com/Stefan-Espant/connecting-people-realtime-web-app-oba/assets/89298385/93928e13-11aa-4c3f-a81d-8eb9c4c547fc)

## Ontwerpen

Voor het ontwerpen heb ik schetsen gemaakt


## Bouwen

Voor het bouwen heb ik gebruik gemaakt van `node`, `express`, `css`, `javascript` en `socket.io`.
Ook heb ik in dit project een UI-stack gebouwd waarmee er informatie met de gebruiker word gedeeld over de status van de webapp.
De UI-stack bestaat uit:
* Loading state
* Empty state
* Error state
* Partial state
* Ideal state

## UI-stack

### Loading state
De pagina begint met de loading state waarmee de pagina word voorbereid. De animatie van de loading state heb ik van LottieFiles, een platform met animaties in een .lottie formaat dat is afgeleid van JSON waardoor animaties vele malen kleiner zijn dan bijvoorbeeld .gif bestanden. 

<img width="1535" alt="Schermafbeelding 2023-05-31 om 14 22 38" src="https://github.com/Stefan-Espant/connecting-people-realtime-web-app-oba/assets/89298385/e49e5129-3e5e-40ec-8997-86f5ef61291b">


### Empty state 
De empty state is bijna vergelijkbaar met de ideal state. Het enige wat verschilt is dat deze state ook een LottieFiles animatie heeft waarbij de gebruiker een impuls krijgt om iets te tekenen.

<img width="1535" alt="Schermafbeelding 2023-05-31 om 14 22 41" src="https://github.com/Stefan-Espant/connecting-people-realtime-web-app-oba/assets/89298385/c9664734-05b7-4997-8fb5-faebf7d7e35e">

## Error state
Bij de error state heb ik een aparte 404.ejs pagina opgebouwd zodat wanneer de gebruiker een pagina bezoekt die niet bestaat deze als vangnet word ingeladen.

In node heb ik hiervoor de volgende code geschreven:

```js
// Maakt een route naar de 404 pagina
app.get("*", (request, response) => {
  response.status(404).render("404");
})
```

Dit is het resultaat ervan:

<img width="1535" alt="Schermafbeelding 2023-05-31 om 14 22 51" src="https://github.com/Stefan-Espant/connecting-people-realtime-web-app-oba/assets/89298385/af1c2789-7c27-4ec7-9520-6eaa73762cc1">

### Partial state / Ideal state

De gecombineerde partial en ideal state werkt de functie om te tekenen en is het ook mogelijk om de input van anderen te weergeven.

<img width="1535" alt="Schermafbeelding 2023-05-31 om 14 22 46" src="https://github.com/Stefan-Espant/connecting-people-realtime-web-app-oba/assets/89298385/5b29d6f3-8a7b-47af-b52e-f0528be4a657">

### Node
In node heb ik de draw pagina gedefineerd en 

## Integreren

Voor het integreren heeft Jalal het mogelijk gemaakt om door middel van adaptable de site te uploaden. Zelf had ik geprobeerd met render de site te "renderen", alleen zonder resultaat omdat de data uit de API niet gedefineerd werd. 

## Testen

Voor het testen maakte ik gebruik van Google Pagespeed Insights. Ik wilde de prestatie diagnostiseren hoe snel de pagina geladen werd omdat er veel `javascript` in de pagina verwerkt zit. Toch scoorde de pagina op prestaties een 93.



[Ga naar test resultaten](https://pagespeed.web.dev/analysis/https-oba-realtime-web-app-adaptable-app-draw/1nz7z7h8a9?form_factor=desktop)



