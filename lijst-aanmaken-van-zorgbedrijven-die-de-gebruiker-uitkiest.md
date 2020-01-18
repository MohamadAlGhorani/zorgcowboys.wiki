Om een lijst te kunnen maken wanneer iemand op een cirkel klikt hebben we een eventlistener gedaan on click. Deze eventlistener wordt getrigerd wanneer iemand op een point(cirkel) clickt. de functie die getrigerd wordt maakt een ```li``` aan en zet de alle waardes en informatie die in de data zijn van dat bedrijf er in. en deze li wordt toegevoegd op een ```ul``` die in de index.html zit.
```js
       points.on("click", function (d) {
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
```
Om de bedrijf van de lijst te verwijderen hebben we een close button aangemaakt voor elke ```li``` en deze closetbutton krijgt een eventlistener die een functie triggert om de ```parentElement``` te verwijderen dus de ```li``` van dat close button.
```js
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
```