## Dag 2 Dinsdag
Vandaag zijn er veel termen voorbij gekomen waar van ik geen weet heb. Het eerste gedeelte was te begrijpen maar naarmate de dag, werd het voor mij lastiger te volgen. Vandaar dat mijn onderzoek gericht is op de basics.

### Onderzoek; Waarom Frameworks ?

#### Voorgeschreven code
JS frameworks are collections of JavaScript code libraries that provide developers with pre-written JS code to use for routine programming features and tasks—literally a framework to build websites or web applications around. [Source](https://skillcrush.com/2018/07/23/what-is-a-javascript-framework/)

#### Makkelijk update baar
Creëert een Virtual DOM;
When you make an update to that content, instead of rendering the entire element again, a “diffing” algorithm would create a virtual DOM map of the new content, compare it to the old one, and then only update the things that changed. [Source](https://gomakethings.com/when-you-actually-should-use-a-javascript-framework/)

#### Werkt met Modules
Losse stukken code die aangeroepen worden. Iets aanpassen breekt niet de hele code. 

## Dag 3 Woensdag
* Concept bedenken en uitwerken
* Introduction to Javascript codecademy 

### Concept web app

![Concept img](https://user-images.githubusercontent.com/14195114/67990072-10fd1b00-fc35-11e9-95f6-d5646a1d6426.png)
#### Doelgroep
Studenten MBO/HBO/Universiteit

#### Doel applicatie
Gebruiker kennis laten maken met objecten en daarmee culturen waar ze in eerste instantie juist geen inter- esse mee hebben.

Connectie creeëren tussen gebruiker en objecten.

#### Methode
Doormiddel van vragen de gebruiker koppelen aan een object.
Objecten + gekoppelde namen weer- geven op homepage.
(Gebruiker descriptie laten schrijven.)

#### Valkuilen
Zwaar beladen objecten; religieus, racistisch, oorlogsobjecten, politiek.


### Introduction to Javascript codecademy 
* Functions
* Arrow functions
* Const & let

## Dag 4 Donderdag
* Introduction to Javascript codecademy 
* Setup React app

### Introduction to Javascript codecademy 
* Arrays
* Scoping
* Update Elements
* .length/ .push / .split

Het leren van de basic javascript gaat goed echter te langzaam. Als ik kijk naar wat er uiteindelijk moet worden opgeleverd is het verschil zeer groot. De focus wordt nu weerlegt naar het opzetten van React en het werken hiermee. 

### Setup React app
Instellen/installeren van de React app.

Ondanks de in eerste instantie onbegrip over React en de werking hiervan, ging het installeren ervan zeer voorspoedig. Ik heb hiervoor gebruik gemaakt van de volgende [Tutorial](https://www.youtube.com/watch?v=1MCW8pjYL3o&list=PLwscDIRkIGjmu4R6GgAe-XHtFwS7q5xEH&index=40&t=245s )

## Dag 5 Vrijdag
* Opzetten React app met form
* SPARQL juiste search bepalen
* Tutorial React (hurdle them library)

## Opzetten React app met form
Voor een beter begrip te krijgen van de werking van React en om alvast een goede stap te zetten naar het eindproduct, heb ik gebruik gemaakt van de volgende [Tutorial](https://www.youtube.com/watch?v=qH4pJISKeoI&list=PLwscDIRkIGjmu4R6GgAe-XHtFwS7q5xEH&index=38&t=0s)


Hierin wordt laten zien hoe je met gebruik van React een simpel formulier kan opzetten. Door dit stap voor stap te volgen is het gelukt om in mijn App een formulier te krijgen waarbij de naam zowel als de achternaam ingevoerd kan worden. De volgende stap is om deze data 'op te slaan' en te gebruiken op de volgende pagina. 

## SPARQL juiste search bepalen
Omdat ik alleen wil zoeken in objecten is het nog lastig te bepalen hoe ik dit eruit kan krijgen. Ik heb een stuk SPARQL overgenomen via slack overgenomen om hier mee te testen en te kijken of na het aanpassen hiervan ik de juiste objecten kan ophalen.: 

```PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX hdlh: <https://hdl.handle.net/20.500.11840/termmaster>
# http://hdl.handle.net/20.500.11840/termmaster15202 - voorouderbeelden
SELECT ?cho ?type ?title ?placeName ?description ?imageLink WHERE {
      <https://hdl.handle.net/20.500.11840/termmaster7745> skos:narrower* ?place .
      ?place skos:prefLabel ?placeName .
 VALUES ?type { "Voorouderbeelden" "Voorouderbeeld" "voorouderbeelden" "voorouderbeeld" }
     ?cho dct:spatial ?place ;
       dc:type ?type ;
       dc:title ?title ;
       dc:description ?description ;
         edm:isShownBy ?imageLink
}
GROUP BY ?place ?placeName