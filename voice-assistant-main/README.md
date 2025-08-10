# Voice Assistant
  [LiveKit](https://www.livekit.io/), [AssemblyAI](http://bit.ly/46oN8MT), and [OpenAI](https://www.openai.com/).

To set up the project, create a file `.env` in the root directory with the following environment variables:

```
LIVEKIT_URL=...
LIVEKIT_API_KEY=...
LIVEKIT_API_SECRET=...
ASSEMBLYAI_API_KEY=...
OPENAI_API_KEY=...
```

This project uses [`uv`](https://docs.astral.sh/uv/). You can run the assistant by executing the following commands:

```
$ uv run python main.py download-files
$ uv run python main.py console
```
Here’s what happens under the hood:

If a virtual environment for the project does not exist yet, uv will create one in a standard location (usually in .venv or a cache directory) the first time you run uv run.

It will then install any dependencies declared in your pyproject.toml or requirements.txt into that environment.

Every time you use uv run, it will automatically use that environment without you needing to activate it manually.


uv run python main.py
is equivalent to:

Creating a venv (if missing).

Installing dependencies.

Running the script in that venv