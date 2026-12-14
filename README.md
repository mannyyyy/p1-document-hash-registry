# P1: Document Hash Registry

A smart contract that records the keccak256 hash of a document together with the time it was registered and the address that registered it. Anyone can later prove that a document existed, unchanged, at that time, without the document itself ever being published.

This is **Project 1 of 7** in my *Smart Contract Development and Competency Framework*: a learning programme that builds towards a capstone project, with every project specified, tested, security-reviewed and deployed to a public test network.

> **Status:** in progress. See the checklist below.

## The problem

Contracts, certificates and reports are often disputed: *was this the version that existed on that date, and has it been altered since?* Proving this usually depends on a trusted third party. A public blockchain offers a neutral, tamper-evident record. By storing only a fingerprint (hash) of the document, the content stays private.

## What the contract does

Specified in full in [docs/SPECIFICATION.md](docs/SPECIFICATION.md). In summary:

- Register a document hash once; duplicates are rejected.
- Look up who registered a hash and when.
- Emit an event on every registration so the history can be rebuilt off-chain.
- (Optional) Register several hashes in one transaction.

## Learning objectives

- Write, compile, test and deploy a contract with Foundry.
- Understand state variables, mappings, structs, events, custom errors and `view` functions.
- Understand what storage costs in gas, and why.
- Recognise the limits of `block.timestamp` and the risk of front-running.

Competencies evidenced: **C1** (EVM fundamentals), **C2** (Solidity), **C10** (testing), at foundational level.

## Progress checklist

- [x] Repository and toolchain set up
- [ ] Specification written ([docs/SPECIFICATION.md](docs/SPECIFICATION.md))
- [ ] Contract written (`src/`)
- [ ] Unit tests written (`test/`), 100% line coverage
- [ ] Gas report reviewed
- [ ] Static analysis (Slither and Aderyn) run, findings fixed or justified
- [ ] Security notes completed ([docs/SECURITY_NOTES.md](docs/SECURITY_NOTES.md))
- [ ] Deployment script written (`script/`)
- [ ] Deployed and verified on Sepolia (address below)
- [ ] Reflection written ([docs/REFLECTION.md](docs/REFLECTION.md))
- [ ] AI use logged ([AI_USE.md](AI_USE.md))

## Acceptance criteria

| Criterion | Target | Result |
| --- | --- | --- |
| Line coverage | 100% | |
| Duplicate registration | Reverts with a custom error | |
| Compiler warnings | None | |
| Static analysis | No unresolved findings | |
| Sepolia deployment | Verified source, address recorded | |

## Repository layout

```
src/        Smart contract source
test/       Foundry tests (*.t.sol)
script/     Deployment scripts
docs/       Specification, security notes, reflection
lib/        Dependencies (forge-std)
```

## Build and test

Requires [Foundry](https://www.getfoundry.sh).

```bash
git clone --recurse-submodules <this repository URL>
cd p1-document-hash-registry
forge build
forge test -vvv
forge coverage
forge test --gas-report
```

## Deployment

| Network | Contract address | Verified source |
| --- | --- | --- |
| Sepolia | not yet deployed | |

## How AI was used

AI is used as a tutor and reviewer, not as the author of the contract or tests. The scaffolding (configuration, CI and document templates) was generated with AI assistance; every interaction is recorded in [AI_USE.md](AI_USE.md).

## Licence

MIT. See [LICENSE](LICENSE).
