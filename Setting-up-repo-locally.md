* Click to clone repo
* Copy URL
* Open VScode
* Click to clone repo and pass in copied url
* Create a virtual environment. I use the following command to do this:
> python3 -m Venn .venv
Agree to select as workspace folder
* Move into virtual environment. I use command:
> source .venv/bin/activate
* Your place location specific in the CLI should now be in the virtual environment.
* Import all dependencies I used command:
> pip3 install -r requirements.txt
* Create an env.py file in the main directory
* Copy and paste contents for env.py located in the spreadsheet under Extra info
* IMPORTANT: check that both the .venv folder and the .env file are greyed out and not counted as a change. Check to ensure they ar both named in the .gitignore file (for me they were already in that file, no need to move).
* Check it's all working by running the program. I used command:
> python3 manage.py runserver
* View project in browser. I directly copy the url given in the terminal and paste into browser.

Hopefully you should now be seeing the project!!!! Any issues at any point message on slack






