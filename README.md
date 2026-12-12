# README - Customized Email Sorting

The original purpose of this project is to create an algorithm for email sorting. This document is a guide of my work through this project, and how one could potentially replicate this for personal use.


## Getting Started: Recommended Applications & Services

- [**Python**](https://www.python.org/downloads/): Primary coding language used for this project. Install on your computer if running code locally.
- [**Google Cloud Project**](https://console.cloud.google.com/): can be used with any owned Google Account. Primary use in this project is to enable the following API:
	- **Gmail API:** allows the user to access any of their email inboxes setup with the application Gmail. This includes the emails themselves and their metadata, but could also be used to implement typical email tasks such as creating, sending, and deleting emails.
- [**VSCode**](https://code.visualstudio.com/) : Code editor by Microsoft. Once installed, add the following extensions from within the application:
	- Python 
	- Jupyter
	- MySQL
- **[MySQL](https://dev.mysql.com/downloads/installer/):** an object relational database management system used to store, manage and query data. This is what I used to hold my emails once called from Gmail API as well as the Enron dataset. This can be installed on your working computer or on a server you can access.
- [**MySQL Workbench 8**](https://downloads.mysql.com/archives/workbench/): Application that uses an user interface to interact with database instead of all code. Useful for quick searches and transformation in tables.

## Setting up Google Cloud & Gmail API

1. Go to [**Google Cloud Project**](https://console.cloud.google.com/) with the Gmail account of your choice.
2. Go Select a Project > New Project
3.  Once you create your project go to APIs & Services > Library. Enable Gmail API
4.  Still in API & Services, go to Auth Platform. Fill out the prompts, but add the scope https://www.googleapis.com/auth/gmail.readonly. You can choose a different scope if you would like to edit your email through API call, but 'readonly' is the safer choice. You can always change this later.
5. Once complete, still under API & Services go to Credentials > Create > OAuth client ID. Choose 'Desktop app' for the application type, then download the JSON file 'credentials.json' and save in the same folder you plan on keeping your code.

## Load Enron Dataset into MySQL

Once you setup MySQL and created your first database, you can upload the sql dump of the [Enron Dataset](https://www.ah-ruhe.de/pub/R/data/enron-mysqldump_v5.sql.gz) using the Import Wizard within MySQL Workbench. 

*Note: This is the easiest way to load the dataset. If you have a docker container running MySQL, you can simply add the directory where the file is located on your server as a volume and it will automatically load in. This is what I personally did.*


## Running the Jupyter Notebook in VSCode

Assuming you have installed all the listed extensions and have python installed on your computer, you should be able to open the Jupyter Notebook located in this GitHub repository.

Optional: To quickly review any tables in your MySQL database, enter your credentials into the VSCode MySQL extension to establish a connection.

The only major change to the code within the notebook to start running the cells properly is to replace the placeholder credentials in the 'MYSQL_CONFIG' cell with your own. The same goes for the placeholder 'your_messages_table' anywhere within the notebook.

Additional documentation such as how to change variables within the models and trying different statistics can be found within the comments of the notebook.