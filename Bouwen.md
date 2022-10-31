Volgens de taakverdeling hadden we besloten dat ik voornamelijk aan de CSS ga werken en dat heb ik ook gedaan. 

## Responsive Design
Ik heb de header gestyled en voornamelijk gewerkt aan de website responsive maken met behulp van media queries en breakpoints.  Op het begin was het wel even inkomen omdat ik op mijn vorige opleiding nog nooit met responsive design had gewerkt, maar na de lessen en wat zelfstudie is het me alsnog gelukt. Tijdens het coderen met de live preview ernaast, begreep ik niet waarom er niets veranderde toen ik bezig was met de media query. Ik kon de aanpassingen wel zien via de mobile view developer tool van Chrome dus dat maakte het verwarrend voor mij. Maar daarna kwam ik erachter dat ik de verkeerde media query had gebruikt aangezien dit alleen te zien was op een device, namelijk <BR> ```@media only screen and (min-device-width: 320px) and (max-device-width: 480px)```. 

Toen ik het veranderde naar <BR>
```@media only screen and (max-width: 600px)``` <BR> kon ik wel gelijk de aanpassingen zien in Visual Studio Code.

### Vertical scroll snap
Daarnaast was ik een tijdje bezig geweest met het verticaal krijgen van de horizontale scroll snap. Dat is gelukt met onderstaande code:
```CSS
.x.mandatory-scroll-snapping {
  scroll-snap-type: y mandatory;
  overflow-y: scroll;
  overflow-x: hidden; /*Horizontale scroll verwijderen*/
}
```
```CSS
.container {
  overflow-y: auto;
  overscroll-behavior-y: contain;
  scroll-snap-type: y mandatory;
  margin-top: -0.01em;
  display: grid;
}
```

Met ```display: grid;``` heb ik onder andere een verticale layout gecreeërd. En met ```scroll-snap-type: y mandatory``` en ```overscroll-behavior-y: contain``` heb ik de snap effect gemaakt bij een verticale scroll.

<BR> 

Verder heb ik ook een simpele hover effect over de afbeeldingen toegevoegd, zodat het duidelijker wordt voor de gebruiker dat erop geklikt kan worden.
```
img:hover {
  opacity: 0.85;
}```