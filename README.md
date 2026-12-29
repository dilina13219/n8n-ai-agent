# n8n AI News Agent

A chat-based AI agent built with n8n. It searches Google News, does calculations and remembers the conversation.

## Workflow

| Node | Purpose |
|---|---|
| When chat message received | Starts the workflow |
| AI Agent | Decides which tool to use |
| OpenAI Chat Model | Language model (`chat-latest`) |
| Simple Memory | Keeps recent chat history |
| Calculator | Math |
| SerpApi (google_news) | News search |

## Requirements

- Docker
- OpenAI API key
- SerpApi API key

## Setup

1. Run n8n:

   ```
   docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n:latest
   ```

2. Open http://localhost:5678
3. Create a new workflow, then use the `...` menu > **Import** > from file, and select `ai-agent.json`.
4. If the SerpApi node shows as missing, install the community node `n8n-nodes-serpapi`.
5. Add your own OpenAI and SerpApi credentials.
6. Click **Open chat** and try:

   > Search the latest AI news and summarize the top 3 stories.

## Security

API keys are not part of this repository. Never commit them.
