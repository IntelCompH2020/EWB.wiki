To ensure that the Evaluation Workbench's frontend displays relevant information, we need to index a logical corpus and one or more topic models associated with that corpus, under the condition that both of the latter have been created using the Interactive Model Trainer.

# Corpus Indexing
To index a corpus into the Evaluation Workbench (EWB), we require the presence of the logical corpus and the raw corpus in the mounted volume ``"/data/source"`` of the ``"ewb-restapi"`` service.

The logical corpus is represented by a JSON file, following the specifications provided for the Interactive Model Trainer. For example, in the case of the CORDIS dataset, the logical corpus would be structured as follows:

```json
{
    "name": "Cordis",
    "description": "TM training dataset of Cordis",
    "valid_for": "TM",
    "visibility": "private",
    "Dtsets": [
      {
        "parquet": "/data/source/CORDIS.parquet",
        "source": "CORDIS",
        "idfld": "id",
        "lemmasfld": [
          "title",
          "lemmas"
        ],
        "filter": ""
      }
    ],
    "creation_date": "2022-07-30 06:03:13.155952"
  }
```

Then, to index the Cordis logical corpus, named ``"Cordis.json"`` we do as depicted in the following image:

![Logical corpus indexing example](https://github.com/IntelCompH2020/EWB/blob/main/static/Images/index_corpus.png)

This process creates a corpus collection named ``"cordis"`` in Solr. The collection includes all the metadata available in the parquet file specified by the "parquet" field in the logical corpus. Additionally, it includes information related to the lemmas used for topic modeling calculations ("all_lemmas"). To maintain consistency among all the possible corpora indexed into the Solr collection, we rename the fields ``"id"``, ``"title"``, and ``"date"`` to these pseudonyms, regardless of their original names. The instructions for performing these field equivalences must be specified in the ``"ewb_config/config.cf"`` file prior to indexing. For more detailed information, you can refer to [here](https://github.com/IntelCompH2020/EWB/blob/main/ewb_config/readme.md) resource.

During corpus indexing, an entry is also created in the "corpora" collection. This collection stores information about all the corpus collections indexed in the Solr instances, along with their indexed models.

# Model Indexing

To index a model into the Evaluation Workbench (EWB), the following requirements must be met:

1. The topic model entity, specified by the Interactive Topic model, should be present in the mounted volume ``"/data/source"`` of the ``"ewb-restapi"``. This includes a folder named after the model, containing at least the ``"TMmodel"`` folder and the training configuration file (``"trainconfig.json"``).

2. The model to be indexed must be associated with a logical corpus that has already been indexed into the Solr instance.

To index a model (e.g., a model named ``"Mallet-10"``), follow the steps illustrated in the image below:

![Model indexing example](https://github.com/IntelCompH2020/EWB/blob/main/static/Images/index_model.png)

This process creates a model collection named ``"mallet-10"`` in Solr. The collection includes all the metadata available in the model's ``"TMmodel"`` folder, such as word distribution, size, entropy, coherence, number of active documents, chemical description, labels, vocabulary, and coordinates in a 2D-space for each topic in the model.

Additionally, the corpus collection associated with the model is modified by adding two fields to each document that has a topical representation for that model:

* ``"doctpc_{model_name}"`` contains the document-topic distribution given by the model with the name "model_name".
* ``"sim_{model_name}"`` contains a list of the 50 most similar documents to the given document, according to the model with the name "model_name".
These additional fields are included in the corpus information within the ``"corpora"`` collection. Furthermore, the name of the model collection is added to the list of models associated with that corpus, as shown in the example below:

![Collection corpora after indexing corpus and model](https://github.com/IntelCompH2020/EWB/blob/main/static/Images/corpora_after_model_indexing.png)
