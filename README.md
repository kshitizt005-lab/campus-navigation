# Bahra University Campus Navigator

An interactive campus navigation prototype built for **Google Colab** using **NetworkX** for shortest-path routing, **Folium** for interactive map visualization, and an embedded HTML/JavaScript interface.

## Features

- **Shortest Path Routing:** Calculates the shortest path and estimated distance (in meters) between campus buildings using Dijkstra's algorithm (`networkx.dijkstra_path`).
- **Interactive Map:** Displays building markers and highlights the calculated route on a Folium map with OpenStreetMap and Esri WorldImagery (Satellite View) layers.
- **Colab Interactive UI:** Uses `IPython.display.HTML` and `google.colab.output` callbacks to connect dropdown location selectors directly to Python pathfinding logic.

## Tech Stack

- **Python**
- **NetworkX** (Graph creation & Dijkstra pathfinding)
- **Folium** (Interactive mapping)
- **HTML / CSS / JavaScript** (Embedded UI inside Google Colab)

## Campus Locations

The current graph includes the following nodes:
- Main Gate
- Admin Block
- Library
- Engg Block
- Hostel_Boys
- Cafeteria
- Sports Ground

## Getting Started (Google Colab)

1. Open `colab_campus_navigation_app.py` in **Google Colab** (or paste the code into a Colab notebook cell).
2. Install the required packages if not already installed:
   ```python
   %pip install networkx folium
