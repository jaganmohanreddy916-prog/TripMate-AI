# TripMate AI

TripMate AI is a travel-planning project built with Python, LangGraph and the Model Context Protocol (MCP).

Enter a travel request in normal language, and the application coordinates different workflow steps to gather information and generate a suggested itinerary.

## Features

- Natural-language travel requests
- Multi-step workflow orchestration using LangGraph
- MCP integration with external tools
- Airport and airline information using AviationStack
- Hotel-related information using Tavily
- Weather information using OpenWeather
- Groq language model integration
- PostgreSQL conversation-state persistence
- FastAPI web interface

## Technologies

Python, LangGraph, LangChain, MCP, FastAPI, Groq, PostgreSQL, Tavily, AviationStack, OpenWeather, HTML, CSS and JavaScript.

## Run locally

1. Clone this repository.
2. Create and activate a Python virtual environment.
3. Install dependencies using `pip install -r requirements.txt`.
4. Copy `.env.example` to `.env`.
5. Add your API keys and PostgreSQL connection string.
6. Run `python app.py`.
7. Open `http://127.0.0.1:8000`.

## Note

This is a learning and portfolio project. It generates suggested travel plans; it does not book flights or hotels or guarantee live prices and availability.

## License

See the LICENSE file.
