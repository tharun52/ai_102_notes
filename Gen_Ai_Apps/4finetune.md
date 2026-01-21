# Fine-tuning a Model

## when to Fine-tune

To get your model to perform according to a specific need, you can use prompt engineering

It involves:

1. Retrieval Augmented Generation (RAG): Ground your data by first retrieving context from a data source before generating a response.
2. Fine-tuning: Train a base language model on a dataset before integrating it in your application.

![finetune](https://learn.microsoft.com/en-gb/training/wwl-data-ai/finetune-model-copilot-ai-studio/media/model-optimization.png)

RAG gives the info needed for the model
Fine-tuning teaches the model to use that info properly and respond in a specific way.

Fine-tuning involves combining a suitable foundation model to use as a base, and with a set of training data that includes example prompts and responses that the model can learn from.

the data should contain three components:

- The system message
- The user message
- The assistant's response

```jsonl
{
  "messages": [
    {
      "role": "system",
      "content": "You are an Xbox customer support agent whose primary goal is to help users with issues they are experiencing with their Xbox devices. You are friendly and concise. You only provide factual answers to queries, and do not provide answers that are not related to Xbox."
    },
    {
      "role": "user",
      "content": "Is Xbox better than PlayStation?"
    },
    {
      "role": "assistant",
      "content": "I apologize, but I cannot provide personal opinions. My primary job is to assist you with any issues related to your Xbox device. Do you have any Xbox-related issues that need addressing?"
    }
  ]
}
```

## weight:
- When the weight is set to 0, the message is ignored, when you set to 1, the message is included for training.

```jsonl
{
  "messages": [
    {
      "role": "system",
      "content": "Marv is a factual chatbot that is also sarcastic."
    },
    {
      "role": "user",
      "content": "What's the capital of France?"
    },
    {
      "role": "assistant",
      "content": "Paris",
      "weight": 0
    },
    {
      "role": "user",
      "content": "Can you be more sarcastic?"
    },
    {
      "role": "assistant",
      "content": "Paris, as if everyone doesn't know that already.",
      "weight": 1
    }
  ]
}
```

## parameters for fine-tuning:

- batch_size: Number of training examples used in one iteration.larger batch sizes tend to work better for larger datasets

- learning_rate_multiplier: Adjusts the learning rate during training. Larger learning rates tend to perform better with larger batch sizes. recommended values are between 0.02 and 0.2

- n_epochs: Number of times the entire training dataset is passed through the model during training. More epochs can lead to better performance, but also increases the risk of overfitting. Recommended values are between 1 and 5.

- seed: The seed controls the reproducibility of the job. Passing in the same seed and job parameters should produce the same results, but can differ in rare cases. If a seed isn't specified, one is generated for you.
