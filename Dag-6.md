## Dag 6 (15-11)

Vandaag ben ik begonnen met het toevoegen van een legenda aan mijn kaart. Hiervoor moest ik voor het eerst aan de slag met het aanmaken van een x-as en het positioneren van elementen langs deze x-as. Dit was dus best een opgave.

### Maken legenda

Voor het tekenen van de legenda heb ik de functie `drawMapLegend()` geschreven. Deze functie maakt de legenda aan en voegt hem toe aan een SVG element in mijn ` index.html`. Ik begin in de functie eerst met het declareren van de minimale en maximale waardes van de percentages. Deze zijn voor mijn visualisatie 40 en 60. Hierna declareer ik de `padding`die nodig is om de x-as van de legenda goed weer te geven in het svg element. Hierna declareer ik de `tick`waarde. Deze waarde geeft weer hoeveel “ticks” er op de x-as aanwezig moeten zijn. In mijn geval waren dat er vijf, namelijk 40, 45, 50, 55 en 60. Ik wilde de kleuren in de legenda weergeven met vier vakken. Hiervoor had ik vier waardes nodig om deze kleuren aan te maken met de`color()` functie die ik eerder had gemaakt. Dit zijn dus de color Values geworden.

Met deze informatie maak ik een scale aan voor de x-as. Deze scale gebruik ik vervolgens om een nieuwe groep aan de `overweightMapLegend` SVG toe te voegen. In deze groep wordt de x-as geplaatst. Omdat het gaat over een x-as moest ik gebruik maken van de `axisBottom()` functie.

```javascript
// Function to draw the legend for the map.
function drawMapLegend() {
  const min = 40;
  const max = 60;
  const padding = 16;
  const tick = 5;
  const colorValues = [42.5, 47.5, 52.5, 57.5];

  const x = d3 // Create the scale for the legend.
    .scaleLinear()
    .domain([min, max])
    .range([0, legendWidth - padding * 2]);

  overweightMapLegend
    .append("g")
    .attr("transform", `translate(${padding}, ${padding})`)
    .call(
      d3
        .axisBottom(x)
        .tickFormat((d) => `${d}%`) // Add a percentage to the ticks.
        .ticks(tick)
    ); // Devide the legend in four sections.

  overweightMapLegend // Add the colored rectangles to the legend based on the color values.
    .append("g")
    .selectAll("rect")
    .data(colorValues)
    .enter()
    .append("rect")
    .attr("width", (legendWidth - 2 * padding) / (tick - 1) + 1)
    .attr("height", padding)
    .attr(
      "transform",
      (d, i) =>
        `translate(${
          ((legendWidth - 2 * padding) / (tick - 1)) * i + padding
        }, 0)`
    )
    .style("fill", (d) => color(d));
}
```

Na het maken en toevoegen van de x-as moesten de rechthoeken nog aan de legenda toegevoegd worden. Hiervoor maak ik per waarde in de colorValues array een rechthoek aan met zijn bijpassende kleur. De breedte van deze rechthoeken bereken ik door de breedte van de legenda min twee maal de padding te delen door vier. Deze breedte gebruik ik ook voor het correct positioneren van de legenda. Dit leidt uiteindelijk allemaal tot de legenda die staat in de onderstaande foto.

![kaart](./images/kaart.png)

Bekijk [hier](https://github.com/Steinberg99/frontend-data/wiki/Dag-7) wat ik de volgende dag heb gedaan.
