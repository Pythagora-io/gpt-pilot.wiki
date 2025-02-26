_Note: This is only applicable to users who want to use Pythagora with their own API key. Pythagora users with a monthly subscription do not need to follow the steps below, as no API key is required for paid users._

To setup the Pythagora VS Code extension using your own API key:

1 - Open the directory where you installed the Pythagora core files. 

* In Local development mode, this directory will be specified by you inside of [Pythagora's settings](https://share.zight.com/QwuJmgx1) underneath `Pythagora Core path`.

* In Cloud development mode, open a new `Terminal` tab directly inside of VS Code (as opposed to using a separate command line application). Navigate to `/pythagora/pythagora-core`.

2 - Open the `config.json` file.

3 - Edit the `config.json` file to include the LLM you want to use and remove the other LLMs that you won't use. 

4 - Add your own API keys and update the `base_url` to the `config.json` file:

* For OpenAI, the `llm` section of the `config.json` file should have:  

```json
"llm": {
  "openai": {
    "base_url": "https://api.openai.com/v1/",
    "api_key": "sk-your-api-key",
```

* For Anthropic:

```json
"llm": {
  "anthropic": {
    "base_url": "https://api.anthropic.com/",
    "api_key": "sk-your-api-key",
    "connect_timeout": 60,
    "read_timeout": 60,
    "extra": null
```

5 - Update the all of the agents in the `agent` section of the `config.json` file so the `provider` and `model` properties contain the correct LLM and model. An example of one agent using Anthropic (note: there may be more than one agent):

```json
"agent": {
    "default": {
      "provider": "anthropic",
      "model": "claude-3-5-sonnet-20240620",
      "temperature": 0.5
      "connect_timeout": 60,
      "read_timeout": 60,
      "extra": null
    },
```

Note: Double-check the LLM's official documentation to ensure you have the correct model number. [Click here for the OpenAI documentation](https://platform.openai.com/docs/models). And [ here for Anthropic's docs](https://docs.anthropic.com/claude/docs/models-overview#model-recommendations). The wiki's [Integrations Guides section](https://github.com/Pythagora-io/gpt-pilot/wiki#integration-guides) has additional config examples for local LLM's, etc.

6 - Remove any commented out code from the `config.json` file.

7 - That's it! Pythagora's settings page should show that you're using your own API key.