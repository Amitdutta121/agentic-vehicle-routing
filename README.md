# Agentic Vehicle Routing

LLM coding agents for hard vehicle routing problems, measured against the best-known
solutions (BKS) on public benchmarks.

Project page: https://amitdutta121.github.io/agentic-vehicle-routing/

## New best-known solutions

| Instance | Problem | Best value | Previous BKS | Status | Verification |
|---|---|---:|---:|---|---|
| XL-n4535-k1134 | CVRP | 1,203,499 | 1,203,500 | Current BKS | [CVRPLib bound history](https://galgos.inf.puc-rio.br/cvrplib/en/bounds/343) |
| XL-n2681-k540 | CVRP | 797,787 | 797,795 | Improved by R. Annaert (797,750) | [CVRPLib bound history](https://galgos.inf.puc-rio.br/cvrplib/en/bounds/315) |
| XL-n1048-k237 | CVRP | 380,065 | 380,067 | Current BKS | [CVRPLib bound history](https://galgos.inf.puc-rio.br/cvrplib/en/bounds/280) |
| XL-n6305-k1042 | CVRP | 1,175,585 | 1,175,592 | Current BKS | [CVRPLib bound history](https://galgos.inf.puc-rio.br/cvrplib/en/bounds/358) |

## Submission history

Every value submitted to CVRPLib, newest first (CVRPLib timestamps).

| Instance | Value | Submitted | Improved on | Status |
|---|---:|---|---|---|
| XL-n1048-k237 | 380,065 | 2026-12-31 19:27 | 380,067 (R. Annaert) | Current BKS |
| XL-n6305-k1042 | 1,175,585 | 2026-12-31 19:26 | 1,175,592 (R. Annaert) | Current BKS |
| XL-n6305-k1042 | 1,175,633 | 2026-12-31 10:24 | 1,175,634 (R. Annaert) | Improved by R. Annaert to 1,175,604 at 12:00 |
| XL-n2681-k540 | 797,787 | 2026-12-31 10:18 | 797,795 (R. Annaert) | Improved by R. Annaert to 797,753 at 12:10 |
| XL-n1048-k237 | 380,069 | 2026-12-31 10:17 | 380,070 (R. Annaert) | Improved by R. Annaert to 380,067 at 12:04 |
| XL-n4535-k1134 | 1,203,499 | 2026-12-31 05:37 | 1,203,500 (EvolveOR) | Current BKS |

## Approach

An LLM coding agent receives the problem instance and a fixed time limit, then designs and
runs its own improvement heuristic. Method details, code and a write-up will be posted here.

Amit Dutta, PhD student, University of Nevada, Reno.
