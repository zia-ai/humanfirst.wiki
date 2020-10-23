### General

<details>
  <summary>Are you a NLU engine?</summary>

***

* HumanFirst is not an NLU engine, but rather a centralized data layer on top of existing conversational AI platforms that makes it easier to discover, build, train, maintain and refactor intents and their training data.
* HumanFirst is platform agnostic in regards to the NLU engine you are using.

***

</details>

<details>
  <summary>What languages do you support ?</summary>

***

* We support 16 languages
* Arabic, Chinese-simplified, Chinese-traditional, English, French, German, Italian, Japanese, Korean, Dutch, Polish, Portuguese, Spanish, Thai, Turkish, Russian

***

</details>

### Data & Integrations

<details>
  <summary>How do you integrate with NLU engines?</summary>

***

* We integrate with Rasa & BotPress via our command line integration.
* DialogFlow & Luis integrations are coming soon.

***

</details>

<details>
  <summary>Where do you get suggestions from?</summary>

***

* Suggestions are not generated, they are taken out of the imported conversational data (utterances or full conversations)

***

</details>

<details>
  <summary>What are your data sources?</summary>

***

* Utterances data import via .txt file or .csv
* Two way conversations data import via .csv files

***

</details>

<details>
  <summary>Do you have templates for common intents hierarchy / taxonomy with public data?</summary>

***

* We are currently working on templates and exposing public / demo datasets

***

</details>

### Machine Learning 

<details>
  <summary>How does HumanFirst handle grammatical mistakes?</summary>

***

* Our system tolerates typos and mistakes because it uses sub-word tokens that will be resilient to typos and grammar errors.

***

</details>

<details>
  <summary>How do we get metrics / F-score / perplexity metrics ?</summary>

***

* Our pipeline does a stratified k-fold split and extracts key metrics for workspaces (f1, precision, recall)
* We don’t expose those just yet, but we do have them on the short term roadmap to help guide the development of intents.
* On top of that, we do plan to expose even more active learning features to streamline intents training process even more. 

***


</details>

<details>
  <summary>Can we manage multiple bots/agents structure?</summary>

***

* We have the concept of a workspace in which you can develop your intents structure. You can create multiple workspaces in a single account, which can be used to manage different projects within the same organization.
  * Conversational data can be shared across multiple workspaces.
* For companies managing projects for various clients, HumanFirst allows for distinct namespaces unique to each organization/client.

***

</details>

### Deployment and Privacy

<details>
  <summary>How is the application deployed at a customer premise?</summary>

***

* HumanFirst studio is a hosted solution, on premise deployment is on our roadmap, please let us know if this is something important for you.

***

</details>

<details>
  <summary>What’s the data privacy policy?</summary>

***

* The gist of it is that you remain in full control of your data. Take a look at how we manage data here.

***


</details>

<details>
  <summary>How secure is your application?</summary>

***

* The 2 co-founders were part of a password management company (PasswordBox) acquired by Intel Security - we apply top security practices throughout our application.

***

</details>

