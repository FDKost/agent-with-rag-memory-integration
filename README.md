# Agent with RAG Memory Integration

## Requirements
- [high] Integrate Qdrant: Set up a Qdrant client, create a collection, and implement functions to add and retrieve embeddings for documents used in RAG.
- [high] Integrate Ollama: Configure an Ollama LLM client, define prompt templates, and ensure the agent can generate responses based on retrieved context.
- [high] Define Tools with @tool: Create at least two tools (e.g., search_document, summarize_text) using the @tool decorator and expose them to the agent.
- [high] Create Agent via create_agent: Use the create_agent function to assemble the LLM, tools, and memory into a functional agent that can handle user queries.
- [normal] Testing and Validation: Write unit tests to verify that the agent retrieves correct context from Qdrant, calls Ollama correctly, and returns coherent responses.
