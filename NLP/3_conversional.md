## Pre-configured features:

Do not need to do anything, already there
- Summarization
- Named entity recognition
- Personally identifiable information (PII) detection
- Key phrase extraction
- Sentiment analysis
- Language detection

## Learned features:

Learned features require you to label data, train, and deploy your model to make it available to use in your application.
- **Conversational language understanding (CLU)** - helps users to build custom natural language understanding models to predict overall intent and extract important information from incoming utterances
- **Custom named entity recognition**- takes custom labeled data and extracts specified entities from unstructured text.
- **Custom text classification**- enables users to classify text or documents as custom defined groups.
- **Question answering** - provides answers to questions provided as input. 


[REST apis](https://learn.microsoft.com/en-gb/training/modules/build-language-understanding-model/2-understand-resources-for-building)



### _Utterances_:
	phrases that a user might enter when interacting with an application that uses your language model

For example:
- **GetTime**:
    - "What time is it?"
    - "What is the time?"
    - "Tell me the time"
- **None**:
    - "Hello"
    - "Goodbye"

|Utterance|Intent|Entities|
|---|---|---|
|What is the time?|GetTime||
|What time is it in _London_?|GetTime|Location (London)|
|What's the weather forecast for _Paris_?|GetWeather|Location (Paris)|
|Will I need an umbrella _tonight_?|GetWeather|Time (tonight)|
|What's the forecast for _Seattle tomorrow_?|GetWeather|Location (Seattle), Time (tomorrow)|
|Turn the _light_ on.|TurnOnDevice|Device (light)|
|Switch on the _fan_.|TurnOnDevice|Device (fan)|

### different component types of _entities_

- **Learned** entities: Give an entity a name like **Monday**
- **List** entities: Give an set of entities a name like monday, tuesday as **DayOfWeek**
- **Prebuilt** entities: Already present common entites

Sometimes, different intent can be with similar _Utterances_ like:
- "Turn on the kitchen light"
- "Is the kitchen light on?"
- "Turn off the kitchen light"

So it is important to define intent with different formats of utterances like:
- **TurnOnDevice**:
    - "Turn on the {DeviceName}"
    - "Switch on the {DeviceName}"
    - "Turn the {DeviceName} on"
- **GetDeviceStatus**:
    - "Is the {DeviceName} on[?]"
- **TurnOffDevice**:
    - "Turn the {DeviceName} off"
    - "Switch off the {DeviceName}"
    - "Turn off the {DeviceName}"


## Creating a Conversional model

Creating a model is an iterative process with the following activities:
![image](https://learn.microsoft.com/en-gb/training/wwl-data-ai/build-language-understanding-model/media/train-test-publish-review.png)
1. Train a model to learn intents and entities from sample utterances.
2. Test the model interactively or using a testing dataset with known labels
3. Deploy a trained model to a public endpoint so client apps can use it
4. Review predictions and iterate on utterances to train your model