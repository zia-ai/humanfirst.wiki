A command-line tool named `hf` is available to better integrate with bot platforms, and to automate certain actions like importing new conversations or utterances data. You can get the latest version of the `hf` binary in the [releases section](https://github.com/zia-ai/humanfirst/releases) of this repository (look for latest "CLI X.X.X" release).

## Authenticating
`hf auth login [email]` will locally prompt for your password and keep you logged in for future commands.

The local state is saved in `~/.config/humanfirst/config.yaml`

Example:
```
$ hf auth login mathieu@example.org
Password: 
Authenticated as mathieu@example.org (org=example uid=ABCDEFGHIJ)
```

## Working with intents
Intents are kept within workspaces, if you have created a workspace already, you can locate its id using `hf workspace list`

Example:
```
$ hf workspace list
id                                name       disabled
playbook-Z6T2R76YXJB65LA62CHOTTPT rasa       false
```

If not, you can create one with `hf workspace create [name]`

Example:
```
$ hf workspace create namehere
Created: playbook-W3WG4KTBIJFNZA357GTKJTD4
```

### Botpress
`hf` expects to be ran from either the Botpress root, or from a bot's directory. 

When importing intents from rasa, you have the choice whether you'd like to completely replace the workspace's contents by the contents of bot. This is recommended, or else duplicate intents will be present in case they were already there. Beware that this overwrites any changes made within HumanFirst Studio.

To import, run: `hf botpress import --workspace [workspace id] --clear`

Example:
```
bp/data/bots/mybot$ hf botpress import --workspace playbook-N4OPGXV42VBMVPARPKOYS4TS --clear
Using bot in directory: '/home/mrene/work/botpress/out/bp/data/bots/jira'
Zipping intents/__qna__0jbqco1kjd_question.json
Zipping intents/query-status.json
Bot data successfully imported into workspace 'playbook-N4OPGXV42VBMVPARPKOYS4TS'
```


You may now open the workspace in your browser. 

To export the data back, run: `hf botpress export --workspace [workspace id]`. Note that this merges the changes back into the respective json files.

Example:
```
bp/data/bots/mybot$ hf botpress export --workspace playbook-N4OPGXV42VBMVPARPKOYS4TS 
Using bot in directory: /home/mrene/work/botpress/out/bp/data/bots/jira
Writing to /bp/data/bots/mybot/intents/__qna__0jbqco1kjd_question.json
Writing to /bp/data/bots/mybot/intents/query-status.json
Workspace 'playbook-N4OPGXV42VBMVPARPKOYS4TS' successfully exported and merged into bot data
```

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


## Working with conversations or utterances
You may choose to import files using the command line tool in order to automate the synchronization with third party systems. 

### Conversations
You can import [conversations in CSV format](https://github.com/zia-ai/humanfirst/wiki/Uploading-unlabeled-data#conversations-csv-file-csv) with `hf conversation import --workspace [workspace id] ./conversations.csv`

Example:
```
$ hf conversation import --workspace playbook-QPGRXYTO45A4PLWNCNO6BJFC ./conversations.csv 
conversations.csv: File uploaded successfully
```

### Utterances
You can import [utterances](https://github.com/zia-ai/humanfirst/wiki/Uploading-unlabeled-data#simple-utterances-file-txt) the same way with `hf utterance import --workspace [workspace id] ./utterances.txt`

```
Example:
$ hf utterance import  --workspace playbook-QPGRXYTO45A4PLWNCNO6BJFC ./utterances.txt 
utterances.txt: File uploaded successfully
```
