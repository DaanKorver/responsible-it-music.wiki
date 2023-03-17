Erik slingerland is voor zijn afstudeer project bezig met een AI die muziek maakt met geluiden die gegenereerd zijn of komen uit een database. Hiervoor moet een knappe frontend komen dus daarvoor ben ik ingezet.

## Week 1

In de eerste week ben ik bezig geweest met het maken van een sampler die geluiden gebruikt die standaard in de library Tone.JS zitten.

### Tone.JS
Tone JS een library waarmee je muziek kan maken doormiddel van instrumenten en andere attributen. Deze library is perfect voor het maken van deze opdracht dus is iets waarmee veel gewerkt gaat worden.

### De Sampler
Om een visie te krijgen van het idee van Erik ben ik eerst bezig geweest met het onderzoeken van zijn API response. Hier kwam al gauw uit dat de response nog al onoverzichtelijk was en het veel werk koste om dat om te schrijven naar iets wat ik kon gebruiken. Daarom heb ik een voorstel gemaakt van het maken van een 2D array die de sampler representeert.

Een klein voorbeeld hiervan:

```js
const sampler = [
["", "", "A1", "", "", "", "A1", ""],
["A1","", "", "", "", "", "", ""],
["", "A1", "", "", "", "", "A1", ""],
["", "", "", "", "", "A!", "", ""],
]

/* 
De sampler is een 2d array die bestaat uit rijen
iedere rij heeft 8 beats
De rij representeert wanneer een bepaald geluid afgespeeld moet worden.
*/
```

Ik heb met Erik besproken of dit een goed idee was en hij vond het een gave oplossing. Later gaan we kijken of we met dit idee kunnen stoeien om de API zo om te schrijven zodat de response zo gevoerd kan worden aan de sampler.

## Week 2

Na in week 1 een simpele sampler te maken in Vanilla JS, ben ik in deze week bezig geweest met het omschrijven naar SvelteKit. Dit helpt bij het schalen van het projecten omdat we gemakkelijk de code kunnen splitten doormiddel van components en andere files. Daarnaast is het handig om een UI framework te gebruik voor de Developer Experience.

