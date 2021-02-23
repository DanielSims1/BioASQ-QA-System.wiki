## Information Retrieval module

### Setup
To install this module:

1. check out the code from github

```
git clone git@github.com:masonnlp/bioasqir.git

```

2. Make sure you have pipenv installed -- if you do not see https://pypi.org/project/pipenv/. Pipenv can typically be installed by issuing the following command:

```
pip install pipenv
```

3. Install all the dependencies
```
cd bioasqir
pipenv install
```
Note: if the above command does not work try the following:
```
python --version
pipenv --python (version number from above) install
```



### Documentation
> Make sure to look at the Indexer.search() from [this file here](https://github.com/masonnlp/bioasq_qa_system/blob/master/BioASQ_QA_System.ipynb)

### XML_Extractor.py
 - Handles writing results of IR process to XML file.

### PubmedArticle.py
 - Data class for storing results of a Pubmed article query.

### PubmedFileDownloader.py
 - Handles downloading of files for indexing process.

### PubmedReader.py
 - Handles reading XML fragments from index.

### PubmedIndexer.py
 - Indexes the Pubmed dataset using Whoosh.
 - Allows querying of the indexed dataset.
