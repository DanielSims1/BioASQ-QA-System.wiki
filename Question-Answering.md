## Question Answering module

### Setup
Pass in the `output.xml` file initially generated in the [Question Understanding module](https://github.com/DanielSims1/BioASQ-QA-System/wiki/Question-Understanding/) and appended onto by the [Information Retrieval Module](https://github.com/DanielSims1/BioASQ-QA-System/wiki/Information-Retrieval) into the QA module


### Documentation

#### Updated_QA_Module.ipynb

This module pulls the various relevant pieces of information from the xml file the previous module appended to, then utilizes a `run_squad.py` or `run_yesno.py` file to generate the proper question answer for output.


JUST USE THIS https://github.com/dmis-lab/bioasq-biobert model and config file