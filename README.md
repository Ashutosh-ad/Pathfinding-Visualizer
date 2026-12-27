
# Pathfinding Visualizer

![React](https://img.shields.io/badge/React-17-61DAFB?logo=react)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript)
![CSS](https://img.shields.io/badge/CSS-3-1572B6?logo=css3)
![Status](https://img.shields.io/badge/Status-Learning%20Project-blue)

## Overview

An interactive web application for exploring pathfinding algorithms through visual grid-based simulations.

The application provides an interactive environment for understanding graph traversal, obstacle avoidance, shortest-path reconstruction, and algorithm visualization.

## Features

- Interactive 20 x 50 grid with 1,000 nodes
- Custom start and destination points
- Mouse-based obstacle creation
- Animated node traversal
- Shortest-path visualization
- Unreachable destination notification
- Grid reset functionality
- Component-based React architecture

## Technology Stack

| Technology | Purpose |
|---|---|
| React 17 | User interface development |
| JavaScript | Application and algorithm logic |
| CSS3 | Styling and animations |
| React Hooks | State management |
| npm | Dependency management |

## How It Works

1. Select a starting node on the grid.
2. Select a destination node.
3. Create obstacles by clicking or dragging across grid cells.
4. Click the BFS button to start visualization.
5. Observe the node traversal and reconstructed path.
6. Reset the grid to explore another configuration.

## Algorithm Implementation

The current implementation uses distance-based node
selection and predecessor tracking on an unweighted grid.

Although the interface labels the algorithm as BFS,
the implementation uses distance sorting similar to
Dijkstra's algorithm.

A queue-based BFS implementation is a planned improvement.

## Project Structure

```text
Path-Visualisor/
├── public/
├── src/
│   ├── algos/
│   │   ├── Bfs.js
│   │   └── getNodeInShortestPath.js
│   ├── components/
│   │   ├── Button.js
│   │   ├── Node.js
│   │   ├── PathFinder.js
│   │   ├── Nodata.js
│   │   └── header.js
│   ├── App.js
│   └── index.js
├── package.json
└── package-lock.json
```

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

```bash
git clone https://github.com/Ashutosh-ad/Pathfinding-Visualizer.git

cd Pathfinding-Visualizer/Path_Visualisor/Path-Visualisor

npm ci
npm start
```

Open http://localhost:3000 in your browser.

## Learning Objectives

- Graph traversal concepts
- Grid-based algorithms
- Shortest-path reconstruction
- React functional components
- State management using Hooks
- Event handling
- CSS-based animations

## Future Improvements

- Queue-based Breadth-First Search
- Depth-First Search
- Dijkstra's algorithm with weighted nodes
- A* search algorithm
- Adjustable animation speed
- Responsive grid layout
- Automated algorithm tests
- Improved React state management

## Project Status

Educational project intended for exploring frontend
development and pathfinding algorithms.
