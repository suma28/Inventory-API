# Inventory-API Migration from Java to Rust
Overview
The oasis-api-glass-flash-lookup service has been successfully migrated from Java to Rust as part of the cost-saving initiative, targeting reduced CPU and memory consumption in a high-QPS lookup service. The migration delivered over $1.05 Million yearly in WCNP infrastructure savings (a 45% cost reduction) with response success rate holding at 100% and P99/P999 latency unchanged compared to the Java baseline.

Background & Motivation
Oasis-api-glass-flash-lookup executes a fast real time availability check to prune the item set before search ranking. This service handles a high-volume regular traffic load of 600K TPS under a SLA of 35ms.Rust's low-overhead execution model and stronger memory efficiency can reduce CPU consumption and minimize GC-driven latency variance.
The Flash Lookup API was selected as a prime migration candidate because:
1. High QPS with a predominantly compute-bound request path
2.Significant GC-driven latency variance from the JVM runtime
3. High combined CPU + memory WCNP cost
4. Contained and testable business logic suitable for a Rust rewrite

Migration Approach
The migration followed Selection → Investigation → Implementation → Evaluation framework with a gradual, gate-controlled traffic rollout.
Task	Time Spent:

Build Knowledge — Rust Language	5 days on Rust syntax, ownership model, lifetimes, and memory safety concepts
Build Knowledge — Rust Framework	20 days	AI-guided exploration of async Rust ecosystem (Tokio, Axum) and idiomatic Rust patterns
Coding in Rust 15 days	AI used for boilerplate generation, idiomatic patterns and inline code suggestions
Understand the Codebase	6 days	AI-assisted code navigation and summarization dramatically cut onboarding time into the existing Java codebase
Debugging and bug fix	12 days	Covered a bug fix and performance analysis, AI helped trace root causes and interpret profiling data faster
Rollout	12 days	Standard gate-controlled rollout process no AI intervention needed
Rust Meetings / Discussions	4 days and cross-functional discussions
output : ~45% reduction in engineering time directly attributable to AI assistance

Traffic Rollout:
Service Mesh Traffic Shifting used to route the traffic from java to rust

Performance Comparison
Metric	                Java	               Rust
Response Time (p99)	    9.5 ms	             9.5 ms
TPS / pod	              1000	               2000
Application CPU Usage	  8	                   8
Istio CPU Usage	        2	                   3
Memory Usage	          36G	                 15G

