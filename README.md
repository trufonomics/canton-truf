# canton-truf

DAML contracts for authoring TRUF Network economic data streams on Canton Network.

## Intent

TRUF Network publishes real-time economic data (inflation, commodities, forex, etc.) on a Kwil-DB decentralized database. Canton Network is a privacy-preserving institutional blockchain with 600+ validators including JPMorgan, DTCC, Goldman Sachs, and Cumberland (DRW).

This repo proves that TRUF's full data model — primitive streams, taxonomy-based composition, and pre-computed snapshots — can be authored natively as DAML smart contracts on Canton. The key finding: TRUF's composed stream aggregation (a 680-line recursive SQL CTE in production) doesn't need to run on-ledger. TRUF already pre-computes these values via `tn_cache` in production. We follow the same pattern — compute off-ledger, publish results as `ComposedSnapshot` contracts with an audit trail (taxonomy version + primitives hash).

All 6 contracts are implemented. 21 tests pass against the local DAML ledger, which runs the same execution model as Canton (authorization, signatories, contract lifecycle, party permissions).

## Architecture

```
TRUF Network (Kwil-DB)              Canton Network (DAML)
──────────────────────              ─────────────────────
Primitive streams        ──►        PrimitiveObservation contracts
Taxonomy definitions     ──►        TaxonomyDefinition contracts
Composed streams (cache) ──►        ComposedSnapshot contracts (pre-computed)
```

An off-ledger aggregation service bridges TRUF data to Canton, following the same
pre-computed materialization pattern TRUF uses in production (`tn_cache`).

## Contracts

| Contract | Description | Lines |
|----------|-------------|-------|
| `PrimitiveObservation` | Single data point for a raw stream. Provider-only write, explicit disclosure for reads. | ~35 |
| `TaxonomyDefinition` | Weighted parent-child composition. Versioned via `groupSequence`. Negative weights rejected. | ~45 |
| `ComposedSnapshot` | Pre-computed weighted average. Includes taxonomy version + primitives hash for audit. | ~40 |
| `StreamDefinition` | Stream metadata (name, category, type, methodology). Created once, updated rarely. | ~30 |
| `DataSubscription` | Propose-accept subscription management. Provider approves, subscriber can unsubscribe. | ~50 |
| `Observable` | Interface for dynamic observer add/remove (Chainlink pattern). | ~40 |

## Data Flow

1. **Primitive observations** — TRUF adapter reads from Kwil-DB, writes `PrimitiveObservation` contracts via Ledger API
2. **Taxonomy definitions** — mirrors TRUF's `insert_taxonomy` as DAML contracts with versioning (group_sequence + start_time)
3. **Composed snapshots** — off-ledger service resolves taxonomy tree, computes weighted average, publishes `ComposedSnapshot`
4. **Subscribers** access data via explicit disclosure (Canton's need-to-know model)

## The Composed Stream Problem

TRUF's composed stream aggregation is a 680-line recursive SQL CTE. DAML has no SQL.

**Solution**: Pre-compute off-ledger (same pattern as TRUF's `tn_cache`), publish results on Canton.
The core tree evaluation is ~50 lines of Haskell. See Obsidian `canton-truf/Composed Stream Problem — Deep Dive.md`.

## Test Suite

21 tests across 5 test modules. All passing.

| Module | Tests | Coverage |
|--------|-------|----------|
| `TestPrimitiveObservation` | 6 | Publish, supersede, time-ordering, multi-stream, auth (impersonation + unauthorized supersede) |
| `TestTaxonomyDefinition` | 6 | Create, empty/negative weight rejection, supersede, group sequence ordering, auth |
| `TestComposedSnapshot` | 3 | Publish, supersede, auth |
| `TestDataSubscription` | 5 | Full lifecycle, reject, deactivate/reactivate, self-approve prevention, auth |
| `TestEndToEnd` | 1 | Full lifecycle: streams → observations → taxonomy → snapshot → subscription → daily updates → reweighting |

## Prerequisites

- Java 17: `brew install openjdk@17`
- [DAML SDK 3.4.9](https://docs.daml.com/getting-started/installation.html): `curl -sSL https://get.daml.com/ | sh -s 3.4.9`

Ensure both are on your PATH:
```shell
export PATH="$HOME/.daml/bin:/opt/homebrew/opt/openjdk@17/bin:$PATH"
```

## Build & Test

```shell
# From src/oracle/main — builds common + oracle packages
daml build

# From src/oracle/test — runs all 21 tests against local DAML ledger
daml test
```

The local DAML ledger behaves identically to Canton. All authorization, contract lifecycle, and party permissions are the same execution model.

## Project Structure

```
canton-truf/
├── multi-package.yaml
├── test-results.txt
└── src/
    ├── common/main/daml/
    │   └── Interface/Observable.daml
    └── oracle/
        ├── main/daml/TrufOracle/
        │   ├── StreamDefinition.daml
        │   ├── PrimitiveObservation.daml
        │   ├── TaxonomyDefinition.daml
        │   ├── ComposedSnapshot.daml
        │   └── DataSubscription.daml
        └── test/daml/
            ├── TestPrimitiveObservation.daml   (6 tests)
            ├── TestTaxonomyDefinition.daml     (6 tests)
            ├── TestComposedSnapshot.daml       (3 tests)
            ├── TestDataSubscription.daml       (5 tests)
            └── TestEndToEnd.daml               (1 test)
```

## Reference

- Chainlink Canton adapter: `github.com/smartcontractkit/data-streams-canton` (MIT, DAML SDK 3.4.9)
- RedStone Canton integration: explicit disclosure pattern for scalable oracle delivery
- TRUF Network node: `github.com/trufnetwork/node`

## What's Next

The contracts and architecture are complete. The remaining work is infrastructure that depends on Canton network access:

1. **Validator node** — requires Canton Super Validator sponsorship. Cumberland (DRW) is the path.
2. **Ledger API integration** — gRPC client to create/exercise contracts on a live Canton node. Blocked on (1).
3. **Off-ledger aggregation service** — service that reads primitives from Kwil-DB, resolves taxonomy trees, computes weighted averages, and publishes `ComposedSnapshot` contracts. The core tree evaluation is ~50 lines of Haskell. Blocked on (1).
4. **Per-subscriber configuration** — factory pattern for managing disclosure to individual subscribers. Production concern once data is flowing.
5. **DevNet deployment** — test against Canton's public dev network before mainnet.
