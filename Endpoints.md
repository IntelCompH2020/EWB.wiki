# Collections
The endpoints in this category refer to generic Solr-related operations that, in principle, **will only be used internally:**
- ``/collections/createCollection/``: Creates a Solr collection.
- ``/collections/deleteCollection/``: Deletes a Solr collection.
- ``/collections/listCollections/``: List all collections available in the Solr instance.
- ``/collections/query/``: Performs a generic Solr query.

# Corpora
These endpoints performs corpora-related operations, that is, those related with the management, indexing and listing of linguistic data sets or collections known as corpora:
- ``/corpora/deleteCorpus/``: Deletes a corpus collection.
- ``/corpora/indexCorpus/``: Index a corpus in a Solr collection, the name of such a collection being that of the logical corpus that describes the corpus.
- ``/corpora/listAllCorpus/``: List all the corpus collections available in the Solr instance.
- ``/corpora/listCorpusModels/``: List all the models associated with a specific corpus previously indexed in Solr.

> *Note that ``/corpora/deleteCorpus/`` and ``/corpora/indexCorpus/`` will be invoked either internally or through the ITMT, but not from the EWB frontend.*

# Models
These endpoints performs models-related operations, that is, those related with the management, indexing and listing of topic models:
- ``/models/deleteModel/``: Deletes a model collection.
- ``/models/indexModel/``: Index the model information in a model collection and its corresponding corpus collection.
- ``/models/listAllModels/``: List all model collections available in the Solr instance.

> *Note that ``/models/deleteModel/`` and ``/models/indexModel/`` will be invoked either internally or through the ITMT, but not from the EWB frontend.*

# Queries

| Query 	| Endpoint 	| Description 	| Returns 	| Ready? 	|
|:---:	|---	|---	|---	|:---:	|
| Q1 	| getThetasDocById 	| Get document-topic distribution of a selected<br>document in a corpus collection 	| ``{"thetas": thetas}`` 	| :ballot_box_with_check: 	|
| Q2 	| getCorpusMetadataFields 	| Get the name of the metadata fields available for<br>a specific corpus collection (not all corpus have<br>the same metadata available) 	|  	|  	|
| Q3 	| getMetadataDocById 	| Get metadata of a selected document in a<br>corpus collection 	|  	|  	|
| Q4 	| getNrDocsColl 	| Get number of documents in a collection 	| ``{"ndocs": ndocs}`` 	| :ballot_box_with_check: 	|
| Q5 	| getDocsWithThetasLargerThanThr 	| Get documents that have a proportion of a<br>certain topic larger than a threshold 	| ``[{"id": id1, "doctpc_{model_name}":, doctpc1 }, {"id": id2, "doctpc_{model_name}":, doctpc2}, ...]`` 	| :ballot_box_with_check: 	|
| Q6 	| getDocsWithHighSimWithDocByid 	| Retrieve documents that have a high semantic<br>relationship with a selected document 	| ``[{"id": id1, "score":, score1 }, {"id": id2, "score":, score2 }, ...]`` 	| :ballot_box_with_check: 	|
| Q7 	| getDocsWithString 	| Given a corpus collection, a field, and a<br>string, retrieves the documents whose field<br>contains such a string 	|  	|  	|
| Q8 	| getCorpusDocumentList 	|  	|  	|  	|
| Q9 	| getTopicsLabels 	| Retrieve the label associated to each of the<br>topics in a selected model 	|  	|  	|
| Q10 	| getTopicsChemicalDescription 	| Retrieve the chemical description associated<br>to each of the topics in a selected model 	|  	|  	|
| Q11 	| getTopicTopDocs 	|  	|  	|  	|