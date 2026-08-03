# MCP Demo (mcpdemo)

A demonstration project showcasing the **Model Context Protocol (MCP)** using `mcp-use` to connect a Large Language Model (LLM) to local and remote MCP servers. 

This project uses MCP servers to let an LLM control a headless/headful web browser (via Playwright), search the web (via DuckDuckGo), or perform specific tasks like querying Airbnb accommodations.

---

## 📂 Project Structure

- **`app.py`**: The main entry point containing:
  - `run_memory_chat()`: An interactive terminal chat application that uses a Qwen model (`qwen-qwq-32b`) on Groq with conversational memory to run MCP tools.
  - `run_airbnb_example()`: A commented-out example showcasing how to search for Airbnb stays in Barcelona.
- **`browser_mcp.json`**: The MCP configuration file defining the servers available to the agent:
  - `playwright`: Automated browser actions (web automation, screenshots, etc.).
  - `airbnb`: Integration to find accommodations.
  - `duckduckgo-search`: Web search capability.
- **`pyproject.toml`**: Project metadata and dependency configuration.
- **`uv.lock`**: Lockfile for dependency management via `uv`.

---

## 🛠️ Setup & Installation

### 1. Prerequisites
- **Python 3.12 or higher**
- **Node.js & npm** (required to run MCP servers via `npx`)
- **[uv](https://github.com/astral-sh/uv)** (recommended for fast package management)

### 2. Install Dependencies
Initialize the virtual environment and install all required packages:
```bash
uv sync
```
*Alternatively, using standard pip:*
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r pyproject.toml
```

### 3. Environment Variables
Create a `.env` file in the root of the project and add your Groq API key:
```env
GROQ_API_KEY=your-groq-api-key-here
```

---

## 🚀 Running the Agent

To start the interactive CLI chat agent:

```bash
uv run python app.py
```

Once running, you can prompt the agent to perform actions. For example:
- *"Search DuckDuckGo for the latest news on MCP servers."*
- *"Open google.com and search for 'Playwright MCP'."*

To exit the chat, type `exit` or `quit`. To clear the agent's memory, type `clear`.

---

## 🔌 Configured MCP Servers

The project utilizes the following MCP servers defined in [`browser_mcp.json`](file:///Users/ragotmaragavendarnandagopal/Desktop/MCP/mcpdemo/browser_mcp.json):

```json
{
    "mcpServers": {
        "playwright": {
            "command": "npx",
            "args": ["@playwright/mcp@latest"]
        },
        "airbnb": {
            "command": "npx",
            "args": ["-y", "@openbnb/mcp-server-airbnb"]
        },
        "duckduckgo-search": {
            "command": "npx",
            "args": ["-y", "duckduckgo-mcp-server"]
        }
    }
}
```

Feel free to add other servers (e.g., SQLite, GitHub, or filesystem tools) to `browser_mcp.json` to extend the agent's capabilities.
