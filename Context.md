## Context
Context is de globale context waarin de javascript code wordt uitgevoerd. Javascript kan in verschillende contexten worden uitgevoerd. Een voorbeeld is in de browser. Als je javascript code runt binnen de browser blijft het ook binnen de lijnen van de browser, dus de context van de browser. Hieronder een voorbeeld

### Voorbeeld
```
const naam = 'Rodney'

if (naam === window.naam) {
  console.log('Hey Rod') // geeft als resultaat 'Hey Rod' 
}
```
_Hierboven je dat de variabelen naam en window.naam hetzelfde zijn. Als javascript een script uitvoer, maakt het een uitvoer-context aan. In dit geval binnen de browser. Als je het script voor de eerste keer runt, controleert het de context(omgeving) waarin het zich moet uitvoeren. In dit geval is het in de browser, dus er wordt een globale object WINDOW gemaakt. Naam valt binnen deze scope, dus vandaar dat je het op deze manier kunt oproepen._

***

## Bronnen

* Understanding Context (2021, 17 juni). Kevin Chisholm. https://blog.kevinchisholm.com/javascript/context-object-literals/
* MDN Web Docs. (2021, 17 juni). MDN-webdocumenten. https://developer.mozilla.org/nl/

