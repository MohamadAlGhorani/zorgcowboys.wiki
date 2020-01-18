De update functie die het mogelijk maakt dat je aan de hand van de slider de scatterplot wordt aangepast:

We hebben een eventlistenr on change aan de slider. Hieronder zie je de code van de ```yearSlider```. als verandering wordt geweeest op dat slider wordt de value van de slider opgeslagen in een variabel die later wordt gebruikt om de jaar data van de scatterplot te bepalen.
```js
slider.addEventListener('change', function () {
      var xMenuValue = document.querySelector(".xMenu").value;
      var yMenuValue = document.querySelector(".yMenu").value;

      console.log(yMenuValue)
      console.log(xMenuValue)

      var yValue = d => d[yMenuValue];
      var xValue = d => d[xMenuValue];
      var slider = document.querySelector('.slider');
      var sliderValue = slider.value;
```
Hieronder updaten we de x en y scale aan de hand van de nieuwe waarde van x en y. Daarna worden de assen geüpdated. 
```js

    var xScale = d3
        .scaleLinear()
        .domain(d3.extent(data[sliderValue].entries, xValue))
        .range([0, width])
        .nice();

      var yScale = d3
        .scaleLinear()
        .domain(d3.extent(data[sliderValue].entries, yValue))
        .range([height, 0])
        .nice();

      var xAxis = d3
        .axisBottom(xScale)
        .ticks(10)
        .tickSize(-height);

      var yAxis = d3
        .axisLeft(yScale)
        .ticks(10)
        .tickSize(-width);

      var gX = d3.select(".x-axis")
        .call(xAxis);

      var gY = d3.select(".y-axis")
        .call(yAxis);


```
Vervolgens geven we de nieuwe data mee aan de cirkels.
Door``` .data() .enter() .append() , merge() .exit() .remove()``` is het mogelijk om de points te updaten elke keer iets verandert in dat menu.
```js

   var points =
        d3.selectAll("circle")
        .data(data[sliderValue].entries)

      points.enter()
        .append("circle")
        .merge(points)
        .attr("class", function (d) {
          if (d.zorgsoort == 1) {
            return "bg-one"
          } else if (d.zorgsoort == 2) {
            return "bg-two"
          } else if (d.zorgsoort == 3) {
            return "bg-three"
          } else if (d.zorgsoort == 4) {
            return "bg-four"
          } else if (d.zorgsoort == 5) {
            return "bg-five"
          } else if (d.zorgsoort == 6) {
            return "bg-six"
          } else if (d.zorgsoort == 7) {
            return "bg-seven"
          };
        })
        .style("opacity", function (d) {
          if (typeof d.omzet != "number") {
            return 0
          } else if (typeof d.winst != "number") {
            return 0
          };
        })
      // .attr("cy", d => yScale(yValue(d)))
      // .attr("cx", d => xScale(xValue(d)))
      // .attr("r", "5")
      // .on("mouseleave", function (d) {
      //   tooltip
      //     .style("opacity", 0)
      //
      //     points.style("opacity", 1)
      //     this.setAttribute("style", "opacity: 1; stroke-width: 0; stroke: black;")
      //
      // })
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
              "<span>Omzet per FTE :</span>   " + (d.omzet_fte) + "<br>" +
              "<span>Winst percentage :</span>   " + (d.perc_winst) + "%<br>" +
              "<span>Loon percentage :</span>   " + (d.perc_loon) + "%<br>"

            );
          points.style("opacity", .2)
          this.setAttribute("style", "opacity: 1; stroke-width: 3; stroke: black; transition: ease all .5s")
        })
        .on("click", function (d) {
          d3.select('.saved-list').append('li')
            .style("left", d3.event.pageX + "px")
            .style("top", d3.event.pageY - 150 + "px")
            .style("opacity", 1)
            .style("display", "inline-block")
            .attr("class", "data-list")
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
              "<span>Omzet per FTE :</span>   " + (d.omzet_fte) + "<br>" +
              "<span>Winst percentage :</span>   " + (d.perc_winst) + "%<br>" +
              "<span>Loon percentage :</span>   " + (d.perc_loon) + "%<br>" +
              "<div class='remove-list'>close</div>"

            );
          closeButtons = document.querySelectorAll('.remove-list');
          console.log(closeButtons)
          if (closeButtons) {
            console.log('click-me')
            for (var i = 0; i < closeButtons.length; i++) {
              closeButtons[i].addEventListener('click', function () {
                console.dir(this);
                this.parentElement.remove();
              })
            }
          }
        });
      points.transition()
        .duration(500)
        .attr("cy", d => yScale(yValue(d)))
        .attr("cx", d => xScale(xValue(d)))
        .attr("r", "5");

      points.exit().remove();
```
Hieronder zie de update functie voor de inzoomen en uitzoomen.
Deze moet mee geüpdated worden zodat je kan inzoomen of uitzoomen na een verandering in de mneu's.
Deze code geldt hetzelfde op de ```yMneu```
```js
var zoom = d3.zoom()
        .scaleExtent([.5, 100])
        .extent([
          [0, 0],
          [width, height]
        ])
        .on("zoom", zoomed);

      d3.select("svg")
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
        points.data(data[sliderValue].entries)
          .attr("cy", d => new_yScale(yValue(d)))
          .attr("cx", d => new_xScale(xValue(d)))
      }

    })
```