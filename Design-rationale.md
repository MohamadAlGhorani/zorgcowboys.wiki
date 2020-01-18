We begonnen het project met het onderzoeken van de data. De eerste periode kwam design nog niet ter sprake. 

Toen we een aantal concepten gingen bedenken hielden we in dit vroege stadium nog niet echt rekening met het design. Na meerdere concepten die het uiteindelijk niet zijn geworden kwamen wij met een tool voor Pointer waarin zij de data snel en gemakkelijk kunnen bekijken. Dit is een multifunctionele tool waarin eventueel ook andere data in kan worden geladen.

Eens ons concept duidelijk was konden wij aan de slag met het bedenken en bouwen van deze tool. Wij zijn gestart met de bouw en het inladen van de data. 

Als eenmaal de basis van de tool werkt kan je verder qua stijl en design. Uiteraard hebben we rekening gehouden met de huisstijl van Pointer zelf. 

Onze allereerste versie was een zeer eenvoudig scatterplot, puur om de klant tijdens de pitch een idee te geven welke kant het op zou kunnen gaan. (V1)

![concept presentatie](https://user-images.githubusercontent.com/45425087/72666984-6f0cf380-3a17-11ea-8b1e-b8b2355a01f8.jpg)

Na de pitch kregen we te horen dat er nog veel mag gebeuren qua design, wat we natuurlijk ook wisten. Zo hadden we nog geen labeling en was het puur de basis.

In onze V2 kwam al wat meer detail. Zo kwamen de details van de zorginstelling in beeld en de waarden van de assen. 

![Pointer  Home V1 2](https://user-images.githubusercontent.com/45425087/72666993-877d0e00-3a17-11ea-9f5c-190d484a70e1.png)

Op deze versie kregen we als feedback dat de legenda niet heel duidelijk was, alles was bold en las niet lekker. De cirkels die de zorginstellingen voorstellen mochten dicht. En de jaar slider mag op een andere plaats.

In V3 verwerken wij deze feedback weer. De cirkels gaan dicht. De legenda wordt duidelijker leesbaar door hirarchie en de jaar slider komt boven de visualisatie. 

![Pointer  Select V2](https://user-images.githubusercontent.com/45425087/72667007-a7accd00-3a17-11ea-841f-11dbdbdba0ea.png)

Over deze visualisatie kregen we ook weer wat feedback. Zo mag eigenlijk het hele blok rechts weg en op een andere manier weergegeven worden omdat we dan meer ruimte hebben voor de hele visualisatie. Ook wilden we een raster toevoegen omdat het de data zo makkelijker af te lezen is. 

Dit hebben we toegepast in onze V4.

![Pointer  V3 3](https://user-images.githubusercontent.com/45425087/72667035-e80c4b00-3a17-11ea-888e-5fa98b59a0aa.png)

De kleuren van de dropdown hebben we ook aangepast naar de algehele stijl van de visualisatie en gelijk getrokken met de kleuren van de hover waarin de details over de zorginstelling vermeldt staan.

Na de laatste pitch kregen we nog enkele punten feedback. Zo was de achtergrond niet helemaal duidelijk qua kleur, kan de hover misschien een click worden met waarden onder de visualisatie? En kan er misschien nog wat gedaan worden aan data encoding.

In onze V5 hebben we deze punten weer verwerkt. 

![Pointer  V4 3](https://user-images.githubusercontent.com/45425087/72667055-0e31eb00-3a18-11ea-914c-cb3261ea623f.png)

De achtergrond is nu grijs waardoor alle kleuren van de data er goed uitkomen. De lijnen in het scatterplot zijn nu veel zachter  waardoor het er heel smooth uitziet omdat het zorgt voor meer rust. De legenda rechts hebben we ook weer iets aangepast door ‘m dezelfde kleur te geven als de achtergrond, dit zorgt ook voor meer rust.

Qua visuele encoding, hoe laten we de data er uitzien zodat het perfect de lading dekt, zijn we nog steeds mee bezig. We hebben een aantal mogelijkheden geprobeerd. Wat lastig is in ons geval, is dat wij werken met een scatterplot met daarin duizenden resultaten. Een ingewikkelde vorm wordt in ons geval juist heel onduidelijk. We kunnen ook niet werken met gradients omdat bij ons resultaten over elkaar heen vallen. 

Hier zijn wat mogelijkheden die we hebben geprobeerd.

![Pointer style](https://user-images.githubusercontent.com/45425087/72667067-299cf600-3a18-11ea-9c69-f1650c14db13.png)

![Data encoding](https://user-images.githubusercontent.com/45425087/72667073-3c172f80-3a18-11ea-8246-2bc74b3f3bd1.png)

We hebben drie verschillende soorten zorg. Ieder bedrijf kan zich in één, twee of drie takken van zorg begeven. Geel is gehandicaptenzorg, rood is geestelijke gezondheidszorg en paars is thuiszorg. 

Wat we tot nu toe nog steeds het beste vinden in de gekleurde cirkels die in één, twee of drie parten verdeeld zijn waarin de kleuren voor de soorten zorg staan.

![Pointer style 1](https://user-images.githubusercontent.com/45425087/72667085-58b36780-3a18-11ea-9e87-ff0d54fd3679.png)

Tijdens ons allerlaatste feedback moment kregen we nog een aantal mooie tips mee. 
Zo moesten we de assen in onze visualisatie nog een beetje aanpassen. We hebben nu x1000 op de assen staan zodat niet het hele getal in beeld staat. We hebben een checkboxen/filters toegepast op de soorten zorg. Zodat je deze aan en uit kan zetten en alleen die bepaalde soorten zorg te zien krijgt. We hebben tussen de grote bedrage/getallen punten gezet zodat het duidelijker leesbaar is.
In de hover van de details over de zorginstelling hebben we bij de soorten zorg ook bolletjes met de kleuren toegevoegd die staan voor die specifieke tak van zorg. Zo is het voor de lezer nog duidelijker. Ook hebben we als de bedragen over de zorginstelling zichtbaar worden, die bedragen gekleurd in rood als het ‘verdachte’ bedragen zijn, zo vallen ze direct op. 
Op de assen hebben we een range slider toegevoegd zodat je naar specifieke waarden kan zoeken.

![Pointer  V5 3](https://user-images.githubusercontent.com/45425087/72667097-7bde1700-3a18-11ea-8e3e-a32640262cf4.png)

Daarnaast kregen we als feedback dat het handig zou zijn voor Pointer als we een functie konden maken waarmee ze zorginstellingen kunnen opslaan. Zo kan Pointer de instellingen opslaan die ze hebben bekeken in een lijst om deze gemakkelijk terug te vinden.

Met deze functie om dingen op te slaan hebben we meteen een comment functie bedacht om comments te schrijven waarom je deze instelling op slaat bijvoorbeeld.

![Pointer  V5 4](https://user-images.githubusercontent.com/45425087/72667110-944e3180-3a18-11ea-93d7-5627a1e59bc2.png)

Alle opgeslagen verhalen kunnen ze terug vinden op de Mijn Lijst pagina.
Op deze pagina kunnen ze ook de comments verwijderen of weer toevoegen. Ook kunnen de verhalen weer verwijderd worden.

![Pointer  V5 5](https://user-images.githubusercontent.com/45425087/72667121-a92ac500-3a18-11ea-814e-b4604362bfef.png)







