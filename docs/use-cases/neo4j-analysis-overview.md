# Neo4j graph analysis demos

These five demos use public datasets and the Graph Lab npm lockfile. Each guide includes the graph model, import steps, checks for the imported data, and queries that build on one another.

| Use case and dataset | Basic exploration | Intermediate analysis | Advanced analysis |
| --- | --- | --- | --- |
| [Movie recommendations](neo4j-movielens-recommendations.md) · MovieLens Latest Small | Inspect one viewer's ratings. | Recommend unseen titles based on shared likes. | Use Jaccard similarity to account for differences in how many movies each viewer likes. |
| [Communication communities](neo4j-email-communities.md) · SNAP email-Eu-core | Find hubs by counting distinct senders and recipients. | Count communication ties between departments. | Compare Louvain communities with departments and rank contacts by PageRank and betweenness. |
| [Airport routing](neo4j-openflights-routing.md) · OpenFlights | List direct destinations from Heathrow. | Find a route with the fewest flight legs. | Use Dijkstra for distance, compare weak and strong connectivity, rank airports with PageRank, and simulate outages. |
| [Trust and reputation](neo4j-bitcoin-alpha-trust.md) · SNAP Bitcoin Alpha | Compare incoming rating scores and the share of negative ratings. | Find pairs of accounts that rated each other negatively. | Compare signed triangles and evaluate link prediction on later ratings. |
| [Dependency impact](neo4j-npm-dependency-impact.md) · Graph Lab npm lockfile | List direct runtime dependencies. | Trace transitive impact to packages and workspaces. | Rank libraries by affected consumers and look for dependency cycles. |

Use the communication graph to compare centrality measures on the same contacts. Use the airport graph to compare different views of connectivity and to see what changes after removing a hub. For a smaller introduction to graph queries, start with the [social network tutorial](graph-tutorial.md).

All basic and intermediate examples run in Cypher. PageRank, betweenness, Louvain, Dijkstra, and the component algorithms use Neo4j Graph Data Science (GDS), with setup instructions in their guides.
