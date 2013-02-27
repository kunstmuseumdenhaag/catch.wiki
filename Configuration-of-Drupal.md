You can easily start using the catch codebase. The things that need to be changed are:

1. The node type for the collection items. The fields should reflect the collection.
2. Configuration of the adlib module.
3. Configuration of the feeds module: the mappings of adlib (or another system) to the nodes must be done.
4. Configuration of the search api module: enable indexing of fields and map fields to a specialized Solr schema.xml.
5. Configuration of the service: the service has its own configuration

## Configuration content type

For the configuration of the content type, use the gemeentemusuem_adlib feature as an example.
The most important step in defining the content type, is to define a set of fields which should be imported from the collection into Drupal. Don't try to import more than 40 different fields, because the searching eventually takes only place in 5 fields:

- who
- where
- what
- how
- when

Using the adlib parser module together with feeds, it is possible to map several collection fields to one Drupal field. Keep in mind that the fields you define in Drupal will eventually be used to deliver a detail view of the object.
There are 2 possibilities to obtain the search fields (where, who etc) in the index: either create the fields in the content type or use the copyfield directive in the schema.xml of Solr. In catch the copyfield directive has been used.
