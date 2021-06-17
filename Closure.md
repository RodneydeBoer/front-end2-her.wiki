## Closure
Closure in Javascript betekend dat als je 2 functies genest in elkaar hebt, de scope van de binnenste functie toegang heeft tot the scope van de buitenste functie.

### Voorbeeld - Heb dit niet toe hoeven passen bij eigen code.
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

Binnen javascript is het niet mogelijk om private variabelen te realiseren. Binnen dit concept van closure is het mogelijk om variabelen in overkoepelende functies te declareren die in de global scope niet bruikbaar zijn maar wel binnen de functions binnen de overkoepelende functie-scope. Het werken met closure zorgt ervoor dat veel variabelen geheim blijven. Hier wordt closure dan ook vaak voor gebruikt. 

### Bronnen

* Wikipedia-bijdragers. (2021, 17 juni). Closure. Wikipedia. https://nl.wikipedia.org/wiki/Closure
* MDN Web Docs. (2021, 17 juni). MDN-webdocumenten. https://developer.mozilla.org/nl/
*JavaScript Closures in 6 Minutes (2021, 17 juni). Freecodecamp. https://www.freecodecamp.org/news/learn-javascript-closures-in-n-minutes/