# canton-truf

DAML contracts for authoring TRUF Network economic data streams on Canton Network.

## Intent

TRUF Network publishes real-time economic data (inflation, commodities, forex, etc.) on a Kwil-DB decentralized database. Canton Network is a privacy-preserving institutional blockchain with 600+ validators including JPMorgan, DTCC, Goldman Sachs, and Cumberland (DRW).

This repo is a proof of concept showing that TRUF's core data model — primitive streams, taxonomy-based composition, and pre-computed snapshots — can be authored natively as DAML smart contracts in a Canton-style local ledger environment. The key finding: TRUF's composed stream aggregation (a 680-line recursive SQL CTE in production) doesn't need to run on-ledger. TRUF already pre-computes these values via `tn_cache` in production. We follow the same pattern — compute off-ledger, publish results as `ComposedSnapshot` contracts with an audit trail (taxonomy version + primitives hash).

All 6 contracts are implemented. 21 tests pass against the local DAML ledger, which is sufficient to validate core DAML semantics such as authorization, signatories, contract lifecycle, and party permissions. It does not by itself prove live Canton network integration, validator onboarding, or production disclosure workflows.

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
| `PrimitiveObservation` | Single data point for a raw stream. Provider-only write. | ~35 |
| `TaxonomyDefinition` | Weighted parent-child composition. Versioned via `groupSequence`. Negative weights rejected. | ~45 |
| `ComposedSnapshot` | Pre-computed weighted average. Includes taxonomy version + primitives hash for audit. | ~40 |
| `StreamDefinition` | Stream metadata (name, category, type, methodology). Created once, updated rarely. | ~30 |
| `DataSubscription` | Propose-accept subscription management. Provider approves, subscriber can unsubscribe. | ~50 |
| `Observable` | Experimental interface for dynamic observer add/remove (Chainlink-inspired pattern, not yet wired into the oracle templates). | ~40 |

## Data Flow

1. **Primitive observations** — TRUF adapter reads from Kwil-DB, writes `PrimitiveObservation` contracts via Ledger API
2. **Taxonomy definitions** — mirrors TRUF's `insert_taxonomy` as DAML contracts with versioning (group_sequence + start_time)
3. **Composed snapshots** — off-ledger service resolves taxonomy tree, computes weighted average, publishes `ComposedSnapshot`
4. **Subscribers** are modeled via `DataSubscription`; production disclosure delivery remains a TODO pending live integration work

## The Composed Stream Problem

TRUF's composed stream aggregation is a 680-line recursive SQL CTE. DAML has no SQL.

**Solution**: Pre-compute off-ledger (same pattern as TRUF's `tn_cache`), publish results on Canton.
The core tree evaluation is ~50 lines of Haskell.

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

Commands must be run from inside a package directory, not from the repo root.

```shell
# Build
cd src/oracle/main
daml build

# Test (21 tests)
cd ../test
daml test
```

The local DAML ledger is appropriate for validating the DAML model and core authorization semantics. It is not a substitute for proving behavior that depends on live Canton network topology, participant configuration, validator sponsorship, or production off-ledger services.

## PoC Boundaries

What this repo demonstrates today:

- TRUF-style primitive streams, taxonomy definitions, and pre-computed snapshots can be represented as DAML contracts
- The off-ledger composition approach is a reasonable fit for Canton rather than attempting to reproduce TRUF's recursive SQL on-ledger
- Core contract authorization and lifecycle behavior is reproducible locally
- Subscription state can be modeled with a propose-accept flow

What this repo does not yet prove:

- Real subscriber delivery via explicit disclosure
- A production-ready Chainlink-style observer implementation
- Real Canton network deployment constraints such as validator sponsorship, participant topology, package upload policy, and live Ledger API operations

## Before Testnet

The following work can be done now, before access to a Canton network:

1. **Prove explicit disclosure compatibility**
   Add a test where a non-stakeholder subscriber can successfully use a disclosed `PrimitiveObservation` or `ComposedSnapshot` in a transaction, and fails without disclosure.
2. **Wire or remove the observer abstraction**
   Either implement `Observable` on a real oracle template and test `AddObserver` / `RemoveObserver`, or remove the Chainlink-style observer claim from the design.
3. **Build the off-ledger adapter boundary**
   Create the service that reads TRUF data, computes composed values off-ledger, and submits the resulting contracts through the Ledger API to the local ledger.
4. **Harden on-ledger invariants**
   Add the minimum identity and consistency checks needed for a stronger PoC, such as canonical stream identity, snapshot monotonicity, and stronger taxonomy validation.
5. **Exercise the real submission path locally**
   Run the adapter against mock or recorded TRUF data end to end so the create/exercise flow is proven through the same API surface a live Canton integration will use.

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

The remaining network-dependent work starts once access to a Canton environment is available:

1. **Validator node** — requires Canton Super Validator sponsorship. Cumberland (DRW) is the path.
2. **Ledger API integration against a live participant** — connect the adapter to a real Canton node and validate package upload, command submission, and operational auth in-network.
3. **Off-ledger aggregation service deployment** — run the service that reads primitives from Kwil-DB, resolves taxonomy trees, computes weighted averages, and publishes `ComposedSnapshot` contracts to a live Canton environment.
4. **Per-subscriber disclosure configuration** — implement the production pattern for delivering data to subscribers using Canton-compatible disclosure mechanics.
5. **DevNet deployment** — test against Canton's public dev network before mainnet.
