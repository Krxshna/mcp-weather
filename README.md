# 🌦️ MCP Weather

A simple, fast, and modern weather API microservice built with Python, powered by [Open-Meteo](https://open-meteo.com/) and the Model Context Protocol (MCP). Get real-time weather for any location—no API keys required!

---

## 🚀 What is this?

This project exposes weather data as an MCP tool, making it easy to fetch current weather for any latitude/longitude from your code, scripts, or AI agents. It uses Open-Meteo (a free, no-auth weather API) and is ready to run locally or as part of a larger MCP toolchain.

---

## 🏁 Quickstart

1. **Clone and set up your environment**
	```bash
	git clone https://github.com/Krxshna/mcp-weather.git
	cd mcp-weather
	python3 -m venv .venv
	source .venv/bin/activate
	pip install -r requirements.txt  
	```

2. **Run the MCP weather server**
	```bash
	python main.py
	```

3. **Call the tool**
	- Use the MCP CLI, or import and call `get_current_weather(latitude, longitude)` from your own Python code.

---

## 🧩 How does it work?

- The core logic is in [`main.py`](main.py).
- The tool uses `httpx` for async HTTP requests to Open-Meteo.
- No API keys or secrets are needed—Open-Meteo is free and anonymous.
- The MCP server exposes a tool:  
  `get_current_weather(latitude: float, longitude: float) -> str`

---

## 🛠️ Project Structure

```
mcp-weather/
├── main.py           # MCP tool server and weather logic
├── pyproject.toml    # Project metadata and dependencies
├── .gitignore
├── README.md
└── ...
```

---

## 🤔 Why MCP?

Model Context Protocol (MCP) lets you expose Python functions as tools for AI agents, scripts, or other services. This project is a minimal, real-world example.

---

This project is for learning and experimentation. PRs and suggestions welcome!
