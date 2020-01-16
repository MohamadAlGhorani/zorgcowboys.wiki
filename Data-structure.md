# Data herstructureren
Om de data goed te gebruiken in d3 moet de data eigenlijk altijd omgevormd worden, dit kan op veel verschillende manieren gedaan worden. Denk aan `.map()` `.reduce()` `d3.nest()` en `d3.rollup`. Eerst laat ik ik zien hoe de data er uitzag voordat we hem gestructureerd hebben, daarna vertel ik hoe dit aangepast is, en ten slotte laat ik het eindresultaat zien. 

## Onbewerkte data
De onbewerkte data was wel al redelijk opgeschoond, door de data exploratie kwamen we achter een aantal onregelmatigheden. Deze hebben we met wat minimale data cleaning opgelost. Maar hoe zag het er dan na de data cleaning uit? Elke entrie bevatte alle info over een bedrijf. Dus een bedrijf wat meerdere jaren actief was had meerdere entries. In totaal had de dataset rond de 12700 entries. Dit was allemaal data van 2011-2018.
``` javascript
{...},
{...},
{
   "concerncode": "X9CMX8ZZCK",
   "bedrijfsnaam": "Stichting Zorggroep Plantein",
   "plaats": "Joure",
   "geestelijkegezondheidszorg": "no",
   "gehandicaptenzorg": "no",
   "thuiszorg": "yes",
   "omzet": "42865903",
   "winst": "-470602",
   "personeelskostentotaal": "31094209",
   "fte": "NA",
   "jaar": 2011,
   "perc_winst": -1.1,
   "perc_loon": 72.5,
   "omzet_fte": "NA"
},
{...},
{...}
```

## Nesten!
Omdat we de waarden per jaar nodig hadden omdat in de scatterplot per jaar naar de data gekeken kan worden. Was het het handigst om gebruik te maken van `d3.nest()`.

``` javascript
function nestDataFunc(data) {
    var nestedData = d3.nest()
        // Nest op de waarde d.jaar
        .key(function (d) {
            return d.jaar;
        })
        // en nest op de waarde .concerncode
        .key(function (d) {
            return d.concerncode;
        })
        // Doe dit met de entries uit (data)
        .entries(data)
        // Map deze en return de nest
        .map(function (group) {
            return {
                jaar: group.key,
                entries: group.values
            }
        })
    return nestedData
}
```
## Reduce!
Nu het genest is willen we het object mooier maken. Hiervoor gaan we reduce gebruiken.
``` javascript
function chartDataFunc(data) {
    // Reduce het object met het item
    return data.reduce((jarenObj, item) => {
        // pas de jaren aan als hij het al heeft
        jarenObj[item.jaar] = item.entries.map(entry => {
            // En return het opgeschoonde object.
            return {
                concerncode: entry.key,
                plaats: entry.values[0].plaats,
                naam: entry.values[0].bedrijfsnaam,
                zorgsoort: checkZorg(entry.values[0]),
                omzet: entry.values[0].omzet,
                fte: checkFte(entry.values[0]),
                omzet_fte: checkFteOmzet(entry.values[0]),
                perc_loon: entry.values[0].perc_loon,
                perc_winst: entry.values[0].perc_winst,
                winst: entry.values[0].winst,
                personeelskosten: entry.values[0].personeelskostentotaal,
                jaar: entry.values[0].jaar,
                gehandicapten: entry.values[0].gehandicaptenzorg,
                geestelijk: entry.values[0].geestelijkegezondheidszorg,
                thuiszorg: entry.values[0].thuiszorg,
                jaar: entry.values[0].jaar
            }
        })
        return jarenObj
    }, {})
}
```

Hier is ook nog te zien dat we een `checkFteOmzet()`, `checkZorg()` en `checkFte()` functie gebruiken. Deze functies passen de FTE aan, omdat voor 2017 dat niet bijgehouden werd. En de zorg zetten we om naar een getal zodat we dit makkelijk kunnen checken met javascript.

## Het Resultaat
Nadat we dit hebben gedaan hebben we de gewenste data gemaakt. Dit kunnen we gelijk in de d3 chart gooien en gebruiken. 
``` javascript
{2011},
{2012},
{ "jaar": 2013,
   entries: {...},
            {...},
            {
              "concerncode": "X9CMX8ZZCK",
              "bedrijfsnaam": "Stichting Zorggroep Plantein",
              "plaats": "Joure",
              "geestelijkegezondheidszorg": "no",
              "gehandicaptenzorg": "no",
              "thuiszorg": "yes",
              "omzet": "42865903",
              "winst": "-470602",
              "personeelskostentotaal": "31094209",
              "fte": "NA",
              "jaar": 2011,
              "perc_winst": -1.1,
              "perc_loon": 72.5,
              "omzet_fte": "NA"
              "zorgsoort": 3
             },
             {...},
             {...}
},
{2014},
{2015}
```

Op naar hoe het gebruikt word: [Scatterplot](url)