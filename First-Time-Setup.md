> Total Setup Time ~30 minutes
### 1) Navigate to the folder you wish to store this project and clone this repository
```
git clone https://github.com/DanielSims1/BioASQ-QA-System.git
```
### 2) Navigate to the cloned repository
```
cd BioASQ-QA-System/
``` 

## Ensuring you have the right python version:
### 3) Install `pyenv` for Python version management
  >Installation instructions from [pyenv repository](https://github.com/pyenv/pyenv-installer)
  
  #### 3a) Installing  `pyenv`: 
  ```
  curl https://pyenv.run | bash
  ```
  #### 3b) Restart shell so path changes take effect:
  ```
  exec $SHELL
  ```
  
  ### 3c) Follow the steps to have pyenv automatically by adding to ~/.bashrc
  ```
  echo 'export PATH="~$HOME/.pyenv/bin:$PATH"' >> ~/.bashrc
  ```
  ```
  echo 'eval "$(pyenv init -)"' >> ~/.bashrc
  ```
  ```
  echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.bashrc
  ```
  ```
  exec $SHELL
  ```
  >Note: Having pyenv added to your ~./bashrc ensures that you have access to pyenv after you close the current terminal instance/restart the shell

  ### 4) Install python 3.7.9 utilizing pyenv
  ```
  pyenv install 3.7.9
  ```
  
  #### 4a) If this build fails on Ubuntu, run this script then retry step 4)
  ```
  sudo apt-get install -y build-essential libssl-dev zlib1g-dev libbz2-dev \
libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev \
xz-utils tk-dev libffi-dev liblzma-dev python-openssl git
  ```
  > See [pyenv Installation FAQ](https://github.com/pyenv/pyenv/wiki/common-build-problems) if the build fails on another Linux distribution

  ### 5) Set 3.7.9 for local environment
  ```
  pyenv local 3.7.9
  ```

## Installing the required dependencies:

  ### 6) Create a python virtual environment `.env` for the project
> You may need to install python3-venv with sudo apt-get install python3-venv
  ```
  python3 -m venv .env
  ```
  ### 7) Activate the `.env` virtual environment
  ```
  source .env/bin/activate
  ```
### 8) Use `pip` to install requirements from `requirements.txt`
> Be advised: This can take around 5 minutes
```
pip install -r requirements.txt
```

### 9) Run `qa_system.py`
This will run the system and do any remaining first-time setup such as downloading the model/index used by the system.
> ⚠️ The first time that you run the system, it can take upwards of 20 minutes to install and verify the PubMed database index, BioBERT model, and supporting files
```
python qa_system.py
```

> Note you can deactivate the python virtual environment after using the system by simply typing `deactivate`


---
## Next Steps
For an overview of the system check out [this wiki page](https://github.com/DanielSims1/BioASQ-QA-System/wiki/System-Overview)