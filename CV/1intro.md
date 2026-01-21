# Computer Vision

![image](https://learn.microsoft.com/en-gb/training/wwl-data-ai/analyze-images/media/computer-vision.png)
- Image analysis
- Optical character recognition (OCR)
- Face detection and analysis
- Video analysis

`ImageAnalysisClient`

```python
from azure.ai.vision.imageanalysis import ImageAnalysisClient
from azure.ai.vision.imageanalysis.models import VisualFeatures
from azure.core.credentials import AzureKeyCredential

client = ImageAnalysisClient(
    endpoint="<YOUR_RESOURCE_ENDPOINT>",
    credential=AzureKeyCredential("<YOUR_AUTHORIZATION_KEY>")
)

result = client.analyze(
    image_data=<IMAGE_DATA_BYTES>, # Binary data from your image file
    visual_features=[VisualFeatures.CAPTION, VisualFeatures.TAGS],
    gender_neutral_caption=True,
)
```

- Tags: a single word a image
- Dense caption: suggested text descriptions for an image
- Caption: longer caption
- objects: box around identified objects

---
# Reading text using azure cv

![image](https://learn.microsoft.com/en-gb/training/wwl-data-ai/read-text-images-documents-with-computer-vision-service/media/optical-character-recognition.png)

```python
from azure.ai.vision.imageanalysis import ImageAnalysisClient
from azure.ai.vision.imageanalysis.models import VisualFeatures
from azure.core.credentials import AzureKeyCredential

client = ImageAnalysisClient(
    endpoint="<YOUR_RESOURCE_ENDPOINT>",
    credential=AzureKeyCredential("<YOUR_AUTHORIZATION_KEY>")
)

result = client.analyze(
    image_data=<IMAGE_DATA_BYTES>, 
    visual_features=[VisualFeatures.READ],
    language="en",
)
```

- **Azure Vision**: includes an _image analysis_ capability that supports _optical character recognition_ (OCR)
- **Azure Document Intelligence**: is a service that you can use to extract information from complex digital documents. Designed for  extracting text, key-value pairs, tables, and structures from documents
- **Azure Content Understanding**: is a service that you can use to analyze and extract information from multiple kinds of content; including documents, images, audio streams, and video.

---
# Face detection, analysis, and recognition

![image](https://learn.microsoft.com/en-gb/training/wwl-data-ai/detect-analyze-recognize-faces/media/face-api.png)

`FaceClient`

```python
features = [FaceAttributeTypeDetection01.HEAD_POSE, FaceAttributeTypeDetection01.OCCLUSION, FaceAttributeTypeDetection01.ACCESSORIES]

with open("<IMAGE_FILE_PATH>", mode="rb") as image_data: detected_faces = face_client.detect( image_content=image_data.read(), detection_model=FaceDetectionModel.DETECTION01, recognition_model=FaceRecognitionModel.RECOGNITION01, return_face_id=True, return_face_attributes=features, )
```

To train a facial recognition model with the Face service:

1. Create a **Person Group** that defines the set of individuals you want to identify (for example, _employees_).
2. Add a **Person** to the **Person Group** for each individual you want to identify.
3. Add detected faces from multiple images to each **person**, preferably in various poses. The IDs of these faces will no longer expire after 24 hours (so they're now referred to as _persisted_ faces).
4. Train the model.
![image](https://learn.microsoft.com/en-gb/training/wwl-data-ai/detect-analyze-recognize-faces/media/person-groups.png)

---
# Image classification

_Image classification_ is a common computer vision problem that requires software to analyze an image and categorize (or _classify_) it.
![image](https://learn.microsoft.com/en-gb/training/wwl-data-ai/classify-images/media/image-classification.png)

`CustomVisionPredictionClient`

`classify_image`


```python 
from msrest.authentication import ApiKeyCredentials
from azure.cognitiveservices.vision.customvision.prediction import CustomVisionPredictionClient


 # Authenticate a client for the prediction API
credentials = ApiKeyCredentials(in_headers={"Prediction-key": "<YOUR_PREDICTION_RESOURCE_KEY>"})
prediction_client = CustomVisionPredictionClient(endpoint="<YOUR_PREDICTION_RESOURCE_ENDPOINT>",
                                                 credentials=credentials)

# Get classification predictions for an image
image_data = open("<PATH_TO_IMAGE_FILE>"), "rb").read()
results = prediction_client.classify_image("<YOUR_PROJECT_ID>",
                                           "<YOUR_PUBLISHED_MODEL_NAME>",
                                           image_data)

# Process predictions
for prediction in results.predictions:
    if prediction.probability > 0.5:
        print(image, ': {} ({:.0%})'.format(prediction.tag_name, prediction.probability))
```
---
# Object detection

![image](https://learn.microsoft.com/en-gb/training/wwl-data-ai/detect-objects-images/media/object-detection.png)

`CustomVisionPredictionClient`

`detect_image`

```python
from msrest.authentication import ApiKeyCredentials
from azure.cognitiveservices.vision.customvision.prediction import CustomVisionPredictionClient


 # Authenticate a client for the prediction API
credentials = ApiKeyCredentials(in_headers={"Prediction-key": "<YOUR_PREDICTION_RESOURCE_KEY>"})
prediction_client = CustomVisionPredictionClient(endpoint="<YOUR_PREDICTION_RESOURCE_ENDPOINT>",
                                                 credentials=credentials)

# Get classification predictions for an image
image_data = open("<PATH_TO_IMAGE_FILE>", "rb").read()
results = prediction_client.detect_image("<YOUR_PROJECT_ID>",
                                           "<YOUR_PUBLISHED_MODEL_NAME>",
                                           image_data)

# Process predictions
for prediction in results.predictions:
    if prediction.probability > 0.5:
        left = prediction.bounding_box.left
        top = prediction.bounding_box.top 
        height = prediction.bounding_box.height
        width =  prediction.bounding_box.width
        print(f"{prediction.tag_name} ({prediction.probability})")
        print(f"  Left:{left}, Top:{top}, Height:{height}, Width:{width}")
```

---
# Analyze Video

The **Azure Video Indexer** service is designed to help you extract information from videos.

- _Facial recognition_ - detecting the presence of individual people in the image.
- _Optical character recognition_ - reading text in the video.
- _Speech transcription_ - creating a text transcript of spoken dialog in the video.
- _Topics_ - identification of key topics discussed in the video.
- _Sentiment_ - analysis of how positive or negative segments within the video are.
- _Labels_ - label tags that identify key objects or themes throughout the video.
- _Content moderation_ - detection of adult or violent themes in the video.
- _Scene segmentation_ - a breakdown of the video into its constituent scenes.

---
# Generate image

With Microsoft Foundry, you can use language models to generate content based on natural language prompts.

![image](https://learn.microsoft.com/en-gb/training/wwl-data-ai/generate-images-azure-openai/media/image-generation.png)

Image-generation models:
- DALL-E 3
- GPT-Image 1