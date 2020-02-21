# Prepare the environment:
## First step:
You'll need to have Python v3 installed on your computer.
For that check [official Python website](https://python.org) and download the compatible version according to your operating system.

## Second step:
It's taken from granted that virtual environments are very important so you'll have to make one. [check this link for making a virtualenv](https://docs.python.org/3/library/venv.html).

## Third step:
Django framework is used in this project which does not install with python by default so you'll need to install it manually by executing the command bellow in your terminal/command-prompt:
`pip install -r requirements.txt`

**Attention: DO NOT forget to run the command in parent directory of the project!**

**Attention: Make sure the virtualenv you made in previous step is activated!**

## Fourth step:
You have to migrate database changes from code and enable it to the actual database.
For that execute these lines from the project parent directory:

`python manage.py makemigrations'

'python manage.py migrate`

## Fifth step:
You'll need a superuser to modify the students, classes and etc.
so you have to make one by following command:

`python manage.py createsuperuser`

while executing this command it'll as for some information such as email address, username and password. You'll need these information so keep them somewhere.

## Last step:
Run the command bellow to run the project:

`python manage.py runserver`

# How to check if the project is running?
You can check if the project is running by opening `127.0.0.1:8000` using your browser.

# What to do next?
You have your project running. Now you can start setting it up by importing school data to the project. Check [this](https://github.com/mehrfirouzian/smart-school/wiki/Importing-school-data-to-the-project) up to see how.