# Scoping


***

## Wat is het?
Scope is de huidige context van de uitvoering. Het beheert de context waarin een variabele en toewijzing zichtbaar of bruikbaar is. Simpelere uitleg is dat scope de beschikbaarheid van een variabele bepaald. Binnen javascript heb je verschillende soorten scopes. De meest bekende zijn block/function- en global scope. 

### Beschrijving scopes
1.  Een variabele zit in een **globale scope** als het aangemaakt wordt en definieert wordt buiten alle functies en blocks om. Deze variabele kan overal gebruikt worden vanaf iedere functie of locale scope.

Voorbeeld uit eigen code:
```
let submit = document.getElementById('loginBtn';
let email = document.getElementById('email');
let password = document.getElementById('password');


function validateForm() {
    if (email.value && password.value) {
        fieldvalidate = true;
    } else {
        submit.disabled = true
        submit.classList.add('false');
    }
}
```
_Hier zie je een voorbeeld van hoe global scope werkt. De bovenstaande 3 variabelen worden globaal aangemaakt en zijn dus binnen een functie op te roepen. Als je bijvoorbeeld die variabele nergens anders nodig zou hebben, zou het veiliger zijn om deze als function/block scope te gebruiken, zodat hij alleen gebruikt kan worden binnen die specifieke functie waarin het nodig is._



2. Een variabele zit in een **Lokale scope** als het aangemaakt en defineert wordt binnen een functie of block (if else bijvoorbeeld). Deze variabelen zijn niet bereikbaar buiten het , dus vandaar de term lokale scope. 


***


***





***


## Bronnen

* Wikipedia-bijdragers. (2021, 12 mei). Closure. Wikipedia. https://nl.wikipedia.org/wiki/Closure
* MDN Web Docs. (2021, 12 mei). MDN-webdocumenten. https://developer.mozilla.org/nl/