## Dag 5 Maandag
* Formulier maken met react app
* Ophalen van json string via de react app

### Formulier React app
Via een youtube [Tutorial](https://www.youtube.com/watch?v=Atbc4zwzSCE)
Is het gelukt om een formulier te maken waarbij de waardes direct en na 'submit' worden opgeslagen. Deze waardes zullen de input worden voor de search in de data base. 

#### SPARQL in React app
Doormiddel van voorschreven code (te vinden op het slack: tech-track kanaal) heb ik door een paar aanpassingen te maken een connectie kunnen maken met de data base en deze ook weer te geven (als json) in de react app. 

```
const el = document.querySelector('p')
const url ="https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-31/sparql"
//Note that the query is wrapped in es6 template strings to allow for easy copy pasting
const query = `
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?datum ?imgUrl ?titel WHERE {
 ?cho dct:created ?datum.
 ?cho dc:title ?titel.
 ?cho edm:isShownBy ?imgUrl .
  
} LIMIT 10
`
runQuery(url, query)

function runQuery(url, query){
  //Test if the endpoint is up and print result to page 
  // (you can improve this script by making the next part of this function wait for a succesful result)
  fetch(url)
    .then(res => el.innerText = "Status of API: " + res.status)
	// Call the url with the query attached, output data
	fetch(url+"?query="+ encodeURIComponent(query) +"&format=json")
	.then(res => res.json())
	.then(json => {
	console.log(json)
	console.table(json.results.bindings);
	el.textContent = JSON.stringify(json.results)
	})
}
```

Het ophalen van de waardes uit de Array en deze op een juiste manier te presenteren in de web app is nog niet gelukt. 

## Dag 6 Dinsdag
* SPARQL query uitgezocht
* Content ophalen uit SPARQL en weergeven in de pagina
* Hoe React echt werkt
* Routing 

#### SPARQL query uitgezocht 
Het is mij nu gelukt om de juiste SPARQL query op te zetten waarbij het uit 5000 objecten een random object weer geeft, het randomise van object gebeurt met de volgende code (deze code heb ik overgenomen van Kyle aan de hand van uitleg van zijn kant en de volgende [Link](https://github.com/kylebot0/frontend-applications/blob/master/client/src/app.js): 
``` fetch(url + "?query=" + encodeURIComponent(query) + "&format=json")
          .then(res => res.json())
          .then(json => {
            let results = json.results.bindings;
            let itemArray = [];
            for(let i = 0; i < 10; i++){
              var item = results[Math.floor(Math.random() * results.length)];
              itemArray.push(item);
            }
```
De SPARQL query die ik nu gebruik ziet er als volgt uit: 
``` const query = 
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
```

## Content ophalen uit SPARQL en weergeven in de pagina
Door op Slack te kijken, te zien hoe een ander dit had gemaakt en met behulp van Tomas is het gelukt om de opgehaalde data weer te geven op de pagina, de code ziet er nu zo uit:

```
class Object extends Component {
    state = {
      stage: 0,
      render: {
      img: "",
      title: "",
      description: "",
      date: ""
    }
    };
    
  
  componentDidMount() {
  
    const url ="https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-31/sparql"
    //Note that the query is wrapped in es6 template strings to allow for easy copy pasting
    const query = `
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
    `
    const runQuery = (url, query) => {
        // Call the url with the query attached, output data
        fetch(url + "?query=" + encodeURIComponent(query) + "&format=json")
          .then(res => res.json())
          .then(json => {
            let results = json.results.bindings;
            let itemArray = [];
            for(let i = 0; i < 10; i++){
              var item = results[Math.floor(Math.random() * results.length)];
              itemArray.push(item);
            }
            console.log(itemArray);
            this.setState({
             
                img: item.imgUrl.value,
                title: item.titel.value,
                date: item.datum.value,
                description: item.tekst.value
              
            });
          });
      }
      runQuery(url, query)
    };

    render() {
      
    return (
      <div className="App">
      <h1>{this.state.title}</h1>
      <p>{this.state.date}</p>
      <p>{this.state.description}</p>
      <img src={this.state.img}></img>
```

De values worden nu opgeslagen in een state, dit moet echter probs zijn. 

## Hoe React echt werkt
Door met Tomas te praten, uit te tekenen en vragen te stellen aan Sjoerd (Voorhoede) heb ik een beter begrip gekregen van de werking van een framework en in dit geval ook React. Het lijkt echter wel elke keer net buiten mijn reach van full understanding te zitten. Op het moment dat ik een ding snap komen er weer 20 nieuwe bij die waar ik geen understanding van heb. 

De globale werking is mij nu wel duidelijk; Components.

## Routing 
Het is gelukt om een Route te installeren en een path op te zetten:
```
import { Route, Link, BrowserRouter as Router } from "react-router-dom";

       <Router>
            <Route exact path="/" component={ Form } />
            <Route path="/Object" component={ Object } />
       </Router>
```
Form component wordt gebruikt op de 'homepage' vandaar de '/'

## Dag 7 Woensdag
* Data overbrengen/ opslaan in state
* Rout via button gefixed
* Styling web app

## Data overbrengen / opslaan in state
De bedoeling van de app is dat een persoon zijn gegevens kan invullen, dat deze worden gebruikt voor de search, dat deze gegevens worden opgeslagen en weer worden weergeven. 

## Rout via button gefixed
Het lukte telkens niet om de route via de onclick te fixen; dit bleek niet te lukken omdat er al een functie in de weg zat bij deze button. 

Door een Link tag te plaatsen om de button heen met hierin to="/Object" lukte het wel. 

Echter bleek dit niet de juiste methode te zijn. Dorus die er was om mensen voor React te helpen kwam met een voor mij ingewikkelde echter juiste code waarbij zowel de ingevoerde data wordt mee genomen als het Routing gebeurt op de ene Onclick button: 

```
export default class Form extends React.Component {
  state = {
    firstName: "",
    lastName: "",
    email: "",
    redirect:false
  };

  onSubmit = (e) => {
    this.setState({redirect:true})
    this.props.verwerk(this.state);
  }
  render() {
    if(this.state.redirect===true){
        return <Redirect push to="/Object" />
    } 
    else{

    return (
      <div className="Form">
       <form>
        <ul>
           <li>
            <button onClick={e => this.onSubmit(e)}>Find my object</button>
           </li>
         </ul>
       </form>
      </div>
```
Hij had deze code gevonden via de volgende [Link](https://stackoverflow.com/questions/29244731/react-router-how-to-manually-invoke-link)

## Styling web app
Een onderwerp waarvan ik dacht dat het mij makkelijker zou afgaan dan de rest. Dit bleek niet het geval; React heeft weer zijn eigen manieren om de Styling te doen. Zo kun je bijvoorbeeld niet zomaar een lokale img inladen maar moet je daarvoor de volgende code toepassen: 

```
 <img src={require('./Components/Images/07.jpg')}/>
```

Als je een background wilt laten veranderen op het in laden van een nieuwe component gaat dit alsvolgt:
```
 render() {
      document.body.style.backgroundColor = "black";
```

Na veel proberen en falen met als voorbeeld voor elke component een eigen style sheet inladen. Heb ik er voor gekozen om 1 style sheet te hebben waarbij ik Div's aanroep als ik iets specifieks wil veranderen.

## Dag 6 Donderdag
* .gitignore gifixed
* Uitzoeken hoe een state over te brengen van 1 component naar ander
* Styling verder aangepast (buttons en form)
* Readme gemaakt


## .gitignore gifixed
In het begin van het project snapte ik niets van GitHub; de werking, waarom het handig was en dus ook niet hoe ik een .gitignore aanmaak. (Stond ook als een van de issues aangemaakt door Giovanni.) Nu wordt het mij steeds meer duidelijk hoe de werking er van is en is het dus gelukt om een werkende .gitignore te maken. 

Het probleem was dat ik al de files had ge-pushed naar Github waardoor ik eerst alles eraf heb moeten hallen. 
Dit heb ik gedaan met de volgende code omschreven op [Stackoverflow](https://stackoverflow.com/questions/19663093/apply-gitignore-on-an-existing-repository-already-tracking-large-number-of-file)
```
git rm -r --cached .
```
Removes everything from the index, then just run:
```
git add .
```
Commit it
```
git commit -m ".gitignore is now working"
```

Hiervoor had ik al mijn .gitnore ingevuld:
```
node_modules/react/.DS_Store
node_modules
package-lock.json
index.js

# dependencies
/.pnp
.pnp.js

# misc
.DS_Store
.env.local
.env.development.local
.env.test.local
.env.production.local
```

## Uitzoeken hoe een state over te brengen van 1 component naar ander
Gedurende deze dag ben ik lange tijd bezig geweest met het uitzoeken hoe ik de ingevulde data vanuit component Form kan overbrengen naar component Object. Deze data bestaat uit een array met daarin onder andere de voornaam en achternaam van de gebruiker. Het is eerder wel gelukt deze data over te brengen naar App.js. Die uitkomt in de volgende functie en het juiste weergeeft in de console.log:
Code uit component Form
```
state = {
    firstName: "",
    lastName: "",
    email: "",
    redirect:false
  };

  // Veranderd de state van redirect van in eerste instantie false naar true; waardoor de Route werkt
  onSubmit = (e) => {
    this.setState({redirect:true})
    this.props.verwerk(this.state); // Plaatst de waarde van this.state in verwerk; een functie in App.jss te vinden
  }
```
Waarna in App.js
```
 verwerk = (data)=>{
      console.log(data)
  }
          <Router>
                <Route exact path="/" component={()=> <Form verwerk={this.verwerk} />} />
          </Router>
```
Op deze manier werkt het dus. Alleen is deze data niet op te halen wanneer component Object is geladen. 
Na meerdere personen hierover gevraagd te hebben heb ik het tot mijn frustratie links laten liggen omdat het te veel tijd in nam.

## Styling verder aangepast (buttons en form)
Kleine aanpassingen aan de stijl van de app. Zoals het juist positioneren van content en kleur gebruik/vorm van de buttons.

## Readme gemaakt
Aan het eind van de dag ben ik begonnen met het maken van de Readme file. Omdat ik dit nog niet eerder heb gedaan heb ik hiervoor gekeken naar uitingen van klasgenoten en het volgende [Template](https://gist.github.com/PurpleBooth/109311bb0361f32d87a2). Wat ik heb geleerd is hoe je deze opzet maakt met links naar de betreffende onderwerpen. Ook hoe je een image upload en gebruikt in de content; uploaden via issue en dan het volgende in de tekst: 

```
![Object page](https://user-images.githubusercontent.com/14195114/67972637-5eff2800-fc0f-11e9-9802-104d22060551.png
```


