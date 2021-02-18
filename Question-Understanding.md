## Question Understanding module

### Setup
1. Download [pre-train model](https://drive.google.com/drive/u/1/folders/1iv7ZXuLAPZGFGsxlgIm2Zi8NBEsvvliq) for question type classification:

2. Change path in lines:

> test_data_path = '/content/gdrive/My Drive/Colab Notebooks/BioASQ/input.csv'

> model = BertForSequenceClassification.from_pretrained('/content/gdrive/My Drive/Colab Notebooks/BioASQ/Model/model 1/', cache_dir=None)

> tree.write('gdrive/My Drive/Colab Notebooks/BioASQ/qp_demo.xml', pretty_print=True)

3. Run:
Run python code in Demo_Question_Processing.ipynb, it uses 'input.csv' as input, and gives output 'qp_demo.xml' 
### Documentation