Eerst hebben we de functie [```genOptionsForDropdownMenu ```](https://github.com/MohamadAlGhorani/zorgcowboys/wiki/Dynamisch-menu-vanuit-de-data-gegenereerd) geïmporteerd zodat we de ```value``` van de dropdown menu kunnen gebruiken voor de waarde van de assen
``` js
import {
  genOptionsForDropdownMenu
} from './dropDownMenu.js'
```
Hieronder hebben we de margin en de width global neergezet zodat we die later kunnen gebruiken voor andere functie zonder scope issues.
```js
var margin = {
    top: 30,
    right: 100,
    bottom: 30,
    left: 100
  },
  width = 1100 - margin.left - margin.right,
  height = 500 - margin.top - margin.bottom;
```
Wat hieronder gebeurt is dat we de classen als argument meegeven aan de functie ``` genOptionsForDropdownMenu(data, xMenuClass)``` zodat we verschil kunnen maken tussen de twee menu's.
Daarna maken we variabelen van de ```value``` van elke menu zodat we kunnen gebruiken voor de waarde van de assen. Daarnaast maken we variabelen van elke menu.

```js
function scotterPlot(data) {
  console.log(data[0].entries);

  var xMenuClass = "xMenu";
  var yMenuClass = "yMenu";
  genOptionsForDropdownMenu(data, xMenuClass)
  genOptionsForDropdownMenu(data, yMenuClass)
  var xMenuValue = document.querySelector(".xMenu").value;
  var yMenuValue = document.querySelector(".yMenu").value;
  var xMenu = document.querySelector(".xMenu");
  var yMenu = document.querySelector(".yMenu");
```
Vervolgens hebben we de waarde van de assen dynamisch gemaakt door de value van elke menu te gebruiken.
```js
  var yValue = d => d[yMenuValue];
  var xValue = d => d[xMenuValue];
```
Daarna hebben we een tooltip aangemaakt met D3.
```js
  var tooltip = d3.select("#app").append("div").attr("class", "toolTip");
```
Wat hieronder gebeurt zijn de scales aangemaakt met een dynamisch```.domain(d3.extent(data[0].entries, xValue)) ``` 
```js
  var xScale = d3
    .scaleLinear()
    .domain(d3.extent(data[0].entries, xValue))
    .range([0, width])
    .nice();

  var yScale = d3
    .scaleLinear()
    .domain(d3.extent(data[0].entries, yValue))
    .range([height, 0])
    .nice();
```
Daarna hebben we de mvg aangemaakt met de D3.
Daarna hebben we een clipPath aangemaakt die zorgt dat de cirkels niet buiten de assen zichtbaar worden.
Daarna worden de assen aangemaakt met D3. Daarnaast worden die assen in een groepen gezet die met D3 zijn aangemaakt.
```js

  var svg = d3
    .select("#app")
    .append("svg")
    .attr("width", width + margin.left + margin.right)
    .attr("height", height + margin.top + margin.bottom)
    .attr("class", "scotter-plot")
    .append("g")
    .attr("transform", "translate(" + margin.left + "," + margin.top + ")");

  svg.append("defs").append("clipPath")
    .attr("id", "clip")
    .append("rect")
    .attr("width", width)
    .attr("height", height);

  var xAxis = d3
    .axisBottom(xScale)
    .ticks(10)
    .tickSize(-height);

  var yAxis = d3
    .axisLeft(yScale)
    .ticks(10)
    .tickSize(-width);

  var gX = svg
    .append("g")
    .attr("class", "x-axis")
    .attr("transform", "translate(0," + height + ")")
    .call(xAxis);

  var gY = svg
    .append("g")
    .attr("class", "y-axis")
    .call(yAxis);
```
Bovendien worden de alle points(cirkels) in een groep gezet die samen met clipPath werkt om ervoor te zorgen dat er geen points buiten de assen zichtbaar worden.
Daarna worden de points aangemaakt als cirkels die krijgen de data mee en elke cirkel representeert een zorgbedrijf. Elke cirkel heeft twee events mousemove en mouseleave die ervoor zorgen dat de tooltip zichtbaar wordt op hover en dat de transitie werkt.
```js
  var pointgroup =
    svg.append('g')
    .attr("clip-path", "url(#clip)")
    .style("z-index", 10)
    .classed("points_g", true);

  var points =
    pointgroup
    .selectAll("circle")
    .data(data[0].entries)
    .enter()
    .append("circle")
    .attr("class", function (d) {
      if (d.zorgsoort == 1) {
        return "bg-one circle"
      } else if (d.zorgsoort == 2) {
        return "bg-two circle"
      } else if (d.zorgsoort == 3) {
        return "bg-three circle"
      } else if (d.zorgsoort == 4) {
        return "bg-four circle"
      } else if (d.zorgsoort == 5) {
        return "bg-five circle"
      } else if (d.zorgsoort == 6) {
        return "bg-six circle"
      } else if (d.zorgsoort == 7) {
        return "bg-seven circle"
      };
    })
    .style("opacity", function (d) {
      if (typeof d.omzet != "number") {
        return 0
      } else if (typeof d.winst != "number") {
        return 0
      };
    })
    .on("mouseleave", function (d) {
      tooltip
        .style("opacity", 0)

        points.style("opacity", 1)
        this.setAttribute("style", "opacity: 1; stroke-width: 0; stroke: black;")

    })
    .on("mousemove", function (d) {
      tooltip
        .style("left", d3.event.pageX + "px")
        .style("top", d3.event.pageY - 150 + "px")
        .style("opacity", 1)
        .style("display", "inline-block")
        .html("<h3> " + (d.naam) + "</h3>" +
          "<span>Plaats :</span>   " + (d.plaats) + "<br>" +
          "<span>Concerncode :</span>   " + (d.concerncode) + "<br>" +
          "<hr>" +
          "<h4> Soort zorg </h4>" +
          "<span>Gehandicaptenzorg :</span>   " + (d.gehandicapten) + "<br>" +
          "<span>Geestelijkegezondheidszorg :</span>   " + (d.geestelijk) + "<br>" +
          "<span>Thuiszorg :</span>   " + (d.thuiszorg) + "<br>" +
          "<hr>" +
          "<h4> Cijfers uit   " + (d.jaar) + "</h4>" +
          "<span>Omzet :</span>   " + (d.omzet) + "<br>" +
          "<span>Winst :</span>   " + (d.winst) + "<br>" +
          "<span>Personeelskosten :</span>   " + (d.personeelskosten) + "<br>" +
          "<span>Winst percentage :</span>   " + (d.perc_winst) + "%<br>" +
          "<span>Loon percentage :</span>   " + (d.perc_loon) + "%<br>"

        );
        points.style("opacity", .2)
        this.setAttribute("style", "opacity: 1; stroke-width: 3; stroke: black;")

    });

  points.transition()
    .duration(500)
    .attr("cy", d => yScale(yValue(d)))
    .attr("cx", d => xScale(xValue(d)))
    .attr("r", "5");
```
De onderste code zijn genomen van de volgende [voorbeeld](https://bl.ocks.org/aleereza/d2be3d62a09360a770b79f4e5527eea8)
Deze code zorgt dat er gezoomd kan worden in de schatterplot en de assen meeupdaten tijdens het zoomen. Daarnaast wordt de positie van de cirkels meeverandert tijdens het zoomen.

```js
  // Pan and zoom
  var zoom = d3.zoom()
    .scaleExtent([.5, 100])
    .extent([
      [0, 0],
      [width, height]
    ])
    .on("zoom", zoomed);

  svg.append("rect")
    .attr("width", width)
    .attr("height", height)
    .style("fill", "none")
    .style("pointer-events", "all")
    .attr('transform', 'translate(0,0)')
    .lower()
    .call(zoom);

  function zoomed() {
    // create new scale ojects based on event
    var new_xScale = d3.event.transform.rescaleX(xScale);
    var new_yScale = d3.event.transform.rescaleY(yScale);
    // update axes
    gX.call(xAxis.scale(new_xScale));
    gY.call(yAxis.scale(new_yScale));
    points.data(data[0].entries)
      .attr("cy", d => new_yScale(yValue(d)))
      .attr("cx", d => new_xScale(xValue(d)))
  }
}


export {
  scotterPlot
};
```
