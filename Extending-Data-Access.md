### Integrate new DataEnvelopes and SubsetDefinitions

This section describes the code additions that have to be made so that WaCoDiS Data Access (Module: _Wacodis Data Access DataWrapper_ can handle new [DataEnvelopes and SubsetDefinition](https://github.com/WaCoDiS/apis-and-workflows).

***

Precondition:  
Java classes must be generated for the new data types that have been added to the schema. This can be done by executing `mvn clean install -p download-generate-models` for the _Wacodis Data Access Models_ module.

***

1. Implement filter providers for new data types:  
Usually there is a corresponding DataEnvelope type for a new SubsetDefinition (and vice versa). For each data type (DataEnvelope and SubsetDefinition) a ([Elasticsearch](https://www.elastic.co/downloads/elasticsearch)) filter provider must be implemented. A filter provider has the purpose to establish connectivity for Elasticsearch. A filter provider for DataEnvelopes contains the conditions that must be met that two DataEnvelopes are considered to be equal. A filter provider for SubsetDefintions contains the conditions that must be met that a DataEnvelope (available data set) fits to a SubsetDefinition (input description). The interfaces [DataEnvelopeElasticsearchFilterProvider](https://github.com/WaCoDiS/data-access-api/blob/master/data-access-datawrapper/src/main/java/de/wacodis/data/access/datawrapper/elasticsearch/queryprovider/filterprovider/DataEnvelopeElasticsearchFilterProvider.java) and [SubsetDefinitionElasticsearchFilterProvider](https://github.com/WaCoDiS/data-access-api/blob/master/data-access-datawrapper/src/main/java/de/wacodis/data/access/datawrapper/elasticsearch/queryprovider/filterprovider/SubsetDefinitionElasticsearchFilterProvider.java) must be implemented. The methods _buildFiltersForDataEnvelope_/_buildFiltersForSubsetDefinition_ must return a list of [QueryBuilder](https://www.elastic.co/guide/en/elasticsearch/client/java-api/current/index.html). The list should contain a QueryBuilder for each condition that must be matched. For the classes to be created the existing implementations of the interfaces can be used as reference.
2. Edit FilterProviderFactory:  
In class [FilterProviderFactory](https://github.com/WaCoDiS/data-access-api/blob/master/data-access-datawrapper/src/main/java/de/wacodis/data/access/datawrapper/elasticsearch/queryprovider/filterprovider/FilterProviderFactory.java) the methods _getFilterProviderForDataEnvelope_ (DataEnvelope) and _getFilterProviderForSubsetDefinition_ (SubsetDefintion) must be edited. If _subset_/_envelope_ is a instance of the new data type the method must return a instance of a suitable filter provider that were implemented in step 1. For that the If-Else block(s) should be extended.
3. Edit DataEnvelopeJsonDeserializerFactory:  
In class [DataEnvelopeJsonDeserializerFactory](https://github.com/WaCoDiS/data-access-api/blob/master/data-access-datawrapper/src/main/java/de/wacodis/data/access/datawrapper/elasticsearch/util/DataEnvelopeJsonDeserializerFactory.java) the method _getObjectMapper_ must be edited. If _jsonDataEnvelope_ (json formatted DataEnvelope) is a instance of the new DataEnvelope type (determined by _srcType_) a instance of that DataEnvelope type (Java Object) must be assigned to the variable _typeReference_. For that the switch statement should be extended. This step must be made to ensure that the data stored in Elasticsearch is returned as correctly formatted json.
4. In addition to the changes to WaCoDiS Data Access, the [WaCoDiS Core Engine](https://github.com/WaCoDiS/core-engine/wiki/Extending-Core-Engine#integrate-new-dataenvelopes-and-subsetdefinitions) must also be extended to handle new data types. 

#### Aditional Resources
[Elasticsearch Java Client](https://www.elastic.co/guide/en/elasticsearch/client/java-api/current/index.html)  
[Elasticsearch Java Query DSL (QueryBuilder)](https://www.elastic.co/guide/en/elasticsearch/client/java-api/current/index.html)  
[Elasitcsearch REST Query DSL](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl.html)  
[WaCoDiS Core Engine](https://github.com/WaCoDiS/core-engine)