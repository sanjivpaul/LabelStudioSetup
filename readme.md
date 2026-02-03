# Label Studio Local Setup

### Install python 3.11 using uv

```bash
uv python install 3.11
```

### create new venv

```bash
python3.11 -m venv labelstudioenv
source labelstudioenv/bin/activate
```

### reinstall label studio

```bash
pip install -U pip
pip install label-studio
```

### run

```bash
label-studio
```
