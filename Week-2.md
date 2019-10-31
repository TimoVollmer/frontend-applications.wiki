## Dag 5 Maandag
* Formulier maken met react app
* Ophalen van json string via de react app

### Formulier React app
Via een youtube tutorial: https://www.youtube.com/watch?v=Atbc4zwzSCE
Is het gelukt om een formulier te maken waarbij de waardes direct en na 'submit' worden opgeslagen. Deze waardes zullen de input worden voor de search in de data base. 

#### SPARQL in React app
Doormiddel van voorschreven code (te vinden op het slack: tech-track kanaal) heb ik door een paar aanpassingen te maken een connectie kunnen maken met de data base en deze ook weer te geven (als json) in de react app. 

Het ophalen van de waardes uit de Array en deze op een juiste manier te presenteren in de web app is nog niet gelukt. 

## Dag 6 Dinsdag
* SPARQL query uitgezocht
* Content ophalen uit SPARQL en weergeven in de pagina
* Hoe React omgaat met data
* Routing 

#### SPARQL query uitgezocht 
Het is mij nu gelukt om de juiste SPARQL query op te zetten waarbij het uit 5000 objecten een random object weer geeft, het randomise van object gebeurt met de volgende code: '''  fetch(url + "?query=" + encodeURIComponent(query) + "&format=json")
          .then(res => res.json())
          .then(json => {
            let results = json.results.bindings;
            let itemArray = [];
            for(let i = 0; i < 10; i++){
              var item = results[Math.floor(Math.random() * results.length)];
              itemArray.push(item);
            }'''

De SPARQL query die ik nu gebruik ziet er als volgt uit: 
''' const query = `
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX dc: <http://purl.org/dc/elements/1.1/>
    PREFIX dct: <http://purl.org/dc/terms/>
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    PREFIX edm: <http://www.europeana.eu/schemas/edm/>
    PREFIX foaf: <http://xmlns.com/foaf/0.1/>
    
    SELECT ?datum ?imgUrl ?titel ?tekst WHERE {
     ?cho dct:created ?datum.
     ?cho dc:title ?titel.
     ?cho edm:isShownBy ?imgUrl .
     ?cho dc:description ?tekst.
      
    } LIMIT 5000  
    `'''


## Dag 7 Woensdag
* Data overbrengen/ opslaan in state
* Rerout via button gefixed
* Styling (zie notes)
