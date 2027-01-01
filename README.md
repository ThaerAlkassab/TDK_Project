# TDK_Project

## API keys

The notebooks read two keys from environment variables:

| Variable | Where to get it | Used by |
|---|---|---|
| `HF_TOKEN` | [Hugging Face access tokens](https://huggingface.co/settings/tokens) | `TDK_v2`, `TDK_v3`, `app_building`, `generate_image` |
| `FORVO_API_KEY` | [Forvo API](https://api.forvo.com/) | `TDK_v1`, `TDK_v2`, `TDK_v3`, `app_building` |

In Google Colab, add both in the **Secrets** panel, turn on notebook access for them, and run this cell first:

```python
import os
from google.colab import userdata

os.environ["HF_TOKEN"] = userdata.get("HF_TOKEN")
os.environ["FORVO_API_KEY"] = userdata.get("FORVO_API_KEY")
```

On your own computer, set both variables before you start Jupyter.
