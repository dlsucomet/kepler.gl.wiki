# Table of Contents
1. [Setting-Up](#Setting-Up)

***
# Setting-Up
## System Requirements
* Postgres - https://www.postgresql.org/download/
* Python 3 - https://www.python.org/downloads/
* Npm / node - https://nodejs.org/en/download/
* Yarn - https://yarnpkg.com/en/docs/install

## Installation
### Database
1. Go to PGadmin (Postgres workspace) and create a database name plexus2.
2. Restore the database using plexus2.sql.

### Admin
1. Pull the project from the repository and switch to _develop_ branch.
2. Run `pip install -r requirements.txt` in the console. This command should install
all the necessary packages.
3. Run `python manage.py runserver`. This command should run the serverin port 8000
by default.

### Client
1. Pull the project from the repository and switch to _develop_ branch.
3. Run `npm install`.
4. Run `start.bat` which will set the Mapbox token that will be used for the system and the command to start the system that will be serve in port 8080 by default.




# Notes
> I am a quote line

you need to have extra spaces 
before and after a block for next line

`I am a
code line`

# Body
_Lez go italic_

**This is boldy**

\*\*this is not boldy\*\*

here

to 

just

make

lines

long

enough


for

testing