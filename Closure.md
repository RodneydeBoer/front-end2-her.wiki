## Closure

Een closure is eigenlijk niets meer of minder dan een functie in een functie. Deze inner functie heeft toegang tot de parameters en variabelen van de outer functie. Dit noem je de scopechain. Dit  Bovendien blijft de staat bewaard, zelfs als de externe functie klaar is. Het volgende voorbeeld laat zien hoe dat in de praktijk werkt. Closure heeft dus ook te maken met de andere onderwerpen uit mijn wiki. 

Binnen de term closure zitten 3 soorten scopechains:
* Toegang tot eigen scope - Variabelen zijn declareert tussen de curly brackets 
* Toegang tot de variabelen van outer functies 
* Toegang tot de globale variabelen (zie Scope in wiki)

### Voorbeeld - Heb dit niet toe hoeven passen bij eigen code.
```
function outer() {
   let b = 40;

   function inner() {
         let a = 60; 
         console.log(a+b);
    }
   return inner;
}
```

Je ziet hierboven 2 functies staan:
* Een **outer** functie "outer" die variabele 'B' bevat en de 'inner' functie moet returnen
* Een **inner** functie "inner" die variabele 'A' bevat en toegang heeft binnen de outer functie tot variabele 'B'. Dit komt dankzij een vorm van scope, namelijk de lexical scope + de term closure. 

## Toelichting
De inner functies heeft tot toegang tot de variabelen van de overkoepelende functie door closures in Javascript. In andere worden behoudt de inner functie de scopechain van de overkoepelende (outer) functie als de outer functie wordt uitgevoerd en de inner functie dus toegang heeft tot de variabelen van de outer functie.

In het voorbeeld hierboven zie je dat de inner functie de waarde van variabele 'B' had bewaard toen de outer() functie werd uitgevoerd en hij bleef dit bewaren (closure).

Het verwijst nu naar zijn scopechain en detecteert dat het de waarde van variabele 'B' binnen zijn eigen scopechain heeft, omdat de waarde van 'B' bewaard is gebleven binnen een closure toen de outer() functie werd uitgevoerd.

Javascript weet dus dat de waarde van variabele 'A' 60 is en variabele 'B' 40 is en kan dus de a+b uitrekenen.

Dit kun je verifiëren door code toe te voegen aan bovenstaand voorbeeld

### Voorbeeld
```
function outer() {
   let b = 40;

   function inner() {
         let a = 60; 
         console.log(a+b);
    }
   return inner;
}

let c = outer();

console.dir(c) // Hiervoor moet je console.dir() gebruiken ipv console.log()
```

Als je deze functie nu uitvoert in de console van je browser krijg je onderstaand screenshot als resultaat

![closure](https://user-images.githubusercontent.com/37179947/123390920-bcda4380-d59b-11eb-8808-69cc4d04e31c.png)

Je ziet hier dat de waarde van variabele 'B' bewaard is gebleven in de closure, zelfs nadat de outer() functie al uitgevoerd is.


Kijk nu opnieuw naar de definitie van closure en test of je het nu makkelijker kunt begrijpen.

De 3 scopechains bij het voorbeeld waren
* Toegang tot de eigen scope - Variabele 'A'
* Toegang tot de outer functie variabele - variabele 'B' die bewaard wordt
* Toegang tot globale variabelen (zie uitleg over Scope)

### Bronnen
* Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Medium. https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4
* Wikipedia-bijdragers. (2021, 17 juni). Closure. Wikipedia. https://nl.wikipedia.org/wiki/Closure
* MDN Web Docs. (2021, 17 juni). MDN-webdocumenten. https://developer.mozilla.org/nl/
*JavaScript Closures in 6 Minutes (2021, 17 juni). Freecodecamp. https://www.freecodecamp.org/news/learn-javascript-closures-in-n-minutes/