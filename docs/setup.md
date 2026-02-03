# install a supported python

brew install python@3.11

# create new venv

python3.11 -m venv labelstudioenv
source labelstudioenv/bin/activate

# reinstall label studio

pip install -U pip
pip install label-studio

# run

label-studio
