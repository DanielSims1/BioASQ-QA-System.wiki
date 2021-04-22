## Overview
The system is comprised of 3 main NLP modules, `question_understanding.py`, `information_retrieval.py`, and `question_answering.py` which each serve individual functions in the pipeline orchestrated by `qa_system.py`. 

The system is able to be run in both live, and batch question answering mode. In the live question answering mode, the user can type their biomedical questions directly into the terminal then the system will work its way through the pipeline to respond with a suitable answer. In the batch question answering mode, individual modules, 

In addition to the 3 main NLP modules, there are methods for performing analysis on the system, found in `analysis.py`

## `qa_system.py`
- In this python file, we ensure that the system has access to all necessary files before we initiate the question answering process. If either the index or BioBERT model is missing, we retrieve them utilizing `setup.py`. 
## `analysis.py`

