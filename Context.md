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


