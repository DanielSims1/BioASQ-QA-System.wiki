# Overview
The system is comprised of 3 main NLP modules, `question_understanding.py`, `information_retrieval.py`, and `question_answering.py` which each serve individual functions in the question answering pipeline orchestrated by `qa_system.py`. 

The system is able to be run in both live, and batch question answering mode. In the live question answering mode, the user can type their biomedical questions directly into the terminal then the system will work its way through the pipeline to respond with a suitable answer. In the batch question answering mode, modules can be run individually or in conjunction with one another to each fulfill their part of the pipeline.In addition to the 3 main NLP modules, there are methods for performing analysis on the system, found in `analysis.py`.

On top of the main NLP modules and the analysis code, this repo also contains a variety of supporting python files that are utilized to make the question answering module work with the BioBERT model created by dmis-lab. These files are listed under `Supporting Files` below.


## Main pipeline files
### `qa_system.py`
- In this python file, we ensure that the system has access to all necessary files before we initiate the question answering process. If either the index or BioBERT model is missing, we retrieve them utilizing `setup.py`. 
- After ensuring all necessary third party files are present, The user is prompted whether or not they want to run in batch mode.
#### Batch mode
The user is prompted to choose which module(s) they want to test. When picking a module, the system will check if the necessary input files from the previous module in the pipeline exists, and if they do, it will execute.
After the selected module(s) finish execution, the system will again prompt the user to select a module to test, or to quit.

#### Live mode
The user will be asked to input the question they want the system to answer, then the system will log intermediary generated data frames as each module in the pipeline completes its iteration. For example, the question understanding module will output an xml representation of the predicted question type, concepts, and query, the information retrieval module will output the title, abstract, and tags of the retrieved PubMed articles, and the question answering module will output the answer to the user's original question, as well as the system's confidence in the validity of the predicted answer.

### `question_understanding.py`
The Question Understanding module is designed to receive either a single question or csv file full of indexed questions which it will pass through the BioBERT model with the goal of predicting the question(s) `type`, relevant `concepts`, and a `query` generated from those relevant concepts.
> A more in-depth explanation of the Question Understanding module can be found [here](https://github.com/DanielSims1/BioASQ-QA-System/wiki/Question-Understanding)

### `information_retrieval.py`

### `question_answering.py`

## Supporting files

### `analysis.py`
This python file can be run after the system has been used to complete a full batch processing cycle from QU->IR->QA. It utilizes a golden training dataset and the generated intermediary datasets outputted after the QU and IR steps in the pipeline to calculate the average f1 scores for both the QU and IR modules. The f1 score for the QU module checks against the relevant concepts extracted by the module, while the f1 score calculation for the IR module checks unique PubMed document ids of documents retrieved by the IR stage.
> Note: The QA module has to be tested manually with separate [evaluation code provided by the creators of BioASQ challenge 8b](https://github.com/BioASQ/Evaluation-Measures) by following data transformation and evaluation steps [here](https://github.com/dmis-lab/bioasq-biobert).

### `testing_datasets/`
This is the directory where datasets used to evaluate the efficiency of the pipeline are stored, as well as the initial csv file for batch processing.

### `biocodes/`
This directory holds various pieces of transformation code which help transform the output of the QA module into a format which can be read by the BioASQ challenge evaluation codebase.

### `PubmedA.py`
This is a data class for representing a PubMed article which is utilized by the IR module.

### `get_tags.py`
This is a script which I utilized to generate the human-readable concepts for the golden database by querying a `MRCONSO.RFF` database to decode the included concept tags from their various formats into a human-readable one necessary for evaluation.

### `modeling.py`
Support file used by QA module to represent/interact with the BioBERT module.

### `optimization.py`
Support functions and classes related to optimization (weight updates) for the model.

### `requirements.txt`
A list of dependencies that need to be installed via `pip` to ensure the system works as intended.

### `run_factoid.py`
Support file which handles the generation of answers for factoid type questions utilizing the BioBERT model.

### `run_list.py`
Support file which handles the generation of answers for list type questions utilizing the BioBERT model.

### `run_yesno.py`
Support file which handles the generation of answers for yes/no type questions utilizing the BioBERT model.

### `setup.py`
Script for downloading the full PubMed index and pre-trained BioBERT model from google drive.

### `tokenization.py`
Support classes for handling tokenization of BioBERT model inputs.
