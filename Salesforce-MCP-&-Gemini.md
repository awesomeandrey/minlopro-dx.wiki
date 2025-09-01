# About

MCP (Model Context Protocol) servers are a relatively new concept in the developer ecosystem, designed to act as a secure bridge between AI assistants (like GitHub Copilot or Claude) and external systems, including Salesforce. The primary purpose of using an MCP server for Salesforce Apex development is to allow AI to perform development tasks directly in your Salesforce org using natural language

Initially inspired by https://www.jthathapudi.com/blog/setting-up-salesforce-dx-mcp-with-claude-code-in-intellij

## Pricing

Familiarize yourself with pricing model before using Gemini!

<img width="258" height="242" alt="image" src="https://github.com/user-attachments/assets/89039116-d216-4eac-aa20-74e791aced4f" />

## Gemini Setup

1️⃣ Install [Google Gemini CLI](https://github.com/google-gemini/gemini-cli)
```
install gemini cli - npm install -g @google/gemini-cli
```

2️⃣ Generate a key from [Google AI Studio](https://aistudio.google.com/apikey) and ingest it into your environment as `GEMINI_API_KEY` variable (e.g. add to `.bashrc`).

3️⃣ Install [Salesforce MCP](https://developer.salesforce.com/blogs/2025/06/introducing-mcp-support-across-salesforce):
```
npm install -g @salesforce/mcp
```

4️⃣ Create/update `.gemini/settings.json` file in your root directory:

```
{
    "mcpServers": {
        "Salesforce DX": { // Arbitrary MCP server name
            "type": "stdio",
            "command": "npx",
            "args": ["-y", "@salesforce/mcp", "--orgs", "DEFAULT_TARGET_ORG", "--toolsets", "all"]
        }
    }
}

```

5️⃣ Invoke `gemini` command in terminal and have fun 😁

| `gemini` command startup | List Local MCP Servers | Sample Task for AI Agent|
| --- | --- | --- |
| <img width="637" height="270" alt="image" src="https://github.com/user-attachments/assets/21326771-157e-4b25-8af6-766a0cc21ab7" /> | <img width="709" height="342" alt="image" src="https://github.com/user-attachments/assets/1b61e995-dc41-4345-abb0-8ed562139998" /> | <img width="656" height="181" alt="image" src="https://github.com/user-attachments/assets/31684629-3ad9-4cc2-bc2f-7fbc95418ddf" /> |
