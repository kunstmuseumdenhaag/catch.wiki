Welkom op het Catch plus Museum project. Het MuSeUM Plus project is gericht op het ondersteunen en zo mogelijk verbeteren van de collectieontsluiting van musea door de ontwikkeling van een zoekmachine.

Achtergrondinformatie is te lezen in het [eindverslag](./wiki/MuSeUM-Plus)

## Technische achtergrond

De zoekmachine Catch is gebouwd in Drupal en SOLR en bestaat uit:
- een **inleesgedeelte** gebaseerd op de feeds module dat de collectie inleest uit een bestaande collectiedatabase. Voor het gemeentemuseum is dit opgezet om te verbinden met Adlib, maar het is ook geschikt om te verbinden met andere collectiesystemen
- een **zoekindexgedeelte** gebaseerd op de search API module en SOLR, waarbij een zoekindex wordt aangemaakt in SOLR
- een **API** waarbij met een REST-service zowel collectie-items als zoekvragen opgevraagd kunnen worden
