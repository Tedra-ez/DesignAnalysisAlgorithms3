# 🏙️ Assignment 3 — Optimization of a City Transportation Network (MST)

**Course:** Design and Analysis of Algorithms  
**Student:** Yskak Zhanibek  
**Instructor:** Aidana Aidynkyzy
**Institution:** Astana IT University

---

## 🎯 Objective

The goal of this project is to apply **Prim’s** and **Kruskal’s** algorithms  
to optimize a **city transportation network** by finding the **Minimum Spanning Tree (MST)** —  
the minimal-cost set of roads that connects all districts.

---

## ⚙️ Project Overview

Each graph is modeled as a **weighted undirected graph**, where:
- **Vertices (V)** → city districts
- **Edges (E)** → potential roads
- **Edge weight (w)** → road construction cost

Two MST algorithms are implemented and compared:

1. 🧮 **Kruskal’s Algorithm** — edge-based, uses Disjoint Set Union (DSU)
2. ⚡ **Prim’s Algorithm** — vertex-based, uses Priority Queue

Both produce identical MST costs but differ in performance  
depending on graph **size** and **density**.

---

## 🧩 Project Structure
```
DesignAnalysisAlgorithms3/
│
├── pom.xml
│
├── data/
│   ├── assign_3_input.json     # Input graphs
│   ├── output.json             # Detailed algorithm results
│   └── summary.csv             # Comparison summary (Prim vs Kruskal)
│
├── src/
│   ├── main/java/aiu/mst/
│   │   ├── App.java
│   │   │
│   │   ├── algo/
│   │   │   ├── Kruskal.java
│   │   │   └── Prim.java
│   │   │
│   │   ├── model/
│   │   │   ├── Graph.java
│   │   │   └── Edge.java
│   │   │
│   │   ├── dsu/
│   │   │   └── DSU.java
│   │   │
│   │   └── util/
│   │       ├── Metrics.java
│   │       ├── JsonIO.java
│   │       └── CsvUtil.java
│   │
│   └── test/java/aiu/mst/
│       └── MstTests.java``
---
```
---

## 🚀 How to Run

### 🧱 Build the project
```bash
mvn clean compile
````
### ▶️ Run the application
```bash
mvn exec:java -Dexec.mainClass="aiu.mst.App"
````

### 🧪 Run automated tests
````bash
mvn test
````
### 📥 Input Example (assign_3_input.json)
````
{
  "graphs": [
    {
      "name": "small-1",
      "n": 4,
      "edges": [
        {"u":0,"v":1,"w":1},
        {"u":1,"v":2,"w":3},
        {"u":2,"v":3,"w":2},
        {"u":0,"v":3,"w":4}
      ]
    }
  ]
}
````
### 📤 Output Example (output.json)
``````
{
  "results": [
    {
      "graph": "small-1",
      "V": 4,
      "E": 4,
      "kruskal": {
        "mstCost": 6,
        "connected": true
      },
      "prim": {
        "mstCost": 6,
        "connected": true
      }
    }
  ]
}
``````
## 📊 Summary Comparison

| Graph | V | E | Kruskal Cost | Prim Cost | Kruskal Time (ms) | Prim Time (ms) | Connected |
|--------|---|---|---------------|------------|--------------------|----------------|------------|
| small-1 | 4 | 4 | 6 | 6 | 0 | 0 | ✅ |
| medium-1 | 8 | 10 | 18 | 18 | 1 | 1 | ✅ |
| large-1 | 12 | 14 | 54 | 54 | 3 | 3 | ✅ |
| disconnected-1 | 6 | 3 | 6 | 6 | 0 | 0 | ❌ |

## ⚖️ Algorithm Comparison

| Feature | Kruskal | Prim |
|----------|----------|------|
| Type | Edge-based | Vertex-based |
| Data Structure | DSU (Union-Find) | Priority Queue |
| Best for | Sparse graphs | Dense graphs |
| Complexity | O(E log E) | O(E log V) |
| Key Concept | Global edge sorting | Local vertex growth |
## 🏅 Extra Bonus — Performance Visualization
This project includes an additional visualization feature that graphically compares the execution performance of both algorithms.

After running the program, two files are generated in the data/ folder:
- 	📄 summary.csv — contains numeric performance results
- 	🖼️ performance_chart.png — visual line chart comparing Kruskal and Prim

# 📊 Chart Overview:
- 	X-axis: Graph names (small-1, medium-1, large-1, etc.)
- 	Y-axis: Execution time (milliseconds)
- 	🔵 Kruskal’s Algorithm vs 🟢 Prim’s Algorithm

The chart is created automatically using JFreeChart and updates whenever the CSV data changes, providing a clear visual comparison of efficiency.
## 📚 References


- Lecture 6: DSU and MST — *Olzhas Aimukhambetov, Astana IT University*

## 🧾 Conclusion

- Both **Prim’s** and **Kruskal’s** algorithms successfully compute the **Minimum Spanning Tree (MST).**
- **Kruskal’s Algorithm** performs better on **sparse graphs**, while **Prim’s Algorithm** is more efficient on **dense graphs**.
- Both produce identical **MST costs**, confirming **algorithmic correctness**.
- practical **city transportation networks** with many connections, **Prim’s Algorithm** is generally preferred due to its **faster performance** with adjacency lists.

