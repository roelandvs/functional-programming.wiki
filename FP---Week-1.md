# Ma 19-10 
## Doel
Het leren over het blok en wat we gaan doen. De specifieke case kennen en de planning.

## Gedaan/Problemen
Ik heb de colleges gevolgd en ben gaan kijken door de datasets om een leuk inzicht te vinden. Verder heb ik ook een git repo aangemaakt.

## Geleerd
- Case van de Volkskrant leren kennen
- Zoek vanuit je interesse een inzicht

<br>

# Di 20-10 
## Doel
Vandaag had ik als doel om mijn JS en git kennis weer te verfrissen en om een JSON bestand met de survey data in te laden in mijn JS bestand, zodat ik kon gaan beginnen met filteren van de oog kleur kolom.

## Gedaan/Problemen
Ik heb opgezocht hoe ik een JSON bestand kan inladen op in een lokaal JS bestand. Ik dacht dat het handig was om `fetch()` hier voor te gebruiken. Ik bleef echter errors krijgen in de console zoals `Fetch API cannot load`. Op dit moment ging ik meerdere JS onderdelen door elkaar halen (het was de eerste dag JS sinds een lange tijd).

Om de API in te laden maakte ik een package.json aan en heb ik vervolgens de Fetch package geïnstalleerd en deze vervolgens ingeladen in mijn JS bestand met `import API from 'fetch-api';`. Hier heb je natuurlijk alleen iets aan als je NodeJS gebruikt, maar ik gebruik JS in de browser. 

Het was de eerste dag dus niet gelukt om het JSON bestand in te laden. Het college van Robert later op de dag maakte dit wel duidelijk.

## Geleerd
- Fetch werkt alleen als je http/https in de url hebt
- Het verschil weer begrepen tussen JS in de browser en in Node
- JS/git kennis weer een beetje verfrist
- Een JSON bestand kan je omzetten tot een JS bestand en dit via HTML toegankelijk maken voor andere JS bestanden.

<br>

# Wo 21-10
## Doel
Vandaag wilde wederom het JSON bestand kunnen inladen en gaan beginnen met het opschonen van de data in de survey, en het beter begrijpen van de informatie van het college van Laurens in de ochtend. 

## Gedaan/Problemen
Tijdens het volgen van het college van Laurens werd het mij duidelijker hoe ik het JSON bestand kon inladen en dat er verschillende manieren waren om door de data te loopen om een specifieke waarde zoals `oogKleur` uit het object te kunnen krijgen. Zelf was ik alleen bekend met de standaard `for loop`, dus ik wilde meerdere manieren leren en begrijpen om de key `oogKleur` uit het survey object te halen. 

Ik heb mij gefocust op: 
- `for loop` (al bekend) 
- `for-in loop`
- `for-of loop`
- `.map`

### For loop
```js
let surveyData = data;
let oogKleurAntwoord = [];

for (var i = 0; i < surveyData.length; i++) {
  oogKleurAntwoord.push(surveyData[i].oogKleur.toUpperCase().replace(/ /g, ''));
};
```
De normale for loop was al bekend en gelijk gelukt. Hierbij loop je door het `surveyData` object door de variabele `i` telkens een te verhogen totdat `i` groter is dan het aantal properties is `surveyData`. De uitkomsten van de loop worden vervolgens in de array `oogKleurAntwoord` gepusht.

### For-in loop
```js
let surveyData = data;
let oogKleurAntwoord = [];

for (answer in surveyData) {
  oogKleurAntwoord.push(surveyData[answer].oogKleur.toUpperCase().replace(/ /g, ''));
}
```
Een for-in loop is bijna een andere manier van de for loop schrijven waarbij `answer` dient als een vervanging van de variabele `i`. Als je `answer` dus in een `console.log` plaatst zie je dat `answer` een variabel is die steeds optelt. Een voordeel van `for-in` t.o.v een normale `for` loop is dat je niet zelf hoeft te noteren tot welke waarde van de `answer` variabele er geteld moet worden. Je kunt echter een `for-in` loop alleen gebruiken bij het loopen over objecten aangezien het over de `key` properties loopt. Het is dus niet te gebruiken voor arrays.

### For-of loop
```js
let surveyData = data;
let oogKleurAntwoord = [];

for (answer of surveyData) {
  oogKleurAntwoord.push(answer.oogKleur.toUpperCase().replace(/ /g, ''));
};
```
Bij for-of dient `answer` niet als een cijfer die loopt door het object, maar weergeeft het gelijk de waardes. Als je dus `answer` in een `console.log` stopt krijg je gelijk de waarde van de key, en niet de index. Een `for-of` loop is dus wel te gebruiken om de waardes uit een array te krijgen.
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration

### Map
```js
const oogKleurAntwoord = surveyData.map(answer => answer.oogKleur.toUpperCase().replace(/ /g, ''));
```
`Map` maakt een nieuwe array aan door de `key` en `value` van een object te onthouden. In deze gemaakte array worden de values geplaatst die je specificeert. Zo wordt er hier een array gemaakt met de waarde van `oogKleur` in hoofdletters, en worden alle spaties ook vervangen door niets. De werking van `.map` begrijp ik nog niet helemaal exact, maar ik kan het wel gebruiken.

Het inladen van de `oogKleur` kolom is dus gelukt, en ik heb vandaag ook het eerste deel gefilterd. Tot nu heb ik alleen de juiste hexadecimale waardes er uit gefilterd met deze code:
```js
let juisteHexWaardes = [];
let onjuisteHexWaardes = [];

for (kleurHex of oogKleurAntwoord) {
  if (kleurHex.startsWith('#') === true && kleurHex.length === 7) {
       juisteHexWaardes.push(kleurHex);
     } else {
  }
};
```

Verder ben ik begonnen met bedenken hoe ik de mensen die een correcte hex waarde zonder '#' hebben ingevoerd te checken en om ze om te zetten naar een correcte waarde. Als tip heb ik van Jonah gekregen om te kijken naar `parseInt`. 

Ook had ik wat problemen met mn lokale directory correct te plaatsen op github, omdat ik pushte naar de master branch. De master branch heet alleen niet meer zo op github vanwege het verband met slavernij. Nu heet de master branch de main branch.

## Geleerd
- Verschillende manieren van loopen door een `object`
- Het bestaan van functies als `.toUpperCase` en `.replace`
- Het gebruik van `.map`, moet het wel beter leren begrijpen
- Het bestaan van `.parseInt`
- De opbouw van hexadecimale getallen
- De hernoeming van de master branch
- `git push -u origin <branchnaam>` om vaste branch in te stellen waar je naar pusht

<br>

# Do 22-10
## Doel
Ik had vandaag als doel om de kolom van oogkleur helemaal op te schonen.

## Gedaan/Problemen
Ik heb vandaag `parseInt` gebruikt om te controleren of de hex een geldige waarde is (gedeeltelijk) met deze code:
```js
for (kleurHex of oogKleurAntwoord) {
	if (kleurHex.startsWith('#') === true && kleurHex.length === 7 && parseInt(kleurHex.slice(1, 3), 16) <= 255) {
		juisteHexWaardes.push(kleurHex);
	} else if (kleurHex.length === 6 && parseInt(kleurHex.slice(0, 2), 16) <= 255) {
		juisteHexWaardes.push('#'.concat(kleurHex));
	} else {
		onjuisteHexWaardes.push(kleurHex);
	};
};
```
`parseInt` zet hexadecimale characters om naar gehele (RGB) waardes. De hex code bestaat uit telkens koppels van 2 characters die de R, G en B  waardes weergeven. Met de index van 16 geef je aan dat het gaat om hexadecimale 'nummers' (De 16 characters van hex: 0-9 en A-F). Dus ik controleer hier alleen alleen of de eerste 2 characters van de hex code valide zijn. Bedacht later dat dit beter met regEx kon, maar ik vind dit ook wel leuk.

Hierna ben ik verder gegaan met de laatste foute ingevulde waarde waar een persoon een verlepte RGB waarde heeft ingevoerd: "RGB(139.69,19)" met zowel een punt als een comma. Dit heb ik opgelost door met regEx alleen alle cijfers die elkaar opvolgen er uit te halen.
```js
let juisteHexWaardes = [];
let onjuisteHexWaardes = [];

//for (kleurHex of oogKleurAntwoord) {
//	if (kleurHex.startsWith('#') === true && kleurHex.length === 7 && parseInt(kleurHex.slice(1, 3), 16) <= 255) {
//		juisteHexWaardes.push(kleurHex);
//	} else if (kleurHex.length === 6 && parseInt(kleurHex.slice(0, 2), 16) <= 255) {
//		juisteHexWaardes.push('#'.concat(kleurHex));
	} else if (kleurHex.includes('RGB') === true) { 
		let rgbKleur = kleurHex.match(/(\d[\d]*)/g);
//	} else {
//		onjuisteHexWaardes.push(kleurHex);
//	};
};
```
Wat de RegEx hier doet is alle getallen uit kleurHex halen. \d = digit, []wat daarna mag komen, *herhaal eeuwig totdat '[]' niet klopt. Je krijgt dus vervolgens `console.log(rgbKleur);  // ["139", "69", "19"]`. Vervolgens moeten de waardes in een functie gestopt worden die RGB om zet naar hex. Deze functie heb ik online gevonden. Deze functie heb ik deels aangepast. 

Mijn code was vervolgend dit:
```js
const oogKleurAntwoord = surveyData.map(answer => answer.oogKleur.toUpperCase().replace(/ /g, ''));

let juisteHexWaardes = [];
let onjuisteHexWaardes = [];

for (kleurHex of oogKleurAntwoord) {
	if (kleurHex.startsWith('#') === true && kleurHex.length === 7 && parseInt(kleurHex.slice(1, 3), 16) <= 255) {
		juisteHexWaardes.push(kleurHex);
	} else if (kleurHex.length === 6 && parseInt(kleurHex.slice(0, 2), 16) <= 255) {
		juisteHexWaardes.push('#'.concat(kleurHex));
	} else if (kleurHex.includes('RGB') === true) { 
		let rgbKleur = kleurHex.match(/(\d[\d]*)/g);

		juisteHexWaardes.push(rgbToHex(rgbKleur[0], rgbKleur[1], rgbKleur[2]));
	} else {
		onjuisteHexWaardes.push(kleurHex);
	};
};

//between "----" code from https://www.w3docs.com/snippets/javascript/how-to-convert-rgb-to-hex-and-vice-versa.html
//----
function componentToHex(c) {
  let hex = c.toString(16);

  if (hex.length == 1) {
  	hex = "0" + hex;
  } else {
  	hex;
  };

  return hex.toUpperCase();
};

function rgbToHex(r, g, b) {
  return "#" + componentToHex(r) + componentToHex(g) + componentToHex(b);
};
//-----
```
Deze code gaf geen correcte uitkomst, en ik begreep niet helemaal waarom. Vincent van Leeuwen en Jonah Meiers keken naar mijn code en vonden mijn fout. De variabele rgbKleur geen numbers returnt, maar strings. Deze moest omgezet worden naar numbers, en zij gaven mijn het advies om dit met Number() of + te doen. 

Door deze lijn code toe te voegen werkte mijn code helemaal 
```js
rgbKleur = rgbKleur.map(kleur => Number(kleur));
```

## Geleerd
- `parseInt` gebruiken
- een basic RegEx deel begrijpen
- Bestaan van `Number()`

<br>

# Vr 23-10
## Doel
Wiki en README maken.

## Gedaan/Problemen
Ik heb de standups van deze week en heb onderzoek over meerdere loops genoteerd.

## Geleerd
- Markdown kennis verfrist

