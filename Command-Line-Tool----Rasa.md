### Rasa
In order to work with a Rasa project, you can perform commands from within the project's directory. If not, replace `hf rasa` by `hf rasa --dir /path/to/rasa/project` in the examples below. Both Rasa1 (using markdown files) and Rasa2 (using yml files) are supported.

When importing intents from rasa, you have the choice whether you'd like to completely replace the workspace's contents by the contents of bot. This is recommended, or else duplicate intents will be present in case they were already there. Beware that this overwrites any changes made within HumanFirst Studio.

To import, run: `hf rasa import --workspace [workspace id] --clear`

Example:
```
$ hf rasa import --workspace playbook-Z6T2R76YXJB65LA62CHOTTPT --clear
Using bot in directory: '/rasa1/bot'
Bot data successfully imported into workspace 'playbook-Z6T2R76YXJB65LA62CHOTTPT'
```

You may now open the workspace in your browser.

To export the data back, run: `hf rasa export --workspace [workspace id]`. Note that this merges the changes back into the rasa project.

Example:
```
$ hf rasa export --workspace playbook-Z6T2R76YXJB65LA62CHOTTPT
Using bot in directory: '/home/mrene/work/rasa1/bot'
Workspace 'playbook-Z6T2R76YXJB65LA62CHOTTPT' successfully exported and merged into bot data
```