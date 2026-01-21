### Azure Content Understanding 

**Azure Content Understanding** is a generative AI service that you can use to extract insights and data from multiple kinds of content.

![image](https://learn.microsoft.com/en-gb/training/wwl-data-ai/analyze-content-ai/media/content-understanding.png)

# Content Understanding analyzer

Content Understanding solutions are based on the creation of an _analyzer_; which is trained to extract specific information from a particular type of content based on a _schema_ that you define.

![image](https://learn.microsoft.com/en-gb/training/wwl-data-ai/analyze-content-ai/media/analyzer.png)

`contentunderstanding/analyzers`


```python
import json
import requests

# Get the buisness card schema
with open("card.json", "r") as file:
    schema_json = json.load(file)

# Use a PUT request to submit the schema for a new analyzer
analyzer_name = "business_card_analyser"

headers = {
    "Ocp-Apim-Subscription-Key": "<YOUR_API_KEY>",
    "Content-Type": "application/json"}

url = f"{<YOUR_ENDPOINT>}/contentunderstanding/analyzers/{analyzer_name}?api-version=2025-05-01-preview"

response = requests.put(url, headers=headers, data=json.dumps(schema_json))

# Get the response and extract the ID assigned to the operation
callback_url = response.headers["Operation-Location"]

# Use a GET request to check the status of the operation
result_response = requests.get(callback_url, headers=headers)

# Keep polling until the operation is complete
status = result_response.json().get("status")
while status == "Running":
    result_response = requests.get(callback_url, headers=headers)
    status = result_response.json().get("status")

print("Done!")
```

---
# Prebuilt models

Microsoft Azure Document Intelligence includes **prebuilt models** so you can handle common document types easily.

Example:
- **Invoice model.** Extracts common fields and their values from invoices.
- **Receipt model.** Extracts common fields and their values from receipts.
- **US Tax model.** Unified US tax model that can extract from forms such as W-2, 1098, 1099, and 1040.
- **ID document model.** Extracts common fields and their values from US drivers' licenses, European Union IDs and drivers license, and international passports.
- **Business card model.** Extracts common fields and their values from business cards.
- **Health insurance card model.** Extracts common fields and their values from health insurance cards.
- **Marriage certificate.** Extracts information from marriage certificates.
- **Credit/Debit card model.** Extracts common information from bank cards.
- **Mortgage documents.** Extracts information from mortgage closing disclosure, Uniform Residential Loan Application (Form 1003), Appraisal (Form 1004), Validation of Employment (Form 1005), and Uniform Underwriting and Transmittal Summary (Form 1008).
- **Bank statement model.** Extracts account information including beginning and ending balances, transaction details from bank statements.
- **Pay Stub model.** Extracts wages, hours, deductions, net pay, and other common pay stub fields.
- **Check model.** Extracts payee, amount, date, and other relevant information from checks.

The other models are designed to extract values from documents with less specific structures:

- # **Read model**:
	- Extracts text and languages from documents.
	- The read model can also detect the language that a line of text is written in and classify whether it's handwritten or printed text.
	- For multi-page PDF or TIFF files, you can use the `pages` parameter in your request to fix a page range for the analysis.
	- The read model is ideal if you want to extract words and lines from documents with no fixed or predictable structure.

- # **General document model:** 
	- Extract text, keys, values, entities, and selection marks from documents.
	- The general document model is the only prebuilt model to support entity extraction.
	- The types of entities you can detect include:
		- `Person`. The name of a person.
		- `PersonType`. A job title or role.
		- `Location`. Buildings, geographical features, geopolitical entities.
		- `Organization`. Companies, government bodies, sports clubs, musical bands, and other groups.
		- `Event`. Social gatherings, historical events, anniversaries.
		- `Product`. Objects bought and sold.
		- `Skill`. A capability belonging to a person.
		- `Address`. Mailing address for a physical location.
		- `Phone number`. Dialing codes and numbers for mobile phones and landlines.
		- `Email`. Email addresses.
		- `URL`. Webpage addresses.
		- `IP Address`. Network addresses for computer hardware.
		- `DateTime`. Calendar dates and times of day.
		- `Quantity`. Numerical measurements with their units.

 - # **Layout model:** 
	 - Extracts text and structure information from documents.
	 - As well as extracting text, the layout model returns selection marks and tables from the input image or PDF file.
	 - Selection marks are extracted with their bounding box, a confidence indicator, and whether they're selected or not.

```python
poller = document_analysis_client.begin_analyze_document(
        "prebuilt-layout", AnalyzeDocumentRequest(url_source=docUrl
    ))
result: AnalyzeResult = poller.result()
```

---
# Extract data from forms

 **`_Azure Document Intelligence_`** is a Vision API that extracts key-value pairs and table data from form documents.

**Uses of the Azure Document Intelligence service include**:
- Process automation
- Knowledge mining
- Industry-specific applications

Azure Document Intelligence uses Optical Character Recognition (OCR) capabilities and deep learning models to extract text, key-value pairs, selection marks, and tables from documents.

## Custom models:
	Azure's Azure Document Intelligence service supports supervised machine learning. You can train custom models and create composite models with form documents _and_ JSON documents that contain labeled fields.

To train a custom model:

1. Store sample forms in an Azure blob container, along with JSON files containing layout and label field information.
2. Generate a shared access security (SAS) URL for the container.
3. Use the **Build model** REST API function (or equivalent SDK method).
4. Use the **Get model** REST API function (or equivalent SDK method) to get the trained **model ID**.
OR
5. Use the Azure Document Intelligence Studio to label and train. There are two types of underlying models for custom forms _custom template models_ or _custom neural models_.
	 - **Custom template models** accurately extract labeled key-value pairs, selection marks, tables, regions, and signatures from documents. Training only takes a few minutes, and more than 100 languages are supported.
    - **Custom neural models** are deep learned models that combine layout and language features to accurately extract labeled fields from documents.This model is best for semi-structured or unstructured documents.

`DocumentAnalysisClient`


```python
endpoint = "YOUR_DOC_INTELLIGENCE_ENDPOINT"
key = "YOUR_DOC_INTELLIGENCE_KEY"

model_id = "YOUR_CUSTOM_BUILT_MODEL_ID"
formUrl = "YOUR_DOCUMENT"

document_analysis_client = DocumentAnalysisClient(
    endpoint=endpoint, credential=AzureKeyCredential(key)
)

# Make sure your document's type is included in the list of document types the custom model can analyze
task = document_analysis_client.begin_analyze_document_from_url(model_id, formUrl)
result = task.result()
```
---
# Azure AI Search

	Azure AI Search provides a cloud-based solution for indexing and querying a wide range of data sources, and creating comprehensive and high-scale search solutions.

![image](https://learn.microsoft.com/en-gb/training/wwl-data-ai/ai-knowldge-mining/media/ai-search.png)

At the heart of Azure AI Search solutions is the creation of an _index_ An index contains your searchable content and is created and updated by an **_indexer_**.

![Diagram of an indexer extracting documents from a source and creating an index.](https://learn.microsoft.com/en-gb/training/wwl-data-ai/ai-knowldge-mining/media/indexer.png)

- The indexing process works by creating a document for each indexed entity.
- During indexing, an _enrichment pipeline_ iteratively builds the documents that combine metadata from the data source with enriched fields extracted or generated by _skills_.
- Each indexed document has a JSON with fields like :
	- ***document***: 
	    - **metadata_storage_name**
	    - **metadata_author**
	    - **content**
	    - **normalized_images**
		    - **image0**
		    - **image1**

`SearchClient. search`