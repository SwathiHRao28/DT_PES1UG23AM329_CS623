# Traffic Digital Twin: Infrastructure Engine

A comprehensive Capstone Project for analyzing traffic infrastructure interventions, checking physical feasibility, modifying network graphs, and leveraging AI for smart infrastructure suggestions.

## Features

- **Region Data Loading**: Ingests real-world road networks and building footprints from OpenStreetMap using OSMnx and GeoPandas.
- **Feasibility Engine**: Checks proposed infrastructure routes against existing building geometries to detect collisions and physical constraints.
- **Graph Modification Engine**: Splices new routes into the existing network graph, analyzing new connections, distances, and network connectivity improvements.
- **Smart Suggestion Configurator (Smart Architect)**: Uses the Groq Mixtral LLM (or fallback heuristics) to recommend optimal infrastructure types (e.g., Flyover, Tunnel, Surface Road) based on collision density, route efficiency, and geometry.
- **Intervention Tools & Proposal Analyzer**: Visualizes infrastructure impacts, compares multiple route proposals, and provides detailed metrics to determine the best solution. Includes exporting to GraphML and SUMO formats.

## Architecture

This project is built around the following core modules:
- `feasibility_engine/` - Physical constraint checking
- `graph_modification/` - Network splicing and edge recalculation
- `smart_suggestion_engine/` - AI-powered recommendations (Groq Mixtral)
- `visualization/` - Interactive folium maps integrated with Streamlit
- `utils/` - Data ingestion (OSM loading) and coordinate transformations

## Tech Stack

- **Frontend**: Streamlit, Streamlit-Folium
- **Data Processing**: OSMnx, GeoPandas, NetworkX, Shapely, Pandas
- **Mapping**: Folium
- **AI/LLM**: Groq API (Mixtral 8x7B)

## Setup & Installation

1. **Clone the repository**:
   ```bash
   git clone <repository_url>
   cd traffic-infra-engine
   ```

2. **Create a virtual environment (Optional but recommended)**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Environment Variables**:
   Copy `.env.example` to `.env` and configure your API keys (e.g., `GROQ_API_KEY`).
   ```bash
   cp .env.example .env
   ```

5. **Run the Application**:
   ```bash
   streamlit run app.py
   ```

## Documentation

- [Smart Architect Engine Guide](SMART_ARCHITECT_GUIDE.md)
- [Groq Setup Guide](GROQ_SETUP.md)

## Usage

1. Open the Streamlit application in your browser.
2. Search for a location in the sidebar to load the base region.
3. Navigate to **Proposal Comparison** to compare multiple route proposals.
4. Navigate to **Smart Architect** to draw a single route and receive an AI-powered recommendation.
5. Navigate to **Intervention Engine** to run complete physical and network impact analysis on new infrastructure ideas.
