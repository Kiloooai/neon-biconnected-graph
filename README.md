# Neon Biconnected Graph

Interactive graph‑theory visualizer — watch articulation points and biconnected components light up, then see bridges break and components drift apart under force‑directed repulsion.

## Features

- **Random graph**: randomly grown spanning tree plus extra edges for connectivity
- **Interactive**:
  - First click highlights **articulation points** (nodes whose removal disconnects the graph) in magenta; **bridges** (cut edges) glow yellow.
  - Second click removes all bridges; the biconnected components become separate clusters and drift apart under repulsion.
  - Third click resets the graph.
- **Force‑directed layout**: spring edges and Coulomb repulsion create organic motion
- **Neon glow** on nodes and edges; adjustable glow strength and color‑mode
- **Controls**: node count, extra edges, glow, color mode, pause, reset
- **Stats overlay**: FPS, stage, node/edge counts

## Physics

Nodes repel each other with an inverse‑square force (like charged particles). Edges act as springs with rest length ≈ 100 px, pulling connected nodes together. A weak attraction to canvas center keeps the graph from drifting off‑screen.

## How It Works

1. Graph generation — builds a random spanning tree by connecting each new node to a random existing node, then adds a configurable number of extra random edges.
2. At any moment the graph can be analyzed using **Tarjan’s algorithm** to find articulation points and bridges.
3. In **highlight** stage the results are color‑coded.
4. In **broken** stage all bridges are removed; the graph splits into its biconnected components, each assigned a distinct neon hue. Additional repulsion between components helps them separate visually.

## Usage

Open `index.html` in a browser.
- Adjust sliders for number of nodes, extra edges, glow, and color rotation.
- Click the canvas to cycle stages: Normal → Highlight → Broken → Reset.
- Pause/Resume freezes the simulation; Reset rebuilds the graph with current parameters.

## Notes

- Large graphs (≈40 nodes) may run slower due to O(n²) repulsion; the default 20 is smooth.
- The force‑directed layout runs continuously; breaking bridges gives a satisfying “snap” as clusters drift apart.

## Live

Hosted on GitHub Pages: https://kiloooai.github.io/neon-biconnected-graph/

## Source

https://github.com/Kiloooai/neon-biconnected-graph
