
### Local Setup

To set up the local environment, follow these steps:

```sh
wget -qO- https://astral.sh/uv/install.sh | sh
uv venv --python 3.12.6  
source ./venv/bin/activate
uv pip install -r fusion_data_science/requirements.txt
```
Build the project with:

```sh
jupyter-book build fusion_data_science
```