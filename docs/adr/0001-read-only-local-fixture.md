# ADR 0001: Read-only API over a verified local fixture

- Status: in use
- Written: 2027-01-01, from the code and `ARCHITECTURE.md`. It records what was already built; it changes nothing.

## Context

The project shows one path end to end: a reader gets a versioned resource and can tell where it came from and whether it was checked
(`PRODUCT.md`). It has to run on one machine and give the same result every time.

## Decision

1. Data lives in files under `data/`: a landing snapshot, a bronze object and a manifest that names both with their SHA-256 digests and the
   record count. There is no database and no network source.
2. `store.load_dataset()` checks paths, digests, schema, count and that both objects hold the same records. Data that fails is not served;
   the failures it knows raise `DataContractError` with a code.
3. The HTTP API is read-only: `GET` and `HEAD`. Routes and who may call them sit in one table, `ROUTE_ACCESS`.
4. Everything under `/v1` needs a bearer token when one is set. Without a token the server starts only on a loopback address, and only when
   the operator asks for it.
5. The runtime uses the Python standard library only.

## Consequences

- A result can be repeated, and a changed file is noticed at load time.
- New data means a commit: there is no upload and no write route.
- The rate limit is kept in the memory of one process. It is a guard for this baseline, not a shared quota.
- Remote storage, tenants and a hosted service are outside this baseline (`PRODUCT.md`, non-goals). Each would need its own record here.

Components: [`ARCHITECTURE.md`](../../ARCHITECTURE.md). Steps: [`01-business-process.md`](../diagrams/01-business-process.md).
