

# Git Hook
to install all the hook for the developer, we use [pre-commit](https://pre-commit.com/). just install the package with the command `python -m pip install pre-commit`. after that you can execute the following command : 

- `pre-commit install` : to install the git hook (install file `pre-commit` in the `.git/hook` folder)
- `pre-commit run --all-files` : run manually the validation on all the file