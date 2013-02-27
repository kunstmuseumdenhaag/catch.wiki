To import an adlib database to Drupal, take the following steps:

1. Enable adlibapi and adlibapi_feeds
1. Create a new adlib database setting at 'admin/structure/adlibapi', or use the supplied adlib_sandbox setting
1. Create a new Feed importer at 'admin/structure/feeds'
1. Change the fetcher to 'Adlib Fetcher'
1. Go to the settings of the 'Adlib Fetcher'
1. Select an adlib database
1. Save the settings
1. Select the fields to retrieve from the adlib database. (be sure to have saved first!)
1. In order to use the adlib parser select the unstructered xml type.
1. Change the parser to the adlib parser (alternatively the xpath parser can be used)
1. Now first create the mappings at the processor (select an adlib expression)
1. At the parser settings, map one or more adlib fields to the drupal fields using the tokens (note the existance of raw_xml, which consists of all the xml of the record).
1. Now import some nodes 
1. The progress of an import/update can be tracked at the fetcher settings.

An example of the catch configuration can be found in the feature gemeentemuseum_adlib. Both the content type and the feeds importer are present in this feature.
