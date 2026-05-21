# UMIS — Urban Mobility Intelligence System

UMIS (Urban Mobility Intelligence System) is a DSA-based ride-sharing and transportation management platform designed to simulate real-world urban mobility operations using advanced Data Structures and Algorithms.

The project demonstrates how algorithms like Graphs, BFS, Dijkstra, Dynamic Programming, BST, Priority Queue, Greedy Algorithms, and Linked Lists can be applied in intelligent transportation systems similar to Uber and Ola.

---

# Features

## 1. City Network Graph
- Weighted graph representation of city locations
- Nodes represent intersections/locations
- Edges represent roads with distances

## 2. Smart Route Finder
- Dijkstra’s Algorithm for shortest path calculation
- Finds optimal routes between locations

## 3. Nearby Driver Radar
- Breadth First Search (BFS)
- Detects nearest available drivers

## 4. Ride Dispatch Queue
- Priority Queue implementation
- VIP/Emergency rides processed first

## 5. Demand Hotspot Prediction
- Dynamic Programming based prediction
- Simulates future demand hotspots

## 6. Dynamic Surge Pricing
- Greedy algorithm approach
- Fare increases dynamically based on demand and supply

## 7. Fraud Detection System
- Detects suspicious ride amounts
- Flags abnormal fare transactions

## 8. Top Drivers Network
- Binary Search Tree (BST)
- Stores and ranks drivers based on trips completed

## 9. Ride History Log
- Linked List implementation
- Dynamically stores ride records

## 10. System Analytics
- Displays overall ride statistics
- Shows average fare, top destinations, active drivers, etc.

---

# Data Structures & Algorithms Used

| Data Structure / Algorithm | Usage |
|---|---|
| Weighted Graph | City transportation network |
| BFS | Nearby driver detection |
| Dijkstra Algorithm | Shortest route calculation |
| Linked List | Ride history storage |
| Priority Queue | Ride dispatch management |
| Binary Search Tree | Driver ranking |
| Dynamic Programming | Demand prediction |
| Greedy Algorithm | Surge pricing |
| Arrays / Linked List | Fraud detection |

---

# Tech Stack

## Backend
- C++
- Object-Oriented Programming
- Data Structures & Algorithms

## Frontend
- HTML
- CSS
- JavaScript

---

# Project Structure

```bash
UMIS/
│
├── graph.cpp / graph.h
├── BFS.cpp / BFS.h
├── dijkstra.cpp / dijkstra.h
├── LinkedList.cpp / LinkedList.h
├── BST.cpp / BST.h
├── PriorityQueue.cpp / PriorityQueue.h
├── DP.cpp / DP.h
├── fraud.cpp / fraud.h
├── surgepricing.cpp / surgepricing.h
├── analytics.cpp / analytics.h
├── FileHandler.cpp / FileHandler.h
├── main.cpp
│
└── umis-web/
    ├── index.html
    ├── style.css
    └── script.js
