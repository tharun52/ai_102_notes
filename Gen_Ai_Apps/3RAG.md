Rag means having a docu as a reference for ai to answer better
## RAG Implementation in Microsoft AI

For RAG to work in Microsoft AI, files must be stored in blob storage.

### AI Search Index
Azure AI Search serves as the data source for RAG operations.

### Keyword-Based Search
```python
rag_params = {
    "data_sources": [
        {
            "type": "azure_search",
            "parameters": {
                "endpoint": search_url,
                "index_name": "index_name",
                "authentication": {
                    "type": "api_key",
                    "key": search_key,
                }
            }
        }
    ],
}
```

### Vector-Based Search
For semantic search using vector embeddings, include an embedding model:

```python
rag_params = {
    "data_sources": [
        {
            "type": "azure_search",
            "parameters": {
                "endpoint": search_url,
                "index_name": "index_name",
                "authentication": {
                    "type": "api_key",
                    "key": search_key,
                },
                "query_type": "vector",
                "embedding_dependency": {
                    "type": "deployment_name",
                    "deployment_name": "<embedding_model_deployment_name>",
                },
            }
        }
    ],
}
```

### Chat Flow in RAG
![Chat Flow Diagram](https://learn.microsoft.com/en-gb/training/wwl-data-ai/build-copilot-ai-studio/media/chat-flow.png)

1. Append chat history to user input
2. Search index for relevant data
3. Augment question with retrieved context
4. Add system message and format chat history
5. Submit to language model for response
