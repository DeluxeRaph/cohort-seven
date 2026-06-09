# Reth: Partial Statefulness and State Expiry Prototype

Prototype explicit partial-state mode in Reth: all accounts, selected storage/code, fail-closed missing-state semantics, and measurements for tracked-contract workloads.

## Motivation

Ethereum execution clients currently assume that a useful full node keeps the full live execution state locally. As state grows, that assumption raises hardware requirements for node operators and makes it harder to experiment with state expiry, statelessness, and smaller local RPC nodes. Reth already has a modern storage architecture and pruning modes, but even a pruned/minimal node still relies on locally available execution state for normal sync, execution, txpool, and RPC behavior.

This project explores a client-local middle ground: a Reth research prototype that retains account-level state while selectively retaining storage and bytecode for configured contracts or state ranges. The important property is not just storing less data; it is making unavailable state explicit. A partial node must not silently interpret skipped storage as zero or skipped code as empty code, because that can produce misleading RPC answers, unsafe transaction-pool behavior, or invalid execution assumptions.

The work is relevant to Ethereum state growth, execution-client storage, transaction validation, wallet/local-RPC use cases, and protocol research around state expiry and block-level access lists. It also gives EPF a realistic project boundary: build and measure a Reth prototype, while clearly documenting which parts are possible as local client engineering and which parts require future protocol support.

## Project description

The project will add a research partial-state mode to Reth. In this mode, the node aims to keep all account state but stores contract storage and bytecode only for an explicitly configured tracking policy, such as an allowlist of contracts or state ranges. State that was intentionally skipped should be represented as unavailable, not as absent, empty, or zero.

The prototype will focus on behavior at four boundaries:

1. Sync/storage: mark skipped storage and bytecode as intentionally unavailable so healing, pruning, and consistency checks can distinguish policy decisions from corruption or interrupted sync.
2. Execution: make EVM access to unavailable code or storage fail closed with enough context to understand what was missing.
3. Txpool: separate transaction checks that can be done with account-only state from checks that require tracked or fetchable code/storage.
4. RPC: return deterministic missing-state errors for methods such as `eth_getStorageAt`, `eth_getCode`, `eth_getProof`, `eth_call`, and `eth_estimateGas` when they touch untracked state.

The initial workload will stay intentionally narrow. Rather than promising arbitrary DeFi execution over unknown state, the prototype will target selected tracked-contract workloads, such as ERC20 balances/allowances for configured tokens and account-level transaction validation. The final output should be a Reth branch, tests or fixtures that demonstrate tracked vs untracked behavior, measurements, and written notes on the protocol-vs-client boundary.

## Specification

The implementation will be structured as a set of incremental work packages.

1. State availability model

   Reth state access is already mediated through provider traits such as account, storage, bytecode, proof, latest, pending, and historical state providers. The prototype will introduce or experiment with a representation that distinguishes three cases: present state, genuinely absent state, and intentionally unavailable state. This distinction should propagate toward revm database access and RPC helpers instead of being collapsed into `Option::None` and then defaulted to zero or empty bytes.

2. Configured tracking policy

   Add a partial-state tracking policy for contracts or state ranges. The first version can be simple configuration: tracked contract addresses, optionally with storage ranges or well-known slots. The policy should be easy to inspect and should be used consistently by storage/sync, RPC, and execution paths. If Reth internals require hashed address keys for sync or trie access, the policy can precompute those representations.

3. Sync and storage markers

   During sync, import, or a controlled fixture-based experiment, the node should be able to intentionally skip untracked contract storage and bytecode. It should also record enough metadata to distinguish skipped state from missing state caused by an incomplete sync. This part of the project should explicitly document what can be done locally in Reth today and where correct state-root maintenance would need additional data such as proofs, witnesses, or block-level access lists.

4. RPC behavior

   Patch and test the main user-visible RPC paths. `eth_getStorageAt` on an untracked contract/slot should return a missing-state JSON-RPC error, not `0x00...00`. `eth_getCode` for untracked code should return a missing-code error, not `0x`. `eth_getProof` should allow account proofs where account state is retained but reject storage proofs for untracked contracts. `eth_call` and `eth_estimateGas` should fail if execution touches unavailable code or storage, returning address/slot/code context where practical.

5. Execution and txpool behavior

   Define which transaction checks remain sound with account-only state, such as sender nonce, balance, intrinsic gas, fees, and basic mempool classification. For transactions that require contract execution or storage reads, the prototype should either require tracked state or surface an explicit missing-state reason. The txpool must not admit or classify a transaction based on unavailable storage being treated as zero.

6. Measurement harness

   Measure the tradeoffs of the prototype against normal Reth modes. Useful comparisons include disk usage, sync/import time, RPC latency, number of missing-state failures, and behavior for configurations such as no tracked contracts, a small ERC20 tracked set, and a larger tracked-contract set. The measurements should be reproducible enough for other fellows and client developers to understand where partial statefulness helps and where it only moves complexity elsewhere.

7. Optional state-expiry / block-access-list experiment

   If time permits, add a devnet or synthetic experiment that consumes block-level access-list-like diffs to update retained state without full re-execution. This is intentionally optional because EIP-7928 is draft protocol work. The core EPF deliverable should not depend on mainnet availability of block-level access lists.

## Roadmap

Week 1-2: Map the relevant Reth architecture and finalize the missing-state design. Identify provider, storage, RPC, revm, sync, and txpool call sites where `None` currently means both absent and unavailable. Produce small fixtures for tracked and untracked contracts.

Week 3-4: Implement the first tracking policy and storage/code availability markers. Build a fixture or controlled sync/import experiment that can retain all accounts while skipping untracked storage/code. Document any limitations around trie roots, healing, historical state, and reorg handling.

Week 5-6: Implement fail-closed RPC and EVM behavior for `eth_getStorageAt`, `eth_getCode`, `eth_getProof`, `eth_call`, and `eth_estimateGas`. Add tests showing that tracked state behaves normally while untracked state returns explicit missing-state errors.

Week 7-8: Define and prototype txpool behavior. Demonstrate account-only validation for simple transactions and explicit parking/rejection for transactions that require unavailable contract code/storage. Test the chosen tracked ERC20 workload.

Week 9: Run measurements. Compare full/minimal Reth baselines with partial-state configurations for disk usage, sync/import behavior, RPC latency, and missing-state counts.

Week 10: Polish the branch and write the final report. Clearly separate client-local engineering results from future protocol-dependent ideas such as proofs, witnesses, state expiry, or block-level access lists.

## Possible challenges

The largest design challenge is that many client APIs naturally model missing data as `Option`. Partial state needs a third state: the data may exist on chain, but this node intentionally does not have it. If that distinction is lost, the node can return incorrect zeros or empty bytecode.

State-root correctness is another hard boundary. A client can locally choose not to retain untracked storage, but maintaining or verifying roots for changing untracked state may require proofs, witnesses, access lists, peer retrieval, or other protocol/network support. The project should be honest about this boundary and avoid presenting a local prototype as a complete state-expiry solution.

Execution can touch state dynamically. Proxies, token hooks, blocklists, permit flows, routers, pools, and other DeFi contracts can read code or storage that was not obvious from the original call. For EPF scope, the workload should be constrained and the missing-state path should be treated as a successful finding, not a failure of the project.

Historical and pending state also need care. A partial node may answer latest-state queries for tracked contracts while still being unable to answer historical storage proofs or pending execution over untracked contracts. Reorgs and unwinds require metadata so skipped state does not look like database corruption.

Finally, JSON-RPC compatibility needs precision. Existing consumers may expect zeros for genuinely absent accounts or empty storage slots. The prototype should only return errors for state known to be unavailable due to partial-state policy, not for ordinary empty state.

## Goal of the project

The project is successful when there is a Reth research branch that can run or be exercised in a configured partial-state mode, retain all accounts plus selected storage/code, and visibly reject unavailable-state paths at sync/execution/txpool/RPC boundaries. It should include tests or fixtures for tracked vs untracked behavior, a constrained tracked-contract workload, measurements against normal Reth modes, and documentation that clearly explains what is client-local today versus what would require protocol support.

A strong final outcome for EPF would let Farmer / DeluxeRaph show a working prototype, concrete failure semantics, and evidence about tradeoffs rather than only a design document. Even if some pieces remain experimental, the branch should make the boundary between safe partial statefulness and unsafe assumptions explicit.

## Collaborators

### Fellows 

Farmer / DeluxeRaph.

### Mentors

Reth team mentors and EPF mentors, to be confirmed during cohort matching. The project would benefit from guidance from Reth developers familiar with storage providers, sync, RPC, txpool, and revm integration.

## Resources

- Reth partial-state project idea: https://github.com/eth-protocol-fellows/cohort-seven/blob/main/projects/project-ideas.md#reth-partial-statefulness-and-state-expiry-prototype
- Reth repository: https://github.com/paradigmxyz/reth
- Reth storage documentation: https://reth.rs/run/storage/
- Validity-Only Partial Statelessness research post: https://ethresear.ch/t/a-pragmatic-path-towards-validity-only-partial-statelessness-vops/22236
- Geth partial-state prototype: https://github.com/ethereum/go-ethereum/pull/33764
- EIP-7928 Block-Level Access Lists: https://eips.ethereum.org/EIPS/eip-7928
- EPF cohort-seven project template: https://github.com/eth-protocol-fellows/cohort-seven/blob/main/projects/project-template.md
