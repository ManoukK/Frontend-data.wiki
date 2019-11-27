Ik wilde dat gebruikers in mijn grafiek zelf opties konden selecteren van welke continenten zij wilde zien. Hiervoor had ik checkboxes aangemaakt in html. In javascript probeerde ik een werkende update pattern te schrijven. Ik had al een stukje code die werkte die leg ik als eerst uit hier onder. 

## Semi werkende code


## Poging 1
Dit was het eind resultaat van poging 1 en ik zal in kleine stukjes vertellen wat ik hiermee wilde doen. 

```javascript
function updateFilter(){
     let newRects;
     newRects = g.selectAll('rect')
     	.data(newData,function(d){return d;})
      .attr('x', d => xScale(xValue(d)))
      .attr('width', d => xScale.bandwidth())
      .attr('y', d => yScale(yValue(d)))
      .attr('height', d => innerHeight - yScale(yValue(d)))
    
     newRects.exit()
     .remove();
    
     if(d3.selectAll('input').property('checked')){
     	newData = results.filter(row => colorContinent(row) === selectedContinent)
       return false;
     }else {
     	newData = results;
     }
     
    console.log(newData);
    console.log(results);
    
     let newRects;
     
     newRects = g.selectAll('rect')
     	.data(newData,function(d){return d;})
      .attr('x', d => xScale(xValue(d)))
      .attr('width', d => xScale.bandwidth())
      .attr('y', d => yScale(yValue(d)))
      .attr('height', d => innerHeight - yScale(yValue(d)))
    
     newRects.exit().remove();
}
```

     
```javascript
function updateFilter(){
     let newData = [];
     let newRects;
     const selectedContinent = this.value
     console.log(selectedContinent)
     console.log(results.filter(row => colorContinent(row) === selectedContinent))

    
    
      if(document.querySelector('input').checked === true) {
        let newData = [];
        newData.push(results.filter(row => colorContinent(row) === selectedContinent))
        
        
        console.log('newdata', newData)
        console.log(g);

  
        //rechthoeken maken
        let bars = d3.selectAll('.bar')
          	.enter()
          	.data(newData)

        console.log('bars', bars.enter())
        
        bars.enter().append('rect')
          .attr('class', `bar ${colorContinent}`)
          .attr('x', d => xScale(xValue(d)))
          .attr('width', d => xScale.bandwidth())
          //deze onderste twee regels code van: 
          //https://codepen.io/bclinkinbeard/pen/aqOLNq?editors=1010 
          //Dit 'invert' de bars omdat 0 eigenlijk boven is. 
          .attr('y', d => yScale(yValue(d)))
          .attr('height', d => innerHeight - yScale(yValue(d)))
          //dit maakt het gestacked omdat ik nu kleuren aan de continenten geef binnen een categorie
          .style('fill', d => color(colorContinent(d)))
        
      }else if(document.querySelectorAll('input').checked === false){
     	newData = results;
	newRects.exit().remove();
     }
}
```