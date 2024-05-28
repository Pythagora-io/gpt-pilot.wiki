## Updating v0.1 to v0.2
Here are the steps on how to update your Pythagora extension and GPT Pilot to v0.2:

1. Update your Pythagora extension to v0.2.x
2. Reload extension
3. Open Pythagora extension settings (cogwheel in the top right corner) and change the installation path to a new empty folder
4. Auto installation of GPT Pilot v0.2 will start
5. Open Pythagora extension settings and verify that both Pythagora and GPT Pilot are version v0.2.x


## Transfering project from v0.1 to v0.2
Run command (don't forget to change path):

`venv/bin/python main.py --import-v0 /path/to/original/gpt-pilot/pilot/gpt-pilot`

or if you are on Windows then run this command:

`venv/scripts/python main.py --import-v0 /path/to/original/gpt-pilot/pilot/gpt-pilot`
