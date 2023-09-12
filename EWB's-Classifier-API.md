The Classification Service relies on the [``clf-inference-intelcomp``](https://pypi.org/project/clf-inference-intelcomp/) library, that allows to classify texts based on a given hierarchy of language models, so for more details referred to the official documentation.

# Endpoints

| **Endpoint**                          | **Description**                                                                                     |
|---------------------------------------|-----------------------------------------------------------------------------------------------------|
| /classification/classify              | Classifies the given text using models trained in the given taxonomy.                               |
| /classification/list_avail_taxonomies | Get the list of available taxonomies.                                                               |
| /classification/cache_models          | Caches languages models in memory to avoid having to download them at inference time.               |
| /classification/list_models           | Lists the models to be used for each taxonomy, with a different indentation for each of its levels. |
| /classification/list_classes          | Lists the possible outputs of all classifiers by mapping class codes to their corresponding names.  |

## Examples of classification (one per each available taxonomy)
* **Classification according to FOS**

![example_clas1](https://github.com/IntelCompH2020/EWB/blob/development/static/Images/clas_example1.png)

* **Classification according to IPC**

![example_clas2](https://github.com/IntelCompH2020/EWB/blob/development/static/Images/clas_example2.png)

* **Classification according to NACE2**

![example_clas3](https://github.com/IntelCompH2020/EWB/blob/development/static/Images/clas_example3.png)