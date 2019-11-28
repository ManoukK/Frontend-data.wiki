Ik wilde dat gebruikers in mijn grafiek zelf opties konden selecteren van welke continenten zij wilde zien. Hiervoor had ik checkboxes aangemaakt in html. In javascript probeerde ik een werkende update pattern te schrijven. Ik had al een stukje code die werkte die leg ik als eerst uit hier onder. 

## Semi werkende code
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

## Poging 1
Dit was het eind resultaat van poging 1 en ik zal in kleine stukjes vertellen wat ik hiermee wilde doen. 

```javascript
function updateFilter(){
    
     if(d3.selectAll('input').property('checked')){
     	newData = results.filter(row => colorContinent(row) === selectedContinent)
       return false;
     }else {
     	newData = results;
     }
```
Aan het begin van de function schrijf ik een if, else. Dit doe ik omdat ik wil weten of de input van mijn checkboxes true of false zijn. De input word true als de checkbox aan geklikt is en false als de checkbox uitstaat. Later kwam ik erachter dat hier het probleem is dat de property altijd checked is en dat je dus moet kijken of de waarde true of false is. In poging 2 heb ik geprobeerd dit probleem op te lossen. 

Als de if door zou gaan, zou het de results filter. Door de rij colorContinent in mijn array door te laten gaan die over een komt met de geselecteerde checkbox. De rest van de data zou dan "achter blijven".

```javascript
let newRects;
    newRects.data(newData)
          .attr('class', `bar ${colorContinent}`)
          .attr('x', d => xScale(xValue(d)))
          .attr('width', d => xScale.bandwidth())
          .attr('y', d => yScale(yValue(d)))
          .attr('height', d => innerHeight - yScale(yValue(d)))
          .style('fill', d => color(colorContinent(d)))
```
Na de if else maak ik nieuwe rect's met de newData. Hier stel ik opnieuw de x en y waarde in en de hoogte en de breedte. Deze code is hetzelfde als wanneer ik voor de eerste keer de rect's aanmaak. Ook de color, fill is hetzelfde. Deze stukjes code zijn nodig omdat de rect's ander niet weten waar ze moeten staan.  

## Poging 2
```javascript
function updateFilter(){
     let newData = [];
     const selectedContinent = this.value
```
Aan het begin van de function definieer ik selectedContinent en newData met een lege array. Bij selectedContinent word er met this.value verwezen naar het aangeklikte checkbox. 

```javascript
      if(document.querySelector('input').checked === true) {
        let newData = [];
        newData.push(results.filter(row => colorContinent(row) === selectedContinent))
```
Vervolgens maak ik een if else. De if kan hier alleen maar door gaan als de checkboxes 100% gechecked zijn met true. Dit doe ik door alle inputs te selecteren met document.querySelector. Als het true is gaat de code verder. Voor de zekerheid definieer ik ook hier weer newData met een lege array. Vervolgens zeg ik dat mijn resultaten uit de query die ik ophaal gefilterd moeten worden op de rij colorConinent. Deze rij moet gelijk staan aan de geselecteerde continent checkbox. Deze waardes moeten in de nieuwe (lege) array gepushed worden zodat de lege array nu vol staat met de gefilterde data. 

```javascript
        //rechthoeken maken
        let bars = d3.selectAll('.bar')
          	.enter()
          	.data(newData)
```
Vervolgens maak ik nieuwe rect’s aan met een class .bar die werkt met de nieuwe data die ik hierboven gefilterd heb. Deze bars worden met enter aangemaakt zodra er nieuwe data in komt te staan.

```javascript        
        bars.enter().append('rect')
          .attr('class', `bar ${colorContinent}`)
          .attr('x', d => xScale(xValue(d)))
          .attr('width', d => xScale.bandwidth())
          .attr('y', d => yScale(yValue(d)))
          .attr('height', d => innerHeight - yScale(yValue(d)))
          .style('fill', d => color(colorContinent(d)))
```
Zodra de nieuwe data in de “bars” staan creëer ik rect’s. Nu worden de rect's pas echt aangemaakt met als class: bar. Deze code had ik gekopieerd van mijn code waar ik de standaard rect's aanmaak. Dit moet je erin hebben zodat de nieuwe rect's weten waar ze komen te staan en hoe hoog ze moeten worden. 

```javascript
      }else if(document.querySelectorAll('input').checked === false){
     	newData = results;
	bars.exit().remove();
     }
}
```
Na de if komt er een else if voor als de checked value false is. Dat betekend dat de checkbox niet is aangevinkt. Als dat zo is dan blijft de newData gewoon de resultaten die worden opgehaald en worden de bars die daaronder vallen verwijderd. 

## Geen oplossing voor mijn probleem
Helaas zat niet niet de oplossing tussen die ik wilde. Het probleem was dat ik 5 verschillende checkboxes had die allemaal moesten kijken welke aan en uit stonden. Dit klinkt heel makkelijk maar uiteindelijk was het nog heel moeilijk om daar de juiste rect's aan te hangen en die ook te verwijderen als dat moest. Kris en Robert hadden mij geholpen om een oplossing te bedenken maar tevergeefs. Daarom heb ik maar besloten om de code die ik bovenaan uitleg te gebruiken zodat ik in ieder geval mijn idee (soort van) kan laten zien. 

## Bronnen
- http://jonathansoma.com/tutorials/d3/clicking-and-hovering/
- https://stackoverflow.com/questions/19849738/checkbox-check-uncheck-using-d3
- https://stackoverflow.com/questions/22052694/how-to-update-d3-js-bar-chart-with-new-data
- https://observablehq.com/@d3/selection-join
- https://bl.ocks.org/HarryStevens/7e3ec1a6722a153a5d102b6c42f4501d
- https://bl.ocks.org/johnnygizmo/3d593d3bf631e102a2dbee64f62d9de4