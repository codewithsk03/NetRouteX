NetRouteX – Network Routing Simulator

An interactive web platform for visualizing, simulating, and understanding network routing algorithms built for students, educators, and networking enthusiasts.


->Overview

Abstract routing algorithms like Dijkstra, BFS, DFS, and Bellman-Ford can be difficult to grasp from paper pseudocode alone. 

NetRouteX unifies theoretical graph algorithms and practical computer networking into a single interactive web tool. 

The simulator features a high-performance C++ engine compiled directly to WebAssembly (.wasm), 

allowing complex graph computations to execute client-side at native speed with zero server latency.



->Key Features

Interactive Graph Canvas: Drag-and-drop nodes, create weighted directed/undirected links, and visually author custom network topologies.

WebAssembly Engine: Pure C++ graph engine running natively inside the browser via Emscripten.

4 Classic Routing Algorithm:

  Dijkstra’s Algorithm (Greedy weighted shortest path)
  
  Breadth-First Search (BFS) (Minimum hop count on unweighted graphs)
  
  Depth-First Search (DFS) (Topological reachability & deep traversal)
  
  Bellman-Ford Algorithm (Supports negative edge weights & cycle detection)
  
  
Visual Pseudocode Debugger: Real-time line-by-line highlighting of executing code alongside packet flow animations.

Dynamic Link-Failure Injection: Toggle link failures on the fly to observe how algorithms recalculate alternate routes in real time.

LEV AI Learning Assistant: An offline, context-aware rule-based assistant that reads live canvas state to explain routing decisions and answer student questions.

Routing Tables & Comparison Dashboard: Inspect per-node next hops, costs, and full paths, or compare algorithm execution times across graph sizes.

JSON Import/Export: Save, load, and share custom topologies easily.
