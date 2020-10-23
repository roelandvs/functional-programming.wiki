# Ma 19-10 
## Doel

## Gedaan/Problemen

## Geleerd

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

Het inladen van de `oogKleur` kolom is dus gelukt, en ik heb vandaag ook het eerste deel gefilterd. Tot nu heb ik alleen de juiste hexadecimale waardes er uit gefilterd. Verder ben ik begonnen met bedenken hoe ik de mensen die een correcte hex waarde zonder '#' hebben ingevoerd te checken en om ze om te zetten naar een correcte waarde. Als tip heb ik van Jonah gekregen om te kijken naar `parseInt`. 

Ook had ik wat problemen met mn lokale directory correct te plaatsen op github, omdat ik pushte naar de master branch. De master branch heet alleen niet meer zo op github vanwege het verband met slavernij. Nu heet de master branch de main branch.

## Geleerd
- Verschillende manieren van loopen door een `object`
- Het bestaan van functies als `.toUpperCase` en `.replace`
- Het gebruik van `.map`, moet het wel beter leren begrijpen
- Het bestaan van `.parseInt`
- De opbouw van hexadecimale getallen
- De hernoeming van de master branch

# Do 22-10
## Doel
Ik had vandaag als doel om de kolom van oogkleur helemaal op te schonen. 
