# Neo4j graph analysis demos

These four demos use public datasets. Each guide includes the graph model, import steps, checks for the imported data, and queries that build on one another.

| Use case and dataset | Basic exploration | Intermediate analysis | Advanced analysis |
| --- | --- | --- | --- |
| [Movie recommendations](neo4j-movielens-recommendations.md) · MovieLens Latest Small | Inspect one viewer's ratings. | Recommend unseen titles based on shared likes. | Use Jaccard similarity to account for differences in how many movies each viewer likes. |
| [Communication communities](neo4j-email-communities.md) · SNAP email-Eu-core | Find hubs by counting distinct senders and recipients. | Count communication ties between departments. | Detect communities with Louvain and compare their membership with department labels. |
| [Airport routing](neo4j-openflights-routing.md) · OpenFlights | List direct destinations from Heathrow. | Find a route with the fewest flight legs. | Use Dijkstra to minimize total geographic distance across the route. |
| [Trust and reputation](neo4j-bitcoin-alpha-trust.md) · SNAP Bitcoin Alpha | Compare incoming rating scores and the share of negative ratings. | Find pairs of accounts that rated each other negatively. | Compare how positive and negative ratings close directed triangles over time. |

MovieLens shows how shared neighbors support recommendations. The email graph shows how patterns across the network reveal communities. OpenFlights shows how the choice of edge cost changes the route, and Bitcoin Alpha shows how edge direction, sign, and timing affect the patterns you find.

All basic and intermediate examples run in Cypher. The advanced Louvain and Dijkstra examples use Neo4j Graph Data Science (GDS), with setup instructions in their guides. For a smaller introduction to graph queries, start with the [social network tutorial](graph-tutorial.md).
