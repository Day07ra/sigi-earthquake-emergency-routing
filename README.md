# Sigi M6.7 Earthquake Emergency Routing & Priority System

> **Algorithms & Systems** · `DISASTER TECH`

Dual-structure computational prototype mapping medical evacuation routes with Dijkstra's algorithm and village disaster severity via recursive N-ary tree traversal.

## Key Metrics
- **13 Faskes** — Dynamic Health Facilities
- **O((V+E)logV)** — Min-Heap Dijkstra

## Tech Stack
`Python` · `Weighted Graph` · `Dijkstra` · `N-ary Tree` · `Recursion`

## Problem Statement
Following the 16 June 2026 M6.7 earthquake in Sigi Regency (Central Sulawesi), damaged bridges and landslides in Palolo and Nokilalaki required rapid medical routing and objective village triage.

## Pipeline & Architecture
```text
BPJS Faskes + BPBD Field Data -> Adjacency-List Weighted Graph (Dijkstra + heapq) & 3-Level N-ary Tree (Kabupaten -> Kecamatan -> Desa) -> Closure Simulator
```

## Methodology & Key Decisions
1. Modeled 6 affected villages and 13 dynamic BPJS health facilities in an adjacency-list weighted graph, routing villages like Tongoa (5 min) and Uwenuni (7 min) to local Puskesmas.
2. Simulated the Trans Napu landslide via remove_edge, mathematically proving Dongi-Dongi lost access to all 13 facilities (triggering airlift TRC recommendations).
3. Built DesaNode N-ary tree with pre-order/post-order recursive aggregation and weighted severity scoring (5x heavy injury, 3x heavy damage, 2x light injury, 1x light damage).

## Results & Impact
Aggregated 18 heavily damaged homes, 12 heavy injuries, and 41 minor injuries across Sigi, pinpointing Kamarora B and Uwenuni (score 54) as top emergency priorities.

## Presentation Slides
- Download / view deck: [`Sigi_Earthquake_Routing_Graph_Tree.pptx`](Sigi_Earthquake_Routing_Graph_Tree.pptx)

---

Part of **[Rahma Aulia Azzahra Laeho's Data Science & ML Portfolio](https://github.com/Day07ra/portfolio)** · S1 Sains Data, Universitas Teknologi Yogyakarta (GPA 4.00)
