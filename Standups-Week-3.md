## Doel
Vandaag wilde ik zo ver mogelijk komen met het ophalen van de data uit de RDW datasets en deze opschonen/in de juiste vorm zetten die ik wil. Dit zal een behoorlijke opgave worden, en ik verwacht dat dit niet gelijk goed zal gaan.

## Gedaan/Problemen
Ik ben de dag begonnen met het college in de ochtend. Tijdens dit college heb ik nagedacht over wat ik met D3 zou willen maken. Momenteel lijkt het mij leuk om een bubble plot te gaan maken, waarbij je als interactiviteit de assen kan bepalen. Ik wil dus meerdere assen beschikbaar maken die de gebruiker kan selecteren.

Ik ben de hele dag bezig geweest met proberen de data die ik binnen kreeg te filteren, zodat er in de objecten alleen de entry's staan die ik wil gebruiken zoals bijvoorbeeld `areaid` en `capacity`. Het filteren hierin is me nog niet gelukt. Ik wil namelijk wel een array met objecten behouden zoals de data is zodra je hem van de API binnen krijgt. Alleen met de entry's die ik nuttig vind. Ik heb nu wel de tip gekregen van Vincent om wellicht met `Object.entry` te werken, dus hier zal ik morgen verder mee gaan.

## Geleerd
- Object.entry is wellicht handig om te gebruiken
- Ik wil een interactieve bubbleplot gaan maken
- `Promise.all` gebruiken om meerdere datasets in een keer te kunnen binnenhalen