De zoekmachine is gebouwd in Drupal 7, met SOLR als zoekindexeerder

# inleesgedeelte
Dit wordt gedaan door middel van de Feeds module. Voor Adlib is een specifieke module geschreven die hiervoor een plugni levert zodat gegevens uit Adlib geconfigureerd en ingelezen kunnen worden. Alle objecten worden geimporteerd via feeds node importer en opgeslagen in Drupal als nodes. De verschillende velden worden gemapt in de velden 'wie', 'wat', 'waar', 'wanneer' en 'hoe' en een veld 'overige gegevens'.
Bepaalde gevoelige informatie wordt om verzekeringstechnische redenen niet geimporteerd. Dat betreft onder meer de waarde van een kunstwerk, de exacte opslagplaats van een kunstwerk. 

# zoekindexgedeelte
Voor het zoekgedeelte wordt gebruik gemaakt van de Search API module, en de SOLR search API module. 

# API voor zoekresultaten en zoekvragen