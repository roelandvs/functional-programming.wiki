# Ma 02-11-20
## Doel
Vandaag wilde ik zo ver mogelijk komen met het ophalen van de data uit de RDW datasets en deze opschonen/in de juiste vorm zetten die ik wil. Dit zal een behoorlijke opgave worden, en ik verwacht dat dit niet gelijk goed zal gaan.

## Gedaan/Problemen
Ik ben de dag begonnen met het college in de ochtend. Tijdens dit college heb ik nagedacht over wat ik met D3 zou willen maken. Momenteel lijkt het mij leuk om een bubble plot te gaan maken, waarbij je als interactiviteit de assen kan bepalen. Ik wil dus meerdere assen beschikbaar maken die de gebruiker kan selecteren.

Ik ben de hele dag bezig geweest met proberen de data die ik binnen kreeg te filteren, zodat er in de objecten alleen de entry's staan die ik wil gebruiken zoals bijvoorbeeld `areaid` en `capacity`. Het filteren hierin is me nog niet gelukt. Ik wil namelijk wel een array met objecten behouden zoals de data is zodra je hem van de API binnen krijgt. Alleen met de entry's die ik nuttig vind. Ik heb nu wel de tip gekregen van Vincent om wellicht met `Object.entry` te werken, dus hier zal ik morgen verder mee gaan.

## Geleerd
- Object.entry is wellicht handig om te gebruiken
- Ik wil een interactieve bubbleplot gaan maken
- `Promise.all` gebruiken om meerdere datasets in een keer te kunnen binnenhalen

<br>

# Di 03-11-20
## Doel
Vandaag wilde ik zo ver mogelijk komen met het ophalen van de data uit de RDW datasets en deze opschonen/in de juiste vorm zetten die ik wil. Ik wil er voor zorgen dat beide datasets helemaal gefilterd worden zodat alleen de entry's over blijven die ik wil gebruiken. Dan kan ik morgen aan de slag gaan met het samenvoegen van de 2 datasets.

## Gedaan/Problemen
Ik ben vandaag dus de hele dag bezig geweest met het opschonen van de data. Het is gelukt om de datasets in te laden en een er van is ook getransformeerd naar alleen zinvolle entries. Ik begrijp ook beter hoe de `.then` correct gebruikt kan worden en deze zo kort mogelijk te noteren. Ook begrijp ik hoe `Promise.all` gebruikt moet worden. 

Ik moet er nu voor gaan zorgen dat de opschoon functie meerdere argumenten accepteert, zodat ik beide datasets in een keer in die functie kan gebruiken. En de stap daarna is om de opgeschoonde datasets samen te voegen zodat ik slechts een object heb met alle nuttige informatie er in. Ook zie ik dat ik de comments in zowel Engels als Nederlands schrijf, dus dat zal ik even moeten aanpassen.

## Geleerd
- `Promise.all` begrijpen en deze gebruiken wanneer het nodig is
- `.then()` netjes te chainen
- Functional programming beter toe te passen met hulp van Jonah en Vincent
- 