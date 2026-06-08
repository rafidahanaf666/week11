# Weekly Coding #9: Midnight Monster Delivery

**Author:** MD Ahanaf Akif Rafid  
**GitHub:** [rafidahanaf666](https://github.com/rafidahanaf66)

---

## Summary

This program finds the cheapest delivery routes through a haunted city using Dijkstra's algorithm. Each location is a node in a weighted directed graph, and each haunted road has a positive travel cost. The driver starts at one location and needs to find the minimum-cost path to a target — or to all targets at once. A heap-based priority queue (`heapq`) ensures we always expand the lowest-cost node first.

---

## Approach

- **Graph representation:** Standard adjacency dictionary — each node maps to a dict of `{neighbor: cost}`.
- **Priority queue / frontier:** A min-heap stores `(cost, node)` tuples. We always pop the cheapest unvisited node next. Stale heap entries (already-settled nodes) are skipped by comparing the popped cost against the known best distance.
- **Relaxation:** For each neighbor of the current node, we compute `new_cost = current_cost + edge_weight`. If this beats the stored distance, we update it and push the new entry to the heap.
- **Path reconstruction:** `shortest_monster_delivery` maintains a `previous` map. After reaching the target (or exhausting the heap), we walk backwards from `target → start` via `previous` and reverse the result.

---

## Complexity

### `monster_delivery_costs`

- **Time:** O((V + E) log V)  
  Each node is settled once. Each edge relaxation may push to the heap (O(log V)). Total: O(V log V + E log V) = O((V + E) log V).
- **Space:** O(V) for the `distances` dict and heap (heap holds at most E entries in the worst case, so technically O(E), but E ≤ V² so O(V²) worst case).
- **Why:** Every node enters the heap at most once per incoming edge; each heap operation is O(log V).

### `shortest_monster_delivery`

- **Time:** O((V + E) log V) — same reasoning as above; we also maintain a `previous` dict and reconstruct the path in O(V).
- **Space:** O(V) extra for `distances`, `previous`, and the heap.
- **Why:** The `previous` map adds only O(V) overhead; path reconstruction is a linear walk.

---

## Edge-Case Checklist

- [x] start equals target → returns `(0, [start])` immediately
- [x] target is unreachable → returns `(math.inf, [])`
- [x] start node is missing → `monster_delivery_costs` raises `ValueError`; `shortest_monster_delivery` returns `(math.inf, [])`
- [x] target node is missing → `shortest_monster_delivery` returns `(math.inf, [])`
- [x] node has no outgoing edges → handled naturally; no neighbors are relaxed
- [x] graph contains cycles → stale-entry check (cost > distances[node]) prevents infinite loops
- [x] tied shortest paths → either valid path is accepted
- [x] negative edge weight → caught by `validate_haunted_map` (raises `ValueError`)
- [x] zero edge weight → caught by `validate_haunted_map` (raises `ValueError`)
- [x] neighbor not listed as a graph node → caught by `validate_haunted_map` (raises `ValueError`)

---

## Tests I Added

- `test_validate_haunted_map_single_isolated_node` — a lone node with no edges is a valid graph
- `test_validate_haunted_map_rejects_non_dict` — passing a list raises an error
- `test_monster_delivery_costs_from_leaf_node` — starting from a sink node (Vampire Tower), all other nodes stay at `inf`
- `test_monster_delivery_costs_all_nodes_returned` — result dict contains every node in the graph
- `test_shortest_monster_delivery_direct_neighbor` — direct edge is returned correctly
- `test_shortest_monster_delivery_path_starts_and_ends_correctly` — path boundaries are correct
- `test_best_next_monster_stop_*` (4 tests) — stretch function: cheapest target, unreachable targets, no reachable targets, tie-breaking

---

## Assistance & Sources

AI used? **Y**

Claude helped review edge-case logic and README formatting.

Other sources:
- Python `heapq` docs: https://docs.python.org/3/library/heapq.html
- Dijkstra's algorithm — lecture notes and course materials

---

## Notes for Instructor

- Stretch function `best_next_monster_stop` is fully implemented and tested.
- `monster_delivery_costs` calls `validate_haunted_map` internally before running Dijkstra, so invalid graphs raise `ValueError` from either function.
- All tests pass with `pytest -q`.