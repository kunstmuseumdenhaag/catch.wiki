De interface bestaat uit een aantal onderdelen.

The adlibapi module is a module which enables Drupal to connect to museum database software 'adlib' by adlibsoft. The basic module provides api functions, as well as connection settings for an unlimited amount databases (using ctools).
Based on the api module, these submodules can perform different tasks:
- adlibapi_feeds: Feeds integration allows to synchronize the adlib data to Drupal nodes with cck fields
- adlibapi_image: Allows to retrieve images from the adlib image server at node load.

The basic communication with the adlib server is handled by specialised classes which are general php classes and could be used in any PHP project.
The classes are now included in the module, but could later be supplied as stand alone, using the library module.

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