## basis bar chart maken
Als eerste wilde ik een basis bar chart maken in D3. Dat heb ik met behulp van dit filmpje gedaan: https://www.youtube.com/watch?v=NlBt-7PuaLk&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=7

```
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

//alle lijnen onder de ticklanden weghalen
//via: https://www.youtube.com/watch?v=c3MCROTNN8g&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=9
g.call(axisBottom(xScale))
  .selectAll('.tick line')
  	.remove();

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
Wat ik lelijk vond aan deze code was dat je aan de linker kant alle landen had en aan de onderkant alle nummers. Ik had liever dat dit anders om was. Dat is mij gelukt door de code om te draaien (y en x assen omdraaien).  

Daarna heb ik het volgende filmpje gekeken van Curran: https://www.youtube.com/watch?v=c3MCROTNN8g&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=9
Hier heb ik tekst onder de assen toegevoegd. Ook heb ik de ticks onder bij de landen weggelaten. 

Het label van de x as heb ik met deze code geschreven:
```
.append('text') 
  //tekst onder de as plaatsen
  .attr('y', 35)
  //bottom tekst in het midden zetten
  .attr('x', innerWidth / 2)
    .attr('fill', 'black')
  .text('Categoriën')
```
En het label van de y as op deze manier. Ik wilde de y as 90 graden laten draaien zodat het er beter bij past. Dat is mij gelukt met de transform en dan de tekst te rotaten met 90 graden. 
```
.append('text')
   .attr('x', -120)
  .attr('y', -60)
  .attr('fill', 'black')
  .text('Aantal objecten')
  .attr('transform', `rotate(-90)`);
```
Dit is hoe mijn code aan het einde van de dag er in het geheel eruit ziet: 
```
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
```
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

const endpoint = "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-13/sparql"

console.log("hoi")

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

runQuery(endpoint, mijnQuery)
	.then(results => {
		barChart(results)
	});
```

Nu kan ik deze query in deze function gebruiken
```
function barChart(results)
```

Wat ik nu zou willen is dat dit in een keer gebeurd. Dit is voor nu een nice to have. Maar wat hier gebeurd is het volgende: Eerst maak ik een const van mijn query en mijn endpoint. Daarna maak ik een function aan met daarin de url(endpoint) en query(mijn query). In die function fetch ik de query en word dit omgezet naar json. Dan geef ik "short-cuts" mee en die return ik door .map te gebruiken en door te gaan met de nieuwe array. Dit stukje, de derde .then, maakt de code semi algemeen. Als je dit in een nieuwe code zou zetten zou het functioneler zijn alleen bij mij crashde de code dus word dit voor mij een nice to have. Vervolgens roep ik de function aan en zeg ik dat het in de volgende function moet komen te staan.

