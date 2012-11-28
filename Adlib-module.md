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

Deze service zorgt ervoor dat aan de volgende specificaties wordt voldaan:
* adres (+inlog) Adlib database invullen, er wordt een lijst databases aangevraagd via
http://test2.adlibsoft.com/api/wwwopac.ashx?command=listdatabases
* http://test2.adlibsoft.com/api/wwwopac.ashx?command=getversion om de Adlibversie op te vragen, gebruiken om de module te checken of de module compatible is
* opvangen van foutmeldingen
* dblog vullen met handelingen
* Permissies voor adlib configuratie en updaten database.