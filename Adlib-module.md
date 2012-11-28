De interface bestaat uit een aantal onderdelen die in komende paragrafen behandeld worden.
#Adlib service
De Adlib service zorgt voor de volgende zaken:
* Inloggen op de Adlib server
* Samenstellen en doen van een request naar de Adlib server
* De volgende Adlib API calls worden in eerste instantie ondersteund:
" search
" getmetadata " getdomains " getcontent " login
" logout
" startsession " endsession

Dit deel zorgt verder voor:
* Opvragen Adlibversie, gebruikt om te checken of de module compatible is
* opvangen van foutmeldingen
* dblog vullen met handelingen
* Permissies voor adlib configuratie en updaten database.

##Afhandeling ophalen afbeeldingen
Als er een afbeelding in Adlib wordt opgehaald zal deze in Drupal gezet moeten worden zodat alle voordelen van de afbeelding afhandeling door Drupal gebruikt kunnen worden. De afbeelding zal pas worden opgehaald, als de content in Drupal bekeken wordt (lazy load).