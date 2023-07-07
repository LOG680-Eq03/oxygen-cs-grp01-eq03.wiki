# Oxygen CS
Oxygen CS is a neat little application that store interact with this simulator : 

![simulator](img/simulator.jpg)

It can store the data in a database and send command to the simulator base on is low and high temp to start the AC or the heater.

## Dependency
All the dependency can be found in the file `pipefile` and `pipefile.lock` found at the root of the repository. The only library that we must install ourself is the pipenv library with the command : 

```
python -m pip install pipenv
```

after that just run the following command to install all the other :

```
pipenv install
```

## How it work
This project is manage with pipenv. You cant execute 3 type of command : 

- `pipenv run start` : to start the application normally
- `pipenv run test` run local test (unit test that are located in `/test` directory)
- `pipenv run lint` run the PyLint into the `main.py` for linting test

To execute, the code need to be feed with variable that will be use later. 

## Environement Variable
Environement variable are use by the code to quickly change how deployment target without editing the code. You can currently modify up to 5 variables : 

- `HOST` : URL of the HVAC (or simulator)
- `TOKEN` : identity token use by the HVAC
- `TICKETS` : time use by the HAVC when something is activate
- `T_MIN` : minimum threshold temperature
- `T_MAX` : maximum threshold temperature
- `DATABASE` : database info



 **Only** `TOKEN` **variable is require to start the application**, otherwise a exception will be raise and the application will crash. The other variable have default value to fall back. Environement variable can be setup 2 ways 

### `.env` file
you can use an file that is located at the root of the repository 

![env file](img/env_file.jpg)

the file must be called `.env` **only** and all the variable must be pass like this : 
```
VARIABLE=<VALUE HERE>
```
each variable must be split with a new line

### Arguments
you can start the program (with the `pipenv run start`) but you add arguments at the end

![arguments](img/arguments.jpg)

like the file, arguments must be pass like this 
```
VARIABLE=<VALUE HERE>
```
each variable must be split with a single space

## No database
You can still start the application even if you dont have any database connected. Just do not add the `DATABASE` variable to you `.env` file or your arguments an the application will run normally. If no database is provided, you will be notify with a warning message in the command line


![no database](img/no_database.jpg)

Because you dont have any database connected, information are only be displayed without being register somewhere.
