# Movie recommendations with MovieLens

Recommend unseen movies using ratings from viewers with similar tastes. This demo uses MovieLens Latest Small from GroupLens. The September 2018 release contains 610 users, 9,742 movies, and 100,836 ratings. The download URL can point to a newer snapshot, so check the release README for the terms and counts. [MovieLens dataset and release README](https://grouplens.org/datasets/movielens/latest/)

The graph is `(:MLViewer)-[:ML_RATED {stars, epoch}]->(:MLMovie)`. A movie stores its title and genre list. Only movies and ratings are imported.

## Import

From the repository root, start the Neo4j service from the [local lab](../../README.md#getting-started). Download and unpack the archive with `curl` and `unzip`.

```bash
demo_dir=$(mktemp -d)
curl -fL https://files.grouplens.org/datasets/movielens/ml-latest-small.zip -o "$demo_dir/ml.zip"
unzip -q "$demo_dir/ml.zip" -d "$demo_dir"
docker compose --project-directory docker cp "$demo_dir/ml-latest-small/movies.csv" neo4j:/var/lib/neo4j/import/ml-movies.csv
docker compose --project-directory docker cp "$demo_dir/ml-latest-small/ratings.csv" neo4j:/var/lib/neo4j/import/ml-ratings.csv
```

Open Neo4j Browser at <http://localhost:7474/browser/>, sign in with the lab credentials, select the `neo4j` database, and run each statement in order. The constraints and `MERGE` let you rerun the same snapshot. [Neo4j LOAD CSV reference](https://neo4j.com/docs/cypher-manual/current/clauses/load-csv/)

```cypher
CREATE CONSTRAINT ml_viewer_id IF NOT EXISTS FOR (v:MLViewer) REQUIRE v.id IS UNIQUE;
CREATE CONSTRAINT ml_movie_id IF NOT EXISTS FOR (m:MLMovie) REQUIRE m.id IS UNIQUE;

LOAD CSV WITH HEADERS FROM 'file:///ml-movies.csv' AS row
MERGE (m:MLMovie {id: toInteger(row.movieId)})
SET m.title = row.title, m.genres = split(row.genres, '|');

LOAD CSV WITH HEADERS FROM 'file:///ml-ratings.csv' AS row
MATCH (m:MLMovie {id: toInteger(row.movieId)})
MERGE (v:MLViewer {id: toInteger(row.userId)})
MERGE (v)-[r:ML_RATED]->(m)
SET r.stars = toFloat(row.rating), r.epoch = toInteger(row.timestamp);
```

```cypher
MATCH (v:MLViewer)-[r:ML_RATED]->(m:MLMovie)
RETURN count(DISTINCT v) AS viewers, count(r) AS ratings,
       COUNT { MATCH (:MLMovie) } AS movies;
```

Expect 610 viewers, 100,836 ratings, and 9,742 movies for the 2018 snapshot, including movies without ratings.

## Basic · Inspect a viewing history

```cypher
MATCH (v:MLViewer {id: 1})-[r:ML_RATED]->(m:MLMovie)
RETURN v, r, m
ORDER BY r.stars DESC, m.id LIMIT 15;
```

Show the viewer's ratings in the Browser graph view. Use a minimum of four stars as the definition of a like in the next two queries.

## Intermediate · Recommend by shared likes

```cypher
MATCH (me:MLViewer {id: 1})-[mine:ML_RATED]->(seed:MLMovie)<-[theirs:ML_RATED]-(peer:MLViewer)
WHERE peer <> me AND mine.stars >= 4 AND theirs.stars >= 4
WITH me, peer, count(seed) AS sharedLikes
WHERE sharedLikes >= 5
MATCH (peer)-[r:ML_RATED]->(candidate:MLMovie)
WHERE r.stars >= 4 AND NOT EXISTS { MATCH (me)-[:ML_RATED]->(candidate) }
RETURN candidate.title AS title, count(*) AS supportingPeers,
       sum(sharedLikes) AS score
ORDER BY score DESC, title LIMIT 10;
```

The score adds each supporting viewer's overlap with viewer 1. Compare it with the support count to see where a smaller group of similar viewers outweighs a larger group.

## Advanced · Normalize similarity with Jaccard

```cypher
MATCH (me:MLViewer {id: 1})
WITH me, COUNT { (me)-[r:ML_RATED]->() WHERE r.stars >= 4 } AS myLikes
MATCH (me)-[mine:ML_RATED]->(seed:MLMovie)<-[theirs:ML_RATED]-(peer:MLViewer)
WHERE peer <> me AND mine.stars >= 4 AND theirs.stars >= 4
WITH me, myLikes, peer, count(seed) AS overlap
WHERE overlap >= 5
WITH me, peer, overlap, myLikes,
     COUNT { (peer)-[r:ML_RATED]->() WHERE r.stars >= 4 } AS peerLikes
WITH me, peer, toFloat(overlap) / (myLikes + peerLikes - overlap) AS similarity
MATCH (peer)-[r:ML_RATED]->(candidate:MLMovie)
WHERE r.stars >= 4 AND NOT EXISTS { MATCH (me)-[:ML_RATED]->(candidate) }
RETURN candidate.title AS title, count(*) AS supportingPeers,
       sum(similarity) AS score
ORDER BY score DESC, title LIMIT 10;
```

Jaccard divides shared likes by the union of both viewers' likes. Compare the two ranked lists and check that every candidate is unrated by viewer 1. The scores are ranking signals. To measure recommendation quality, hold out later ratings and apply the same time cutoff to every viewer's training edges.

## Reset this demo

```cypher
MATCH (n) WHERE n:MLViewer OR n:MLMovie DETACH DELETE n;
```
