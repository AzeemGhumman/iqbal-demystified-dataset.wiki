Rename poems so they follow the following format
{2 digit book id}_{3 digit poem index}
e.g, 2_1.yaml -> 02_001.yaml
e.g, 1_1.yaml -> 01_001.yaml

This will make looking for files easier.
___

Add Contribution paragraph:
- translations coming from http://www.allamaiqbal.com/
- audios coming from http://www.allamaiqbal.com/ (for now)
- introduction from Iqbal Demystified App users
- Project supported by: http://iqbal.com.pk/
___

Describe the structure of YAML
___

Describe the structure of text files
___

Go over intent of this repo
This fits in with web-client and android app
It will serve as the source of truth
Other projects will regularly update their local repos by fetching the latest changes in the master branch of this repo.
___

Anyone can help fix typos using this repo
Go over workflow for someone without technical background
___

Add list-parser.py after cleaning it up a little - just for reference
The issue there is that List_X.txt is missing the name of the list, so even if someone uses the python script, they still have to edit the generated yaml file to add the list name at the start of the file
___

Add the remaining 2 Persian books in the repo
___

Mark the text files as deprecated so that someone does not spend time fixing it
Make it clear that we WILL NOT BE supporting text files anymore. 
If there is a genuine use-case, someone can write a script that converts a .yaml poem into a .txt poem