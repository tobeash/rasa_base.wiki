# Get Python 🐍 <a id='get_python'></a>
The version of Python you want is **3.8.10**

Please follow [this general tutorial](https://www.tutorialspoint.com/how-to-install-python-in-windows) on how to install Python to your PC. Do not let their screenshots confuse you though - they are making the example on a different version.

- Link for the specific version of Python (3.8.10) is [here](https://www.python.org/downloads/release/python-3810/) - you have to scroll quite a bit until you get to the list of downloadable files ❗

- If you are unsure whether you are 32 or 64 bit Windows (needed to select the right file to download), you can follow [these instructions](https://helpcenter.trendmicro.com/en-us/article/tmka-14342)

- During the installation, beware of option to include Python to PATH. You want that.

![image](https://user-images.githubusercontent.com/71963709/232205588-688f6d19-68fc-45a2-88ee-6e05427a022b.png)

# Download project 💾 <a id='download_project'></a>
### Get PyCharm
Just like you work with R code within RStudio, you can work with Python code within Pycharm. Download the [PyCharm Community Edition](https://download.jetbrains.com/python/pycharm-community-2023.1.exe?_ga=2.92685467.746287484.1681551717-9570591.1681551717). 

Next you want to download the entire GitHub project to your own (we call it "local") machine (so that you can work on it inside PyCharm).

When you run PyCharm it for the first time, create a new project and choose the "Get from VCS":

![image](https://user-images.githubusercontent.com/71963709/232206322-41ae80bc-9f24-423b-98a1-4bb2902809df.png)

In the URL box you want to type a link from GitHub. 

![image](https://user-images.githubusercontent.com/71963709/232207831-900cecc2-2a7d-4e77-8645-29a5716b2e09.png)

### Get link from GitHub

When you are in the main repository, you will see selection similar as below:

![image](https://user-images.githubusercontent.com/71963709/197876117-c5a22d6d-e26c-43af-bd5c-595d8c1a1cf0.png)

Make sure you are in the **main** branch. Then you click the green button and copy the link of the project:

![image](https://user-images.githubusercontent.com/71963709/232206126-d4534671-c54c-4a14-b5da-3421a38c2e56.png)

That is the link you want to type in the URL box. 

### Last steps
With the URL box filed with link from gitHub you are almost set. You can choose a specific location where you will find the project, but do not have to. Once done you just click on "Clone" button.

It might give you a warning that you need to install Git. Just do it, it should take a few seconds.
# Create & Activate virtual environment 💬 <a id='virtual_environment'></a>
Now that you have both Python and the project available (alongside with PyCharm), you want to make something called "virtual environment". 

Do no worry too much about what this step means - it is a tool for managing code - a tool we need to use.

Go into your new project folder. Click inside the path explorer (mine below) and type `cmd`.
![image](https://user-images.githubusercontent.com/71963709/197878252-ef6415eb-3afe-4416-b8a4-01fd996f0ba5.png)

It will launch something called command line or terminal - a black box. Now you have to type `python -m venv venv` to it and press enter - if everything works you should have a new folder called "venv" inside your project folder.

Now we have to turn the environment on. 

- **Windows**: You do that by typing `venv\Scripts\activate` to your terminal and pressing enter
- **Mac OS**: You do that by typing `source venv/bin/activate` to your terminal and pressing enter

On the left side of the terminal the name of the virtual environment (venv) should appear in paranthesis - if it does, you know you are done.

# Get requirements 📝 <a id='requirements'></a>
With venv being active we can make sure you have all the necessary components in your computer.

This step is extra easy! Just type `pip install -r requirements.txt` into your terminal.  It might take a while, please be patient.

# Run chatbot 🥳 <a id='run_chatbot'></a>
You have to train your first model - without it, chatbot will not be able to do anything. Train it using:
```
rasa train --domain domain
```

When done, you should be able to interact with our chatbot by typing `rasa shell`. It will take a moment to load but then you can interact with it by typing some text. When you are done you can stop it by typing `\stop`.

Some functionality will require you to run a second command line (with venv activated) and starting an action server. Just be in the correct directory, with venv activated and run:
```
rasa run actions
```
Now all the things should be available for your testing when in "rasa shell" mode.

# Final instructions 🧠 <a id='final_instructions'></a>
The next time you will want to interact with our chatbot, you can do it just by activating your venv (using `venv\Scripts\activate`) and then running the chatbot. You do NOT have to download the requirements again. However, if something does not work, it might be the solution to try and run it again.

If you want to use the most recent version of chatbot, you will have to update your PyCharm project by clicking on this button in the top right corner (it will always update the branch you are currently in - usually you want to update "main"):

![image](https://user-images.githubusercontent.com/71963709/232205845-428ba760-7361-4849-84b6-42dc33d15f44.png)
