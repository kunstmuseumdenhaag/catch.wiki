Catch is a search engine based on Apache Solr specialized in querying a the gemeentemuseum collection.

You can build your own implementation for this kind of search engines using the code base of catch. 

## Overview of the catch implementation

The architecture of catch consists of 3 more ore less indepent parts:

1. Import of collection data in a Drupal content type containing all the fields that need to be available in the detail view of an object.
2. Creation of a Solr search index which can be used by any system.
3. Lightweight service between Solr and the end user to create specialized queries.

The import of collection data has been done using the adlibapi module together with the feeds module. The fields retrieved from adlib are mapped to a Drupal node type, using a specialized mapper.
The creation of the Solr index has been done using the Search Api module, using the Apache Solr backend.
The service is build using the Slim framework. Using Drupal only for rewriting queries to Solr would mean a performance hit. Because none of the Drupal funcionality would be used, a lean PHP micro framework would be enough.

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







