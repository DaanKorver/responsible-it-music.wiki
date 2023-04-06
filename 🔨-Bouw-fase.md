## Stack
Voor het bouwen van de Hitloop sampler heb ik een simpele maar effectieve stack gebruikt.
Ik heb gebruik gemaakt van **[SvelteKit](https://kit.svelte.dev/)** & **[Tone.js](https://tonejs.github.io/)**. 

### Sveltekit
Sveltekit is handig voor de structuur van het project. Hiermee kan je namelijk components maken en verdelen in hun eigen files. Daarnaast heeft het heel veel fijne features die de Developer Experience een stuk beter maken (state management, routing, actions).

### Tone.js
Tone.js is een Web Audio library waarmee je interactieve muziek kan maken vannuit je browser. Tone is speciaal gemaakt voor het maken van muziek binnen je browser en is daarom perfect voor het hitloop project.

## Data structuur
De sampler bestaat aan een variabel aantal rijen met daarin 16 beats. Ieder van deze beats moet je kunnen aanpassen. Om deze frontend uit te lezen en binnen Tone te kunnen gebruiken heb ik gebruik gemaakt van een 2D array met noten en informatie. Dit heb op de volgende manier gedaan

```json
{
  "rows": [
    {
      "notes": [
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": "A1"
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": "A1"
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": "A1"
        },
        {
          "note": ""
        },
        {
          "note": "A1"
        }
      ],
      "pitch": 1
    },
    {
      "notes": [
        {
          "note": ""
        },
        {
          "note": "A2"
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": "A2"
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": "A2"
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        }
      ],
      "pitch": 0
    },
    {
      "notes": [
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": "A3"
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": "A3"
        },
        {
          "note": ""
        }
      ],
      "pitch": 2
    },
    {
      "notes": [
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": "A4"
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": "A4"
        },
        {
          "note": ""
        },
        {
          "note": ""
        },
        {
          "note": ""
        }
      ],
      "pitch": 0
    }
  ]
}
```

Deze data bestaat uit 4 rijen met 16 noten per rij. iedere rij bevaat ook een pitch property waarmee de pitch kan worden aangepast waarop de noten van die rij afspelen. Deze state houd ik vervolgens bij in een store waarbij ik Tone aanpas wanneer er een verandering is binnen deze state. Dit doe ik in de [audio.ts](https://github.com/DaanKorver/responsible-it-music/blob/main/src/lib/state/audio.ts) file.

## Code optimalisatie

Om mijn code te optimaliseren heb ik ChatGPT gebruik om een kijkje te nemen door mijn code. Vooral voor de global state was dit belangrijk aangezien die zo performant mogelijk moeten zijn voor een mooi en goed resultaat. Dit is waar de AI mee kwam:

![Screenshot from 2023-03-17 13-35-00](https://user-images.githubusercontent.com/30351629/225908386-7c8381c5-755c-4233-8847-32888b66c21e.png)

Ik heb deze changes (bijna) allemaal toegepast in [deze commit](https://github.com/DaanKorver/responsible-it-music/commit/fbc326a67b6a2e680755896db61463775031a455)