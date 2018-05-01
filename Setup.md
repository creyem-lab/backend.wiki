# Setup Virtual Python Env

    Get the pip installer wget https://bootstrap.pypa.io/get-pip.py -O get-pip.py
    Install pip sudo -H python3 get-pip.py
    Install pipenv sudo -H pip3 install pipenv
    cd to the applications root directory
    Create the virtual env pipenv --three
    Install Flask pipenv install flask
    As I develop in VSCode I install a linter and formatter as dev dependencies pipenv install pylint --dev & pipenv install autopep8 --dev (optional)
    You will need to tell VSCode where the pipenv environment is stored (optional)
        Get the path to the virtual env pipenv --venv
        Put it in your workspace settings as "python.pythonPath": "_path to env_"

# Using Heroku

    Install Gunicorn web server pipenv install gunicorn
    Install the heroku CLI toolkit
        sudo add-apt-repository "deb https://cli-assets.heroku.com/branches/stable/apt ./"
        curl -L https://cli-assets.heroku.com/apt/release.key | sudo apt-key add -
        sudo apt-get update
        sudo apt-get install heroku
    Log into heroku heroku login
    Create a heroku app for the project
        In the project root heroku create
        Add a Procfile with the content web: gunicorn --chdir todo-list index:app
    Deploy to heroku git push heroku master

# Installing MongoDB for Local Development

[Official Instruction Here](https://docs.mongodb.com/v3.4/tutorial/install-mongodb-on-ubuntu/#install-mongodb-community-edition)

## Mongo on WSL

After installing Mongo on WSL, the following commands should be ran:

`mkdir /data/db/`

`mongod --fork --syslog`