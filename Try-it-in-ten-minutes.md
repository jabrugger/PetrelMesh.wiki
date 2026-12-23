# Try it in ten minutes

Two new databases in one computer. Nothing of yours is touched. You need a running Firebird (3, 4 or 5) and the SYSDBA password.

**1. Download** PetrelMesh from the [releases page](https://github.com/jabrugger/PetrelMesh/releases): the ZIP is enough. Unpack it in a folder.

**2. Create two databases** with `isql`. Use a folder where the Firebird server can write:

```sql
CREATE DATABASE 'localhost:C:/data/north.fdb' USER 'SYSDBA' PASSWORD 'your_password' DEFAULT CHARACTER SET UTF8;
CREATE TABLE CUSTOMER (ID INTEGER NOT NULL PRIMARY KEY, NAME VARCHAR(60), CITY VARCHAR(40));
COMMIT;
CREATE DATABASE 'localhost:C:/data/south.fdb' USER 'SYSDBA' PASSWORD 'your_password' DEFAULT CHARACTER SET UTF8;
CREATE TABLE CUSTOMER (ID INTEGER NOT NULL PRIMARY KEY, NAME VARCHAR(60), CITY VARCHAR(40));
COMMIT;
```

**3. Write `petrelmesh.toml`** next to the program. For this test, SYSDBA replicates; for real use, let `init-db` create the user `REPLIC`.

```toml
[web]
enabled = true

[[nodes]]
id = "NORTH"
database = "localhost:C:/data/north.fdb"
user = "SYSDBA"
password = "your_password"
charset = "UTF8"

[[nodes]]
id = "SOUTH"
database = "localhost:C:/data/south.fdb"
user = "SYSDBA"
password = "your_password"
charset = "UTF8"

[[links]]
id = "NORTH-SOUTH"
source = "NORTH"
target = "SOUTH"

[[links]]
id = "SOUTH-NORTH"
source = "SOUTH"
target = "NORTH"
```

**4. Prepare and run:**

```cmd
petrelmesh init-db --config petrelmesh.toml
petrelmesh run --config petrelmesh.toml
```

**5. Play.** Open a **new** connection to each database: the ones that were open before `init-db` do not run the new triggers.

- Insert a customer in NORTH and look for it in SOUTH.
- Stop PetrelMesh with Ctrl+C, change the same customer in both, and start it again. The last edit stays in both. (If you kill it instead, the next one waits 40 seconds before starting, in case the first one is still alive.)
- See the edit that lost: `petrelmesh conflicts --all --config petrelmesh.toml`. Or in the panel, at <http://127.0.0.1:8090>.
- Check that both are equal: `petrelmesh compare --link NORTH-SOUTH --config petrelmesh.toml`

If Firebird events are not available, changes take up to 2 seconds (`poll_interval_ms`).

Next: the [checklist](Checklist) for a copy of a database of yours.
