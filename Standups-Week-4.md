# Gedaan in weekend:  

In het weekend heb ik een API gevonden waar ik het me lukt om een correcte fetch te doen en data terug te krijgen. (OpenCage Geocoding API)

Het enige is dat deze API het aantal request beperkt met:
- 2500 requests per dag
- 1 request per seconde

Ik heb dus een script geschreven die telkens een nieuwe url genereert met de longitude en latitude van een specifieke locatie (`createAPIUrl`). Vervolgens wordt elke link om de 2 seconde gestuurd naar een functie die de fetch uit voert om er dus voor te zorgen dat ik niet te frequent een fetch doe:
```js
getData(endpoints)
	.then(response => makeJSON(response))
	.then(RDWData => filterEntries(RDWData, usefullColumns))
	.then(RDWFilteredEntries => mergeObjects(RDWFilteredEntries))
	.then(RDWSingleObject => filterGeoLocations(RDWSingleObject))
	.then(RDWFilteredObject => createAPIUrl(RDWFilteredObject))

// delayed forEach loop from https://travishorn.com/delaying-foreach-iterations-2ebd4b29ad30
function createAPIUrl(dataset) {
	console.log('het proces is gestart');
	dataset.forEach((entry, i) => {
		setTimeout(() => {
			const geoData = entry.lat + '+' + entry.lng;
			const APIUrl = 'https://api.opencagedata.com/geocode/v1/json?q=' + geoData + '&key=' + process.env.API_KEY;
			fetchAPI(APIUrl);
		}, i * 2000)
	})
};

function fetchAPI(url) {
	const APIAnswer = fetch(url);
	APIAnswer.then(answer => {
		turnToJSON(answer);
	});
};
```

<br>

# Ma 09-11-20
## Doel
Vandaag wil ik er voor zorgen dat ik met de API van alle 1003 parkeerplaatsen de plaatsnaam weet. Deze data zal ik dus een keer ophalen, en vervolgens opslaan in een apart JSON bestand en lokaal inladen zodat ik niet elke keer 1003 request zal moeten doen naar de API. 

## Gedaan/Problemen
Het is gelukt om alle data op te halen uit de API en deze op te slaan in een JSON bestand. Dit heb ik gedaan door het alle data die ik ontving in een array te pushen en dit te loggen naar de console. Dit duurde meer dan 35 min omdat ik om de 2 seconde een fetch deed.

In Chrome kan je `console.save(array/object, "bestandsnaam.json")` te doen en dit genereert een json bestand van wat je logt. Hiervoor moet je eerst een [Snippet](https://coderwall.com/p/prhwzg/add-console-save-to-chrome) aanmaken in je Chrome met code die er voor zorgt dat je een JSON bestand uit de console.save krijgt. 

## Geleerd
- Een dynamische url creëren die elke keer een nieuwe fetch naar de API doet.
- Ik heb geleerd dat ik met npm package [parcel](https://parceljs.org/getting_started.html) npm packages kan gebruiken in combinatie met JS in de browser en ook in modules kan werken. 
- Ik heb geleerd om een JS object om te zetten in een JSON bestand met `console.save(____, ____)` in combinatie met een [Chrome Snippet](https://coderwall.com/p/prhwzg/add-console-save-to-chrome) waardoor ik alle gefetchde data van de API om kon zetten in een JSON bestand en deze lokaal in te laden.