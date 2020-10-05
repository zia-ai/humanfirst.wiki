A command-line tool named `hf` is available to better integrate with bot platforms, and to allow 

## Authenticating
`hf auth login [email]` will locally prompt for your password and keep you logged in for future commands.

The local state is saved in ~/.config/humanfirst/config.yaml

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
```

### Botpress

### Rasa
#### v1 (Markdown)

#### v2 (yml)

## Working with utterances

