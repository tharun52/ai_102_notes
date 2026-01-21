
# Intro to NLP (Natural Language Processing)

NLP helps computers understand and analyze human language. Common NLP tasks include:

- **Language detection** – determining the language in which text is written  
- **Key phrase extraction** – identifying important words and phrases that represent the main points  
- **Sentiment analysis** – determining how positive or negative the text is  
- **Named entity recognition (NER)** – detecting entities like people, locations, dates, organizations, etc.  
- **Entity linking** – linking detected entities to known references (for example, Wikipedia)

---

## 1. Detect Language

Used to identify the language of a given text.  
Maximum text length: **5,120 characters**

### Example

**Input**
```json
{
  "documents": [
    {
      "id": "1",
      "text": "Hello, I would like to take a class at your University. ¿Se ofrecen clases en español? Es mi primera lengua y más fácil para escribir. Que diriez-vous des cours en français?"
    }
  ]
}
```

**Output**

```json
{
  "documents": [
    {
      "id": "1",
      "detectedLanguage": {
        "name": "(Unknown)",
        "iso6391Name": "(Unknown)",
        "confidenceScore": 0.0
      },
      "warnings": []
    }
  ],
  "errors": [],
  "modelVersion": "2022-10-01"
}
```

---

## 2. Extract Key Phrases

Key phrase extraction identifies the main ideas or topics in the text.

### Input

```json
{
  "kind": "KeyPhraseExtraction",
  "parameters": {
    "modelVersion": "latest"
  },
  "analysisInput": {
    "documents": [
      {
        "id": "1",
        "language": "en",
        "text": "You must be the change you wish to see in the world."
      },
      {
        "id": "2",
        "language": "en",
        "text": "The journey of a thousand miles begins with a single step."
      }
    ]
  }
}
```

### Output

```json
{
  "kind": "KeyPhraseExtractionResults",
  "results": {
    "documents": [
      {
        "id": "1",
        "keyPhrases": ["change", "world"],
        "warnings": []
      },
      {
        "id": "2",
        "keyPhrases": ["miles", "single step", "journey"],
        "warnings": []
      }
    ],
    "errors": [],
    "modelVersion": "2021-06-01"
  }
}
```

---

## 3. Analyze Sentiment

Sentiment analysis determines whether the text is **positive**, **negative**, or **neutral**.

### Input

```json
{
  "kind": "SentimentAnalysis",
  "parameters": {
    "modelVersion": "latest"
  },
  "analysisInput": {
    "documents": [
      {
        "id": "1",
        "language": "en",
        "text": "Good morning!"
      }
    ]
  }
}
```

### Output

```json
{
  "kind": "SentimentAnalysisResults",
  "results": {
    "documents": [
      {
        "id": "1",
        "sentiment": "positive",
        "confidenceScores": {
          "positive": 0.89,
          "neutral": 0.1,
          "negative": 0.01
        },
        "sentences": [
          {
            "sentiment": "positive",
            "confidenceScores": {
              "positive": 0.89,
              "neutral": 0.1,
              "negative": 0.01
            },
            "offset": 0,
            "length": 13,
            "text": "Good morning!"
          }
        ],
        "warnings": []
      }
    ],
    "errors": [],
    "modelVersion": "2022-11-01"
  }
}
```

---

## 4. Extract Entities (Named Entity Recognition)

NER identifies real-world entities such as people, places, and dates.

### Input

```json
{
  "kind": "EntityRecognition",
  "parameters": {
    "modelVersion": "latest"
  },
  "analysisInput": {
    "documents": [
      {
        "id": "1",
        "language": "en",
        "text": "Joe went to London on Saturday"
      }
    ]
  }
}
```

### Output

```json
{
  "kind": "EntityRecognitionResults",
  "results": {
    "documents": [
      {
        "id": "1",
        "entities": [
          {
            "text": "Joe",
            "category": "Person",
            "offset": 0,
            "length": 3,
            "confidenceScore": 0.62
          },
          {
            "text": "London",
            "category": "Location",
            "subcategory": "GPE",
            "offset": 12,
            "length": 6,
            "confidenceScore": 0.88
          },
          {
            "text": "Saturday",
            "category": "DateTime",
            "subcategory": "Date",
            "offset": 22,
            "length": 8,
            "confidenceScore": 0.8
          }
        ],
        "warnings": []
      }
    ],
    "errors": [],
    "modelVersion": "2021-01-15"
  }
}
```

---

## 5. Extract Linked Entities

Entity linking resolves ambiguous words by linking them to specific real-world references.

**Example:**

- _“Venus shining in the sky”_ → Planet Venus
    
- _“Venus, the goddess of beauty”_ → Roman goddess Venus
    

### Input

```json
{
  "kind": "EntityLinking",
  "parameters": {
    "modelVersion": "latest"
  },
  "analysisInput": {
    "documents": [
      {
        "id": "1",
        "language": "en",
        "text": "I saw Venus shining in the sky"
      }
    ]
  }
}
```

### Output

```json
{
  "kind": "EntityLinkingResults",
  "results": {
    "documents": [
      {
        "id": "1",
        "entities": [
          {
            "bingId": "89253af3-5b63-e620-9227-f839138139f6",
            "name": "Venus",
            "matches": [
              {
                "text": "Venus",
                "offset": 6,
                "length": 5,
                "confidenceScore": 0.01
              }
            ],
            "language": "en",
            "id": "Venus",
            "url": "https://en.wikipedia.org/wiki/Venus",
            "dataSource": "Wikipedia"
          }
        ],
        "warnings": []
      }
    ],
    "errors": [],
    "modelVersion": "2021-06-01"
  }
}
```

---
