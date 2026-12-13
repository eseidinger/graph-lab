# Communication communities in SNAP email-Eu-core

Find communication hubs, measure ties between departments, and compare detected communities with the organization's department labels. SNAP's anonymized research institution network contains 1,005 people across 42 departments and 25,571 directed ties. A tie means at least one internal email went from sender to recipient. [SNAP email-Eu-core dataset and citation](https://snap.stanford.edu/data/email-Eu-core.html)

The graph is `(:EUContact {id, department})-[:EU_EMAILED]->(:EUContact)`. The source is an aggregate of communication ties, so degree measures distinct connections and the file provides no message volumes.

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

From the repository root, download the whitespace-delimited files, convert them to CSV, and copy them into the container.

```bash
demo_dir=$(mktemp -d)
curl -fL https://snap.stanford.edu/data/email-Eu-core.txt.gz -o "$demo_dir/edges.gz"
curl -fL https://snap.stanford.edu/data/email-Eu-core-department-labels.txt.gz -o "$demo_dir/departments.gz"
gzip -dc "$demo_dir/edges.gz" | awk 'NF == 2 { print $1 "," $2 }' > "$demo_dir/eu-edges.csv"
gzip -dc "$demo_dir/departments.gz" | awk 'NF == 2 { print $1 "," $2 }' > "$demo_dir/eu-departments.csv"
docker compose --project-directory docker cp "$demo_dir/eu-edges.csv" neo4j:/var/lib/neo4j/import/eu-edges.csv
docker compose --project-directory docker cp "$demo_dir/eu-departments.csv" neo4j:/var/lib/neo4j/import/eu-departments.csv
```

Open <http://localhost:7474/browser/>, select the `neo4j` database, and run each statement in order. Import the department file first to include people without ties to other contacts. [Neo4j LOAD CSV reference](https://neo4j.com/docs/cypher-manual/current/clauses/load-csv/)

```cypher
CREATE CONSTRAINT eu_contact_id IF NOT EXISTS FOR (n:EUContact) REQUIRE n.id IS UNIQUE;

LOAD CSV FROM 'file:///eu-departments.csv' AS row
MERGE (n:EUContact {id: toInteger(row[0])})
SET n.department = toInteger(row[1]);

LOAD CSV FROM 'file:///eu-edges.csv' AS row
MATCH (a:EUContact {id: toInteger(row[0])}), (b:EUContact {id: toInteger(row[1])})
MERGE (a)-[:EU_EMAILED]->(b);
```

```cypher
MATCH (n:EUContact)
RETURN count(n) AS contacts, count(DISTINCT n.department) AS departments,
       sum(COUNT { (n)-[:EU_EMAILED]->() }) AS directedTies;
```

Expect 1,005 contacts, 42 departments, and 25,571 directed ties before excluding self-loops in the analyses.

## Basic · Find communication hubs

```cypher
MATCH (n:EUContact)
RETURN n.id AS contact, n.department AS department,
       COUNT { (n)-[:EU_EMAILED]->(m) WHERE m <> n } AS recipients,
       COUNT { (n)<-[:EU_EMAILED]-(m) WHERE m <> n } AS senders
ORDER BY recipients DESC, contact LIMIT 10;
```

Contact 160 ranks first by outgoing degree, with 333 recipients and 211 senders. Sort by senders to compare the rankings. Incoming and outgoing degree answer different questions about the same contact.

## Intermediate · Measure cross-department communication

```cypher
MATCH (a:EUContact)-[:EU_EMAILED]->(b:EUContact)
WHERE a.department <> b.department
WITH a.department AS senderDept, b.department AS recipientDept, count(*) AS ties
RETURN senderDept, recipientDept, ties
ORDER BY ties DESC, senderDept, recipientDept LIMIT 10;
```

The first row shows 229 directed ties from department 36 to department 4. Each row counts ties in the specified direction across two departments. Larger departments have more possible pairs, so compare raw counts with counts divided by the product of department sizes when comparing connectivity across differently sized pairs.

## Advanced · Compare Louvain communities with departments

This step uses Neo4j Graph Data Science (GDS). Install a compatible version on your Neo4j instance, then run `RETURN gds.version();` before proceeding. The Cypher sections above work on the local lab without the plugin. [GDS installation](https://neo4j.com/docs/graph-data-science/current/installation/)

Project a simple undirected graph. Collapse reciprocal communication into one pair and project contacts without neighbors too. Louvain groups nodes by optimizing modularity. [GDS Cypher projection](https://neo4j.com/docs/graph-data-science/current/management-ops/graph-creation/graph-project-cypher-projection/), [GDS Louvain](https://neo4j.com/docs/graph-data-science/current/algorithms/louvain/)

```cypher
MATCH (a:EUContact)
OPTIONAL MATCH (a)-[:EU_EMAILED]-(b:EUContact)
WHERE a.id < b.id
WITH DISTINCT a, b
WITH gds.graph.project('euCommunities', a, b, {},
     {undirectedRelationshipTypes: ['*']}) AS graph
RETURN graph.graphName AS graphName, graph.nodeCount AS contacts;
```

```cypher
CALL gds.louvain.stream('euCommunities', {concurrency: 1})
YIELD nodeId, communityId
WITH communityId, gds.util.asNode(nodeId).department AS department
WITH communityId, department, count(*) AS members
ORDER BY communityId, members DESC, department
WITH communityId, sum(members) AS communitySize,
     collect({department: department, members: members}) AS breakdown
RETURN communityId, communitySize, breakdown[0].department AS mainDepartment,
       toFloat(breakdown[0].members) / communitySize AS mainDepartmentShare
ORDER BY communitySize DESC, communityId LIMIT 10;
```

Expect 1,005 projected contacts. Community IDs are algorithm labels. Compare the largest groups by the share of their members from the dominant department. High shares can also occur in tiny communities, so read the share alongside group size.

Drop the projection before rebuilding it or after the demo.

```cypher
CALL gds.graph.drop('euCommunities');
```

## Advanced · Compare in-degree, PageRank, and betweenness

Use a directed projection for these two centrality measures. Keep senders and recipients in their original roles and omit self-loops. The PageRank score increases when a contact receives ties from other highly ranked contacts. Betweenness measures how often a contact lies on shortest directed paths between other contacts. [GDS PageRank](https://neo4j.com/docs/graph-data-science/current/algorithms/page-rank/), [GDS betweenness centrality](https://neo4j.com/docs/graph-data-science/current/algorithms/betweenness-centrality/)

```cypher
MATCH (a:EUContact)
OPTIONAL MATCH (a)-[:EU_EMAILED]->(b:EUContact)
WHERE a <> b
WITH gds.graph.project('euDirected', a, b) AS graph
RETURN graph.nodeCount AS contacts, graph.relationshipCount AS ties;
```

```cypher
CALL gds.pageRank.stream('euDirected', {maxIterations: 100, dampingFactor: 0.85})
YIELD nodeId, score
WITH gds.util.asNode(nodeId) AS n, score
RETURN n.id AS contact, n.department AS department,
       COUNT { (n)<-[:EU_EMAILED]-(m) WHERE m <> n } AS senders,
       round(score, 4) AS pageRank
ORDER BY score DESC, contact LIMIT 15;
```

Rerun the query ordered by `senders DESC, contact` and compare the two lists. In this dataset, contact 86 has 153 senders and ranks higher by PageRank than contact 107, who has 168 senders. Inspect the two sets of senders and their scores to see how those connections contribute to the difference.

```cypher
CALL gds.betweenness.stream('euDirected')
YIELD nodeId, score
WITH gds.util.asNode(nodeId) AS n, score
RETURN n.id AS contact, n.department AS department,
       COUNT { (n)-[:EU_EMAILED]-(m) WHERE m <> n } AS incidentTies,
       round(score, 2) AS betweenness
ORDER BY score DESC, contact LIMIT 15;
```

Compare the two rankings. PageRank highlights contacts reached by highly ranked senders. Betweenness highlights contacts that connect other parts of the network through short routes. The incident tie count includes both directions when two contacts emailed each other.

```cypher
CALL gds.graph.drop('euDirected');
```

## Reset this demo

```cypher
MATCH (n:EUContact) DETACH DELETE n;
```
