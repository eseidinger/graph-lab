# Dependency impact analysis with the Graph Lab lockfile

Find the application packages that depend on a library and trace how its removal would affect builds that need it. The dataset is this repository's [npm lockfile](../../package-lock.json). Use the same repository commit to reproduce the same graph.

Each `NpmPackage` node represents one workspace or installed package location. A directed `NPM_DEPENDS_ON` edge points from a package to one of its resolved runtime dependencies. The import follows the `dependencies` and `optionalDependencies` sections from both application workspaces. Development dependencies and peer dependency declarations are outside this model. Optional dependencies make this a view of potential impact across installation environments. [npm lockfile format](https://docs.npmjs.com/cli/v11/configuring-npm/package-lock-json)

## Import

Start the Neo4j service from the [local lab](../../README.md#getting-started). From the repository root, use Node.js 24 to convert the lockfile into two CSVs and copy them into the container. Package locations distinguish separate installed versions of a dependency.

```bash
demo_dir=$(mktemp -d)
node --input-type=module - "$demo_dir" <<'JS'
import { readFileSync, writeFileSync } from 'node:fs';
import { posix as path } from 'node:path';

const { packages } = JSON.parse(readFileSync('package-lock.json', 'utf8'));
const workspaces = ['apps/api', 'apps/web'];
const pending = [...workspaces];
const seen = new Set();
const nodes = [['location', 'name', 'version', 'workspace']];
const edges = [['consumer', 'dependency']];

function resolve(location, name) {
  for (let dir = location; ; dir = path.dirname(dir)) {
    if (path.basename(dir) !== 'node_modules') {
      const candidate = path.join(dir, 'node_modules', name);
      const entry = packages[candidate];
      if (entry) return entry.link ? entry.resolved : candidate;
    }
    if (dir === '.') return undefined;
  }
}

while (pending.length > 0) {
  const location = pending.pop();
  if (seen.has(location)) continue;
  seen.add(location);
  const pkg = packages[location];
  const name = pkg.name ?? location.split('node_modules/').at(-1);
  nodes.push([location, name, pkg.version ?? '', String(workspaces.includes(location))]);
  const targets = new Set();
  for (const name of Object.keys({ ...pkg.dependencies, ...pkg.optionalDependencies })) {
    const target = resolve(location, name);
    if (target === undefined) {
      if (Object.hasOwn(pkg.optionalDependencies ?? {}, name)) continue;
      throw new Error(`Missing lockfile entry for ${location} → ${name}`);
    }
    targets.add(target);
    pending.push(target);
  }
  for (const target of targets) edges.push([location, target]);
}

function csv(rows) {
  return rows.map(row => row.map(value => '"' + value.replaceAll('"', '""') + '"').join(',')).join('\n') + '\n';
}
writeFileSync(path.join(process.argv[2], 'npm-nodes.csv'), csv(nodes));
writeFileSync(path.join(process.argv[2], 'npm-edges.csv'), csv(edges));
JS
docker compose --project-directory docker cp "$demo_dir/npm-nodes.csv" neo4j:/var/lib/neo4j/import/npm-nodes.csv
docker compose --project-directory docker cp "$demo_dir/npm-edges.csv" neo4j:/var/lib/neo4j/import/npm-edges.csv
```

Open <http://localhost:7474/browser/>, select the `neo4j` database, and run each statement in order.

```cypher
CREATE CONSTRAINT npm_package_location IF NOT EXISTS
FOR (p:NpmPackage) REQUIRE p.location IS UNIQUE;

LOAD CSV WITH HEADERS FROM 'file:///npm-nodes.csv' AS row
MERGE (p:NpmPackage {location: row.location})
SET p.name = row.name, p.version = row.version, p.workspace = (row.workspace = 'true');

LOAD CSV WITH HEADERS FROM 'file:///npm-edges.csv' AS row
MATCH (a:NpmPackage {location: row.consumer}), (b:NpmPackage {location: row.dependency})
MERGE (a)-[:NPM_DEPENDS_ON]->(b);
```

```cypher
MATCH (p:NpmPackage)
RETURN count(p) AS packageLocations,
       sum(CASE WHEN p.workspace THEN 1 ELSE 0 END) AS workspaces,
       sum(COUNT { (p)-[:NPM_DEPENDS_ON]->() }) AS dependencies;
```

The lockfile used for this demo produces 100 package locations, including two workspaces, and 121 dependency edges. Clear the demo data before importing a different lockfile revision so removed packages and edges do not carry over.

## Basic · Inspect direct dependencies

```cypher
MATCH (a:NpmPackage {location: 'apps/api'})-[:NPM_DEPENDS_ON]->(b:NpmPackage)
RETURN b.name AS dependency, b.version AS version
ORDER BY dependency;
```

The current API workspace directly depends on `fastify` and `pg`.

## Intermediate · Trace transitive impact

Start at `pg-protocol`, a library used by the PostgreSQL client. Traverse toward it from each package and report the shortest dependency chain. The bound keeps this example focused on chains of at most 12 edges.

```cypher
MATCH (target:NpmPackage {location: 'node_modules/pg-protocol'})
MATCH (consumer:NpmPackage)
WHERE consumer <> target
MATCH p = shortestPath((consumer)-[:NPM_DEPENDS_ON*1..12]->(target))
RETURN consumer.name AS consumerName, consumer.workspace AS workspace,
       length(p) AS distance, [n IN nodes(p) | n.name] AS chain
ORDER BY distance, consumer.location;
```

Expect the API workspace to appear with a chain through `pg`. Switch the target to a package in the Web workspace to compare the affected consumers.

## Advanced · Rank libraries by reach and check for cycles

Count the workspaces and other package locations that can reach each dependency within 12 edges. `DISTINCT` prevents multiple paths from counting a consumer twice.

```cypher
MATCH (consumer:NpmPackage)-[:NPM_DEPENDS_ON*1..12]->(target:NpmPackage)
WHERE consumer <> target
WITH DISTINCT consumer, target
RETURN target.name AS package, target.location AS location,
       sum(CASE WHEN consumer.workspace THEN 1 ELSE 0 END) AS affectedWorkspaces,
       count(*) AS affectedPackages
ORDER BY affectedWorkspaces DESC, affectedPackages DESC, location LIMIT 15;
```

Report one witness path per package that participates in a directed cycle of at most 12 edges. Several packages can report witnesses from the same cycle. An empty result means the query found no cycles within the bound.

```cypher
MATCH (a:NpmPackage)
CALL (a) {
  MATCH p = (a)-[:NPM_DEPENDS_ON*1..12]->(a)
  RETURN p ORDER BY length(p) LIMIT 1
}
RETURN a.location AS package, [n IN nodes(p) | n.location] AS cycle
ORDER BY package LIMIT 15;
```

## Reset this demo

```cypher
MATCH (n:NpmPackage) DETACH DELETE n;
```
