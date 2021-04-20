## Question Understanding module

### `question_understanding.py`
#### Overview 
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



