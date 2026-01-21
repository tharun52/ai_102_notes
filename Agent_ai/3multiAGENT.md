# Multi-agent solutions

Microsoft Foundry Agent Service helps build multi-agent systems that break complex tasks into smaller, specialized roles.

## Connected agents

Connected agents let you decompose large tasks into collaborating agents with clearly defined responsibilities, useful for sensitive or personalized workflows.

- Main agent (orchestrator)
    1. Interpret user input  
    2. Select the appropriate connected agent  
    3. Forward relevant context and instructions  
    4. Aggregate or summarize results

- Connected agents (specialists)
    1. Execute a specific subtask from a clear prompt  
    2. Use tools if needed  
    3. Return results to the main agent

## Example agents in a ticketing triage workflow

- Priority agent — assigns priority: Low, Medium, High  
- Team agent — categorizes and assigns teams: frontend, backend, infra, marketing, etc.  
- Effort agent — estimates effort: Small, Medium, Large  
- Connected-agent tools — one tool per agent as required  
- Triage agent — consolidates outputs from priority, team, and effort agents

Code: [agent_triage.py](../../code/ai-agents/Labfiles/03b-build-multi-agent-solution/Python/agent_triage.py)

Example output:

The ticket regarding users being unable to reset their passwords from the mobile app has been triaged as follows:

- **Priority**: High — user-facing issue preventing account access  
- **Assigned Team**: Frontend — likely mobile app UX/code related  
- **Effort Estimate**: Medium — ~2–3 days, assuming existing APIs are available
