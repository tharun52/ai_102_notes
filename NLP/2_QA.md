# Question Answering solutions with Azure

**Azure Language** includes a _question answering_ capability, which enables you to define a _knowledge base_ of question and answer pairs that can be queried using natural language input.

![image](https://learn.microsoft.com/en-gb/training/wwl-data-ai/create-question-answer-solution-ai-language/media/diagram.png)


The **Knowledge base** includes sources from:

- Websites
- Files
- question and answer pairs

|                  | Question answering                                                                                   | Language understanding                                                                                               |
| ---------------- | ---------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Usage pattern    | User submits a question, expecting an answer                                                         | User submits an utterance, expecting an appropriate response or action                                               |
| Query processing | Service uses natural language understanding to match the question to an answer in the knowledge base | Service uses natural language understanding to interpret the utterance, match it to an intent, and identify entities |
| Response         | Response is a static answer to a known question                                                      | Response indicates the most likely intent and referenced entities                                                    |
| Client logic     | Client application typically presents the answer to the user                                         | Client application is responsible for performing appropriate action based on the detected intent                     |

## Multi-turn conversation

Sometimes you might need to ask follow-up questions to elicit more information from a user before presenting a definitive answer.

**For example:** suppose an initial question for a travel booking knowledge base is "How can I cancel a reservation?". A reservation might refer to a hotel or a flight, so a follow-up prompt is required to clarify this detail.


## Using Knowledge base

To ask a question to KB in REST API is like this 

```json
{
  "question": "What do I need to do to cancel a reservation?",
  "top": 2,
  "scoreThreshold": 20,
  "strictFilters": [
    {
      "name": "category",
      "value": "api"
    }
  ]
}
```


|Property|Description|
|---|---|
|`question`|Question to send to the knowledge base.|
|`top`|Maximum number of answers to be returned.|
|`scoreThreshold`|Score threshold for answers returned.|
|`strictFilters`|Limit to only answers that contain the specified metadata.|

**Response:**
```json
{
  "answers": [
    {
      "score": 27.74823341616769,
      "id": 20,
      "answer": "Call us on 555 123 4567 to cancel a reservation.",
      "questions": [
        "How can I cancel a reservation?"
      ],
      "metadata": [
        {
          "name": "category",
          "value": "api"
        }
      ]
    }
  ]
}
```


