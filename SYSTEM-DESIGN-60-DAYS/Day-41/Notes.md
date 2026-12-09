# Day 41 — Geospatial Indexing: Geohash, Quadtree and Nearby Search

**Learning outcome:** Understand the specialized technique, its accuracy/consistency/cost trade-offs and where it belongs in a production design.

## Geospatial problem
A proximity service needs to find objects near a latitude/longitude point. A naive scan computes distance to every object, O(N) per query. Spatial indexes reduce candidates, after which exact distance filtering returns correct results.

## Geohash
Geohash interleaves latitude/longitude bits into a string. Nearby points often share a prefix, so a prefix can identify a grid cell. Query the target cell and neighboring cells, then calculate exact distance. Cell boundaries matter: two nearby points can have different prefixes.

## Quadtree
A quadtree recursively divides a 2D region into four quadrants. Dense regions subdivide more; sparse regions remain coarse. It adapts to uneven spatial density but needs updates and balancing as objects move.

## R-tree
R-trees index bounding rectangles and are useful for spatial objects and range intersection queries. Many spatial databases provide built-in indexes; use them rather than hand-building an index without need.

## Nearby-search workflow
1. Convert query radius into candidate cells/bounding box.
2. Fetch candidates from spatial index.
3. Compute exact great-circle distance (e.g. Haversine) for each candidate.
4. Filter by radius and business constraints.
5. Rank by distance, availability and freshness.

Location updates are high-write; stale coordinates can return unavailable drivers. Use timestamps, TTL and region partitioning.

## Interview questions
1. Why not just geohash prefix? Cell edges can omit nearby points; query neighbors and exact-filter.
2. Geohash vs quadtree? Fixed grid encoding/prefix vs adaptive recursive subdivision.
3. Why exact distance after index? Index returns candidates, not necessarily exact circular radius.
4. What is a hot cell? Dense region receiving disproportionate location/query load.

## Exercise and answer
Find drivers within 3 km. **Answer:** query geohash cell and adjacent cells covering the radius, fetch fresh driver locations, compute exact distance and filter availability. Expand cells carefully near boundaries and poles.

## Further reading
- [PostGIS spatial indexing](https://postgis.net/workshops/postgis-intro/indexing.html)
- [Geohash overview](https://en.wikipedia.org/wiki/Geohash)
- [Google S2 geometry library](https://s2geometry.io/)
