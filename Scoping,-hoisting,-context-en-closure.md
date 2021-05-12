# Scoping, hoisting, context en closure


***

## Scoping
De scope in jouw javascript code bepaald waar en wanneer functies, variabelen en objecten bereikbaar zijn bij het runnen van jouw script. Dus de bereikbaarheid van een variabele hangt af van WAAR je hem aanmaakt.

### De 2 verschillende scopes
1.  Een variabele zit in een **globale scope** als het aangemaakt wordt en definieert wordt buiten alle functies. Deze variabele kan overal gebruikt worden vanaf iedere functie of locale scope.

2. Een variabele zit in een **Lokale scope** als het aangemaakt en defineert wordt binnen een functie. Deze variabelen zijn niet bereikbaar buiten de functie, dus vandaar de term lokale scope. 

### Voorbeeld:
```
let GlobaleScope = "Globale scope"

function LokaleScope() {
	let LokaleScope = "Lokale scope";
}
		
console.log(GlobaleScope);
console.log(LokaleScope);
```
_Als je bovenstaande variabelen zou gaan gebruiken in de console.log
Dan krijg je bij de Lokale variabele een error dat deze niet bestaat, omdat hij alleen binnen de functie gebruikt kan worden_


***
## Hoisting
Functies en variabelen zijn Hoisted (getakeld) in Javascript. Hoisting binnen Javascript is dat declaraties naar het begin van een scope verplaatst worden (globaal of lokaal)
Dit komt neer op dat je je variabele kunt aanmaken, nadat deze al in gebruik genomen is.

### Voorbeeld
```
voorbeeld = 2
let voorbeeld;

// wordt door Javascript begrepen als:

let voorbeeld;
voorbeeld = 2;

```



***
## Context
Context heeft te maken met het gebruiken van objecten in Javascript. Je kunt bijvoorbeeld 'this' in een functie gebruiken door context. 'this' verwijst naar de overkoepelende functie waarin het gebruikt wordt. Als je 'this' buiten een functie gebruikt, wordt het window object hiervoor gebruikt.

### Voorbeeld
```
let voorbeeld = {
  leeftijd: 42,
  func: function() {
    return this.leeftijd;
  },
};

console.log(voorbeeld.func());
// Verwachte resultaat: 42
```



***



## Closure
Closure in Javascript betekend dat als je 2 functies genest in elkaar hebt, de scope van de binnenste functie toegang heeft tot the scope van de buitenste functie

### Voorbeeld
```
let maakClosure = function(a) {
  return function (b) {
      return a + b;
  };
};

let closure1 = maakClosure(3);
let closure2 = maakClosure(8);

let x = closure1(4);  // x is nu 7
let y = closure2(4);  // y is nu 12
```
_Hierboven zie je dat (b) toegang heeft tot (a) terwijl ze niet in dezelfde lokale scope zitten._



***


## Bronnen

* Wikipedia-bijdragers. (2021, 12 mei). Closure. Wikipedia. https://nl.wikipedia.org/wiki/Closure
* MDN Web Docs. (2021, 12 mei). MDN-webdocumenten. https://developer.mozilla.org/nl/