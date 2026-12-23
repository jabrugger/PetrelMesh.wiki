# Before you start: checklist

- [ ] **A backup**, restored somewhere to be sure that it works.
- [ ] **A copy to try with.** Not the production database, not yet.
- [ ] **Primary keys.** Tables without one do not replicate, unless they have unique `NOT NULL` columns that you declare in `pk_columns`. `init-db` lists them.
- [ ] **Keys that do not collide** between nodes: see [recipes](Topologies-and-recipes#keys-that-do-not-collide).
- [ ] **Triggers.** Rows that arrive fire the triggers of the target. The ones that change the row itself, such as `NEW.CHANGED = CURRENT_TIMESTAMP`, or that write in other replicated tables, need [a guard](https://github.com/jabrugger/PetrelMesh/blob/main/docs/installation-and-operations.md#3-preparing-the-databases). `petrelmesh audit-triggers` lists them.
- [ ] **The same structure** in the nodes, or the differences declared in the configuration.
- [ ] **Clocks synchronized** (NTP).
- [ ] **Port for events.** Set `RemoteAuxPort` in `firebird.conf` and open it in the firewall. Without events it also works, by looking for changes every so often.
- [ ] **Restart of the applications** planned for after `init-db`: open connections do not run the new triggers.
- [ ] **A retention longer than your oldest backup** (`retention_days`, 30 by default).
