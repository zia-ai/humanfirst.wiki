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

### Dialogflow
HumanFirst supports importing Dialogflow ES agents into a workspace, but Dialogflow CX isn’t supported at the moment (see a comparison of the editions [here](https://cloud.google.com/dialogflow/docs/editions)). If you are interested in Dialogflow CX support, come give us a shout on [our Slack community](https://humanfirst-users.slack.com/join/shared_invite/zt-ghkum6xs-uo538x7cgXUBQgO5l8k3sA#/).

Not all features of Dialogflow ES are supported yet since some features don’t have an equivalent in HumanFirst. For example, intents hierarchy with follow-up intents and responses are not supported. It’s possible to import their structure in HumanFirst, but the follow-up structure may be lost when you import your agent back into Dialogflow. 

HumanFirst doesn't support entities yet. Importing a Dialogflow agent with entities should work, but exporting them back may not be fully supported. Support for them in the HumanFirst Studio user interface is on the roadmap, so stay tuned !

#### Importing a Dialogflow agent
1. In Dialogflow ES, go to the `Export and Import` section of your agent’s settings, then export your agent to a zip file.
2. Unzip the downloaded file.
3. Open a terminal to the directory in which the agent was unzipped. This directory should contain a file named `agent.json`.
4. Import the agent in a workspace by running: `hf dialogflow import --workspace [workspace id] --clear `	

   Example:
```
$ hf dialogflow import --workspace playbook-55ZOH4OG3ZH6NNZXH6IG2ZXD --clear 
Zipping agent.json
Zipping entities/car-type.json
Zipping entities/car-type_entries_en.json
Zipping intents/Buy a car.json
Zipping intents/Buy a car_usersays_en.json
Zipping intents/Default Fallback Intent.json
...
Zipping package.json
Agent intents successfully imported into workspace 'playbook-55ZOH4OG3ZH6NNZXH6IG2ZXD'
```
5. You may now open the workspace in your browser.

#### Exporting a Workspace
Note: HumanFirst doesn’t export all files that are required for Dialogflow to be valid. This means that you’ll need to provide a base agent structure (i.e. a directory that contains the `agent.json` file) from an existing agent, or by simply creating a new agent in Dialogflow and exporting it.

Hint: You can track changes that have been done in HumanFirst by initializing a git repository in the directory of your unzipped agent and then committing the initial files originating from Dialogflow. By doing this, you will be able to easily compare the changes by using `git diff`.

1. Open a terminal to the directory in which an exported Dialogflow agent has been unzipped. This directory should contain a file named `agent.json`.
2. Export a HumanFirst workspace into the directory by running: `hf dialogflow export --workspace [workspace id]` 

   Example:
```
$ hf dialogflow export --workspace playbook-55ZOH4OG3ZH6NNZXH6IG2ZXD    
Writing to /path/to/intents/question about team.json    
Writing to /path/to/intents/question about team - yes.json    
Writing to /path/to/intents/identity - custom.json    
Writing to /path/to/intents/identity.json    
Writing to /path/to/intents/Default Welcome Intent.json    
...    
Workspace 'playbook-55ZOH4OG3ZH6NNZXH6IG2ZXD' successfully exported  
```

3. Zip the agent directory: `zip -r agent.zip .`
4. In Dialogflow ES, go to the `Export and Import` section of your agent’s settings, click on `Import from zip`, select the just-created `agent.zip` file and click on import.

#### Advanced usage
* As previously mentioned, it is possible to mimic the follow-up intents hierarchy when importing the agent into HumanFirst. This will allow you to see the follow-up structure. Since HumanFirst doesn’t support follow-up intents yet, keep in mind that the follow-up structure may not be accurate when importing it back into Dialogflow. Use the `--followup-hierarchy` option at both the import and export to enable this option.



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

### Rasa

`hf` allows conversations to be imported from the [Tracker Store](https://rasa.com/docs/rasa/arch-overview) of an existing Rasa deployment. In order for this feature to work, a few dependencies and configuration are needed.

#### Dependencies

* The `rasa` command needs to be accessible from your shell.
* The Rasa deployment needs to be configured and accessible for the machine running the command line tool. More precisely, you need a `endpoints.yml` file with a properly configured [tracker_store](https://rasa.com/docs/rasa/tracker-stores) section.
* The python `rasa` package needs to be accessible when executing a python program in the current shell. This means that if Rasa got installed in a [virtualenv](https://virtualenv.pypa.io/en/stable/), this virtual environment needs to be activated prior to executing the `hf` command line.

#### Importing

Importing conversations from Rasa’s tracker into an existing workspace is as simple as executing:

`$ hf rasa import-conversations --workspace playbook-QPGRXYTO45A4PLWNCNO6BJFC`

in the directory in which the `endpoints.yml` file is. It is also possible to specify the endpoints file from the command line:

`$ hf rasa import-conversations --workspace playbook-QPGRXYTO45A4PLWNCNO6BJFC --endpoints /path/to/endpoints.yml`

Note: All conversations are imported into your HumanFirst workspace at once. We don't support incremental import at the moment, but if it's a feature you are interested in, come talk to us on [our Slack community](https://humanfirst-users.slack.com/join/shared_invite/zt-ghkum6xs-uo538x7cgXUBQgO5l8k3sA#/).