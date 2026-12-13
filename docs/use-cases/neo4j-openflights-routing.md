# Route planning with OpenFlights

Explore airport connectivity and compare routes with the fewest legs against routes with the shortest total distance. OpenFlights provides airport coordinates and a historical route snapshot whose upstream route updates ended in June 2014. The source page lists the schema, attribution, and license. [OpenFlights data](https://openflights.org/data)

The graph is `(:OFAirport)-[:OF_FLIES_TO {km}]->(:OFAirport)`. Keep one directed edge per airport pair with a zero-stop service, regardless of carrier. Its cost is the great-circle distance between the endpoints. Timetables, fares, and flight frequency are outside this model.

## Import

Start the Neo4j service from the [local lab](../../README.md#getting-started), or use the override below to enable GDS for the advanced section.

To run the advanced section in the local lab, enable GDS before copying the dataset files. From the repository root, start Neo4j with this temporary Compose override in place of the usual Neo4j startup. Use the same project and credentials as the [local lab](../../README.md#getting-started). [Neo4j Docker plugins](https://neo4j.com/docs/operations-manual/current/docker/plugins/)

```bash
gds_override=$(mktemp)
cat > "$gds_override" <<'YAML'
services:
  neo4j:
    environment:
      NEO4J_PLUGINS: '["graph-data-science"]'
YAML
docker compose --project-directory docker -f docker/compose.yaml -f "$gds_override" up -d neo4j
```

From the repository root, download the two headerless files to a temporary directory and copy them into the container. Save the downloaded files if you want to reproduce a particular snapshot.

```bash
demo_dir=$(mktemp -d)
curl -fL https://raw.githubusercontent.com/jpatokal/openflights/master/data/airports.dat -o "$demo_dir/of-airports.csv"
curl -fL https://raw.githubusercontent.com/jpatokal/openflights/master/data/routes.dat -o "$demo_dir/of-routes.csv"
docker compose --project-directory docker cp "$demo_dir/of-airports.csv" neo4j:/var/lib/neo4j/import/of-airports.csv
docker compose --project-directory docker cp "$demo_dir/of-routes.csv" neo4j:/var/lib/neo4j/import/of-routes.csv
```

Open <http://localhost:7474/browser/>, select the `neo4j` database, and run each statement in order. Join on OpenFlights IDs. Missing IDs and routes whose endpoints are absent from the airport file are skipped. [Neo4j LOAD CSV reference](https://neo4j.com/docs/cypher-manual/current/clauses/load-csv/)

```cypher
CREATE CONSTRAINT of_airport_id IF NOT EXISTS FOR (a:OFAirport) REQUIRE a.id IS UNIQUE;

LOAD CSV FROM 'file:///of-airports.csv' AS row
WITH row, toFloat(row[6]) AS latitude, toFloat(row[7]) AS longitude
WHERE latitude IS NOT NULL AND longitude IS NOT NULL
MERGE (a:OFAirport {id: toInteger(row[0])})
SET a.name = row[1], a.city = row[2],
    a.code = CASE WHEN size(row[4]) = 3 THEN row[4] END,
    a.location = point({latitude: latitude, longitude: longitude});

LOAD CSV FROM 'file:///of-routes.csv' AS row
WITH toInteger(row[3]) AS sourceId, toInteger(row[5]) AS targetId,
     toInteger(row[7]) AS stops
WHERE stops = 0 AND sourceId <> targetId
MATCH (a:OFAirport {id: sourceId}), (b:OFAirport {id: targetId})
WITH DISTINCT a, b, point.distance(a.location, b.location) / 1000.0 AS km
WHERE km > 0
MERGE (a)-[r:OF_FLIES_TO]->(b)
SET r.km = km;
```

```cypher
MATCH (a:OFAirport)
RETURN count(a) AS airports, sum(COUNT { (a)-[:OF_FLIES_TO]->() }) AS directedRoutes;
```

Expect thousands of airports and tens of thousands of directed airport pairs. OpenFlights counts carrier records in its published route total, while this model collapses duplicate airport pairs and filters rows as described above.

## Basic · Explore direct destinations from Heathrow

```cypher
MATCH (a:OFAirport {id: 507})-[r:OF_FLIES_TO]->(b:OFAirport)
RETURN b.code AS destination, b.city AS city, round(r.km) AS km
ORDER BY r.km, b.id LIMIT 15;
```

Airport 507 is London Heathrow (LHR). The result ranks nearby destinations with a direct route in the snapshot.

## Intermediate · Minimize the number of legs

```cypher
MATCH (a:OFAirport {id: 507}), (b:OFAirport {id: 3361})
MATCH p = shortestPath((a)-[:OF_FLIES_TO*1..8]->(b))
RETURN [n IN nodes(p) | coalesce(n.code, n.name)] AS airports,
       length(p) AS legs,
       round(reduce(km = 0.0, r IN relationships(p) | km + r.km)) AS km;
```

Airport 3361 is Sydney (SYD). Expect a connecting route. When multiple paths have the same minimum number of legs, `shortestPath` can return any one of them.

## Advanced · Minimize total route distance with Dijkstra

Install compatible Neo4j Graph Data Science (GDS) and check `RETURN gds.version();`. Use a directed projection with the imported positive distance weights. [GDS installation](https://neo4j.com/docs/graph-data-science/current/installation/), [GDS Dijkstra](https://neo4j.com/docs/graph-data-science/current/algorithms/dijkstra-source-target/)

```cypher
MATCH (a:OFAirport)-[r:OF_FLIES_TO]->(b:OFAirport)
WITH gds.graph.project('openFlightsKm', a, b,
       {relationshipProperties: {km: r.km}}) AS graph
RETURN graph.graphName AS graphName, graph.relationshipCount AS routes;
```

```cypher
MATCH (a:OFAirport {id: 507}), (b:OFAirport {id: 3361})
CALL gds.shortestPath.dijkstra.stream('openFlightsKm',
  {sourceNode: a, targetNodes: [b], relationshipWeightProperty: 'km'})
YIELD totalCost, nodeIds
WITH totalCost, [id IN nodeIds | gds.util.asNode(id)] AS airports
RETURN [n IN airports | coalesce(n.code, n.name)] AS route,
       size(airports) - 1 AS legs, round(totalCost) AS km;
```

The Dijkstra route can have more legs. Compare the unweighted result's distance with the weighted result, which should be no greater. To see how routes with the same leg count can differ in distance, rerun the previous query with `allShortestPaths` and sort the results by `km`.

## Advanced · Compare weak and strong connectivity

Use the same directed projection for both algorithms. Weakly connected components (WCC) group airports that are connected when route direction is ignored. Strongly connected components (SCC) group airports that can reach one another in both directions, possibly through different routes. The projection covers airports with at least one route in the import. [GDS WCC](https://neo4j.com/docs/graph-data-science/current/algorithms/wcc/), [GDS SCC](https://neo4j.com/docs/graph-data-science/current/algorithms/strongly-connected-components/)

```cypher
CALL gds.wcc.stream('openFlightsKm')
YIELD componentId
WITH componentId, count(*) AS airports
RETURN 'weak' AS connectivity, count(*) AS components, max(airports) AS largest
UNION ALL
CALL gds.scc.stream('openFlightsKm')
YIELD componentId
WITH componentId, count(*) AS airports
RETURN 'strong' AS connectivity, count(*) AS components, max(airports) AS largest;
```

The strongly connected partition should have at least as many components as the weakly connected partition. Its largest component can be smaller if some airports can be reached without a return route.

## Advanced · Rank airports with PageRank

Rank airports by the importance of the airports that link to them. Use equal weights because the historical snapshot provides routes rather than flight frequencies. Compare each score with the number of inbound origin airports. [GDS PageRank](https://neo4j.com/docs/graph-data-science/current/algorithms/page-rank/)

```cypher
CALL gds.pageRank.stream('openFlightsKm', {maxIterations: 100, dampingFactor: 0.85})
YIELD nodeId, score
WITH gds.util.asNode(nodeId) AS a, score
RETURN a.id AS airportId, a.code AS code, a.name AS airport,
       COUNT { (a)<-[:OF_FLIES_TO]-() } AS inboundOrigins,
       round(score, 4) AS pageRank
ORDER BY score DESC, airportId LIMIT 15;
```

Drop the projection before rebuilding it or after the GDS analyses.

```cypher
CALL gds.graph.drop('openFlightsKm');
```

## Advanced · Simulate a hub outage

Compare the same origin–destination pairs at baseline, with the busiest eligible hub removed, and with one randomly chosen connected airport removed. Define the hub by the number of outbound routes and keep all selected endpoints available in every scenario. The prefilter on the path removes the failed airport before shortest-path selection. [Cypher shortest-path filters](https://neo4j.com/docs/cypher-manual/current/patterns/shortest-paths/)

```cypher
WITH [{from: 507, to: 3361}, {from: 3797, to: 340}, {from: 3469, to: 1382}] AS pairs
WITH pairs, [p IN pairs | p.from] + [p IN pairs | p.to] AS endpoints
CALL (endpoints) {
  MATCH (a:OFAirport)
  WHERE NOT a.id IN endpoints AND EXISTS { (a)-[:OF_FLIES_TO]-() }
  WITH a, COUNT { (a)-[:OF_FLIES_TO]->() } AS outbound
  ORDER BY outbound DESC, a.id LIMIT 1
  RETURN a AS hub
}
CALL (endpoints, hub) {
  MATCH (a:OFAirport)
  WHERE NOT a.id IN endpoints AND a <> hub AND EXISTS { (a)-[:OF_FLIES_TO]-() }
  WITH a, rand() AS draw ORDER BY draw LIMIT 1
  RETURN a AS randomAirport
}
UNWIND [{name: 'baseline', excluded: null},
        {name: 'hub outage', excluded: hub.id},
        {name: 'random outage', excluded: randomAirport.id}] AS scenario
UNWIND pairs AS pair
MATCH (a:OFAirport {id: pair.from}), (b:OFAirport {id: pair.to})
OPTIONAL MATCH SHORTEST 1
  (p = (a)-[:OF_FLIES_TO]->{1,5}(b)
   WHERE scenario.excluded IS NULL OR none(n IN nodes(p) WHERE n.id = scenario.excluded))
RETURN scenario.name AS scenario, scenario.excluded AS excludedAirportId,
       a.code AS origin, b.code AS destination, length(p) AS legs
ORDER BY scenario, origin, destination;
```

Compare the leg count for each pair across the three scenarios. A null result means no route within five legs under that scenario. An outage can leave the leg count unchanged, increase it, or remove all routes within the bound. Rerun several times to compare the hub outage with several random draws.

## Reset this demo

```cypher
MATCH (n:OFAirport) DETACH DELETE n;
```
