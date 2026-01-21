# 🔗 Agent-to-Agent (A2A) Protocol

- **Agent-to-Agent (A2A) protocol**
   - A standardized way for AI agents to communicate and collaborate
    - Enables seamless, secure, and structured agent communication
- **Key Benefits**
    - Manage connections to remote agents
    - Delegate requests to the appropriate agent
    - Enable standardized inter-agent communication
- **Core A2A Concepts**
    
    - **Agent Skills**
        
        - Define what an agent can do
        - **Agent Card**
        - A document describing the agent and its capabilities

---
## 🧠 Agent Skills

- Describe a **specific capability or function** an agent can perform
- Used by other agents or routing systems to determine suitability for tasks
---

## 🪪 Agent Card

- Acts like a **digital business card** for the agent
- A structured document that:
    - Describes agent capabilities
    - Lists supported skills
    - Explains how to interact with the agent
- Retrieved by
    - Routing agents
    - Clients
    - Other agents
---
## ⚙️ Agent Executor

- Core component of an A2A agent
- Responsible for:
    - Processing incoming requests
    - Generating responses
    - Communicating with clients or other agents
- Acts as a **bridge** between:
    - A2A protocol
    - Agent-specific business logic
- The `AgentExecutor` interface:
    - Handles all incoming requests sent to the agent     

---

## 🏗️ Core Components of an Agent Server

### 📄 Agent Card

- Describes:
    - Agent capabilities
    - Skills
    - Input/output modes
- Exposed at a standard endpoint:
    - `/.well-known/agent-card.json`
- Enables discovery by clients and other agents

---

### 🔁 Request Handler

- Routes incoming requests to the appropriate `AgentExecutor` methods
   - Examples:
        - `execute`
        - `cancel`

- Manages task lifecycle using a **Task Store**
    - Tracks:
        
        - Tasks
        - Streaming data
        - Resubscriptions
- Required even for simple agents to ensure reliable interactions
---

### 🌐 Server Application

- Built using a web framework:
    - **Starlette** (Python)
- Runs with an ASGI server:
    - **Uvicorn**
- Responsibilities:
    - Listen on a network interface and port
    - Expose:
        - Agent Card endpoint
        - Request Handler endpoints       
- Enables clients and agents to interact with the agent
