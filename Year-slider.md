Eerst selecteer ik de jaren en die sla ik op in een variabel ``` jaaren```.
Daarna maak ik een group om de slider en alles daar in neer te zetten ```groupSlider```
vervolgens maak ik door een year slider aan door D3 ```yearSlider```
Deze slider is input type range en krijgt min waarde en max waarde mee de min waarde is 0 en max waarde is data.length-1.
Vervolgens sla ik de value van de slider op in een variabel die heet ```sliderValue```.
Daarna maak ik een label aan, en zet ik daar in de juiste jaar van de slider door ```jaaren``` te gebruiken en ```sliderValue```.
tenslotte maak ik een eventlsitener op de ```yearSlider``` en deze event is change event. Deze event zorgt ervoor dat de label wordt geüpdated als iemand de slider gebruikt en geeft de goede jaar mee en dit is allemaal dynamisch gebeurt vanuit de data.
```js
export function genYearSlider(data, sliderClass) {
    //console.log(Object.keys(data))
    var jaaren = data.map(object => object.jaar);
    // console.log(jaaren)
    var groupSlider =
        d3.select(".select-overlay")
        .append("div")
        .attr("class", "slider-container");

    var yearSlider =
        groupSlider
        .append("input")
        .attr("class", sliderClass)
        .attr("type", "range")
        .attr("min", "0")
        .attr("max", data.length - 1)
        .attr("value", 0);

    var sliderValue = document.querySelector('.slider').value

    var sliderLabel = groupSlider.append("p")
        .text(jaaren[sliderValue])

    yearSlider.on("change", function () {
        var sliderValue = document.querySelector('.slider').value
        sliderLabel.text(jaaren[sliderValue])
    })

    return yearSlider;
}
```