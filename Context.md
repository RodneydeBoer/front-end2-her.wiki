## Context
Context is de globale context waarin de javascript code wordt uitgevoerd.Scope en context worden vaak door elkaar gehaald maar zijn totaal anders. Scope heeft te maken met je script zelf en context gaat over de gehele omgeving, bijvoorbeeld je browser. Javascript kan in verschillende contexten worden uitgevoerd. Een voorbeeld is in de browser. Als je javascript code runt binnen de browser blijft het ook binnen de lijnen van de browser, dus de context is de browser. Hier kun je de term 'THIS' voor gebruiken

### This
Deze term binnen je code verwijst naar de context waarin je je op dat moment bevind. Als wij dus in de browser gaan werken zit je meestal binnen de context 'window' maar je kunt hier ook 'this' voor gebruiken, omdat this verwijst naar de huidige context, dus naar window. Als je bijvoorbeeld console.log(this) doet krijg je het window object terug. Let hier wel op als je NodeJS gebruikt. Deze code wordt vaak uitgevoerd vanaf een server, dus niet lokaal in je browser. Dit betekend dat de context en dus ook 'this' anders zijn. Als je in je Server-side script verwijst naar 'this' verwijst het vaak naar je console of proces, omdat dat de context is op dat moment.

### Voorbeeld 1
```
const naam = 'Rodney'

if (naam === window.naam) {
  console.log('Hey Rod') // geeft als resultaat 'Hey Rod' 
}
```
_Hierboven in voorbeeld 1 zie je dat de variabelen naam en window.naam hetzelfde zijn. Als javascript een script uitvoer, maakt het een uitvoer-context aan. In dit geval binnen de browser. Als je het script voor de eerste keer runt, controleert het de context(omgeving) waarin het zich moet uitvoeren. In dit geval is het in de browser, dus er wordt een globale object WINDOW gemaakt. Naam valt binnen deze scope, dus vandaar dat je het op deze manier kunt oproepen._

### Voorbeeld 2
```
const naam = 'Rodney'

if (naam === this.naam) {
  console.log('Hey Rod') // geeft als resultaat 'Hey Rod' 
}
```
_Hierboven in voorbeeld 2 zie je er eigenlijk precies dezelfde code staat als bij voorbeeld 1, alleen gebruiken wij nu this. Binnen deze situatie betekend this hetzelfde als window, omdat wij het in de browser uitvoeren, dus window de context is en this hiernaar verwijst. Het resultaat is precies hetzelfde._


## Context veranderen
Om de context te veranderen binnen javascript kun je daar 3 methoden voor gebruiken, namelijk call() / apply() / bind()

### Call 
Met call kun je een functie binden aan een object, bijvoorbeeld het toewijzen van this. Het eerste argument dat call gebruikt is de context die je wilt gebruiken. Achteraf kun je een flink aantal waardes gebruiken, gescheiden door een komma.
```
foo.call(context, waarde1, waarde2, waarde3 );
```

### Aply 
Apply lijkt heel erg op Call maar heeft 1 groot verschil. Apply ondersteunt alleen 2 argumenten, namelijk context en array
```
foo.apply( context,[waarde1, waarde2, waarde3]);
```

### Bind 
Returned een functie die permanent gebonden is aan het eerste argument van 'Bind', ongeacht van hoe de functie wordt gebruikt. Bind invoked het binden van iets niet gelijk, maar het geeft eerder een functie terug die wij later kunnen uitvoeren.
```
let obj = {name: 'test'};
// deze geeft undefined

let foo = function(a) {
  return this.name + a;
};
// Geeft ook undefined
foo.call(obj, 'er')
// geeft "tester"
foo.apply(obj, ['ing'])
// geeft "testing"
let bar = foo.bind(obj
// geeft undefined
bar ('er)
"tester
```

***

## Bronnen

* Gupta, D. (2019, 26 december). Understanding Javascript ‘this’ keyword (Context) - Towards Data Science. Medium. https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786
* Understanding Context (2021, 17 juni). Kevin Chisholm. https://blog.kevinchisholm.com/javascript/context-object-literals/
* MDN Web Docs. (2021, 17 juni). MDN-webdocumenten. https://developer.mozilla.org/nl/

