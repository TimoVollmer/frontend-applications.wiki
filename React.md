## Inhoud
- [Keuze framework](#Keuze-framework)
- [Onderzoek React](#Onderzoek-React)
  - [Groepsonderzoek](#Groepsonderzoek) 
  - [Wie zit er achter React](#Wie-zit-er-achter-React)
  - [Hoe React werkt](#Hoe-React-werkt)
- [Working with React](#Working-with-React) 
  - [Installeren React](#Installeren-React)
  - [Making of](#Making-of)
    - [Components](#Components)
    - [Formulier](#Formulier)
    - [Dynamic content](#Dynamic-content)
    - [Routing](#Routing)
    - [Styling](#Styling)
- [Mijn ervaring met React](#Mijn-ervaring-met-React)

# Keuze framework
Een belangrijk vereiste en methode voor het project van onze web app was het gebruik van een framework. Dit om het process te versnellen en om te leren het gebruik van frameworks te kunnen toepassen. Tijdens de opgave van onze keuze had ik nog geen goed besef van frameworks laat staan welke fijn is om mee te werken. Ik hoorde er twee langskomen vanuit de rest van de groep: React & Vue. Mijn keuze viel op React omdat Vue al vol zat.

# Onderzoek React

## Groepsonderzoek
Na het ingedeeld zijn in de framework groepen werd er gevraagd om eerst een onderzoek te doen naar het betreffende framework. Ieder in het team nam een onderdeel op zich, omdat ik nog vrij onwetend was over wat een framework precies inhield ben ik dat gaan onderzoeken. Hieronder vind je het onderzoek gedaan door het hele React team:

## Waarom Frameworks?

### Voorgeschreven code
JS frameworks are collections of JavaScript code libraries that provide developers with pre-written JS code to use for routine programming features and tasks—literally a framework to build websites or web applications around. [Bron](https://skillcrush.com/2018/07/23/what-is-a-javascript-framework/)

### Makkelijk te updaten
Creëert een Virtual DOM; When you make an update to that content, instead of rendering the entire element again, a “diffing” algorithm would create a virtual DOM map of the new content, compare it to the old one, and then only update the things that changed. [Bron](https://gomakethings.com/when-you-actually-should-use-a-javascript-framework/)

### Werkt met Modules
Losse stukken code die aangeroepen worden. Een component aanpassen betekent dat niet de hele code/applicatie breekt.

## JSX (Javascript xml)

JSX is zowel geen String als HTML. JSX is een syntax uitbreiding op javascript en lijkt een beetje op een templating Engine. JSX helpt je bij het schrijven van HTML binnen react.

Jsx in react is niet verplicht. De meeste mensen kiezen ervoor om met JSX te werken omdat JSX als een visuele hulpmiddel dient wanneer je binnen javascript werkt.

JSX word uiteindelijk gecompileerd naar javascript. Dit houdt dus in dat je conditionele logica kan gebruiken binnen jsx

JSX representeert objecten.

### Populariteit

Benefits:

* Clean programming
* Strong community (loads of packages)
* Fast performance (virtual dom)
* Popularity:
* Ranks #3 in most popular frameworks (2018)
* Ranks #2 in most loved frameworks/libraries/tools
* Ranks #1 in most wanted frameworks/libraries/tools
* stateofjs.com survey (2018):
* 64.8% used React and would use it again
* 6.7% of users would not use it again

## Virtual DOM

### Real DOM vs virtual DOM

De real DOM is de normale DOM die wordt ingeladen als je een webpagina laadt. React heeft een virtuele DOM, dit houdt in dat wanneer je een state aanmaakt in React dat die state kan veranderen. Elke keer wanneer iets de state update, dan update alleen de virtual DOM en niet de real DOM.

### Render

render () is waar de UI wordt bijgewerkt en weergegeven. render () functie is het punt van binnenkomst waar de boom met React-elementen wordt gemaakt. Wanneer een status of object binnen de component wordt bijgewerkt, retourneert render () een andere structuur met React-elementen. Als de setState () binnen het component gebruikt wordt, detecteert React onmiddellijk de statusverandering en wordt de component opnieuw weergegeven.

## React Components

React is een declaratieve, efficiënte en flexibele JavaScript-bibliotheek om gebruikersinterfaces te bouwen. Hiermee kan je complexe UI's samenstellen uit kleine en geïsoleerde stukjes code die "componenten" worden genoemd.

Een component neemt parameters op, genaamd props (kort voor 'properties'), en als dit uitgevoerd wordt dan krijg je een hiërarchische lay-out die verdeeld wordt in content blokken. De uitvoering wordt gedaan door de render methode.

### React & het MVC verhaal

Wat is MVC? MVC is een design pattern gebruikt in webtoepassingen en software om systeemlogica op te delen in 3 “interconnected” elementen.

### Model

The central component of the pattern. It is the application's dynamic data structure, independent of the user interface.[5] It directly manages the data, logic and rules of the application. View Any representation of information such as a chart, diagram or table. Multiple views of the same information are possible, such as a bar chart for management and a tabular view for accountants. Controller Accepts input and converts it to commands for the model or view.[6]

### Hoe verschilt MVC met de architectuur van React

React maakt gebruik van een architectuur genaamd FLUX. Flux werkt iets anders dan het MVC model, maar er zijn wel veel overeenkomsten. De developers van React beweren dat het model niet MVC is, maar vele ontwikkelaars beweren juist dat dit een van de eerste juist geïmplementeerde MCV modellen is.

Het belangrijkste verschil is het volgende:

### MVC:

FLUX: “Here, view talks to a component called Dispatcher through actions. Actions are generated through user-generated events like click or keypress. Dispatcher figures out what data this action needs to update and sends it to the Application Store for further processing. Application Store contains all the state information of the application. It can also communicate with the server for updates. Updates to the store are listened by the View which in turn updates itself.”

## Separation of rendering & logic

Deze react guide legt alles duidelijk uit op het gebied van rendering & logic, dus je kunt eigenlijk beter deze guide volgen

Rendering en logic liggen dichtbij elkaar in React. Elements zijn de kleinste bouwblokken binnen React applicaties. “Unlike browser DOM elements, React elements are plain objects, and are cheap to create. React DOM takes care of updating the DOM to match the React elements.” React elements zijn immutable, wanneer ze gecreëerd worden kun je hierna niet meer de attributen of children aanpassen React update alleen de data/elementen die veranderd zijn sinds de vorige update.

### Voordelen React:

* Virtual DOM maakt de UX een stuk makkelijker, hierdoor kunnen developers er sneller in werken.
* In react kan je werken met components, wat dus ervoor zorgt dat veranderingen op de child, geen invloed hebben op de parent.

### Nadelen React:

* Veel boilerplate code nodig om een project op te zetten.
* React leunt op JSX, hiervoor is wat meer kennis voor nodig dan Vue bijvoorbeeld.

### Voordelen Vue:

* De boilerplate van vue is maar 18kb, erg klein dus.

### Nadelen Vue:

* Is over het algemeen wat makkelijker te leren dan React.

## Wie zit er achter react
Een simpele google search geeft het volgende aan:
React is a JavaScript library for building user interfaces. It is maintained by **Facebook** and a **community of individual developers and companies**. React can be used as a base in the development of single-page or mobile applications, as it is optimal for fetching rapidly changing data that needs to be recorded. [Wikipedia](https://en.wikipedia.org/wiki/React_(web_framework))

### Ethische kwestie
Naar mijn mening kun je het gebruik van een framework zien als het gebruik van het OV. Het maakt niet echt uit wat de motieven zijn van het bedrijf (bijvoorbeeld NS die het doet om geld te verdienen). Het werkt niet helemaal goed; je moet vaak wachten. Maar je komt uiteindelijk waar je moet zijn. They got it, you need it. Natuurlijk is dit een zeer matige vergelijking; een bedrijf als NS heeft hele andere intenties dan een bedrijf als Facebook. Maar toch voelt het zo voor mij. Ik gebruik iets wat dan wel van hen uitkomt en ik sta zeker niet achter de motieven of Facebook an sich. Echter vind ik dat het gebruik van iets wat zij hebben gemaakt los staat van hun gedachten goed. If anything kun je eindelijk iets terug nemen wat van hun is en gebruiken voor iets 'goeds'.

Als er een framework zou zijn waarbij de motieven van de creators wel goed zijn; een groep developers is die het doet omdat ze het tof vinden en andere willen helpen, zou ik daar uiteraard wel voor kiezen. Als ik hiervoor zou moeten betalen vind ik dat oké, mits ze garanties kunnen geven op het volgende: goede support (documentatie & tutorials), dat ze updates blijven verschaffen, er goed wordt nagedacht over de frontend side.

## Hoe React werkt
**React** the game is in de name. Het is als ware regels op zetten van hoe onderdelen komen te werken en eruit zien. De input van deze onderdelen komen uit een centraal punt waardoor alles in sync werkt. Wordt de input (data) aangepast dan reageert het hierop door de componenten aan te passen met de nieuwe data. 

### Hoe components worden ingeladen en gebruikt 
Components zijn als het ware bouwstenen. Hieruit bouw je je applicatie op. in tegen stelling tot een echte bouwsteen kun je deze hergebruiken op verschillende plekken. Je kunt zelfs deze components gebruiken in andere components.
```javascript
import React, { Component } from 'react'

class MijnComponent extends React.Component {
  render() {
    return (
      <div>
        
      </div>
    )
  }
}

export default MijnComponent
```
Het inladen ervan gebeurt als volgt:
```javascript
import MijnComponent from './Components/MijnComponent';
```
Nu kun je het component overal in de app aanroepen via:
```javascript
<MijnComponent />
```
### De werking van state & props 
React maakt gebruik van een virtuele DOM. Dat wil zeggen dat de HTML onderdelen als het waren worden gecreëerd in de browser. Het handige hieraan is dat wanneer je state of props aanpast (data in een component) deze ook in de browsers wordt laten zien met de geüpdate data. Zonder dat je hiervoor de hele pagina hoeft te herladen.

#### Wat is state? 
De state is uniek aan elk component. In deze state kun je data stoppen maar er ook uithalen.
Hieronder zie je een voorbeeld van het gebruik van een state:
```javascript
import React from 'react';
  
class MijnComponent extends React.Component {
  state = {
      firstName: "Timo"
    };
  }
  render () {
    return (
    <h1> Mijn naam is {this.state.firstName} </h1>
  );
  }
}
// Uitkomst
Mijn naam is Timo
```
#### Props
Met props kun je als het ware een component customizable maken. Bijvoorbeeld als we een component hebben met voor naam en daar onder geboorte jaar:
```javascript
class MijnComponent extends React.Component {
  render () {
    return (
      <div>
      <h1>Timo</h1>
      <p>1994</p> 
      </div>
   );
  }
}
```
Dit component is nu niet aanpasbaar en zal altijd het zelfde laten zien. Als we dit een aanpasbaar component willen maken doen we het volgende:
```javascript
class MijnComponent extends React.Component {
  render () {
    return (
      <div>
      <h1>{this.props.firstName}</h1>
      <p>{this.props.dateOfBirth}</p> 
      </div>
  );
  }
}
// Als we dit component willen gebruiken kun je de waarde mee geven bij het aanroepen van het component
<MijnComponent firstName="Timo" dateOfBirth="1994" />
<MijnComponent firstName="Boris" dateOfBirth="1972" />
<MijnComponent firstName="Peter" dateOfBirth="1989" />
```
Uitkomst:

# Timo
1994

# Boris
1972

# Peter
1989

### Het verschil
Props zijn variabele mee gekregen van 'parent component'. State zijn variabele in een component.

## Working with React
Werken met React begon voor mij als een lastige opgaven en het leek te veel om te begrijpen. Ik ben tegen verscheidenen dingen aangelopen tijdens het gebruik hiervan. Het is wel gelukt om het meeste van wat ik wilde gebruiken in mijn web app te realiseren. Hieronder vind je het proces: 

### Installeren React
Het installeren van de React app ging zeer voorspoedig. Ik heb hiervoor deze stappen genomen waarbij ik gebruik heb gemaakt van deze [Tutorial](https://www.youtube.com/watch?v=zT62eVxShsY&list=PLwscDIRkIGjmu4R6GgAe-XHtFwS7q5xEH&index=37&t=0s):

In de juiste directory; frontend-applications:
```
npm install
```
Gevolgd door:
```
npx create-react-app
```
Omdat ik de tutorial volgde en een formulier wilde maken heb ik ook een library installed, die bepaalde vormgeving en functies implementeert (mistake numbero uno)
```
npm i material-ui
```
Hierna starte ik de app
```
npm start
```
Ik heb de tutorial nog een tijdje gevolgd om React te leren kennen. 

Al snel kwam ik erachter dat dit formulier niet bruikbaar was voor mijn applicatie. De looks and feel waren vrij goed, het probleem met de gebruikte material-ui library is dat deze nauwelijks aan te passen is. 

### Making of

### Components
Voordat ik verder ging heb ik een plugin geïnstalleerd in Visual Studio Code die het coderen van React vereenvoudigt: [ES7 React/Redux/GraphQL/React-Native snippets](https://marketplace.visualstudio.com/items?itemName=dsznajder.es7-react-js-snippets)

Stel we maken een component aan met de naam Header.js, dan kun je het volgende invoeren:
```javascript
rce
```
Press Enter, en je krijgt:
```javascript
import React, { Component } from 'react'

export class Header extends Component {
    render() {
        return (
            <div>
                
            </div>
        )
    }
}

export default Header
```
Zie dat Header al wordt ingevuld op de juiste plaatsen. 

Om dit component vervolgens te gebruiken in App.js moet je het component eerst importeren:
```javascript
import Header from './Components/Header';
```
Om het te gebruiken in de App.js:
```javascript
return (
      <div className="App">
          <Header></Header>
      </div>
```

### Formulier 
Ik wilde verder gaan met de basics van React te leren maar tegelijk tijd ook progressie maken in het ontwerpen van  de web app. Hiervoor ben ik opzoek gegaan naar een 'clean' way om een formulier te maken. Dat wil zeggen een formulier zonder enig gebruik van een library of looks. Daarbij kwam ik na enig zoeken op de volgende [Tutorial ](https://www.youtube.com/watch?v=qH4pJISKeoI&list=PLwscDIRkIGjmu4R6GgAe-XHtFwS7q5xEH&index=37).
Wat ik hieruit heb geleerd is dit:
```javascript
<li>
    <input
     type="text"
     min="2" 
     max="50"
     name="firstName"
     placeholder="First name"
     value={this.state.firstName} ///Plaatst de ingevoerde waarde in de state firstName
</li>
```
Deze state ziet er dan als volgt uit:
```javascript
export default class Form extends React.Component {
  state = {
    firstName: "",
  };
```
Dit process kun je per invoer veld herhalen.

De values worden nu wel aangepast en in de console.log kun je dit zien. Echter worden ze niet meegegeven aan het volgende component. Door een functie te schrijven, op submit, wordt deze wel mee gegeven:

```javascript
<li>
    <input
     type="text"
     min="2" 
     max="50"
     name="firstName"
     placeholder="First name"
     value={this.state.firstName} ///Plaatst de ingevoerde waarde in de state firstName
     onChange={e => this.setState({ firstName: e.target.value})}/>// geeft de waarde mee via de submit functie
</li>
 
```
De submit functie ziet er dan zo uit:
```javascript
onSubmit = (e) => {
    this.props.verwerk(this.state); // Plaatst de waarde van this.state in verwerk; een functie die in App.js te vinden is
  }
```
De functie uit App.js:
```javascript
verwerk = (data)=>{
      console.log(data)
  }
```
En bij het aanroepen van het component komt het volgende:
```javascript
Form verwerk={this.verwerk}
```
Hoe dit nu echt wordt doorgegeven vind ik lastig om geheel te begrijpen. Ik heb bij dit onderdeel hulp gekregen van de tutorial en Dorus.

### Dynamic content
Als eerst ging ik kijken of mijn endpoint wel juist werkte en of ik een JSON string uit de data base kon ophalen en weergeven in de pagina. Ik vond een code van iemand via slack wat er zo uitzag:  
```javascript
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
Alles werkte, nu ging ik mijn SPARQL query zo aan passen dat ik de juiste objecten zou kunnen vinden:
```javascript
 SELECT ?datum ?imgUrl ?titel ?tekst WHERE {
     ?cho dct:created ?datum.
     ?cho dc:title ?titel.
     ?cho edm:isShownBy ?imgUrl .
      
    } LIMIT 50  
```
Om uit de gevonden objecten één random eruit te halen en dan weergeven op de pagina met titel, image en date created; gebruikte ik het volgende:
```javascript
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
            
            //Zet een state neer; haalt de waarde op uit de array van de betreffende labels
            this.setState({
                img: item.imgUrl.value,
                title: item.titel.value,
                date: item.datum.value,
            });
```
De state:
```javascript
// Stopt de values van de array in het betreffende 'variabele'.
class Object extends Component {
    state = {
      stage: 0,
      img: "",
      title: "",
      date: ""
    };
```
Om dit vervolgens weer te geven op de pagina via:
```javascript
return (
      <div className="App">
            <h1>{this.state.title}</h1>
            <p>{this.state.date}</p>
            <img src={this.state.img}></img>
      </div>         
```
Later heb ik nog description toegevoegd:
```
SPARQL: ?cho dc:description ?tekst.
```
```javascript
this.setState({ description: item.tekst.value
```
```javascript
class Object extends Component {
    state = {
      description: "",
    };
```
En ingevoegd via een:
```javascript
<p>{this.state.description}</p>
```
Dit werkte allemaal goed en ik ondervond hier geen problemen in. Het enige wat er later bij kwam is dat er in de description soms stukken HTML code zitten zoals ```<BR>```

### Routing
In eerste instantie heb ik gewoon gebruik gemaakt van het aanroepen van componenten in mijn App.js. Wat ik wilde is dat je van Form.js werd doorverwezen naar Object.js (waar het object wordt laten zien). Je kan hiervoor gebruik maken van display:none;. In mijn app wilde ik ook waardes meegeven van het ene component naar het andere en het oplossen op de meer 'elegantere' manier. Ik heb er dus voor gekozen dit op te lossen met routing. Hoe dit te doen vond ik [hier](https://www.npmjs.com/package/react-router):

Installeren van routing
```npm
$ npm install --save react-router
```
Het importeren van deze functionaliteit deed ik met
```javascript
import { Route, BrowserRouter as Router } from "react-router-dom";
```
Nu de componenten toevoegen
```javascript
return (
      <div className="App">
          <Router>
                <Route exact path="/" component={()=> <Form verwerk={this.verwerk} />} /> 
                <Route path="/Object" component={ Object } />
          </Router>
      </div>
```
Form heeft is anders geschreven; heeft ```exact path="/"``` omdat dit de start pagina is. Ook heeft deze ```verwerk={this.verwerk}``` om de waardes door te geven die worden ingevuld in Form.js. 

#### Routing via submit button
Het lukte telkens niet om de route via de onclick te fixen; dit bleek niet te lukken omdat er al een functie in de weg zat bij deze button. 

Door een Link tag te plaatsen om de button heen met hierin ```to="/Object"``` lukte het wel. 

Echter bleek dit niet de juiste methode te zijn. Dorus die er was om mensen voor React te helpen kwam met een voor mij ingewikkelde echter juiste code waarbij zowel de ingevoerde data wordt mee genomen als de Routing gebeurt op de ene Onclick button: 

```javascript
export default class Form extends React.Component {
  state = {
    firstName: "",
    lastName: "",
    redirect:false
  };

   // Veranderd de state van redirect van in eerste instantie false naar true; waardoor de Route werkt
  onSubmit = (e) => {
    this.setState({redirect:true})
    this.props.verwerk(this.state); // Plaatst de waarde van this.state in verwerk; een functie in App.js te vinden
  }

  render() {
    document.body.style.backgroundColor = "white";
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
Hij had deze code gevonden via de volgende [Link](https://stackoverflow.com/questions/29244731/react-router-how-to-manually-invoke-link). De werking hiervan werd mij later duidelijk.

### Styling
Een onderwerp waarvan ik dacht dat het mij makkelijker zou afgaan dan de rest. Dit bleek niet het geval; React heeft zijn eigen manieren om de styling te verwerken. Zo kun je bijvoorbeeld niet zomaar een lokale image inladen maar moet je daarvoor de volgende code toepassen: 

```javascript
 <img src={require('./Components/Images/07.jpg')}/>
```

Als je een background wilt laten veranderen op het in laden van een nieuwe component gaat dit alsvolgt:
```javascript
 render() {
      document.body.style.backgroundColor = "black";
```
Na veel proberen en falen met als voorbeeld voor elke component een eigen style sheet inladen. Heb ik er voor gekozen om 2 style sheets te hebben waarbij ik div's met classNames/id's aanroep als ik iets specifiek wil veranderen.

## Mijn ervaring met React
Ik vond het begrip van React en frameworks in het begin moeilijk om volledig te begrijpen. Omdat ik al niet een goede understanding had van de basis van Javascript leek dit heel veel stappen verder op de road te zijn. Naarmate het project is dit begrip steeds meer gegroeid met een hier en daar 'aha' moment waar het kwartje viel. Het vereenvoudigt juist het javascript gedeelte. Het werken met components is fijn en dat het niet compiled als er een fout in zit vond ik eerst zeer vervelend. Ik kreeg hierdoor direct een verhoogd stress level. Maar door goed te kijken naar de fout melding kun je het juist heel gemakkelijk oplossen. Ik ben van mening dat zonder het gebruik van React de app binnen twee weken maken veel lastiger was geweest. 