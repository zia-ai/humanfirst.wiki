## Menu
[Workspaces](https://github.com/zia-ai/humanfirst/wiki/Tutorial-videos#humanfirst-workspaces)

[Uploading Unlabeled Data](https://github.com/zia-ai/humanfirst/wiki/Tutorial-videos#uploading-unlabeled-data)

[Exploring Unlabeled Data](https://github.com/zia-ai/humanfirst/wiki/Tutorial-videos#exploring-unlabeled-data)

[Creating Intents from Unlabeled Data](https://github.com/zia-ai/humanfirst/wiki/Tutorial-videos#creating-intents-from-unlabeled-data)

[Training Intents with Similarity Search](https://github.com/zia-ai/humanfirst/wiki/Tutorial-videos#training-intents-with-similarity-search)

[Creating Intents without Data](https://github.com/zia-ai/humanfirst/wiki/Tutorial-videos#creating-intents-when-you-dont-have-data)

[Using Intent Hierarchy](https://github.com/zia-ai/humanfirst/wiki/Tutorial-videos#using-intent-hierarchy)

[Merging Similar Intents](https://github.com/zia-ai/humanfirst/wiki/Tutorial-videos#merging-similar-intents)

[Exporting your Project](https://github.com/zia-ai/humanfirst/wiki/Tutorial-videos#exporting-your-humanfirst-project)


### HumanFirst workspaces

[Watch video](https://vimeo.com/455826554 "HumanFirst workspaces")
- What are workspaces: A workspace is where you are able to discover, create, train and organize intents. You will also have access to your imported 2-way conversations or utterance lists, allowing you to explore and find similar utterances easily and efficiently.
- How to create a workspace: In the right panel, simply type your new workspace’s name and click “Create”. You can enter this new workspace by clicking on its name in the center column.
![](https://github.com/zia-ai/humanfirst/blob/master/media/wiki/Create%20Workspace.png)
- Of course, you’re able to invite your team members to your created workspaces to collaborate on projects using the user menu found in the left panel.
![](https://github.com/zia-ai/humanfirst/blob/master/media/wiki/Add%20users.png)


### Uploading unlabeled data

[Watch video](https://vimeo.com/455826494 "Uploading unlabeled data")
- How to upload unlabeled data to a workspace: Once you’ve entered a workspace, click on “Data Sources” in the left column. You will then be prompted to choose between importing an utterance list or 2-way conversation log. An utterance list can be uploaded using a TXT file with one utterance (word or phrase) per line. A conversation list can be uploaded using a CSV file. The needed columns for the CSV are: 
1) conversation_id (string), 
2) timestamp (integer representing the number of miliseconds since Jan 1 1970, UTC. (unix epoch)), 
3) source ("client" or "expert") and 
4) utterance (string). 
- To upload either data set, simply drag and drop or click “Browse Files” to select a file from your computer.
![](https://github.com/zia-ai/humanfirst/blob/master/media/wiki/Upload%20Data.gif)


### Exploring unlabeled data

[Watch video](https://vimeo.com/455826154 "Exploring unlabeled data")
- Explore uploaded data: To explore the data that you have imported, you can hover over the uploaded file and click “Explore” or you can click “Unlabeled Data” in the left column. 
![](https://github.com/zia-ai/humanfirst/blob/master/media/wiki/Unlabeled%20data.png)
- Here you will see a list of your uploaded utterances. If you are already aware of intents that exist in your data set and are looking for specific utterances, you can use the search function directly above the list of utterances. If you are looking to discover intents from your data set, you may select individual utterances by clicking the boxes on the left of the column. In either case, the list of utterances will be automatically re-sorted based on the similarity of the selected utterance. You can toggle this feature by clicking the check box directly below the last selected utterance, next to “Update on select”. Leaving this unchecked will maintain a static list that will remain in the same order no matter how many utterances you select.
![](https://github.com/zia-ai/humanfirst/blob/master/media/wiki/Explore%20Unlabeled%20data.gif)



### Creating intents from unlabeled data

[Watch video](https://vimeo.com/455826408 "Creating intent from unlabeled data")
- If you have very few or no intents created yet, it is recommended to work from the “Unlabeled data” menu. Here you’ll be able to select utterances and be quickly shown similar utterances as the list re-ranks based on similarity. You are able to create an intent from these utterances by clicking “Next” in the right column and then “Create here” in the left column. You will then be prompted to name the intent whatever you wish. 
![](https://github.com/zia-ai/humanfirst/blob/master/media/wiki/Create%20Intent.gif)
- When you have many well trained intents, or you are aware of intents that exist in your data, it is recommended to create intents directly from the “Labeled data” menu. From here, you can click “Create Intent” directly above all previously created intents. After naming this new intent, you are able to manually add training phrases (in the top right of the page) before being shown similarity-based suggestions based on your utterance data. You are able to accept singular utterances by clicking on the phrase and reject utterances by clicking on the “x” to the right of the given phrase. You are also able to accept and reject all remaining utterances by clicking on the respective buttons beneath the list. After creating the intent you are always able to train it further using this approach simply by clicking on the intent and then on “Get utterance suggestions” in the right column.
![](https://github.com/zia-ai/humanfirst/blob/master/media/wiki/Create%20Known%20Intent.gif)



### Training intents with similarity search

- The best way to efficiently train your intents is by using our similarity search feature. It can be accessed be clicking on the intent you would like to train when in the "Labeled data" menu. Simply click on "Get utterance suggestions" in the right panel and similarity based suggestions will be shown. You can add the utterance to the selected intent simply by clicking on it. When none of the remaining suggestions match the intent, you can reject them by clicking "None of these look good". Our machine learning model is improved by both accepted and rejected intents. You can also refresh the list, after selecting at least one utterance, by clicking on the spinning arrows directly below the list.
![](https://github.com/zia-ai/humanfirst/blob/master/media/wiki/Tinder%20Train.gif)



### Creating intents when you don't have data

[Watch video](https://vimeo.com/455826345 "Creating intents without data")
- When you don’t have data, creating valuable intents can be difficult. Most current solutions force you to create intents first and then manually add training phrases. HumanFirst allows you to work the other way around. 
- The suggested approach would be to create a TXT file with a brainstorm of relevant utterances. Once it has been imported you’ll be able to discover intents how you normally would from the “Unlabeled data” menu (see 
[Uploading](https://github.com/zia-ai/humanfirst/wiki/Tutorial-videos#uploading-unlabeled-data) and 
[Exploring Unlabeled Data](https://github.com/zia-ai/humanfirst/wiki/Tutorial-videos#exploring-unlabeled-data)).


### Using intent hierarchy

[Watch video](https://vimeo.com/455826223 "Using intent Hierarchy")
- Intent hierarchies help you collect utterances for an abstract concept and create a generic intent (ex: Has a question), and lets you refine it into more specialized sub-intents or specific intents (ex: Do you offer free trials).
![](https://github.com/zia-ai/humanfirst/blob/master/media/wiki/Hierarchy.png)
- From the “Labeled data” menu you are able to create sub-intents by clicking on the higher level intent and then clicking “Create sub-intent” directly beneath it.
![](https://github.com/zia-ai/humanfirst/blob/master/media/wiki/Create%20Sub-Intent.png)
- You are also able to create sub-intents by using the utterances already present in the generic intent. To do this, click on an intent and then on “Refactor utterances” in the right panel. You will then be able to select all utterances that may be grouped into a sub-intent while having the list re-sort, similar to the experience in “Unlabeled data”. You can then click “Next” and select the destination for these utterances. They can be used to create a sub-intent by clicking “Create here” beneath the original intent or they can be added to an existing intent by hovering over the intent and clicking “Move here”.
![](https://github.com/zia-ai/humanfirst/blob/master/media/wiki/Refactor%20sub-intent.gif)



### Merging similar intents

[Watch video](https://vimeo.com/455826470 "Merging similar intents")
- Whenever creating many intents, it is always possible to create two very similar intents. In this case, you’d like to merge these intents, grouping together all their training data. 
- Doing this is very simple. From the “Labeled data” menu, you can drag one of the intents onto the other. You will then be prompted to decide between making this intent a child of the other (a sub-intent) or merging the intents together. Simply click the “Merge intents” toggle and “confirm” to finish merging these intents.
![](https://github.com/zia-ai/humanfirst/blob/master/media/wiki/Merge%20Intents.gif)



### Exporting your HumanFirst project

[Watch video](https://vimeo.com/455826220 "Exporting your HumanFirst project")
- Once you've built, improved & refactored your intent classifiers in HumanFirst, you can export them for use in your 3rd party NLU platform of choice, such as RASA, Botpress, or a custom CSV format. This can be done from the "Export/integrations" menu. You will be prompted to select which intents you wish to export as well as the file format.
![](https://github.com/zia-ai/humanfirst/blob/master/media/wiki/Export.png)