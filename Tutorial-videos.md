### HumanFirst workspaces

[Tutorial video](https://vimeo.com/455826554 "HumanFirst workspaces")
- What are workspaces
- How to create a workspace



### Uploading raw data

[Tutorial video](https://vimeo.com/455826494 "Uploading raw data")
- How to upload unlabeled data to a workspace
    - How to upload a simple utterance list
    - How to upload a conversation list or chat transcript
- See [Uploading unlabeled data](https://github.com/zia-ai/humanfirst/wiki/Uploading-unlabeled-data) for more details



### Exploring raw data

[Tutorial video](https://vimeo.com/455826154 "Exploring raw data")
- Explore uploaded data
- Use similarity matching to get a to quickly find utterances from which to build a classifier



### Creating intents from raw data

[Tutorial video](https://vimeo.com/455826408 "Creating intent from raw data")
- Use the explore tool to quickly find similar utterances to bootstrap an intent classifier
    - this is the recommended approach if you have very few or no intents yet.
- Create intents top-down, and improve their training data by using the similarity suggestion tool
    - this is the recommended approach once you have many well trained intents.



### Creating intents when you don't have data

[Tutorial video](https://vimeo.com/455826345 "Creating intents without data")



### Using intent hierarchy

[Tutorial video](https://vimeo.com/455826223 "Using intent Hierarchy")
- Use intent hierarchies to expand & refine your intent classifiers
- Intent hierarchies help you collect utterances for an abstract concept (_ex: has a problem_), and lets you refine the broad intent into more specialized sub-intents.



### Merging similar intents

[Tutorial video](https://vimeo.com/455826470 "Merging similar intents")
- Merge similar or duplicate intents to create a single, stronger intent classifier.



### Exporting your HumanFirst project

[Tutorial video](https://vimeo.com/455826220 "Exporting your HumanFirst project")
- Once you've built, improved & refactored your intent classifiers in HumanFirst, you can export them for use in your 3rd party NLU platform of choice, such as RASA, Botpress, or a custom CSV format.