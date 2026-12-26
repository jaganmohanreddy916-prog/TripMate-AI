# TripMate AI ✈️

TripMate AI is an AI-powered travel planning assistant built using Python, LangGraph and the Model Context Protocol (MCP).

The idea behind this project is to make travel planning easier. Instead of searching for flights, hotels, weather conditions and places separately, users can describe their travel requirements in normal language and get a suggested travel plan in one place.

The application uses a multi-step AI workflow to collect travel-related information, process it and generate an itinerary.

## What can TripMate AI do?

- Accept travel requests in natural language.
- Coordinate multiple travel-planning steps through LangGraph.
- Retrieve airport and airline information using AviationStack.
- Search for hotel-related information using Tavily.
- Retrieve weather conditions and forecast information using OpenWeather.
- Generate travel suggestions using a Groq-hosted language model.
- Maintain conversation state using PostgreSQL.
- Display the generated travel plan through a web interface.

## How does it work?

TripMate AI follows a multi-step workflow rather than depending on a single LLM call to handle the entire request.

### 1. User Request

The user enters travel details such as destination, duration, budget and other requirements through the web interface.

### 2. Workflow Orchestration

FastAPI receives the request and passes it to the LangGraph workflow. LangGraph manages the execution and movement of information between the different steps.

### 3. Flight Information

The flight step connects through MCP to AviationStack to retrieve available airport and airline information relevant to the request.

### 4. Hotel Research

The hotel step uses the Tavily MCP integration to search the web for relevant accommodation information.

### 5. Weather Information

A custom OpenWeather MCP server retrieves weather conditions and forecast information for the destination.

### 6. Itinerary Generation

The collected information is passed through the itinerary-generation step. The language model uses the available information and the user's requirements to prepare a suggested travel schedule.

### 7. Final Response

The final response is returned to the FastAPI application and displayed on the website.

## Why did I use these technologies?

**LangGraph:** Used to organize the travel-planning process into separate steps and manage the flow of information between them.

**MCP:** Used as a standard way for the AI application to connect with external tools and services.

**Groq:** Provides the language model used to understand requests and generate travel suggestions.

**PostgreSQL:** Stores workflow checkpoint information so conversation state can be maintained.

**FastAPI:** Handles requests between the frontend and backend.

**Tavily, AviationStack and OpenWeather:** Provide access to external travel-related information.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| AI Workflow | LangGraph, LangChain |
| Tool Integration | Model Context Protocol (MCP) |
| LLM | Groq |
| Backend | FastAPI |
| Database | PostgreSQL |
| Web Search | Tavily |
| Flight Information | AviationStack |
| Weather Information | OpenWeather |
| Frontend | HTML, CSS, JavaScript |

## Project Structure

```text
TripMate-AI/
├── app.py
├── backend.py
├── mcp_client.py
├── custom_weather_mcp_server.py
├── tools/
│   ├── __init__.py
│   ├── flight_tool.py
│   └── tavily_tool.py
├── templates/
│   └── index.html
├── static/
│   ├── style.css
│   └── script.js
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Running the Project Locally

### Prerequisites

- Python 3.11 or newer
- PostgreSQL database
- Groq API key
- Tavily API key
- AviationStack API key
- OpenWeather API key
- uv and uvx installed

### 1. Clone the repository

```bash
git clone https://github.com/jaganmohanreddy916-prog/TripMate-AI.git
cd TripMate-AI
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file from the example:

```powershell
Copy-Item .env.example .env
```

Add your own API keys and PostgreSQL connection string to the `.env` file.

Never upload your actual `.env` file to GitHub.

### 5. Start the application

```bash
python app.py
```

Open the following address in your browser:

http://127.0.0.1:8000

## Project Scope

TripMate AI is a personal learning and portfolio project developed to explore multi-step AI workflows and MCP-based tool integration.

It generates suggested travel plans using information returned by connected services. It is not a flight or hotel booking platform. It does not guarantee live ticket prices, seat availability, hotel availability or bookings. Information and estimates should be verified with the respective providers.

## What I explored while building this project

- Building multi-step AI workflows with LangGraph.
- Connecting external services through MCP.
- Managing asynchronous operations in Python.
- Maintaining workflow state with PostgreSQL.
- Integrating APIs with an AI-powered backend.
- Connecting a frontend to a FastAPI application.

## License

See the LICENSE file.
