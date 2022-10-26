# Vervoerregio Amsterdam
Ik heb gekozen voor de website van de Vervoerregio Amsterdam, omdat ik nu ook met een ander project van hun bezig ben.

## De score van ligthouse:
<img src="https://user-images.githubusercontent.com/112860052/197734971-cc3918ba-2bb7-472b-b090-9168fda0c51f.png" widht="50%">

Volgens de extensie van lighthouse heeft de website van de Vervoerregio Amsterdam de volgende problemen:

* Het heeft geen duidelijke namen voor de verschillende aria labels die worden gebruikt.
* Er is geen duidelijke naam aan de linkjes gegeven.
* De heading elementen staan niet in een goede volgorde.

***

### De problemen uitgelegd:
* De namen van de aria labels geven geen duidelijk verschil aan in de verschillende is geen duidelijk verschil in de aria labels, daardoor noemt de voorlees software waarschijnlijk verschillende aria labels bij de zelfde naam.
* De linkjes hebben geen duidelijke naam, hiermee wordt bedoelt dat als een voorlees software de pagina gaat voorlezen dat zodra die bij een link aankomt die heel onduidelijke informatie gaat geven.
* De heading elementen staan niet op de juiste volgorde, en worden niet gebruikt zoals het hoort. Zo worden er h5 en h6 verkeerd om gebruikt en kan je beter op een andere manier de kopjes gebruiken zodat het duidelijker is.

### De problemen oplossen:
* Je zou dit kunnen oplossen door bijvoorbeeld heel duidelijk aan te geven waar je bent en wat het doet zoals in dit voorbeeld 
  ```css 
  aria-label="Dit is het menu knopje, klik voor het menu"
  ```
* Om een duidelijkere naam aan een link te kunnen geven moet je een alt toevoegen waarin duidelijk staat wat er gaat gebeuren en wat het is waar die link voor staat.
* Wat je hiervoor zou kunnen doen is in plaats van H6 of H5 te gebruiken een aparte class kunnen maken voor de teksten die je groter wilt zodat het normaal wordt gelezen en het duidelijker is om aan te geven.

***

## De handmatige test
Voor de handmatige test heb ik een andere website gekozen aangezien de website van Vervoerregio Amsterdam al heel goed was. Daarom heb ik een andere website gekozen die wat minder goed toegankelijk is.

### Navigeren met toetsenbord
Bij sommige elementen wordt het niet duidelijk gemaakt wat er wordt geselecteerd, hierdoor is het lastig te zien waar je je nou precies op de pagina bevind. Verder werkt het wel goed met het gebruiken van tab om naar het volgende element te gaan en vervolgens met enter ook de pagina te bezoeken.

### De pagina beluisteren met screenreaders
Tijdens het doorgaan van de pagina met een screenreader merkte ik dat het eigenlijk best onduidelijk was aangegeven wat wat allemaal is. Zo werden bijvoorbeeld sommige delen niet benoemd of hoor je alleen dat het een `link` element is. 

### Testen op interactieve elementen 
Er zijn best veel niet-interactieve elementen, de menubalk werkt bijvoorbeeld prima. Maar er zijn ook bepaalde onderdelen die je wel met de muis kan gebruiken of die je kunt lezen maar die niet naar boven komen met een screenreader.

### Headings en landmarks testen
De site is niet lekker opgebouwd, alles staat in een main div. Er wordt dus geen gebruikt gemaakt van articles. Het is opgebouwd uit een header, main en footer.

Er wordt ook gebruikt gemaakt van h1 en h5, het is dus duidelijk wat belangrijk is en wat zij willen laten zien aan de bezoeker. Maar met een screenreader is moeilijk om door de pagina heen te gaan omdat je eigenlijk alleen een header, main en footer hebt.

## Conclusie
Een score van 95% is een hoge score die je kunt krijgen voor toegankelijkheid, iemand 
Met een score van 95% is veel te verbeteren op deze site voor toegankelijkheid, iemand die geen muis kan bedienen zal niet door de website heen kunnen. Doordat er geen goede alt attributes zijn is het erg vervelend dat de screenreader hele broncode van de img voor gaat lezen.

Het is dus in het algemeen lastig om door de website heen te gaan, omdat het niet goed is opgebouwd.