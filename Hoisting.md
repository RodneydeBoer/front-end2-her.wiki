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