# Testing the beta

The most useful thing you can do is to run it with **a copy of a real database**: strange keys, old triggers and mixed charsets are what no test imagines.

## What we would like to know

- **It worked.** With which versions, how many nodes, tables and rows. This is as useful as a failure.
- **Two nodes ended up different** and `petrelmesh compare` shows it. This is the most serious thing that can happen.
- **Your application got an error** that it did not get before.
- **It stopped**, or a row never arrives and the reason is not clear.
- **You did not understand** a message or a page of the documentation.

## Ideas to make it suffer

- Edit the same rows in two nodes at once.
- Kill the program or the server in the middle of a load.
- Disconnect a node for a day.
- Restore a backup of one node and leave the others as they are.
- Run your nightly process.

And at the end: `petrelmesh compare` on each link.

## How to report

[Open an issue](https://github.com/jabrugger/PetrelMesh/issues/new) with:

1. the versions of PetrelMesh (`petrelmesh --version`) and of Firebird in each node, and the operating system;
2. how the nodes are linked;
3. what you did, what you expected and what happened;
4. the output of `petrelmesh status`, and the log around that moment;
5. the `CREATE TABLE` and the triggers of the table involved, if it is about one.

**Issues are public.** Remove passwords, names of servers and data of people. If the problem is about security, use
[a private report](https://github.com/jabrugger/PetrelMesh/security/advisories/new) instead.
