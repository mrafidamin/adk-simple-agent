# My First Agent

A small Google Agent Development Kit (ADK) example that introduces a patient algebra tutor powered by `gemini-3.5-flash-lite`. It demonstrates both ADK's `root_agent` convention and running an agent directly with a programmatic runner.

## What the agent does

The tutor helps students work through algebra problems step by step. The example agent is configured in `agent.py` as `math_tutor_agent`; `app.py` contains a separate, minimal tutor setup and sends it the sample question, “How do I solve 2x + 5 = 13?”

## Run

Install Google ADK and the dependencies used by `app.py` in your Python environment, and configure the Gemini credentials required by your ADK setup. The standalone script loads environment variables from a local `.env` file using `python-dotenv`; keep credentials out of source control.

From the workspace root, run the agent through the ADK CLI:

```shell
adk run my_first_agent
```

Or run the standalone example:

```shell
python my_first_agent/app.py
```

The standalone example uses an in-memory session service and prints the agent's final response to the sample question.

## Project files

- `agent.py` — defines the ADK-discoverable `root_agent`.
- `app.py` — creates an agent and runner directly, then runs the sample algebra question.
- `__init__.py` — exposes the agent module for ADK discovery.
- `.gitignore` — excludes `.env` and local ADK state.
