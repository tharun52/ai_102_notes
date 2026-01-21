http://learn.microsoft.com/en-gb/training/modules/get-started-prompt-flow-ai-studio/1-introduction


![Development Lifecycle](https://learn.microsoft.com/en-gb/training/wwl-data-ai/get-started-prompt-flow-ai-studio/media/development-lifecycle.png)

the lifecycle is like this

1.Initialization
2.Experimentation
3.Evaluation & refinement
4.Production

in Initialization
![Initalization](https://learn.microsoft.com/en-gb/training/wwl-data-ai/get-started-prompt-flow-ai-studio/media/initialization.png)

- Define the objective
- Collect a sample dataset
- Build a basic prompt
- Design the flow

in Experimentation
![Experimentation](https://learn.microsoft.com/en-gb/training/wwl-data-ai/get-started-prompt-flow-ai-studio/media/experimentation.png)

- Run the flow against a sample dataset
- Evaluate the prompt's performance
- If satisfied, move to evaluation and refinement
- If not, modify the flow or prompt

in Evaluation and refinement

- if satisfied, go with larger dataset
- if not, modify flow, identify potential bottlenecks or areas for optimization or refinement
- do this until satisfied so that we can test on larger dataset where we get to know how the model performs to new data

in Production
![Production](https://learn.microsoft.com/en-gb/training/wwl-data-ai/get-started-prompt-flow-ai-studio/media/production.png)

1. Optimize the flow for efficiency and effectiveness
2. Deploy the flow to an endpoint
3. Monitor performance and collect usage data and user feedback
4. Improve the flow as necessary based on insights

| Connection Type | Built-in Tools          |
|------------------|-------------------------|
| Azure OpenAI     | LLM or Python           |
| OpenAI           | LLM or Python           |
| Azure AI Search  | Vector DB Lookup or Python |
| Serp             | Serp API or Python      |
| Custom           | Python                  |



## Variant
   variant can represent a different prompt content or connection setting. Variants allow users to customize their approach for specific tasks, like, summarizing news articles.

## Monitoring metrics

- Groundedness: Measures alignment of the LLM application's output with the input source or database.
- Relevance: Assesses how pertinent the LLM application's output is to the given input.
- Coherence: Evaluates the logical flow and readability of the LLM application's text.
- Fluency: Assesses the grammatical and linguistic accuracy of the LLM application's output.
- Similarity: Quantifies the contextual and semantic match between the LLM application's output and the ground truth.

So basically prompt flow is what we did in mediverse