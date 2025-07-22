Welcome to the nhp-api-v2 wiki!

## Submitting a model run to the API locally

### Preparation

1. You will need the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) package installed
1. If correctly installed you should be able to run `az login` at the command prompt
1. Clone the `nhp-api-v2` repository to a local directory and open this folder so you are working in the project root
1. Prepare your `my-scenario-params.json` (or whatever) file and save it within the project directory
1. Copy essential envvars into a `.env` file in the project root (the necessary variables can be obtained from a Strategy Unit colleague)
1. Create a Python venv using `uv venv`
1. Install dependencies using `uv pip install requirements.txt`

### Submitting parameters to the API

Either at the Python command prompt or in a notebook:
```python

from run_model.helpers import create_model_run, validate_params
import json
import time
from pprint import pprint

# optional
from status.list_current_model_runs import get_current_model_runs

with open("params.json", "r", encoding="UTF-8") as f:
    p = json.load(f)

# get model version from params
ver = p["app_version"]

# you may optionally validate your params JSON file before sending it
validate_params(p, ver)

# if there are no validation errors:
create_model_run(p, ver)

time.sleep(10)

# %%
# optional: check which runs are currently in progress

pprint(get_current_model_runs())

```

That's it!