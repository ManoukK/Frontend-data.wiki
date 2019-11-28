## basis bar chart maken
Als eerste wilde ik een basis bar chart maken in D3. Dat heb ik met behulp van dit filmpje gedaan: https://www.youtube.com/watch?v=NlBt-7PuaLk&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=7 Zo ziet het resultaat eruit en de code die erachter zit. Dit is nog wel met een csv van het voorbeeld van curran. 

![Schermafbeelding 2019-11-22 om 14 01 31](https://user-images.githubusercontent.com/45541885/69430245-6b216580-0d35-11ea-8f9b-a6eb6b7c2a39.png)

Dit is de code die erbij hoort. Ik heb het even in losse blokjes op gedeeld en schrijf erbij wat het doet. 
```javascript
//Basis code van https://www.youtube.com/watch?v=NlBt-7PuaLk&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=7
//Ik heb meegeschreven en uiteindelijk met hulp van andere code de assen omgedraait

// g staat voor group

import { select,
csv,
scaleLinear,
max,
scaleBand,
axisLeft,
axisBottom,
} from 'd3';
```
Dit is een lijstje met alle dingen die je gebruikt in je code, die je dus wilt importeren van d3. Door dat hierin te zetten weet d3 wat jij nodig hebt en import hij dit voor jou. 

```javascript
const svg = select('svg');
const width = +svg.attr('width');
const height = +svg.attr('height');
```
Hier stel ik de hoogte en de breedte vast voor de svg. In html heb ik aan de width en height waardes mee gegeven alleen javascript ziet dat nog als strings. Door de + te gebruiken zet je zo de strings om naar nummers zodat javascript nu de juiste hoogte en breedte mee kan geven. 

```javascript
const render = data => {
const xValue = d => d.population;
const yValue = d => d.country;
const margin = {top: 100, right: 100, bottom: 150, left: 100};
const innerWidth = width - margin.left - margin.right;
const innerHeight = height - margin.top - margin.bottom;
```
Dit is de function waarin gewerkt word. Hierin word de y en x waardes meegegeven. De margin word ook meegegeven, dit zijn de randen van de svg. Vervolgens word ook de binnenste hoogtes en breedtes aangepast. Dit zorgt ervoor dat de grafiek op zijn plek blijft staan, mooi in het midden van de svg. 

```javascript
const xScale = scaleLinear()
.domain([0, max(data, xValue)])
.range([0, innerWidth]);
```
Hier word de domain en range voor de x-as ingesteld. Voor de x-as moet je scaleLinear meegeven. Zoals de naam het al zegt is dit voor lineaire assen. Wil je de asses "flippen" dan moet de y-as bij scaleLinear. De domain gaat van 0 tot de maximale value uit de xValue. Vervolgens schrijf je de range. Deze begint op 0, 0 kan je ook vervangen voor iets anders, het is de waarde waar jouw grafiek op moet beginnen. De innerWidth is de lengte tot hoelang de code in pixels door moet lopen. Dit kan je zelf ook instellen door een andere waarde mee te geven. 

```javascript
//spacing maken met dezelfde tussensprongen
const yScale = scaleBand()
.domain(data.map(yValue))
.range([0, innerHeight])
.padding(0.1);
```
Vervolgens gebeurd hier hetzelfde als bij de x-as. Het verschil is dat er nu een scaleBand word gebruikt. scaleBand zorgt ervoor ervoor dat er banden komen in de grafiek. De banden zijn de bars, het zijn eigenlijk een soort BANDsporen. Vervolgens stel ik de domain met de yValue. Daar loopt javascript doorheen en krijgt een nieuwe array terug met waardes in dit geval landen. Voor elk land maakt javascript dus een nieuwe band/bar aan en is de range 0 tot de inner hoogte van de svg. De padding zorgt ervoor dat de bars niet tegen elkaar aanstaan. 

```javascript
const g = svg.append('g')
.attr('transform', translate(${margin.left},${margin.top}));
```
Dit stukje code zorgt ervoor dat de linker en top margin voor de svg worden ingesteld. De door transform, transformeert de svg naar de margin left en top die we eerder in de code hebben vastgesteld.  

```javascript
g.append('g').call(axisLeft(yScale));
g.append('g').call(axisBottom(xScale))
.attr('transform', translate(${0},${innerHeight}));
```
Hier worden de assen geroepen en zeg je tegen d3 dat het links en onder moet staan. Op deze manier komen de labels naast de assen links en beneden te staan. Het probleem bij de axisBottom is dat het niet automatisch herkend dat je het onder in je grafiek wilt hebben. Hier heb je die laatste regel code voor nodig. Hier zeg je dat de as op 0 moet staan van de inner hoogte. Dit zorgt ervoor dat je as onder komt te staan. 

```javascript
g.selectAll('rect').data(data)
.enter().append('rect')
	.attr('y', d => yScale(yValue(d)))
	.attr('width', d => xScale(xValue(d)))
	.attr('height', yScale.bandwidth());
};
```
Binnen de groep (de groep is g) worden nu alle rectangles geselecteerd. Op dit moment zijn er nog geen rect's binnen de svg maar die worden dankzij enter en append aangemaakt. De data die gebruikt word is data. Vervolgens geef je aan dat de y-as de waarde uit de yValue moet gebruiken. D word hier returnt en gebruikt als y-as. Met de width doe je hetzelfde en dan moet je voor de height ook nog instellen dat javascript de bandwidth moet gebruiken. 

```javascript
csv('data.csv').then(data => {
data.forEach(d => {
d.population = +d.population;
});
render(data);
});
```
In dit stukje code laad je de csv in en loop je er door heen om van de populatie getallen nummers te maken. Dan roep je de render function aan en geef je de data die je uit de csv krijgt erin. 

Wat ik lelijk vond aan deze code was dat je aan de linker kant alle landen had en aan de onderkant alle nummers. Ik had liever dat dit anders om was. Dat is mij gelukt door de code om te draaien (y en x assen omdraaien). Ik heb even in een foto gezet welke code ik heb aangepast en wat ik aan heb gepast. Zo kan je het makkelijker vergelijken. 

##### Oude, eerste code
![Schermafbeelding 2019-11-22 om 14 26 42](https://user-images.githubusercontent.com/45541885/69430452-f13dac00-0d35-11ea-8cd5-79b9d96beda0.png)

##### Nieuwe code 
![Schermafbeelding 2019-11-22 om 14 26 53](https://user-images.githubusercontent.com/45541885/69430493-04e91280-0d36-11ea-90c8-6f1adbf85286.png)

Nu ziet mijn bar chart er zo uit. Het was nog best ingewikkeld om alles om te draaien maar ik heb elke keer getest en geprobeerd tot ik echt begreep hoe het werkte en toen lukte het.

![Schermafbeelding 2019-11-22 om 14 41 35](https://user-images.githubusercontent.com/45541885/69430574-36fa7480-0d36-11ea-8678-654488143921.png)

## Labels toegevoegd
Daarna heb ik het volgende filmpje gekeken van Curran: https://www.youtube.com/watch?v=c3MCROTNN8g&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=9
Hier heb ik tekst onder de assen toegevoegd.

![Schermafbeelding 2019-11-22 om 14 45 56](https://user-images.githubusercontent.com/45541885/69430868-d0c22180-0d36-11ea-82c3-436de7503e09.png)

Het label van de x as heb ik met deze code geschreven:
```javascript
.append('text') 
  //tekst onder de as plaatsen
  .attr('y', 35)
  //bottom tekst in het midden zetten
  .attr('x', innerWidth / 2)
    .attr('fill', 'black')
  .text('Categoriën')
```
Door append te gebruiken heb ik een tekst "veld" aangemaakt. De positie daarvan heb ik aangegeven met de y en de x as. y had ik zelf bepaald door te testen wat ik mooi vond. En x staat in het midden doordat ik innerwidth door 2 deel en die waarde is dus het midden. Daarna heb ik het een zwarte kleur gegeven door de fill aan te passen. De fill komt van svg. Daar heeft alles een fill en een stroke. Hier word er gebruik gemaakt van .attr maar je kan ook .style gebruiken. Dit is ook netter. Als laatst zet ik er nog in wat ik in de text wilt hebben. 

En het label van de y as op deze manier. Ik wilde de y as 90 graden laten draaien zodat het er beter bij past. Dat is mij gelukt met de transform en dan de tekst te rotaten met 90 graden. 
```javascript
.append('text')
   .attr('x', -120)
  .attr('y', -60)
  .attr('fill', 'black')
  .text('Aantal objecten')
  .attr('transform', `rotate(-90)`);
```
deze code komt erg overeen met de code hierboven alleen werk ik nu met de min omdat de 0 punt de y-as lijn is. En ik wil het aan de linkerkant hebben waardoor ik in de min moet werken. Wat anders is hier, is de laatste regel code waarin ik de text roteer. Door transform te gebruiken weet d3 dat het iets moet transformeren. Door rotate weet d3 dat het iets moet roteren. De waarde daarbinnen kan je zelf bepalen. Ik heb gekozen voor -90 zodat je de tekst van onder naar boven leest. 

Dit is hoe mijn code aan het einde van de dag er in het geheel eruit ziet: 
```javascript
//Basis code van https://www.youtube.com/watch?v=NlBt-7PuaLk&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=7
//Ik heb meegeschreven en uiteindelijk met hulp van andere code de assen omgedraait

// g staat voor group

import { select, 
    csv, 
    scaleLinear, 
    max, 
    scaleBand,
    axisLeft,
    axisBottom
   } from 'd3';


const svg = select('svg');

// + zet stings om in nummers
const width = +svg.attr('width');
const height = +svg.attr('height');

//basis regels voor de bar chart
const render = data => {
const yValue = d => d.population;
const xValue = d => d.country;
const margin = {top: 50, right: 50, bottom: 150, left: 100};
const innerWidth = width - margin.left - margin.right;
const innerHeight = height - margin.top - margin.bottom;

//ticks maken met dezelfde tussensprongen
const yScale = scaleLinear()
  .domain([0, max(data, yValue)])
  .range([innerHeight, 0]);

//per land een bar maken
const xScale = scaleBand()
  .domain(data.map(xValue))
  .range([0, innerWidth])
	.padding(0.2);


//betere margin maken
const g = svg.append('g')
  .attr('transform', `translate(${margin.left},${margin.top})`);

  
const xAxisGroup = g.append('g')
  .call(axisBottom(xScale))
  //X as onder zetten ipv boven
  .attr('transform', `translate(0,${innerHeight})`)
	.append('text') 
  	//tekst onder de as plaatsen
  	.attr('y', 35)
  	//bottom tekst in het midden zetten
  	.attr('x', innerWidth / 2)
 	 	.attr('fill', 'black')
  	.text('Categoriën')

//alle lijnen onder de ticklanden weghalen
//via: https://www.youtube.com/watch?v=c3MCROTNN8g&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=9
g.call(axisBottom(xScale))
  .selectAll('.tick line')
  	.remove();

const yAxisGroup = g.append('g')
  .call(axisLeft(yScale))
	.append('text')
 		.attr('x', -120)
  	.attr('y', -60)
		.attr('fill', 'black')
  	.text('Aantal objecten')
		.attr('transform', `rotate(-90)`);

//rechthoeken maken
g.selectAll('rect').data(data)
  .enter().append('rect')
      .attr('x', d => xScale(xValue(d)))
      .attr('width', d => xScale.bandwidth())
  		//deze onderste twee regels code van: 
  		//https://codepen.io/bclinkinbeard/pen/aqOLNq?editors=1010 
  		//Dit 'invert' de bars omdat 0 eigenlijk boven is. 
      .attr('y', d => yScale(yValue(d)))
  		.attr('height', d => innerHeight - yScale(yValue(d)));
};

//csv data inladen en omzetten
csv('data.csv').then(data => {
data.forEach(d => {
 d.population = +d.population;
});
render(data);
});

```

## Query in javascript 
Nu ik de basis heb wil ik mijn query in javascript krijgen. De vorige keer was het mij ook gelukt om een query erin te krijgen alleen ik kreeg als feedback dat het wat beter kon. Ik had even de code van Mohamad bekeken, hoe hij de query inlaad en ik heb een soort gelijke code geschreven. Die ziet er zo uit: 
```javascript
const mijnQuery = `PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
	PREFIX dc: <http://purl.org/dc/elements/1.1/>
	PREFIX dct: <http://purl.org/dc/terms/>
	PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
	PREFIX edm: <http://www.europeana.eu/schemas/edm/>
	PREFIX foaf: <http://xmlns.com/foaf/0.1/>
	PREFIX gn: <http://www.geonames.org/ontology#>

  SELECT ?continentLabel ?categoryLabel (COUNT(?cho) AS ?choCount) 
    WHERE {
         <https://hdl.handle.net/20.500.11840/termmaster2802> skos:narrower ?category .
         ?category skos:prefLabel ?categoryLabel .
         ?category skos:narrower* ?subcategory .

          ?cho edm:isRelatedTo ?subcategory .
          ?cho dct:spatial ?place .
          ?place skos:exactMatch/gn:countryCode ?countryCode  .
          FILTER(?countryCode != "ID")

          <https://hdl.handle.net/20.500.11840/termmaster2> skos:narrower ?continent .
           ?continent skos:prefLabel ?continentLabel .
           ?continent skos:narrower* ?place .
    } GROUP BY ?continentLabel ?categoryLabel
    ORDER BY DESC(?choCount)`
```
Dit is mijn query die data uit de database haalt.

```javascript
const endpoint = "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-13/sparql"
```
Dit is de endpoint die ik gebruik. 

```javascript
//Deze code zo gekregen dankzij Mohamad
//function is zo geschreven dat het herbruikbaar is. runQuery overschrijft de parameters
function runQuery(url, query) {
    return fetch(url + "?query=" + encodeURIComponent(query) + "&format=json")
        .then(res => res.json())
        .then(data => data.results.bindings)
      	.then(results => {
        	return results.map(result => {
            return {
		continent: result.continentLabel.value,
		categorie: result.categoryLabel.value,
		aantalObjecten: Number(result.choCount.value)
            }
        })
    })
        .catch(error => {
            console.log(error)
        })
};

```
In deze code gebeurd het volgende: ik maak een function aan met daarin de url(endpoint) en query(mijn query). In die function fetch ik de query en word dit omgezet naar json. Dan geef ik "short-cuts" mee en die return ik door .map te gebruiken en door te gaan met de nieuwe array. Dit stukje, de derde .then, maakt de code semi algemeen. Als je dit in een nieuwe code zou zetten zou het functioneler zijn alleen bij mij crashte de code dus word dit voor mij een nice to have.

```javascript

runQuery(endpoint, mijnQuery)
	.then(results => {
		barChart(results)
	});
```
Nu kan ik deze query in deze function gebruiken door de function aan te roepen en het in een volgende function mee te geven. 

## Onderste labels draaien zodat het past

![Schermafbeelding 2019-11-22 om 15 31 16](https://user-images.githubusercontent.com/45541885/69434157-5b0d8400-0d3d-11ea-9419-8b11c15fea7d.png)

Nu ik de basis heb zag ik dat mijn teksten over elkaar heen vallen als ik de categorie op de x as plaats. Dit wilde ik mooier maken door de teksten schuin te zetten zodat ze te lezen zijn. Ik wilde niet dat ze helemaal verticaal stonden. Aan de hand van dit voorbeeld was het me gelukt: https://bl.ocks.org/mbostock/4403522 zij hadden gebruik gemaakt van deze code:

#### Dit is niet mijn code maar een voorbeeld code
```javascript
svg.append("g")
    .attr("class", "x axis")
    .attr("transform", "translate(0," + height + ")")
    .call(xAxis)
  .selectAll("text")
    .attr("y", 0)
    .attr("x", 9)
    .attr("dy", ".35em")
    .attr("transform", "rotate(90)")
    .style("text-anchor", "start");
```
en aan de hand daarvan heb ik mijn eigen code geschreven die er zo uit ziet. Ik heb gebruik gemaakt van call omdat ik met de axisBottom wilde werken en eerder in mijn code heb ik dit stukje ook zo aangeroepen dus dit leek mij het beste. Vervolgens selecteer ik alle teksten met een id tick. Ik stel de y as beter in zodat het beter leesbaar is en met transform rotate ik 35 graden zoals ook in het voorbeeld hierboven. Ik moest daarna ook nog de text-anchor instellen, als ik dat niet deed vielen de teksten niet meer op hun plaats. Nu ziet mijn x as er zo uit met deze code.

```javascript
  //de teksten onder aan rotaten 
  g.call(axisBottom(xScale))
  .selectAll('.tick text')
  	.attr('y', 20)
  	//35 graden draaien
	.attr('transform', `rotate(35)`)
        // de anchor van de teksten staan bij start, dus onder de bar waar ze bijhoren
  	.style("text-anchor", "start");
```
![Schermafbeelding 2019-11-22 om 15 30 48](https://user-images.githubusercontent.com/45541885/69434199-6fea1780-0d3d-11ea-82d2-8bdd912410b2.png)

## Kleuren toevoegen aan de bar chart
Ik wilde kleuren van de continenten toevoegen binnen de categorieën. Ik volgde het filmpje van Curran: https://www.youtube.com/watch?v=6Xynj_pBybc Alleen deze is best outdated. Hij begon met het toevoegen van kleuren, wat mij al niet lukte. Dit was de code die ik gebruikte en dus niet werkte. 

#### Deze code werkte niet
```javascript
const colorColumn = results => results.continent;
const colorScale = d3.scale.category10();
colorScale.domain(data.map(function (d){ return d[colorColumn]; }));

(onder de rectangles)
.attr("fill", function (d){ return colorScale(d[colorColumn]); });
```
In slack vroeg ik of mensen hier (al) mee bezig waren en Laurens had hiervoor al soort gelijke code geschreven. Toen ik zijn code gebruikte werkte het! Curran gebruikte in zijn voorbeeld .attr voor een fill terwijl dat in de nieuwe d3 onder style valt. Ook de kleuren thema die hij koos is van naam veranderd waardoor het niet werkte. 

Dit was de code van Laurens (https://vizhub.com/Razpudding/b42c2072180348658542212b91614b82) die ik naar mijn eigen hand heb omgezet. Zo heb ik een andere kleur palette gekozen en de namen natuurlijk anders genoemd. Met deze code besefte ik dat de code van Curran niet meer up to date is. Ik leg gelijk uit wat het doet. 
```javascript
const colorConinent = results => results.continent;
```
Eerst maak ik een const met alle verschillende continenten. Later wil ik dus dat elk continent een andere kleur krijgt. 

```javascript
function colorPalette() {
  return d3.scaleOrdinal(d3.schemeSet1)
};

const color = colorPalette();
```
Vervolgens word er een function aangemaakt die de kleuren van een kleurenset terug geeft. Deze kleurenset heeft Curran gemaakt om makkelijk en snel goede kleuren te gebruiken. Het is een palette van 10 verschillende kleuren en in mijn geval worden er nu de eerste 5 kleuren gebruikt. Vervolgens maar ik een variable, color aan die deze function aanroept. 

```javascript
(onder de code die rectangles maakt)
.style('fill', d => color(colorConinent(d)));
```
Onder de code van de rectangles geef ik met style de kleuren mee. Elke unieke d (value binnen een item in de array) krijgt een nieuwe code. 

![Schermafbeelding 2019-11-22 om 15 15 22](https://user-images.githubusercontent.com/45541885/69432959-ffda9200-0d3a-11ea-9804-012add2e5c83.png)

## Stacked bar chart maken 
Om een stacked bar chart te maken heb ik het filmpje van Curran verder gekeken: https://www.youtube.com/watch?v=6Xynj_pBybc Ik vond het heel moeilijk om dit te volgen en te begrijpen! Hij ging best snel en als ik zijn code online bekeek wist ik niet zo goed wat het deed. Ik typte wel gewoon mee om te kijken of het ging werken. Uiteindelijk werkte het helemaal niet, ook niet na het trouble shooten dus ik had alles weggehaald.
#### Code hier is niet gelukt, uiteindelijk ook weer weggehaald
```javascript
console.log(stack);
const stacked = stack(d);

//ticks maken met dezelfde en juiste tussensprongen en waardes
const yScale = scaleLinear()
  .domain([0, max(stacked, testkleurstack = d => d.y0 + d.y)])
  .range([innerHeight, 0]);

//per land een bar maken
const xScale = scaleBand()
  .domain(stacked.map(xValue))
  .range([0, innerWidth])
  .padding(0.2);

g.selectAll('rect').data(stacked)
  .enter().append('rect')
    .attr('x', d => xScale(xValue(d)))
    .attr('width', d => xScale.bandwidth())
    //deze onderste twee regels code van: 
    //https://codepen.io/bclinkinbeard/pen/aqOLNq?editors=1010 
    //Dit 'invert' de bars omdat 0 eigenlijk boven is. 
    .attr('y', d => yScale(yValue(d)))
    .attr('height', d => innerHeight - yScale(yValue(d)))
    .style('fill', d => kleur(kleurConinent(d)))
};
```
Toen ik mijn oude code terug had zag ik dat het soort van wel is gelukt! Doordat ik kleuren aan mijn code had toegevoegd is mijn bar chart stacked geworden. En dat is eigenlijk heel logisch omdat d3 nu onderscheid maakt tussen verschillende continenten binnen de categorieeën. 

![Schermafbeelding 2019-11-22 om 10 34 52](https://user-images.githubusercontent.com/45541885/69414827-c5113380-0d13-11ea-8348-5d11ea4b132f.png) 

![Schermafbeelding 2019-11-22 om 10 36 44](https://user-images.githubusercontent.com/45541885/69415062-3650e680-0d14-11ea-8d1a-1c298f83ff63.png)

D3 heeft nu voor elke kleur een nieuwe <rect> aangemaakt en vanuit hier wil ik een grouped bar chart maken in plaats van een stacked. Dit moet ik nog even uitvogelen maar het lijkt mij niet heel moeilijk. 

## Legenda toevoegen
Nu ik de kleuren had wilde ik een legenda toevoegen. Dit heb ik via deze site gedaan: https://www.d3-graph-gallery.com/graph/custom_legend.html De legenda zag er eerst zo uit: 

![Schermafbeelding 2019-11-22 om 11 14 23](https://user-images.githubusercontent.com/45541885/69417657-651d8b80-0d19-11ea-9e24-1dfe5ecdcb08.png)

#### voorbeeld code van een legenda die ik heb gebruikt
```javascript
var SVG = d3.select("#my_dataviz3")

var keys = ["Mister A", "Brigitte", "Eleonore", "Another friend", "Batman"]

var color = d3.scaleOrdinal()
  .domain(keys)
  .range(d3.schemeSet1);

var size = 20
SVG.selectAll("mydots")
  .data(keys)
  .enter()
  .append("rect")
    .attr("x", 100)
    .attr("y", function(d,i){ return 100 + i*(size+5)}) 
    .attr("width", size)
    .attr("height", size)
    .style("fill", function(d){ return color(d)})

SVG.selectAll("mylabels")
  .data(keys)
  .enter()
  .append("text")
    .attr("x", 100 + size*1.2)
    .attr("y", function(d,i){ return 100 + i*(size+5) + (size/2)}) 
    .style("fill", function(d){ return color(d)})
    .text(function(d){ return d})
    .attr("text-anchor", "left")
    .style("alignment-baseline", "middle")
```
Toen ik dit in mijn code had gezet had ik het omgezet naar mijn eigen code. Allereerst heb ik de dubbele quotes omgezet naar enkele en heb ik alle vars vervangen met const. De eerste regel kon al weg omdat ik dit al in mijn code heb staan onder g. vervolgens heb ik de array omgezet naar mijn continenten en heb ik de juiste kleur code toegevoegd. Ik heb de juiste waardes gegeven zodat het goed op zijn plek stond, nu ziet het er bij mij zo uit:

![Schermafbeelding 2019-11-22 om 12 17 46](https://user-images.githubusercontent.com/45541885/69421750-1d4f3200-0d22-11ea-9d73-3269cefc3231.png)

Ik laat nu mijn eigen code zien en leg even stap voor stap uit wat er gebeurd. Ik maak ik een array met de continenten. Dit komt later van pas om tekst en kleur toe te voegen. De size word ook meerdere malen gebruikt om de vierkanten een waarde te geven. Dit kon ik weglaten maar dan moest ik over 20 invullen. Dit is dan toch wat makkelijker. De array heb ik wel op volgorde moeten zetten van wat d3 denkt wat eerst komt. Ik had in plaats van de categorieën het even ingesteld op continenten en dit was de volgorde die eruit kwam.
```javascript
const keys = ['Amerika', 'Azië', 'Afrika', 'Oceanië', 'Eurazië'];
const size = 20;

const colorScale = d3.scaleOrdinal()
  .domain(keys)
  .range(color);
```
Omdat ik met namen van continenten werk heb ik dus scaleOrdinal nodig. Deze gebruik je voor bijvoorbeeld namen. Vervolgens is de domain dus de array met continenten en de range is dezelfde kleuren set die ik eerder heb gebruikt, color verwijst ook naar deze kleurenset. Op deze manier worden de kleuren en de continenten aan elkaar gelinkt. 
```javascript
//legenda vierkanten plaatsen en grootte aangeven
 g.selectAll('legendrectangles')
  .data(keys)
  .enter().append('rect')
    .attr('x', 0)
    // 270 is waar de eerste vierkant staat. 25 is de afstand (size(20)+5=25)
    .attr('y', function(d,i){ return 270 + i*(size+5)}) 
    .attr('width', 100)
    .attr('height', size)
    .style("fill", d => color(d));
```
Hier selecteer ik de svg met daarin alle <rect> voor de legenda. Omdat die nog niet aangemaakt zijn heb ik ze voor mijn eigen duidelijkheid de naam legendrectangles gegeven zodat ik weet wat er gebeurd. Vervolgens pakt hij de data waar hij mee gaat werken en in dit geval is dat de array met alle continenten. Voor elke array item maakt het nu een <rect> aan. Vervolgens stel ik de x en y as waardes in. De y waarde ziet er een beetje ingewikkeld uit maar wat hier gebeurd is dat de eerste <rect> op y waarde 270 begint. Om de volgende waarde eronder te zetten meet hij de size van het vierkant erboven en doet hij plus 5 zodat er afstand tussen zit. Als dit is gebeurd is i in het eerste geval 25 en veranderd d naar 295 en zo loopt het door alle <rect> heen tot er niks meer is om te loopen. in de laatste twee .attr stel ik de hoogte en de breedte voor de vierkanten in. Ik wilde de dat teksten in het gekleurde vierkant kwamen dus heb ik als width 100 ingesteld zodat ik later tegen de teksten 50 als width mee kan geven. Zo staan ze precies in het midden. En als laatste geef ik de kleuren mee uit de kleurenset die ik al eerder heb gebruikt. 

```javascript
// Voegt voor elke vierkant een naam toe (de continenten)
g.selectAll('mylabels')
 .data(keys)
 .enter().append('text')
 .attr('x', 50)
 // 275 is waar de eerste vierkant staat. 25 is de afstand (size(20)+5=25)
 .attr('y', function(d,i){ return 285 + i*(size+5)})
 //zorgt ervoor dat de kleuren van de tekst overeen komen met de kleuren van het vierkant
 .style('fill', 'white')
 .text(d => d)
 .style('font-size', '1.5em')
```
Ongeveer dezelfde code gebruik ik ook voor de teksten. Het verschil met deze code en de code hierboven is dat het een text aan maakt in plaats van een rect. De x waarde van de tekst staat hier op 50 zodat het in het midden komt te staan van de rect's. Bij de y as heb ik hier de waarde 285 meegeven. Dit was een goede waarde om de teksten in het midden te zetten van de y as. Als styling heb ik een witte kleur toegepast en heb ik de font size mee gegeven zodat ik dat niet in css hoef te doen. 

## filter maken
Uiteindelijk wil ik dat je kan filteren op continent. Ik heb hier heel lang mee gestruggled omdat ik elke keer maar niet kreeg wat ik wilde. Hiervoor had ik in mijn html checkboxes aangemaakt die er zo uit zagen: 
```html
<form>
  <input type="checkbox" id="continent1" class="Amerika" name="continent" value="Amerika"> 
  <label for="continent1">Amerika</label>
     
  <input type="checkbox" id="continent2" class="Azië" name="continent" value="Azië"> 
  <label for="continent2">Azië</label>
     
  <input type="checkbox" id="continent3" class="Afrika" name="continent" value="Afrika">
  <label for="continent3">Afrika</label>
     
  <input type="checkbox" id="continent4" class="Oceanië" name="continent" value="Oceanië">
  <label for="continent4">Oceanië</label>
     
  <input type="checkbox" id="continent5" class="Eurazië" name="continent" value="Eurazië">
  <label for="continent5">Eurazië</label>
</form>
```
Hier in de wiki kan lezen wat ik heb geprobeerd om het resultaat te krijgen wat ik wilde. https://github.com/ManoukK/Frontend-data/wiki/Waarom-mijn-enter,-update-en-exit-niet-is-zoals-ik-het-wil

Uiteindelijk heb ik een filter die semi werkt. Het is niet precies wat ik wil. Hiervoor heb ik deze html code geschreven: 

```html
<form>
  <input type="radio" id="continent1" class="Amerika" name="continent" value="Amerika"> 
  <label for="continent1">Amerika</label>
     
  <input type="radio" id="continent2" class="Azië" name="continent" value="Azië"> 
  <label for="continent2">Azië</label>
     
  <input type="radio" id="continent3" class="Afrika" name="continent" value="Afrika">
  <label for="continent3">Afrika</label>
     
  <input type="radio" id="continent4" class="Oceanië" name="continent" value="Oceanië">
  <label for="continent4">Oceanië</label>
     
  <input type="radio" id="continent5" class="Eurazië" name="continent" value="Eurazië">
  <label for="continent5">Eurazië</label>
</form>
```
Ik heb nu gekozen voor radio buttons zodat het voor de gebruiker nu logischer is wat er gebeurd. Als ik checkboxes gebruikte veranderde mijn grafiek ook steeds als je een checkbox uit zette. Dit was ook niet de bedoeling. Dit is misschien wel een goedkope oplossing maar voor bij deze update pattern wel het beste.

Dankzij de radio buttons kunnen gebruikers nu maar een continent aanklikken. Dat ziet er nu zo uit: 

![Schermafbeelding 2019-11-28 om 14 05 58](https://user-images.githubusercontent.com/45541885/69808621-40795600-11e8-11ea-8d83-32d171f9da15.png)


Mijn update pattern heb ik in de link hierboven ook beschreven maar voor alle duidelijkheid zal ik de beschrijving ook hieronder zetten. 

#### Deze beschrijving komt van deze wiki page: https://github.com/ManoukK/Frontend-data/wiki/Waarom-mijn-enter,-update-en-exit-niet-is-zoals-ik-het-wil

### Semi werkende code met een update pattern
```javascript
function updateFilter(){
     const selectedContinent = this.value
```
Dit is het begin van mijn update function. Hier geef ik aan dat die const moet kijken naar de value die aan word geroepen buiten de scope. Als ik nu op een checkbox klikt ziet hij dat door de this.value en die word hier in deze function meegegeven. 

```javascript
     g.selectAll('rect')
     //pakt de rij colorcontinent wat continent is en daarvan matched ie de selecteerde continetn
     	.data(results.filter(row => colorContinent(row) === selectedContinent))
```
Vervolgens selecteer ik alle rect's die binnen de group van de svg vallen. Dit zijn gewoon de rect's er al staan. Die worden aan het begin aangemaakt. Vervolgens geef ik aan met welke data er gewerkt moet worden. Deze code lijkt misschien een beetje ingewikkeld maar wat hier gebeurd is dat er een filter word gemaakt op de resultaten waarmee ik werk. Ik pak de row/rij waarbij de colorContinent gelijk staan aan de selectedContinent. Er word dus gekeken of in de rij van colorContinent wat continent is de values overeen komen van de checkbox waar op geklikt is. De rest worden verwijderd die niet overeen komen met de match. Als je dit zou console loggen zo het er zo uit zien: 

![Schermafbeelding 2019-11-28 om 10 03 53](https://user-images.githubusercontent.com/45541885/69792324-b371d500-11c6-11ea-8df4-a0031300ad14.png)

```javascript
     	.attr('class', colorContinent)
```
Vervolgens geef ik een class mee die ik eerder aan de rect's ook mee gaf. Hiermee wil ik de juiste kleuren mee geven. Tot nu toe is dat nog niet gelukt maar daar ga ik nog naar kijken. 

```javascript
        .attr('x', d => xScale(xValue(d)))
        .attr('width', d => xScale.bandwidth())
        .attr('y', d => yScale(yValue(d)))
        .attr('height', d => innerHeight - yScale(yValue(d)))
     	.style('fill', colorContinent)
```
Hier geef ik dezelfde waardes mee aan de rect's als wanneer ik ze voor het eerst aanmaak. Dit is nodig omdat ze nu weer de positie per rect moeten bepalen omdat ze anders niet weten waar ze moeten staan en hoe hoog ze moeten worden.

```javascript
     	.exit().remove();
};
```
Vervolgens remove ik alle overbodige rect's die niet overeen komen met het filter systeem. Zo zie je alleen de rect's die je wilt zien. 

## Kleuren zijn nu goed geordend 
Ik heb nu ook gefixed dat de kleuren aansluiten op het continent waar je op klikt. Ik had eerst dit met deze regels code: 
#### Dit zit in mijn update function 
```javascript
g.selectAll('rect')
 .data(results.filter(row => colorContinent(row) === selectedContinent))
 .attr('class', colorContinent)
 .attr('x', d => xScale(xValue(d)))
 .attr('width', d => xScale.bandwidth())
 .attr('y', d => yScale(yValue(d)))
 .attr('height', d => innerHeight - yScale(yValue(d)))
 .style('fill', colorContinent)
 .exit().remove();
```

![Schermafbeelding 2019-11-28 om 14 09 25](https://user-images.githubusercontent.com/45541885/69808842-c6959c80-11e8-11ea-98fb-83bf2d2f3568.png)

Het probleem lag hem in de .style. Daar gaf ik alleen colorContinent aan maar ik moest juist wat extra code toevoegen om het te laten werken. En zoals de rest van de code binnen deze selectAll moest die code overeen komen met wat ik al eerder had geschreven wanneer ik voor het eerst alle rect's aanmaak. Deze regel: 
```javascript
.style('fill', colorContinent)
```
moest ik vervangen voor deze regel: 
```javascript
.style('fill', d => color(colorContinent(d)))
```
En nu ziet er er netjes uit met verschillende kleuren

![Schermafbeelding 2019-11-28 om 14 12 59](https://user-images.githubusercontent.com/45541885/69809055-399f1300-11e9-11ea-9dff-ad6f1a9c8fb1.png)
![Schermafbeelding 2019-11-28 om 14 13 06](https://user-images.githubusercontent.com/45541885/69809063-402d8a80-11e9-11ea-9607-d0fbcad88c4f.png)

## Tooltip toevoegen
Ik heb een tooltip toegevoegd. De link had ik gekregen van Wiebe. Hij had deze ook gebruikt en ik vond het wel heel mooi bij hem. Dit is de link: https://bl.ocks.org/alandunning/274bf248fd0f362d64674920e85c1eb7

#### voorbeeld code
```javascript
var tooltip = d3.select("body").append("div").attr("class", "toolTip");

.on("mousemove", function(d){
  tooltip
    .style("left", d3.event.pageX - 50 + "px")
    .style("top", d3.event.pageY - 70 + "px")
    .style("display", "inline-block")
    .html((d.area) + "<br>" + "£" + (d.value));
     })
    .on("mouseout", function(d){ tooltip.style("display", "none");});
```

```css
.toolTip {
  position: absolute;
  display: none;
  min-width: 80px;
  height: auto;
  background: none repeat scroll 0 0 #ffffff;
  border: 1px solid #6F257F;
  padding: 14px;
  text-align: center;
}
```
Het ziet er nu zo uit en ik wil het nog een beetje stijlen naar mijn eigen hand. Zodra ik dat heb wil ik de uiteindelijke code uitleggen. 

![Schermafbeelding 2019-11-28 om 14 35 15](https://user-images.githubusercontent.com/45541885/69810499-54bf5200-11ec-11ea-8fd1-f2380d64faf3.png)

Dit is hoe het er nu bij mij uit ziet: 

![Schermafbeelding 2019-11-28 om 15 31 11](https://user-images.githubusercontent.com/45541885/69814287-2a719280-11f4-11ea-830d-94e2db73c65e.png)

Dit zijn de stukjes code die erachter zitten:
```javascript
const tooltip = d3.select('body').append('div').attr('class', 'toolTip');
```
Boven in mijn code maak ik een const aan voor de tooptip. Hierin word de tooltip gecreëerd alleen het bestaat pas als je de tooltip gebruikt.  

```javascript
.on('mousemove', function(d){
 tooltip
```
Hier word de tooltip gemaakt. Dit gebeurd in de function die data meekrijgt als parameter. Door .on te gebruiken maak je een event listener aan die luistert wanneer de muis ergens overheen gaat. In mijn geval zijn dat de rect's die ik aanmaak voor de bar chart. Daarom heb ik deze tooltip code onder mijn enter pattern gezet. Daarna zeg je nog dat je een tooltip wilt door heel simpel tooltip te schrijven. 

```javascript
 .style('left', d3.event.pageX - 50 + 'px')
```
Dit is het eerste deel van de "styling" van de tooltip. Hier geef je aan dat op de x waarde de tooltip in het midden van je muis moet komen te staan. Het is belangrijk dat je aangeeft waar jouw tooltip moet komen omdat het anders niet werkt. Dan weet de tooltip ook niet waar hij moet staan. Als ik het goed begrijp rekent de pageX elke keer de x waarde van jouw muis uit zodat het weet waar de muis zich bevind ten opzichte van de linkerkant van het scherm en waar de tooltip zich op de x as moet plaatsen. 

```javascript
 .style('top', d3.event.pageY - 70 + 'px')
```
Dit stukje is hetzelfde als de code hierboven alleen dan voor de y-as. Hier word volgens mij dus gekeken naar waar de muis zich om de y-as bevind en opzichte van de hoogte van het scherm en door hier -70px aan mee te geven zeg je hoe hoog de tooltip moet staan van de muis af. 

```javascript
 .style('display', 'inline-block')
```
In deze styling word van de div, die voor de tooltip aan het begin is aangemaakt, een inline block gemaakt. Dit moet zodat je voor het blokje  de width, height, margins en paddings kan toevoegen. Daarnaast neemt heb nu dan ook geen ruimte in beslag zoals een block wel zou doen. 

```javascript
//tekst in het blokje
 .html((colorContinent(d)) + '<br>' + (yValue(d)) + ' objecten')
})
```
Dit stukje code zorgt voor de teksten in de tooltip. Ik heb ingesteld dat je de continent namen kan zien en het aantal objecten. Met + ' objecten' schrijf ik achter het getal nog dat het een object is. 

```javascript
.on('mouseout', function(d){ tooltip.style('display', 'none');});
```
Als de muis buiten de rect staat word de mouseout geactiveerd met een event listener en word de tooltip niet meer zichtbaar door display none. 