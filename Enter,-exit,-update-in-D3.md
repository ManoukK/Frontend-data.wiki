#### note:
Ik had geprobeerd mijn update pattern zo te maken dat je meerdere continenten tegelijkertijd kon laten zien. Dit is helaas niet gelukt. Mijn proces van dit probleem kan je hier lezen: https://github.com/ManoukK/Frontend-data/wiki/Waarom-mijn-enter,-update-en-exit-niet-is-zoals-ik-het-wil

# Wat is enter
In enter creëer je voor het eerst jouw cirkels, barstaven of wat je ook wilt gebruiken in je datavisualisatie. Ik heb gebruik gemaakt van rectangles of bars als je het zo wilt noemen. Voordat de enter begint zijn er in mijn geval nog geen bars. Ik selecteer die wel om er mee te werken en nadat ik ze heb geselecteerd maak ik ze pas aan. Dit is de manier hoe d3 werkt. 

## Hoe zit mijn enter pattern in elkaar
dit is mijn enter pattern die ik stukje voor stukje ga uitleggen. 
```javascript
g.selectAll('rect').data(results)
 .enter().append('rect')
```
Aan het begin van mijn enter pattern roep ik alle rect's aan binnen mijn group svg. Deze bestaan nog niet. Die ga ik nog maken. Vervolgens zeg je met .data met welke data de rect's moeten werken. Dan pas worden de rect's aan gemaakt met .enter en .append. In append vertel je welke svg vorm je wilt creëren. In mijn geval zijn het rectangles maar je kan ook cirkels, lines of ellipses maken. Ellipses zijn eigenlijk "vrije" vormen. 

```javascript
 .attr('class', colorContinent)
```
Vervolgens geef ik een class mee die gelijk staat aan het colorContinent. Boven in mijn code heb ik colorContinent gedefineerd met de continent namen. Dus als het continent Amerika is, is de class ook Amerika. Op deze manier wilde ik ervoor zorgen dat ook de juiste kleuren worden toegevoegd aan de rect's en dat als je op een checkbox klikt er word gefilterd via deze continent classes. 

```javascript
 .attr('x', d => xScale(xValue(d)))
 .attr('width', d => xScale.bandwidth())
```
Deze twee regels code zijn voor de lengte in mijn grafiek. Bij attr 'x' zeg ik tegen de rect's dat ze op de plaatsen moeten staan die overeen komen met de categorieën. De xValue staat voor de categorieën binnen de rect's. Als ik dat niet vertel gaan ze allemaal op elkaar staan en ziet het er zo uit. 

![Schermafbeelding 2019-11-28 om 10 42 54](https://user-images.githubusercontent.com/45541885/69795112-da7ed580-11cb-11ea-92a5-a428447fe093.png)

De .attr 'width' is nodig om aan de rect's te vertellen dat ze de hele breedte van de group svg kunnen gebruiken. Zo worden de rect's netjes naast elkaar gezet onder de juiste categorieën.  

```javascript
 //deze onderste twee regels code van: 
 //https://codepen.io/bclinkinbeard/pen/aqOLNq?editors=1010 
 //Dit 'invert' de bars omdat 0 eigenlijk boven is. 
 .attr('y', d => yScale(yValue(d)))
 .attr('height', d => innerHeight - yScale(yValue(d)))
```
Deze twee regels code zijn voor de hoogte van mijn grafiek. In .attr 'height' word er gekeken naar de nummers naast de y-as. De y geeft aan waar de rect's beginnen. Dit kan dus aan de bovenkant of aan de onderkant zitten. Dit hangt af van de .attr 'height'. In height geef ik aan dat de y onderaan moet beginnen. 

```javascript
 //dit maakt het gestacked omdat ik nu kleuren aan de continenten geef binnen een categorie
 .style('fill', d => color(colorContinent(d)));
```
Hierin stel ik de fill op de colorContinent. Met een stukje code haal ik een array met kleuren op. Nu krijgen alle kleuren met dezelfde class ook dezelfde kleurwaarde. 

# Wat is update
In een update pattern worden de (in mijn geval) rect's erdoorheen geloopt en krijgt het andere waardes mee waardoor je met interactie nieuwe dingen kunt laten zien binnen jouw data visualisatie. Het is belangrijk dat de bestaande waardes worden geüpdate in plaats dat het eerst word verwijderd en vervolgens nieuwe waardes mee krijgt. Want anders word niks geüpdate.  

## Hoe zit mijn update pattern in elkaar
Dit is mijn update pattern die ik nu stap voor stap ga uitleggen

```javascript
 d3.selectAll('input').data(results)
  	.on('change', updateFilter);
```
Voordat mijn update pattern gaat werken moet ik alle inputs in mijn html aanroepen. Dat doe ik met selectAll. Ik geef de data results me en zet er een event listener op door .on te gebruiken. Elke keer als het nu veranderd word dat gezien en word de function updateFilter uitgevoerd. 

```javascript
function updateFilter(){
    const selectedContinent = this.value
```
Aan het begin van de update function zeg ik dat de selectedContinent this.value is. Dit betekend dat er buiten de scope word gekeken en de value afhankelijk is van waar op geklikt is. 

```javascript
    g.selectAll('rect')
      .data(results.filter(row => colorContinent(row) === selectedContinent))
```
Vervolgens selecteer ik hier alle gemaakte rect's. De data waarmee gewerkt gaat worden word gefilterd door het volgende: er word gekeken naar de rij van colorContinent, waar de continent values instaan, als deze value gelijk is aan de geselecteerde continent 

```javascript
      .attr('class', colorContinent)
```
Hier geef ik weer de class mee van de colorContinent want verder in mijn code wil ik daar kleuren aan hangen. Dit werkt nog niet optimaal en zal er later nog naar kijken dus wellicht dat dit stukje kan veranderen. Als dat zo is kan je het terug vinden in mijn wiki over hoe mijn d3 code is opgebouwd. 

```javascript
      .attr('x', d => xScale(xValue(d)))
      .attr('width', d => xScale.bandwidth())
```
Hier geef ik de x en width waarde mee. Deze code staat ook in mijn enter pattern. Dit moet je hier weer aangeven zodat de rect's weten waar ze weer moeten staan. Als dit er niet in staat worden er ook geen rect's getoond. 

```javascript
      .attr('y', d => yScale(yValue(d)))
      .attr('height', d => innerHeight - yScale(yValue(d)))
```
Hier geld hetzelfde als erboven. Deze code staat ook in mijn enter pattern. Dit moet je ook hier weer meegeven zodat het weet hoe hoog de rect's moeten worden. Deze herhaling kan je volgens mij met merge oplossen maar ik heb er niet voor gekozen omdat ik het mezelf niet te ingewikkeld wilde maken. 

```javascript
      .style('fill', colorContinent)
```
Hier geef ik de kleuren mee die bij de continenten horen. Dit stukje code werkt nog niet helemaal dus het kan nog veranderen. 

```javascript
      .exit().remove();
};
```
Aan het einde van mijn update pattern remove ik alle rect's die overbodig zijn. Dit zijn de rect's die niet mee gefilterd worden. 

# Wat is exit
Exit gebruik je om alles te verwijderen wat overbodig is. Zo blijven er geen rect's staan die jij niet wilt .exit komt samen met remove. Exit maakt een soort lijst/selectie van de elementen die niet (meer) gebruikt worden en remove verwijderd deze elementen daadwerkelijk. .exit().remove(); komt altijd aan het einde van jouw update pattern te staan omdat je niet wilt dat het en update en de oude dingen nog laat staan. 