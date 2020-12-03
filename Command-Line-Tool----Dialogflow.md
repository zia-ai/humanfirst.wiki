## Download 
You can download the latest version of the `hf` binary [here](https://github.com/zia-ai/humanfirst/releases/tag/cli-0.0.4).

### Dialogflow
HumanFirst supports importing Dialogflow ES agents into a workspace, but Dialogflow CX isn’t supported at the moment (see a comparison of the editions [here](https://cloud.google.com/dialogflow/docs/editions)). If you are interested in Dialogflow CX support, come give us a shout on [our Slack community](https://humanfirst-users.slack.com/join/shared_invite/zt-ghkum6xs-uo538x7cgXUBQgO5l8k3sA#/).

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

Note: HumanFirst doesn't support entities yet. Importing a Dialogflow agent with entities should work, but exporting them back may not be fully supported. Support for them in the HumanFirst Studio user interface is on the roadmap, so stay tuned !

#### Exporting a Workspace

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
* It is possible to mimic the follow-up intents hierarchy when importing the agent into HumanFirst. This will allow you to see the follow-up structure. Since HumanFirst doesn’t support follow-up intents yet, keep in mind that the follow-up structure may not be accurate when importing it back into Dialogflow. Use the `--followup-hierarchy` option at both the import and export to enable this option.