# 🚀 Microsoft Agent Framework

The **Microsoft Agent Framework** enables developers to quickly build intelligent agents on the **Foundry Agent Service**, supporting natural language processing and seamless access to built-in and custom tools with minimal code.

---

## 🔑 Core Concepts

- **BaseAgent**
    
    - Foundation class for all agents
        
    - Provides a unified interface
        
- **Agent Threads**
    
    - Maintain persistent conversation context
        
    - Manage history across interactions
        
- **Chat Messages**
    
    - Role-based messages:
        
        - `USER`
            
        - `ASSISTANT`
            
        - `SYSTEM`
            
        - `TOOL`
            
- **Workflow Orchestration**
    
    - Sequential execution
        
    - Parallel execution
        
    - Group conversations
        
    - Agent handoffs
        
- **Multi-modal Support**
    
    - Text
        
    - Images
        
    - Structured outputs
        
    - Vision capabilities
        
- **Function Tools**
    
    - Custom tools with automatic schema generation
        
- **Authentication**
    
    - Azure CLI
        
    - API Keys
        
    - MSAL
        
    - Role-Based Access Control (RBAC)
        

---

## 🧠 Microsoft Foundry Agent Core Components

- **AzureAIAgentClient**
    
    - Connects the agent to the Azure AI Foundry project
        
- **ChatAgent**
    
    - Main agent class
        
    - Combines:
        
        - Client
            
        - Instructions
            
        - Tools
            
- **AgentThread**
    
    - Manages:
        
        - Conversation history
            
        - Context state
            
- **Tools Integration**
    
    - Supports built-in and custom tools
        
- **Authentication Credentials**
    
    - Secure access management
        
- **Thread Management**
    
    - Ensures continuity across agent runs
        

---

## 🛠️ Types of Tools

### 🔹 Built-in Tools

- Web Search
    
- File Search
    
- Code Interpreter
    

### 🔹 Custom Function Tools

- Define functions using:
    
    - `Annotated`
        
    - `Field`
        
- Add tools by:
    
    - Passing the function to `ChatAgent` via the `tools` parameter
        
- Tool invocation:
    
    - Happens automatically based on the user prompt
        

---

## 🧪 Example: Custom Function Tool

```python
def get_weather(
    location: Annotated[str, Field(description="The location to get the weather for.")],
) -> str:
    """Get the weather for a given location."""
    return f"The weather in {location} is sunny with a high of 25°C."

# Create a ChatAgent with Azure AI client
async with (
    AzureCliCredential() as credential,
    ChatAgent(
        chat_client=AzureAIAgentClient(async_credential=credential),
        instructions="You are a helpful weather agent.",
        tools=get_weather,
    ) as agent,
):
    thread = agent.get_new_thread()

    # Ask a question
    first_query = "What's the weather like in Seattle?"
    print(f"User: {first_query}")

    first_result = await agent.run(first_query, thread=thread)
    print(f"Agent: {first_result.text}")
```

---

# 🤖 Multi-Agent Architecture in Agent Framework

In the Agent Framework, **multi-agents are organized using orchestration patterns**.

## Agent Roles

- **Executors**
    
    - Main agents that perform tasks
        
- **Edges**
    
    - Connections between agents
        
- **Switch-Case Edges**
    
    - Route execution to different executors
        
- **Fan-Out Edges**
    
    - Broadcast a message to all executors
        
- **Fan-In Edges**
    
    - Collect responses and merge them into one step
        

---

## 📡 Events in Agent Framework

- **WorkflowStartedEvent**
    
    - Triggered when workflow execution begins
        
- **WorkflowOutputEvent**
    
    - Emitted when workflow produces output
        
- **WorkflowErrorEvent**
    
    - Raised when an error occurs
        
- **ExecutorInvokeEvent**
    
    - Fired when an executor starts processing
        
- **ExecutorCompleteEvent**
    
    - Fired when an executor finishes execution
        
- **RequestInfoEvent**
    
    - Logged when an external request is made
        

---

# 🔄 Orchestration Patterns

## 1️⃣ Concurrent Orchestration

![Image](https://learn.microsoft.com/en-us/semantic-kernel/media/multi-agent-concurrent.png)

- Multiple agents work **at the same time**
    
- Best for:
    
    - Exploring different ideas
        
    - Solving problems from multiple angles
        
- Benefits:
    
    - Faster execution
        
    - Broader coverage of solutions
        

---

## 2️⃣ Sequential Orchestration

![Image](https://learn.microsoft.com/en-us/semantic-kernel/media/multi-agent-sequential.png)

- Agents execute **one after another**
    
- Output of one agent becomes input for the next
    
- Best for:
    
    - Step-by-step workflows
        
    - Predictable task pipelines
        
- Characteristics:
    
    - Fixed execution order
        
    - No dynamic decision-making
        

---

## 3️⃣ Group Chat Orchestration

![Image](https://learn.microsoft.com/en-us/semantic-kernel/media/multi-agent-group-chat.png)

- Models a **collaborative conversation**
    
- Participants:
    
    - Multiple AI agents
        
    - Optional human user
        
- Controlled by:
    
    - A central chat manager
        
- Use cases:
    
    - Meetings
        
    - Brainstorming
        
    - Debates
        
    - Collaborative problem solving
        

---

## 4️⃣ Handoff Orchestration

![Image](https://learn.microsoft.com/en-us/semantic-kernel/media/multi-agent-handoff.png)

- Multiple specialized agents
    
- Tasks are **handed off** based on:
    
    - Agent expertise
        
    - Task requirements
        
- Ideal for:
    
    - Large systems
        
    - Domain-specific workflows
        

---

## 5️⃣ Magnetic Orchestration

![Image](https://learn.microsoft.com/en-us/semantic-kernel/media/multi-agent-magentic.png)

- Uses a **Magnetic Manager**
    
- Responsibilities:
    
    - Decide which agent acts next
        
    - Track task progress
        
    - Maintain shared context
        
    - Adapt workflow dynamically
        
- Best for:
    
    - Complex problems
        
    - Iterative refinement
        
    - Adaptive decision-making


