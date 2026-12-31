# Agentic Vehicle Routing

LLM coding agents for hard vehicle routing problems, measured against the best-known
solutions (BKS) on public benchmarks.

Project page: https://amitdutta121.github.io/agentic-vehicle-routing/

## New best-known solutions

| Instance | Problem | New BKS | Previous BKS | Status | Verification |
|---|---|---:|---:|---|---|
| XL-n4535-k1134 | CVRP | 1,203,499 | 1,203,500 | BKS, 2026-12-31 | [CVRPLib bound history](https://galgos.inf.puc-rio.br/cvrplib/en/bounds/343) |
| XL-n1048-k237 | CVRP | 380,069 | 380,070 | BKS, 2026-12-31 | [CVRPLib bound history](https://galgos.inf.puc-rio.br/cvrplib/en/bounds/280) |
| XL-n2681-k540 | CVRP | 797,787 | 797,795 | BKS, 2026-12-31 | [CVRPLib bound history](https://galgos.inf.puc-rio.br/cvrplib/en/bounds/315) |
| XL-n6305-k1042 | CVRP | 1,175,633 | 1,175,634 | BKS, 2026-12-31 | [CVRPLib bound history](https://galgos.inf.puc-rio.br/cvrplib/en/bounds/358) |

## Approach

An LLM coding agent receives the problem instance and a fixed time limit, then designs and
runs its own improvement heuristic. Method details, code and a write-up will be posted here.

Amit Dutta, PhD student, University of Nevada, Reno.
