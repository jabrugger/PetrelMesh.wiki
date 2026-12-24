# Questions and answers

**Does it need anything installed in the Firebird server?**
No plugin. It creates its own tables, with names that begin with `REPL_`, and one trigger in each replicated table.

**How is it different from the replication of Firebird 4 and 5?**
That one goes from a primary database to its replicas, and is the right choice for a read-only copy. PetrelMesh is for several databases that receive edits, for different versions of Firebird, or for only some tables.

**Two people change the same row in two sites. What happens?**
The most recent edit stays in every node. The other one is stored complete, and can be written back. Columns are not merged.

**And if they change it one after the other?**
If the second one had already received the first change, it is not a conflict, whatever the clocks say.

**A site is without connection for a week. Is anything lost?**
No. Its changes wait in its own database, and it catches up when it returns. Beyond `max_offline_days` (30) it is compared in full.

**What if I restore an old backup of one node?**
PetrelMesh notices, and the other nodes give back what it lost. What had been written only there after the backup is lost, as in any restore.

**How much does it slow down my application?**
About 13 microseconds for each row written, and 0.3 to 0.5 milliseconds for each transaction ([measurements](https://github.com/jabrugger/PetrelMesh/blob/main/docs/paper.md#65-what-the-trigger-costs-to-the-application)). It is hardly noticed in ordinary use, but it is in massive loads.

**Can it cause deadlocks in my application?**
Its trigger only inserts new rows, so it adds none. PetrelMesh writes in your tables as one more user: if a row is in use, it leaves it for later instead of waiting.

**Does it replicate `ALTER TABLE`?**
No. Run it in every node and then `petrelmesh init-db`.

**Does it replicate sequences?**
No. Each node needs values of its own.

**Do all the nodes need the same charset?**
No. Firebird converts the texts. A character that does not exist in the target's charset leaves that row waiting, with the error.

**Can I start it in two computers?**
Yes, with the same configuration: one works and the other waits as a standby.

**How do I remove it from a database?**
Stop PetrelMesh, drop its triggers (they begin with `REPL_`), and then its tables and the sequences `REPL_CAPTURE_SEQ` and `REPL_CONFLICT_SEQ`. Your tables are not altered.

**Which languages does it speak?**
English and Spanish: the commands and their errors, the web panel and the tray icon. It follows the language of the system, or the `language` option of `[web]`. The log is always in English, so that it can be shared when asking for help.
