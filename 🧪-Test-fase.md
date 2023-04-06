De sampler is meerdere keren getest door studenten en docenten binnen de werkplaats. Hier heb ik te horen gekregen over wat ze er van vonden. Uitgebreide test stonden nog op de planning maar vallen niet meer binnen mijn stageperiode dus die ga ik missen.

Wel heb ik zelf nog wat testjes gedaan en kwam achter een paar dingetjes

## Blob lengte
Omdat ik de recording doormiddel van MediaRecorder API opneem is er een probleem met de duratie van de blob, deze kan namelijk niet worden uitgelezen. De .mp3 file is wel af te spelen maar de duratie kan niet worden gelezen door VLC of andere media players. Er zijn hier wel oplossingen voor maar deze zijn best moeilijk te begrijpen en te intergreren.

## Rerenders
Voordat ik alles in components had opgedeeld zat er veel code samen. Dit zorgde ervoor dat er veel rerenders triggerde waardoor alle componenten die binnen 1 bestand zaten allemaal opnieuw werden gerenderd, dit kost rekenkracht en dit kon beter. Daarom heb ik alles meer verdeeld en beter gecheckt wanneer de state word geupdate.