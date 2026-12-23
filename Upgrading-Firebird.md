# Upgrading Firebird with PetrelMesh

Firebird 3, 4 and 5 can be in the same network, so the old and the new server can work side by side until you are sure.

1. **Try it all first with a copy**, including the applications against the new version.
2. Install the new Firebird in another computer or port.
3. Create an **empty** database there with the same structure: extract it with `isql -x` from the old one, and review what changed between versions.
4. Configure two nodes, with a link in each direction. In the one that goes from the old to the new, the initial copy is made by PetrelMesh.
5. Run `petrelmesh init-db`. Attend to its notices: tables without a key, missing permissions, triggers.
6. Restart the applications, so that they run the new triggers, and start PetrelMesh. The copy goes on while they work.
7. When `petrelmesh compare` finds no differences, move the applications to the new server, one at a time if you like. What each one writes reaches the other server.
8. Keep the old one receiving changes for some days, as a way back. Then remove the links and the old node.

**What does not travel:** changes of structure, the current value of the sequences, and tables without a primary key or unique columns. Set the sequences of the new server before any application writes there, and copy those tables by hand.

As a reference, copying 28 million rows took 47 minutes, with 41 MB of memory, in one computer.
