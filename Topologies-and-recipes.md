# Topologies and recipes

A **link** goes in one direction. A node passes on what it receives, so not every pair of nodes needs a link: it is enough that all of them are connected by some path.

## Two sites that write

`A -> B` and `B -> A`. Both in the same configuration file.

## Head office and branches (star)

For each branch, `HQ -> BRANCH` and `BRANCH -> HQ`. What one branch writes reaches the others through the head office. If the head office is down, the branches keep working and catch up later.

## Ring

`A - B - C - A`, with links in both directions. If one connection fails, changes go round the other side.

## Prices are decided in the head office

Both directions for the rest, and for that table:

```toml
[[links]]
id = "HQ-BRANCH"
source = "HQ"
target = "BRANCH"

[[links.tables]]
source_table = "PRICES"
conflict = "one_way"

[[links.tables]]
source_table = "ORDERS"
```

With a `[[links.tables]]` list only the listed tables travel. An edit of a price made in the branch is undone. If the branch passes the prices on to other nodes, those links have to be `one_way` for that table too.

## A copy for reports

A single link `PRODUCTION -> REPORTS` with `conflict = "one_way"`.

## A standby for PetrelMesh itself

Run it in two computers with the **same configuration**. One attends the links and the other waits; if the first one dies, the second takes over in about 40 seconds. `petrelmesh status` says which one is working.

## Keys that do not collide

Two nodes that generate the same key create one row instead of two. With N nodes, let each one start at a different number and advance by N:

```sql
-- three nodes; in the second one:
CREATE SEQUENCE GEN_ORDERS START WITH 2 INCREMENT BY 3;
```

With an existing sequence, choose the first value above the greatest key of **all** the nodes. Mind the code that adds to the generator by itself, such as `GEN_ID(GEN_ORDERS, 1)`: it has to advance by 3 too. `petrelmesh audit-sequences` lists the ones at risk.
