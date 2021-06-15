## Wat is progressive enhancement?
Progressive enhancement is een term binnen development dat er voor zorgt dat websites en webapplicaties die geavanceerde technologieën gebruiken wel zullen werken in browsers waarin deze functies niet worden ondersteund.

Bij progressive enhancement wordt van een website of webapplicatie eerst een basisversie gemaakt die ook werkt voor bezoekers met verouderde browsers of devices die surfen terwijl technieken zoals JavaScript niet mogelijk zijn.. Extra functies die de UX en de werking van de interface uitbreiden worden toegevoegd als laag bovenop de basisversie.

### Hoe ga ik het toepassen?
Ik ga het toepassen door een basis validatie met css te doen als er css aanwezig is. Als er javascript actief is wil ik het registratieformulier progressive disclosure tonen, dus valideren met javascript en aan de hand daarvan pas het tweede deel van het formulier tonen als het eerste deel goed is ingevoerd. Ook werk ik met local-storage, indien javascript beschikbaar is, dus aan de hand van de ingevoerde data kan ik écht valideren of het juist is. Bijvoorbeeld een verificatie van wachtwoord en email en de error tonen in een berichtenbalk (zie voorbeeld)


### Voorbeeld - Alles uit
Als CSS en JS uit staan kun je je gegevens invoeren en als de vereiste onderdelen compleet zijn, door naar de volgende pagina. Zie screenshot hieronder

![Voorbeeld - alles uit](https://user-images.githubusercontent.com/37179947/122053940-81938400-cde7-11eb-8083-4ce2df3d26c0.png)


### Voorbeeld - Alleen JS uit
Als javascript uit staat, kun je nog steeds valideren, maar dit keer wat uitgebreider. Als er nog geen input in de velden staat, zijn de velden oranje om het aan te geven. Zodra de JUISTE waarde (zoals email bij email) wordt ingevoerd, veranderen de randen naar groen om aan te geven dat het gevalideerd is.

![Voorbeeld - JS uit](https://user-images.githubusercontent.com/37179947/122054260-cb7c6a00-cde7-11eb-8df0-bf8877810165.png)



### Voorbeeld - Alles aan
Omdat ik werk met localstorage kan ik echt de ingevoerde data valideren. Als je een verkeerde email invoerd, maar het wachtwoord bestaat wel krijg je onderstaande error. Bij beiden fout of een verkeerd wachtwoord, ontvang je een andere error. Ook heb ik de login-button gedisabled als er nog geen valide input in zit. Dit om fouten te voorkomen

![Voorbeeld - Alles aan](https://user-images.githubusercontent.com/37179947/122054501-07afca80-cde8-11eb-9356-713ce52b7093.png)




De bovengenoemde voorbeelden heb ik door de hele feature toegepast. Bij het registreren verbergt hij de submit button en het laatste deel van het formulier, als het eerste deel nog niet compleet/valide is. Ook kun je niet registreren als je al een account hebt.