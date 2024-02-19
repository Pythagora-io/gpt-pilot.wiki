# Apps created with GPT Pilot

## Prompt Lab ([DEMO](https://prompt-lab.examples.pythagora.ai/))

This is like OpenAI Playground on steroids - it enables you to load a conversation from a JSON array or enter it manually, run the conversation with GPT-4 X number of times (we use this when we engineer a prompt and want to see how it behaves on many different examples), save the conversation to the database and load it back in.

- Time spent to create this: 2 days
- OpenAI tokens spent: \~1.6M ($50)
- [Codebase](https://github.com/Pythagora-io/pythagora-prompt-lab)
- [Overview video link]()

---

## Star History ([DEMO](https://star-history.examples.pythagora.ai/))

I always wanted to be able to zoom into the graph on https://star-history.com/ so I asked GPT Pilot to build this functionality. It scrapes Github repos for stargazers, saves it into the database, plots them on a graph and enables the graph to be zoomed in and out

- Time spent to create this: 6 hours
- OpenAI tokens spent: \~400k ($12)
- [Codebase](https://github.com/Pythagora-io/star-history)
- [Overview video link]()

---

## SQLite database looker ([DEMO](https://gpt-pilot-db-looker.examples.pythagora.ai/))

analyse your local SQLite database (this is very specific to our database structure but it can easily be modified to fit other structures). It reads your SQLite database, splits the rows by specific field,

- Time spent to create this: ~ 2 days
- OpenAI tokens spent: \~1.2M ($38)
- [Codebase](https://github.com/Pythagora-io/gpt-pilot-db-analysis-tool)
- [Overview video link]()

---

## Code Whisperer ([DEMO](https://gpt-pilot-db-looker.examples.pythagora.ai/))

It can scrape Github, chunk it, send it to an LLM for analysis, save into the database and query what do you want to know about your codebase

- Time spent to create this: 7 hours
- OpenAI tokens spent: \~460k ($14)
- [Codebase](https://github.com/Pythagora-io/code-whisperer)
- [Overview video link]()