**How to use YAML file**  
YAML script is used to give inputs to the python script **`yaml2uvmf.py`**  ,for that we need to create a YAML file in which all the script is written declaring the variables and lists and dictionaries. later in command line we pass the file for parsing to the **`yaml2uvmf.py`** script that divides the data and generates the code file.  
SYNTAX is  : **`python yaml2uvmf.py <filename.yaml or path> <--dest_dir=any_directory_where you want to store the generated TB>`** on the CMD line.  
[Watch the video](https://verificationacademy.com/sessions/uvmf-code-generation/video/1363?play=1)  
  
How It works?
python script written is using `templates` written in ninja language to genrate the sv files with `yaml` files as input. 