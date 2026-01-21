## AI Agents

AI agents are smart applications that use language models to understand what you need and then take action to help you. They can answer questions, make decisions, and complete tasks automatically.

![AI Agent Architecture](https://learn.microsoft.com/en-gb/training/wwl-data-ai/ai-agent-fundamentals/media/ai-agent-architecture.png)

### Capabilities

AI agents can perform:
- Knowledge integration and reasoning
- Task automation through functions
- Intelligent decision-making
- Service integration
- Cross-agent communication
- End-to-end automation

### Security Measures

To protect agents from security threats:
- Control access tightly (RBAC)
- Validate all inputs
- Add human oversight for critical actions
- Track everything
- Keep your models healthy

### AI Agents vs. Traditional AI

While traditional AI helps developers integrate features like recommendation systems, chatbots, and image recognition into applications, AI agents can help build the entire application end-to-end.

### Developing AI Agents in Microsoft Azure AI Foundry

![AI Agent Code Pattern](https://learn.microsoft.com/en-gb/training/wwl-data-ai/develop-ai-agent-azure/media/ai-agent-code-pattern.png)

1. Connect to the AI Foundry project using the endpoint and Entra ID authentication
2. Get or create an agent, specifying the model deployment, instructions, and tools
3. Create a thread for the chat session
4. Add messages to the thread and invoke the agent
5. Check thread status and retrieve messages and artifacts
6. Repeat steps 4-5 as needed for the conversation loop
7. Delete the agent and thread to clean up resources

### Tools

**Knowledge Tools:**
- Bing Search
- File Search
- Azure AI Search
- Microsoft Fabric

**Action Tools:**
- Code Interpreter
- Custom Function
- Azure Function
- OpenAPI Spec

VS Code Extension

![Gif](https://learn.microsoft.com/en-gb/training/wwl-data-ai/develop-ai-agents-vs-code/media/vs-code-deploy-model.gif)

