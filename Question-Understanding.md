## Question Understanding module
The Question Understanding module is designed to receive either a single question or csv file full of indexed questions which it will pass through the BioBERT model with the goal of predicting the question(s) `type`, relevant `concepts`, and a `query` generated from those relevant concepts. This query is eventually passed into the [Information Retrieval module](https://github.com/DanielSims1/BioASQ-QA-System/wiki/Information-Retrieval) to continue the question answering pipeline.

### Overview of `question_understanding.py`
After a question is passed into the module, it begins generating a series of ID/question pairs with the end goal of running through the [BERT model](https://huggingface.co/transformers/model_doc/bert.html#bertforsequenceclassification) and classifier to determine the question's type and relevant concepts from said question.

After generating the ID/question pairs, there are a series of operations done on this data to properly convert the csv into a format that is appropriate for the BERT model to understand. First we run the data through a tokenizer which breaks apart the question sentences into sub-sentence tokens in the preprocessing step, then feeds these token groups, known as tensors, into the model in batches after shuffling them.

After this setup work is done, the pre-processed data can be run through our BioBERT model and classifier to predict the question type whether it be yesno, factoid, or list, as well as relevant concepts within said question. It joins these relevant concepts together into a query which is later used in the information retrieval module to retrieve documents from the PubMed database.

When the question understanding module is run under batch mode, all data generated for a list of questions is written to an xml file with the format of each question being what is seen below:

```
<Q id="55031181e9bde69634000014">
  Is Hirschsprung disease a mendelian or a multifactorial disorder?
  <QP>
    <Type>yesno</Type>
    <Entities>Hirschsprung disease</Entities><Entities>mendelian</Entities><Entities>multifactorial disorder</Entities>`
    <Query>Hirschsprung disease mendelian multifactorial disorder</Query>
  </QP>    
</Q>
```
---
### Technical Documentation

- `preprocess(df,tokenizer)`: maps the original question(s) to tokens utilizing a tokenizer.
  - **df**: numpy dataframe containing original questions
  - **tokenizer**: BERT tokenizer for tokenizing questions

- `feed_generator(device, encoded_tokens,attention_mask)` : converts indexed tokens into Torch tensor and dumps tensors into cuda cores or CPU.
  - **device**: specifies whether we are using NVIDEA gpu cuda cores, or CPU cores
  - **encoded_tokens**: encoded tokens generated in preprocessing function
  - **attention_mask**: attention mask generated in preprocessing function

- `predict(device, model, data)` : returns a prediction of question type and relevant concepts utilizing BioBERT model and classifier.
  - **device**: specifies whether we are using NVIDEA gpu cuda cores, or CPU cores
  - **model**: BioBERT language representation model
  - **data**: data which is going to be passed into the BioBERT model

- `ask_and_receive(df, device, tokenizer, model, nlp , batch_mode = False)` : Generates type/relevant concepts from a user-defined question or batch of questions. If we are in batch mode, we write this data to an xml file, otherwise we pass the question type and relevant concepts back to `qa_system.py`
  - **df**: numpy dataframe containing original questions
  - **device**: specifies whether we are using NVIDEA gpu cuda cores, or CPU cores
  - **tokenizer**: BERT tokenizer for tokenizing questions
  - **model**: BioBERT language representation model
  - **nlp**: BioBERT model with classifier for generating concepts
  - **batch_mode**: whether or not we are running in batch mode

- `send_qu_data(df,nlp)` : Handles formatting of question,concepts,query and question type for use in live question answering pipeline
  - **df**:  numpy dataframe containing original questions and generated concepts
  - **nlp**: BioBERT model

- `xml_tree(df,nlp)` : Handles writing of question,concepts,query and question type to xml file for use in batch question answering pipeline
  - **df**:  numpy dataframe containing original questions and generated concepts
  - **nlp**: BioBERT model
