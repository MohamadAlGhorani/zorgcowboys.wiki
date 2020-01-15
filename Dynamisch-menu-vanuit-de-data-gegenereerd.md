Deze functie ```genOptionsForDropdownMenu(data, menuClass) ``` wordt meteen geëxporteerd zodat we deze functie ergens anders kunnen gebruiken.
Deze functie kan twee argumenten mee krijgen de data en de menuClass.
Eerst maken we een dropdown menu met D3. Daarnaast maken we options aan deze options krijgen de data van de functie ```checkKeys()``` checkKeys checkt of de data numeriek is en als het niet numeriek is dan haalt het eruit. omdat we willen niet options komen in de dropdownmenu die niet gebruikt kunnen worden in de assen.
```js
export function genOptionsForDropdownMenu(data, menuClass) {
    // console.log(Object.keys(data[0].entries[0]))
    var selectMenu = d3.select(".select-overlay").append('select').attr("class", menuClass)
    var option =
        selectMenu
        .selectAll("option")
        .data(checkKeys(data))
        .enter().append('option')
        .attr('value', d => d)
        .text(d => d);

    return selectMenu
}

function checkKeys(data) {
    // console.log(data[0].entries[0])
    var newArr = []
    for (const [key, value] of Object.entries(data[0].entries[0])) {
        // console.log(key, value)
        if (typeof value != 'number') {

        } else if (key == "jaar" || key == "zorgsoort") {

        } else {
            newArr.push(key)
        }

    }

    return newArr
}

```