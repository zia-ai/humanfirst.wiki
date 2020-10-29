HumanFirst Studio supports importing and exporting intent data in order to aid in the maintenance of ongoing projects. An intent is a collection of training phrases that represent a specific label in your data. If, instead, you have unlabeled data, take a look at [uploading unlabeled data](https://github.com/zia-ai/humanfirst/wiki/Uploading-unlabeled-data)

## Importing
Start by creating workspace, then select the `Import intents` button to get started. Select the appropriate file format and the file to be imported. Intents will be visible immediately.

## Exporting
Select the `Export` section on the left sidebar. Feel free to review which intents have to be exported (you may not want to export some intents that are used to facilitate the discovery process). Select the file format and click `Export` - the file will be downloaded shortly.

## Supported Formats
### Rasa
The following elements will be imported (and kept during export) from a rasa-formatted markdown file.

Intents:
- name
- training data
- tagged entities
- synonyms

Example:
```md
## intent:question
- How can I crunch things in your [pipeline](product)?
- I have a question about [HumanFirst studio]{"entity":"product","value":"studio"}
- I have a question about [studio](product)

##

## intent:problem
- I have a problem
- This feature is not working, can you help out?

## synonym:studio
- studio
- humanfirst
- humanfirst studio

```

For better Rasa support, take a look at our [command-line tool](https://github.com/zia-ai/humanfirst/wiki/Command-line-integration#rasa)

Note: Managing entities is not yet supported, but they will be preserved if training phrases are moved between intents.

### Botpress
HumanFirst Studio expects all intents to be a single file, the top-level object should be a JSON array with each element representing a different intent.

The first context will be used as a parent intent, use `+` as a delimiter to support more complex hierarchies. 

For better Botpress support, take a look at our [command-line tool](https://github.com/zia-ai/humanfirst/wiki/Command-line-integration#botpress)

Example:
```json
[
  {
    "name": "question",
    "utterances": {
      "en": [
        "I have a question about HumanFirst Studio",
        "I have a question about your product"
      ]
    },
    "slots": [],
    "contexts": []
  },
  {
    "name": "problem",
    "utterances": {
      "en": [
        "I have a problem",
        "This feature is not working, can you help out?"
      ]
    },
    "slots": [],
    "contexts": []
  }
]
```

### CSV
The CSV format expects the text as the first column, and the intent name as the 2nd column. Fields should be enclosed by quotation marks (") if they contain comas.

If your intents are organized in a hierarchy, you can use the `/` delimiter to replicate the structure inside Studio.

```csv
"I have a question about your product",question
"I have a question about HumanFirst Studio",question/studio
"I have a problem",problem
"This feature is not working, can you help out?",problem/specific
```

