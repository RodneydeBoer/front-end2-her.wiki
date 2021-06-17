# Scoping


***

## Wat is het?
Scope is de huidige context van de uitvoering. Het beheert de context waarin een variabele en toewijzing zichtbaar of bruikbaar is. Simpelere uitleg is dat scope de beschikbaarheid van een variabele bepaald. Binnen javascript heb je verschillende soorten scopes. De meest bekende zijn block/function- en global scope. 

### 1. Global scope
Een variabele zit in een **globale scope** als het aangemaakt wordt en definieert wordt buiten alle functies en blocks om. Deze variabele kan overal gebruikt worden vanaf iedere functie of locale scope.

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


### 2. Function/block scope
Een variabele zit in een *Function/block scope* als het aangemaakt en defineert wordt binnen een functie of block (if else bijvoorbeeld). Deze variabelen zijn niet aan te roepemn buiten de functie of block om, dus vandaar deze term. 

**Function scope in eigen code**

```
function check() {
    let storedEmail = localStorage.email;
    let storedPw = localStorage.pw;

    if (existingAccount == true) {
        notification.classList.replace('none', 'block');
        if (email.value == storedEmail && password.value == storedPw) {
            location.href = 'Pages/readytostart.html';
        } else if (email.value !== storedEmail && password.value == storedPw) {
            email.classList.add('wronginput');
            notification.classList.add('error');
            notification.innerHTML = "Email not recognized";
        } else if (email.value == storedEmail && password.value !== storedPw) {
            password.classList.add('wronginput');
            notification.classList.add('error');
            notification.innerHTML = "Wrong password";
        } else {
            email.classList.add('wronginput');
            password.classList.add('wronginput');
            notification.classList.add('error');
            notification.innerHTML = "Account not found. Please create one";
        }

    } else {
        notification.classList.add('error');
        notification.classList.replace('none', 'block');
        notification.innerHTML = "No existing account, please create one";
        location.href = 'https://rodneydeboer.github.io/front-end2-her/';
    }
};
```

_Hierboven zie je een voorbeeld van hoe je 2 variabelen als function scope aan maakt. Zie StoredEmail + stored Pw. Deze 2 variabelen heb ik alleen binnen deze functie nodig, dus is het veiliger om deze ook alleen hier aan te maken, zodat je geen conflicten krijgt._

**Block scope - Geen eigen voorbeeld mogelijk**

```
if (naam != naam) {
  const naam = 'Rodney'
  console.log(naam) // Geeft: 'Rodney'
}

console.log(naam) // ReferenceError: naam is not defined

```
_Hierboven zie je een voorbeeld van hoe je een block scope gebruikt. Variabele 'naam' is nergens anders nodig, dus wordt puur binnen dit block aangemaakt en gebruikt. Je ziet dat als je de variabele aanroept buiten het block, dat het niet gedefineerd is, omdat hij het niet kan ophalen, omdat deze buiten het block niet bestaat._
***


## Bronnen

* Wikipedia-bijdragers. (2021, 17 juni). Closure. Wikipedia. https://nl.wikipedia.org/wiki/Closure
* MDN Web Docs. (2021, 17 juni). MDN-webdocumenten. https://developer.mozilla.org/nl/