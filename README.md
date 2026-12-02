# Food-Chain — Supply Network Max-Flow Optimizer

A supply-chain distribution and bottleneck analysis tool powered by **Dinic's Maximum Flow algorithm** in Java, paired with an interactive web interface (`index.html`).

### 🧠 How It Works
* **Flow Network Modeling:** Models producers, distribution hubs, and consumers as a directed capacity graph.
* **Dinic's Algorithm (`Main.java`):** Computes maximum sustainable food distribution throughput using level graphs (BFS) and blocking flows (DFS) in $O(V^2 E)$ time.
* **Web Interface (`index.html`):** Visualizes network nodes, edge capacities, and optimal flow paths.

### 📂 Repository Structure
* `Main.java` — Core Java implementation of Dinic's Maximum Flow algorithm.
* `index.html` — Interactive frontend interface for network visualization.
