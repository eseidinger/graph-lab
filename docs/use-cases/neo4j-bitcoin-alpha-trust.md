# Trust and reputation in Bitcoin Alpha

Explore reputation scores, reciprocal distrust, and time-ordered signed motifs. SNAP's Bitcoin Alpha dataset contains 3,783 accounts and 24,186 directed ratings on a scale from −10 to +10. Ratings record assessments between accounts. Use the patterns to generate investigative leads and consult the dataset page for the original paper citation. [SNAP Bitcoin Alpha dataset](https://snap.stanford.edu/data/soc-sign-bitcoin-alpha.html)

The graph is `(:BAAccount)-[:BA_TRUST {score, epoch}]->(:BAAccount)`. Preserve direction, magnitude, and Unix time in seconds on each edge. All steps use Cypher.

## Import

Start the Neo4j service from the [local lab](../../README.md#getting-started). Download and unpack the headerless CSV from the repository root.

```bash
demo_dir=$(mktemp -d)
curl -fL https://snap.stanford.edu/data/soc-sign-bitcoinalpha.csv.gz -o "$demo_dir/alpha.gz"
gzip -dc "$demo_dir/alpha.gz" > "$demo_dir/alpha-trust.csv"
docker compose --project-directory docker cp "$demo_dir/alpha-trust.csv" neo4j:/var/lib/neo4j/import/alpha-trust.csv
```

Open <http://localhost:7474/browser/>, select the `neo4j` database, and run each statement in order. Identity for each rating uses both endpoints, the timestamp, and the score so rerunning the import preserves the graph. [Neo4j LOAD CSV reference](https://neo4j.com/docs/cypher-manual/current/clauses/load-csv/)

```cypher
CREATE CONSTRAINT ba_account_id IF NOT EXISTS FOR (a:BAAccount) REQUIRE a.id IS UNIQUE;

LOAD CSV FROM 'file:///alpha-trust.csv' AS row
MERGE (a:BAAccount {id: toInteger(row[0])})
MERGE (b:BAAccount {id: toInteger(row[1])})
MERGE (a)-[:BA_TRUST {score: toInteger(row[2]), epoch: toInteger(toFloat(row[3]))}]->(b);
```

```cypher
MATCH (a:BAAccount)
RETURN count(a) AS accounts, sum(COUNT { (a)-[:BA_TRUST]->() }) AS ratings;
```

Expect 3,783 accounts and 24,186 ratings.

## Basic · Compare reputations

```cypher
MATCH (a:BAAccount)<-[r:BA_TRUST]-(reviewer:BAAccount)
WITH a, count(DISTINCT reviewer) AS reviewers, avg(r.score) AS meanScore,
     avg(CASE WHEN r.score < 0 THEN 1.0 ELSE 0.0 END) AS negativeShare
WHERE reviewers >= 10
RETURN a.id AS account, reviewers, round(meanScore, 2) AS meanScore,
       round(negativeShare, 3) AS negativeShare
ORDER BY negativeShare DESC, reviewers DESC, account LIMIT 10;
```

The reviewer threshold reduces the effect of very small samples. Compare the fraction of negative ratings with the mean, which also reflects score magnitude.

## Intermediate · Investigate reciprocal distrust

```cypher
MATCH (a:BAAccount)-[ab:BA_TRUST]->(b:BAAccount)-[ba:BA_TRUST]->(a)
WHERE a.id < b.id AND ab.score < 0 AND ba.score < 0
RETURN a.id AS accountA, b.id AS accountB, ab.score AS aToB, ba.score AS bToA,
       duration.inDays(datetime.fromEpoch(ab.epoch, 0), datetime.fromEpoch(ba.epoch, 0)).days AS signedDays
ORDER BY aToB + bToA, accountA, accountB LIMIT 10;
```

The ID order emits each reciprocal pair once for the dataset. Positive signed days mean the B-to-A rating occurred later. Mutual distrust can reflect disputes or retaliation, and the rating graph alone cannot establish the cause.

## Advanced · Measure how later ratings close signed triangles

Take directed paths A → B → C and look for a direct A → C rating cast after both earlier ratings, within 90 days of the second rating in time. Compare closure signs by the product of the two historical signs.

```cypher
MATCH (a:BAAccount)-[ab:BA_TRUST]->(b:BAAccount)-[bc:BA_TRUST]->(c:BAAccount),
      (a)-[ac:BA_TRUST]->(c)
WHERE a <> b AND b <> c AND a <> c AND ab.score <> 0 AND bc.score <> 0 AND ac.score <> 0
WITH ab, bc, ac, CASE WHEN ab.epoch > bc.epoch THEN ab.epoch ELSE bc.epoch END AS readyAt
WHERE ac.epoch > readyAt AND ac.epoch <= readyAt + 90 * 86400
WITH sign(ab.score) * sign(bc.score) AS priorSign, sign(ac.score) AS closingSign
RETURN priorSign, count(*) AS closedMotifs,
       sum(CASE WHEN priorSign = closingSign THEN 1 ELSE 0 END) AS signAgreements,
       round(avg(CASE WHEN closingSign = 1 THEN 1.0 ELSE 0.0 END), 3) AS positiveShare
ORDER BY priorSign;
```

Each row reports closure evidence for a prior sign class. Compare its positive share with the dataset-wide positive base rate (about 93%). This is a retrospective count over observed closures, and overlapping motifs can contain the same closing rating. To evaluate prediction, split by time and count outcomes per closing rating.

## Advanced · Evaluate link prediction on later ratings

Rank previously unconnected ordered pairs by the number of distinct intermediaries on positive two-hop paths A → B → C. Use only ratings before January 1, 2014 to select and score candidates. Count a hit when A gives C a positive rating during 2014. Both graph traversal and the exclusion of existing A → C ratings use the same cutoff.

```cypher
WITH datetime('2014-01-01T00:00:00Z').epochSeconds AS cutoff,
     datetime('2015-01-01T00:00:00Z').epochSeconds AS horizon
MATCH (a:BAAccount)-[ab:BA_TRUST]->(b:BAAccount)-[bc:BA_TRUST]->(c:BAAccount)
WHERE a <> b AND b <> c AND a <> c
  AND ab.score > 0 AND bc.score > 0 AND ab.epoch < cutoff AND bc.epoch < cutoff
  AND NOT EXISTS { MATCH (a)-[old:BA_TRUST]->(c) WHERE old.epoch < cutoff }
WITH cutoff, horizon, a, c, count(DISTINCT b) AS sharedIntermediaries
WITH a, c, sharedIntermediaries,
     EXISTS {
       MATCH (a)-[later:BA_TRUST]->(c)
       WHERE later.score > 0 AND cutoff <= later.epoch AND later.epoch < horizon
     } AS hit
ORDER BY sharedIntermediaries DESC, a.id, c.id
WITH collect(hit) AS orderedHits
WITH orderedHits, orderedHits[..100] AS topHits
RETURN size(orderedHits) AS candidates, size(topHits) AS evaluated,
       size([hit IN topHits WHERE hit]) AS hits,
       CASE WHEN size(topHits) > 0
            THEN toFloat(size([hit IN topHits WHERE hit])) / size(topHits) END AS precisionAt100,
       CASE WHEN size(orderedHits) > 0
            THEN toFloat(size([hit IN orderedHits WHERE hit])) / size(orderedHits) END AS candidateBaseRate;
```

Compare precision in the first 100 predictions with the hit rate for all eligible candidates, which is the expected precision of random ranking within that set. A pair without an observed rating during 2014 counts as a miss for this evaluation. That outcome can include pairs that never interacted.

## Reset this demo

```cypher
MATCH (n:BAAccount) DETACH DELETE n;
```
