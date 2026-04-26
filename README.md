# 🤖 AI Project - n8n Workflows

A curated collection of AI-powered automation workflows built with [n8n](https://n8n.io/), integrating Large Language Models (LLMs), Jira, LinkedIn, and more.

---

## 📁 Project Structure

```
AI-Project-n8n/
└── n8n/
    ├── AI_2X_ 01 groq_Agent.json              # Groq LLM Agent workflow
    ├── AI_2X_02_OllamaAgent.json              # Ollama Agent (v1)
    ├── AI_2X_03_OllamaAgent.json              # Ollama Agent (v2)
    ├── AI_2X_04_Jira_Agent.json               # Jira integration agent
    ├── AI_2X_05_Jira_Agent_Read.json          # Jira read agent
    ├── AI_2X_06_Jira_Agent_Testcase_generator.json  # AI test case generator
    ├── Chat with the news.json                # News chat workflow
    ├── LinkedIn_Workflow Upload.json          # LinkedIn upload automation
    ├── LinkedIn_Workflow.json                 # LinkedIn posting workflow
    └── Send_TC.json                           # Send test cases workflow
```

---

## 🚀 Workflows Overview

| Workflow | Description |
|----------|-------------|
| **Groq Agent** | AI agent powered by Groq's ultra-fast LLM inference |
| **Ollama Agent (v1 & v2)** | Local AI agents using Ollama for privacy-first LLM execution |
| **Jira Agent** | Bidirectional Jira integration — create, read, and manage issues |
| **Jira Test Case Generator** | AI-powered automatic test case generation from Jira tickets |
| **Chat with News** | Conversational AI agent that fetches and discusses current news |
| **LinkedIn Workflows** | Automated LinkedIn content creation and publishing |
| **Send TC** | Automated delivery of generated test cases |

---

## 🛠️ Prerequisites

- [n8n](https://n8n.io/) (self-hosted or cloud)
- API keys for the relevant services:
  - **Groq** — [console.groq.com](https://console.groq.com)
  - **Ollama** — [ollama.ai](https://ollama.ai) (local setup)
  - **Jira** — Atlassian API token
  - **LinkedIn** — LinkedIn Developer App credentials

---

## 📥 How to Import Workflows

1. Open your n8n instance
2. Navigate to **Workflows** → **Import from File**
3. Select any `.json` file from the `n8n/` folder
4. Configure your credentials in the workflow nodes
5. Activate the workflow

---

## ⚠️ Security Notice

- **Never commit** `.env` files, API keys, or credentials directly into workflows
- Use n8n's built-in **Credentials Manager** to store secrets securely
- Review the `.gitignore` to ensure sensitive files are excluded

---

## 📄 License

This project is for educational and demonstration purposes.

---

## 👩‍💻 Author

**Deepika Lakshmikanth**  
[GitHub](https://github.com/DeepikaLakshmikanth)
