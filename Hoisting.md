## Hoisting
Functies en variabelen zijn Hoisted (getakeld) in Javascript. Hoisting binnen Javascript is dat declaraties naar het begin van een scope verplaatst worden (globaal of lokaal)
Dit komt neer op dat je je variabele kunt aanmaken, nadat deze al in gebruik genomen is. Dit betekend dat waar de functie of variabele ook gedeclareerd wordt, ze 'opgehezen' worden naar de top van hun scope, ongeacht of het een global of local scope betreft. Vandaar de term 'hoisting' alsof het aan een kraan door de scope getild wordt.

Het is wel een feit dat hoisting de declaratie verplaatst en niet de toewijzing van value. 

### Voorbeeld - Niet nodig gehad, dus een ander voorbeeld dan uit eigen code
```
function hoist() {
  a = 20;
  var b = 100;
}

hoist();

console.log(a);
/*
Bereikbaar als een globale variabele buiten de functie om

Uitkomst: 20
*/

console.log(b);
/*

Omdat het al gedeclareerd is, is het beperkt tot de scope van de hoist() functie.
Je kunt het niet oproepen/loggen buiten de grenzen van de hoist()-functie.

Uitkomst: ReferenceError: b is not defined

*/

```

Zoals ik aangaf zijn alle variabelen en functies declaraties gehoist naar de top van hun eigen scope. Ook worden declaraties van variabelen al behandeld voordat er code wordt uitgevoerd.

Aan de andere kant bestaan ongedeclareerde variabelen niet, totdat ze gebruikt worden bij het uitvoeren. Daarom geeft het toevoegen van waarde het aan als een globale variabele als de code uitgevoerd wordt. Dit betekend dat alle variabele zonder value globale variabelen zijn.

Zie voorbeeld hierboven.




***

### Bronnen

* Wikipedia-bijdragers. (2021, 17 juni). Hoisting. Wikipedia. https://nl.wikipedia.org/wiki/hoisting
* MDN Web Docs. (2021, 17 juni). MDN-webdocumenten. https://developer.mozilla.org/nl/
* JavaScript Hoisting (2021, 17 juni). W3schools. https://www.w3schools.com/js/js_hoisting.asp