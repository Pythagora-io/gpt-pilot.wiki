These are some of the most asked questions about GPT Pilot. If you don't find an answer here, [try asking in our Discord community](https://discord.gg/HaqXugmxr9).

<details>
<summary><b>Do you support AI models other than OpenAI GPT4?</b></summary>

While you can [configure GPT Pilot to use other models, including local LLMs](https://github.com/Pythagora-io/gpt-pilot/wiki/Using-GPT%E2%80%90Pilot-with-Local-LLMs), it probably won't work well. This is because GPT Pilot prompts are optimized for GPT4, and can easily confuse other models (including GPT3.5). If you use other model and GPT Pilot seems to get stuck, this is the probable reason.

If you're willing to experiment, you can modify [the LLM prompts](https://github.com/Pythagora-io/gpt-pilot/tree/main/pilot/prompts) in your GPT Pilot installation and see how far you can get with other models. Several people in our Discord community are interested in this so if you're feeling adventurous, join our Discord to learn and share your hacks.
</details>

<details>
<summary><b>The VSCode extension asks me to log in? What I am logging into? Do I need to use my OpenAI email and password?</b></summary>

This is separate from your OpenAI email/password - don't reuse them (you can use the same email address, but the accounts are separate, and you should never reuse passwords anyways). We're building a cloud version of GPT Pilot so the VSCode extension already signs up to our system. We also use this to ask you for feedback (how was GPT Pilot for you).

</details>


<details>
<summary><b>I entered my OpenAI key but I get "you don't have access to gpt-4" or "openai model not found" error</b></summary>

Please note that *ChatGPT Plus* subscription and *OpenAI API* subscriptions are separate. To use GPT Pilot with GPT4, you need to have a paid subscription to OpenAI API. To verify this, you can go to [OpenAI API Playground](https://platform.openai.com/playground/) and check if you can use `gpt-4-1106-preview` model.

If you can use gpt4 from the playground, double-check that the API key you pasted is correct.
</details>

<details>
<summary><b>When I start GPT Pilot, it asks me some questions and then offers advice how to start coding, but doesn't actually do anything.</b></summary>

If you're using an AI model other than GPT4, you've run into our compatibility issue (see *Do you support AI models other than OpenAI GPT4?* question).
</details>

<details>
<summary><b>Can I use this for an existing project?</b></summary>

Not yet. This is on our todo list, but currently you need to start the project with GPT Pilot. After finishing project with GPT Pilot, you are able to add additional features/changes to it, but at this moment you can't just open an existing project you built or downloaded from elsewhere and point GPT Pilot to it.
</details>

<details>
<summary><b>When starting, GPT Pilot asks me to ensure I have a list of technologies installed, what do I do?</summary>

This list is a list of things GPT Pilot will use to build your app. This is a reminder for you to make sure you have the programming language, database, and other platform requirements (eg. nodejs, python, php, mongodb, etc..) already installed so it can start building the app. You don't need to install (python or node or php....) packages, these will be installed by GPT Pilot as part of the process.
</details>

<details>
<summary><b>GPT Pilot is very slow and eats tokens like there's no tomorrow, why?</b></summary>

GPT Pilot currently gets slower the more files you have in your project. This is especially noticable if you're using a framework that creates a bunch of files when initializing the project (eg. react, laravel, django,...). This is a known issue and we're working on it.
</details>

<details>
<summary><b>This rocks! Can I buy you coffee?</b></summary>

Thanks! The best way to help right now is to tell your friends about GPT Pilot and help spread the word about us!
</details>
