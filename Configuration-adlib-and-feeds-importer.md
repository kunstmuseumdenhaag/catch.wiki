To import an adlib database to Drupal, take the following steps:

- Enable adlibapi and adlibapi_feeds
- Create a new adlib database setting at 'admin/structure/adlibapi', 
  or use the supplied adlib_sandbox setting
- Create a new Feed importer at 'admin/structure/feeds'
- Change the fetcher to 'Adlib Fetcher'
- Go to the settings of the 'Adlib Fetcher'
- Select an adlib database
- Save the settings
- Select the fields to retrieve from the adlib database. 
  (be sure to have saved first!)
- In order to use the adlib parser select the unstructered xml type.
- Change the parser to the adlib parser (alternatively the xpath 
  parser can be used)
- Now first create the mappings at the processor (select an adlib expression)
- At the parser settings, map one or more adlib fields to the drupal fields 
  using the tokens (note the existance of raw_xml, which consists of 
  all the xml of the record).
- Now import some nodes 
- The progress of an import/update can be tracked at the fetcher settings.

An example of the catch configuration can be found in the feature gemeentemuseum_adlib. Both the content type and the feeds importer are present in this feature.
