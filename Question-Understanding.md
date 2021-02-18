## Question Understanding module

### Setup
1. Download [pre-trained model](https://drive.google.com/drive/u/1/folders/1iv7ZXuLAPZGFGsxlgIm2Zi8NBEsvvliq) for question type classification:

2. Change path in lines to the downloaded model, and supplied input.csv and qp_demo.xml files:

> test_data_path = '/content/gdrive/My Drive/Colab Notebooks/BioASQ/input.csv'

> model = BertForSequenceClassification.from_pretrained('/content/gdrive/My Drive/Colab Notebooks/BioASQ/Model/model 1/', cache_dir=None)

> tree.write('gdrive/My Drive/Colab Notebooks/BioASQ/qp_demo.xml', pretty_print=True)

3. Run:
Run python code in Demo_Question_Processing.ipynb, it uses 'input.csv' as input, and gives output 'qp_demo.xml' 


***

### Documentation

#### Demo_Question_Processing.ipynb

The first half of this notebook is dedicated to generating a series of ID/question pairs pulled from a json response containing a variety of properly formed questions for running through the [BERT model](https://huggingface.co/transformers/model_doc/bert.html#bertforsequenceclassification).

After generating the input csv, there are a series of operations done on this csv to properly convert the csv into a format that is appropriate for the BERT model to understand. First we run the csv through a tokenizer which breaks apart the question sentences into sub-sentence tokens in the preprocessing step, then feeds these token groups, known as tensors, into the model in batches after shuffling them.

After this setup work is done, finally the predict() method is run which has the model predict a series of outputs which are outputted into a XML file with each line being the question processing result for each question/id pair in the input csv.

One output line looks like this:

***


`<Q id="55031181e9bde69634000014">`

`Is Hirschsprung disease a mendelian or a multifactorial disorder?`   --> Original Question

`<QP>`

`<Type>yesno</Type>` --> This can be `yesno`, `factoid`, `list`, or `summary`

`<Entities>Hirschsprung disease</Entities><Entities>mendelian</Entities><Entities>multifactorial disorder</Entities>`

`<Query>Hirschsprung disease mendelian multifactorial disorder</Query>` --> Query that IR module should use

`</QP>`    

`</Q>`



