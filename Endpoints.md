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

| Query 	| **Endpoint** 	| **Description** 	| **Returns** 	| **Ready?** 	|
|:---:	|---	|---	|---	|:---:	|
| **Q1** 	| getThetasDocById 	| Retrieve the document-topic distribution of a selected document<br>in a corpus collection for a given topic model 	| ``{"thetas": thetas}`` 	| ✅ 	|
| **Q2** 	| getCorpusMetadataFields 	| Get the available metadata fields for a specific corpus collection 	| ``{"metadata_fields": meta_fields}`` 	| ✅ 	|
| **Q3** 	| getNrDocsColl 	| Get the number of documents in a collection 	| ``{"ndocs": ndocs}`` 	| ✅ 	|
| **Q4** 	| getDocsWithThetasLargerThanThr 	| Get documents with a topic proportion larger than a threshold <br>according to a selected topic model 	| ``[{"id": id1, "doctpc_{model_name}": doctpc1 }, {"id": id2, "doctpc_{model_name}": doctpc2}, ...]`` 	| ✅ 	|
| **Q5** 	| getDocsWithHighSimWithDocByid 	| Retrieve documents that have a high semantic relationship with<br>a selected document, i.e., its most similar documents 	| ``[{"id": id1, "score": score1 }, {"id": id2, "score": score2 }, ...]`` 	| ✅ 	|
| **Q6** 	| getMetadataDocById 	| Get the metadata of a selected document in a corpus collection 	| ``{"metadata1": metadata1, "metadata2": metadata2, "metadata3": metadata3, ... }`` 	| ✅ 	|
| **Q7** 	| getDocsWithString 	| Retrieve the IDs of documents whose title contains a specific<br>string in a corpus collection 	| ``[{"id": id1}, {"id": id2}, ...]`` 	| ✅ 	|
| **Q8** 	| getTopicsLabels 	| Get the labels associated with each topic in a given model 	| ``[{"id": id1, "tpc_labels": label1 }, {"id": id2, "tpc_labels": label2}, ...]`` 	| ✅ 	|
| **Q9** 	| getTopicTopDocs 	| Get the top documents for a given topic in a model collection 	| ``[{"id": id1, "doctpc_{model_name}": doctpc1 }, {"id": id2, "doctpc_{model_name}": doctpc2}, ...]`` 	| ✅ 	|
| **Q10** 	| getModelInfo 	| Get information (chemical description, label, statistics,<br>top docs, etc.) for each topic in a model collection 	| ``[{"id":id1, "betas": betas1, "alphas": alphas1, "topic_entropy":entropies1, "topic_coherence":cohrs1, "ndocs_active":active1, "tpc_descriptions":desc1, "tpc_labels":labels1, "coords":coords1, "top_words_betas":top_words_betas1,}, {"id":id2, "betas": betas2, "alphas": alphas2, "topic_entropy":entropies2, "topic_coherence":cohrs2, "ndocs_active":active2, "tpc_descriptions":desc2, "tpc_labels":labels2, "coords":coords2, "top_words_betas":top_words_betas2}, ...]`` 	| ✅ 	|
| **Q11** 	| getBetasTopicById 	| Get the word distribution of a selected topic in a model collection 	| ``{"betas": betas}`` 	| ✅ 	|
| **Q12** 	| getMostCorrelatedTopics 	| Get the most correlated topics to a given topic in a selected model 	| ``[{"id": id1, "betas": betas1 }, {"id": id2, "betas": betas2}, ...]`` 	| ✅ 	|
| **Q13** 	| getPairsOfDocsWithHighSim 	| Retrieve pairs of documents with a semantic similarity larger than<br>a certain threshold in a given topic model 	|  	| ❌ 	|
| **Q14** 	| getDocsSimilarToFreeText 	| Get documents that are semantically similar to a free text according<br>to a given topic model 	| ``[{"id": id1, "score": score1 }, {"id": id2, "score": score2 }, ...]`` 	| ✅ 	|
| **Q15** 	| getLemmasDocById 	| Retrieve the lemmas of a selected document in a corpus collection 	| ``{"thetas": thetas}`` 	| ✅ 	|
| **Q16** 	| getThetasAndDateAllDocs 	| Get the date and document-topic representation associated with a<br>given model for all documents in a corpus collection 	| ``[{"id": id1, "date": date1, "doctpc_{model_name}":doctpc1}, {"id": id2, "date": date2, "doctpc_{model_name}":doctpc2}, ...]`` 	| ✅ 	|
| **Q17** 	| getBetasByWordAndTopicId 	| Get the topic-word distribution of a given word in a given topic<br>associated with a given model 	| ``{"betas": betas}`` 	| ✅ 	|