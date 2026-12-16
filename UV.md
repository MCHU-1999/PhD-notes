---
notion-id: 4064d8a9-b221-803a-b2e9-c8cda1bc853f
---
### 1. Create an environment
```bash
cd my-projectuv venv           # creates .venv with the default Python
uv venv --python 3.13          # or a specific version
uv venv myenv --python 3.13    # or a custom folder name
```
If that Python version isn’t installed, uv downloads it automatically.
### 2. Activate it
```bash
source .venv/bin/activate
```
Your prompt now shows `(my-project)` or similar. Check with:
```bash
which python       # should point inside .venv
python --version
```
### 3. Install packages
```bash
uv pip install numpy pandas
uv pip install "numpy<2"
uv pip install -e .
uv pip install -r requirements.txt
```
Use `uv pip install --upgrade pandas` to upgrade a package, or `uv pip uninstall pandas` to remove one.
### 4. See what’s installed
```bash
uv pip listuv pip show numpy     # details for one package
uv pip tree           # dependency tree
```
### 5. Save and recreate the environment
```bash
uv pip freeze > requirements.txt     # snapshot exact versions
```
On another machine:
```bash
uv venv --python 3.12source .venv/bin/activateuv pip sync requirements.txt
```
`uv pip sync` makes the environment match the file **exactly**, removing anything not listed. `uv pip install -r` only adds packages.
A nicer variant is to keep a short `requirements.in` with just the packages you chose (e.g. `numpy`, `laspy`) and let uv pin everything:
```bash
uv pip compile requirements.in -o requirements.txt
```
### 6. Work without activating (optional)
Every `uv pip` command accepts `--python` to target an environment directly:
```bash
uv pip install numpy --python .venv.venv/bin/python script.py
```
### 7. Deactivate and delete
```bash
deactivate         # leave the environment
rm -rf .venv       # delete it entirely, since it's just a folder
```
To rebuild from scratch, run `uv venv --clear`, which wipes and recreates the existing `.venv`.
