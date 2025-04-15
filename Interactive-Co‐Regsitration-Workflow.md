# Workflow Overview and Terminology
![image](https://github.com/user-attachments/assets/17ddb66e-108f-408a-a883-9aa92c170343)


# Setup

## Conda Environment
- download [anaconda](https://www.anaconda.com/) python environment management system supporting python 3.12
- install as system
- register system python
- uninstall old pythons versions if problems occur

when correctly installed you should be able to use `conda` in your command line. To test this try

```bash
conda --version
# example output: conda 24.9.2
```

next import the co-registration environment provided through coreg_environment.yaml and activate it

```bash
# create from env
conda env create --file coreg_env.yml

# check if it is listed
conda env list

# active new env
conda activate coreg

# check if coreg is marked with an asterisk
conda env list
```

## VS Code
- install [vs code](https://code.visualstudio.com/)
- install python extension
- install jupyter extension

... of course you can also choose another jupyter notebook server setup