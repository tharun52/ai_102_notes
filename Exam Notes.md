
##  2️⃣Language & NLP 

### 🔹 Conversational Language Understanding (CLU / LUIS)

**Core concepts**

- **Intent** → What the user wants
- **Entity** → Important data in the utterance
- **Utterance** → Multiple examples of the same line 
#### Entity types (EXAM FAVORITES)

|Scenario|Entity to use|
|---|---|
|Free-form address, reason, description|**Machine-learned entity**|
|Fixed list (country, color, city list)|**List entity**|
|Strict format (email, phone)|**Regex entity**|
|Capture everything after phrase|**Pattern.any**|

📌 **Active Learning**

- Enable it by:
    ```
    log=true
    ```
    in the **prediction endpoint**
- Without logging → no active learning

---

### 🔹 Azure AI Language (Text Analytics)

|Task|Feature|
|---|---|
|Sentiment|Sentiment analysis|
|Extract names/places|Named Entity Recognition|
|Credit cards, emails|**PII detection**|
|Key topics|Key phrase extraction|

📌 **Disable data storage**

- Use:
    ```
    loggingOptOut=true
    ```

---
## 2️⃣ Speech (HEAVILY TESTED)

### 🔹 Speech Recognition vs Synthesis

|Task|Object|
|---|---|
|Speech → Text|**SpeechRecognizer**|
|Text → Speech|**SpeechSynthesizer**|
|Speech → Speech translation|TranslationRecognizer|

📌 **Speech-to-Speech Translation**

```csharp
translationConfig.SpeechRecognitionLanguage = "en-US";
translationConfig.AddTargetLanguage("de");
```

📌 **Azure AD authentication for Speech**

- Requires:
    - **Custom subdomain**
    - **Private endpoint**
---

## 3️⃣ Computer Vision 

### 🔹 OCR

- Use **Computer Vision Read API**
- For sensitive data → **run in container on-prem**

### 🔹 Image analysis (prebuilt)

| Requirement         | Feature                  |
| ------------------- | ------------------------ |
| Caption in sentence | **Image description**    |
| Photo vs drawing    | **Image type detection** |
| Objects             | Object detection         |
| Tags                | Content tags             |

📌 **Smart cropping**
- Endpoint:
    ```
    POST /vision/v3.1/generateThumbnail
    ```
- Param:
    ```
    smartCropping=true
    ```
    
- Use **region endpoint** (e.g. westus.api.cognitive.microsoft.com)

---
## 4️⃣ Custom Vision

### 🔹 Classification vs Detection

| Need             | Choose               |
| ---------------- | -------------------- |
| Label image      | Image classification |
| Location + count | **Object detection** |

### 🔹 Offline / Edge / No internet

- Use **Compact domain**
    - `General (compact)`
    - `Food` ❌ (not compact)

### 🔹 Fast retraining with new images

1. Upload all images
2. Get suggested tags
3. Review & confirm

---

### 🔹 Evaluation metrics (KNOW THIS)

| Metric    | Meaning                |
| --------- | ---------------------- |
| Precision | TP / (TP + FP)         |
| Recall    | TP / (TP + FN)         |
| mAP       | Mean AP across classes |

❌ Custom Vision does NOT show:

- F-score
- AUC
- Weighted accuracy

---

## 5️⃣ Face API (TRICKY BUT SCORABLE)

### 🔹 FaceList vs LargeFaceList

| List              | Limit         |
| ----------------- | ------------- |
| FaceList          | 1,000         |
| **LargeFaceList** | **1,000,000** |

📌 **Find similar faces**

```http
POST /face/v1.0/findsimilars
mode = matchFace
```

📌 **Identify people**

```http
POST /face/v1.0/identify
```

📌 **Add multiple images**

- Call:
    ```
    AddFaceFromStreamAsync
    ```
    multiple times

---

## 6️⃣ Content Moderation vs Content Safety

| Service                     | When to use             |
| --------------------------- | ----------------------- |
| **Content Moderator**       | Legacy exams, profanity |
| **Azure AI Content Safety** | Modern apps, GenAI      |

📌 **Text moderation**

- Use:
    
    - Text classification
    - Personal data (PII)

📌 **Image moderation**

- Adult score
    
- Racy score
    
- OCR (if text in image)
    

---

## 7️⃣ Azure OpenAI (SHORT BUT IMPORTANT)

📌 **Authentication**

- Use **API key**
    
- NOT SAS
    
- NOT bearer token (for REST)
    

📌 **Choose model**

- Use **deployment name**
    

📌 **ARM template throughput**

- Capacity is NOT RPM
    
- Rule:
    
    ```
    capacity = RPM ÷ 6
    ```
    
    Example:
    
    - 600 RPM → capacity **100**
        

---

## 8️⃣ Search, Monitoring, Video

### 🔹 Azure Cognitive Search

|Requirement|Solution|
|---|---|
|Block public access|**Private endpoint**|
|Per-app access|Query API keys|
|Drill-down filter|facetable|

### 🔹 Metrics & Anomalies

|Scenario|Service|
|---|---|
|Multi-sensor anomaly + RCA|**Metrics Advisor**|
|Single time series|Anomaly Detector|

### 🔹 Video Indexer

- Exclude brand:
    

```json
"tags": ["Excluded"],
"useBuiltIn": false
```

---

## 9️⃣ Containers (ON-PREM QUESTIONS)

📌 **All Cognitive Services containers require**

- Billing endpoint
    
- API key
    
- EULA acceptance
    

📌 **Speech containers**

- Need **approval first**
    
- Flow:
    
    1. Request approval
        
    2. Export model
        
    3. Run container
        

---

## 🔟 Responsible AI (EASY POINTS)

|Action|Principle|
|---|---|
|Inform users about data usage|**Transparency**|
|Fair access|Inclusiveness|
|Human review|Accountability|
|Data protection|Privacy & Security|

