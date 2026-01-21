You can use foundry portal at https://ai.azure.com to deploy a ai model and chat with it.

choosing a ai model depends on :
    size
    purpose
    presision
    etc

you can compare different models on the foundry portal 


Microsoft Foundry SDK is a rest API that you can use to work with AI Foundry projects

pip install azure-ai-projects

from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient

project_endpoint = "https://......"
project_client = AIProjectClient(            
    credential=DefaultAzureCredential(),
    endpoint=project_endpoint)

check under the ai_test_1 folder for the first example code
here using the DefaultAzureCredential() it can use the az login credentials to run the code
also in the endpoint you need to use the endpoint of the model deployed not the full endpoint since it did not work for me

