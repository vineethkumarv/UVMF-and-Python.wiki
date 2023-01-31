**How to use YAML file**  
YAML script is used to give inputs to the python script **`yaml2uvmf.py`**  ,for that we need to create a YAML file in which all the script is written declaring the variables and lists and dictionaries. later in command line we pass the file for parsing to the **`yaml2uvmf.py`** script that divides the data and generates the code file.  
SYNTAX is  : **`python yaml2uvmf.py <filename.yaml or path> <--dest_dir=any_directory_where you want to store the generated TB>`** on the CMD line.  
[Watch the video](https://verificationacademy.com/sessions/uvmf-code-generation/video/1363?play=1)  
  
How It works?
python script written is using `templates` written in ninja language to genrate the sv files with `yaml` files as input.   

**After generating YAML what to do?**  
* Setenv UVMF_HOME to the directory where the project files both project bench and verification_ip are present.  
* Then go to sim folder under projectbench/sim/....   run `make cli` to compile and run the system generated files.
*  Now it is mere a architecture with out any methods implemented in driver,monitor,scoreboard and predictor. under UVM_CHANGE_ME of each of those you can run the same tb again and see the output.
* by default we have a random sequence generated in them,if we want our own sequence and test we can create one and add them to respective pkgs.
*for that create a sequence in interface package and it's virtual sequence in tb/sequences and for that virtual sequence create a test extended from parent test. and include them in respective packages
* to run that test use `make cli TEST_NAME=our_test_name`.