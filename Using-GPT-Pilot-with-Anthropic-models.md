To use Anthropic, [you'll need their API key](https://console.anthropic.com). Then edit `config.json` file and edit the `llm` section to look like this:

```
"llm": {
  "anthropic": {
    "base_url": "https://api.anthropic.com/",
    "api_key": "your-anthropic-key",
    "connect_timeout": 60.0,
    "read_timeout": 10.0
  }
},
```

If you're using Anthropic via a proxy or through AWS Bedrock, you'll also need to set `base_url` accordingly.

Then also replace `"provider": "openai"` with `"provider": "anthropic"` for `default`, `CodeMonkey` and any other agents defined in the `agents` section.

To get the correct Anthropic model name, check their [models overview](https://docs.anthropic.com/claude/docs/models-overview#model-recommendations) documentation.
