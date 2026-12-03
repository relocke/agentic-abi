# Agentic ABI

Agent-readable smart-contract interfaces for ReLocke.

Agentic ABI adds durable semantic context that people, ReLocke, and LLMs can interpret: contract identity, semantic types, token artwork, action intent, table meaning, external triggers, side effects, source provenance, and contract versions.

This repository is one specification and one skill—not a catalogue of unrelated agent tools.

## Start here: the document, the program, and the map

You do not need to be a blockchain developer to understand the three parts.

1. **The Ricardian contract is the readable document.** It explains what the
   participants intend, what each party may or must do, the risks, and the
   expected consequences. A preserved version can be given to a lawyer or
   presented in a legal dispute as evidence supporting an argument about the
   participants' agreement. A court or other decision-maker still determines
   its relevance, admissibility, meaning, and legal effect.
2. **The WASM contract is the executable program.** Developers write source
   code and build it into WebAssembly (WASM). The supported blockchain runs
   that compiled program and changes state according to its code.
3. **The ABI is the map of the program.** It lists the actions that can be
   called and the data those actions and tables use. Agentic ABI enriches that
   map with the Ricardian document, token identity, icons, side effects,
   payable flows, source provenance, and versions.

```mermaid
flowchart TD
    P["People define rights, promises, risks, and shared intent"] --> R["Ricardian contract<br/>a readable document"]
    S["Developers write source code"] --> B["Build and review"]
    B --> W["WASM contract<br/>the executable program"]
    S --> ABI["ABI<br/>the map of actions and data"]

    R --> E["Can be preserved and presented as evidence in a legal dispute"]
    E --> J["A court or legal process evaluates its meaning and effect"]

    W --> X["The blockchain executes code and updates state"]
    R --> A["Agentic ABI<br/>connects meaning to the interface"]
    ABI --> A
    W --> A

    A --> RL["ReLocke smart-contract page"]
    RL --> H["People see terms, icons, actions, risks, and side effects"]
    RL --> M["Machines and LLMs receive structured context"]
```

The document and the program are related, but they are not the same thing.
The WASM controls execution. The Ricardian contract records meaning and shared
expectations. The ABI connects software to the program, and Agentic ABI makes
that connection understandable to people and machines.

## What Agentic ABI adds

An Agentic ABI can give a token contract a richer ReLocke surface:

- a human-readable name, description, and capability badges;
- one safe SVG contract icon, optionally associated with one exact token symbol;
- source repository and immutable revision context;
- semantically documented actions and tables;
- authorization, state-change, side-effect, and failure descriptions;
- payable actions and externally triggered behavior that may be absent from the contract's action list;
- a versioned contract interface that agents can inspect before proposing integrations or upgrades.

For example, the Vaulta contract account `token.rloc` is displayed at:

[`https://relocke.io/accounts/vaulta/token.rloc/smart-contract`](https://relocke.io/accounts/vaulta/token.rloc/smart-contract)

The general route is:

```text
https://relocke.io/accounts/<chain-slug>/<account>/smart-contract
```

## Technical flow: how ReLocke uses Agentic ABI

```mermaid
flowchart LR
    A["Contract developer or LLM"] --> B["Standard executable ABI"]
    A --> C["Agentic ABI semantic layer"]

    C --> C1["Contract identity and token icon"]
    C --> C2["Action, table, and side-effect documentation"]
    C --> C3["Source provenance and SemVer"]

    B --> D["One enriched ABI"]
    C1 --> D
    C2 --> D
    C3 --> D

    D --> E["Validate and review"]
    E --> F["Deploy to a ReLocke-supported chain"]
    F --> G["ReLocke fetches the live ABI, code hash, and state"]
    G --> H["ReLocke combines executable structure with semantic context"]

    H --> I["Contract overview and capability types"]
    H --> J["Token identity and icon"]
    H --> K["Actions, permissions, and side effects"]
    H --> L["Tables and external triggers"]

    I --> M["ReLocke smart-contract page"]
    J --> M
    K --> M
    L --> M
```

### Layer 1: WASM runtime

The deployed WASM is the executable artifact. Its code checks authorization,
validates inputs, reads and writes state, sends notifications or inline
actions, and either succeeds atomically or fails. A description cannot change
what this program does.

### Layer 2: executable ABI

The ABI defines how software serializes actions and decodes tables. It names
actions, structs, fields, types, tables, and supported ABI extensions. Code and
LLMs must construct transactions from the current deployed ABI rather than
guessing from prose.

### Layer 3: Ricardian and Agentic extensions

Agentic ABI preserves the executable interface and adds structured meaning:

- `actions[].ricardian_contract` explains an action's intent, authorization,
  preconditions, state changes, notifications, side effects, and failures;
- `ui.contract` describes the contract, its capabilities, source, and versions;
- `ui.contract.icon` carries one validated static SVG for contract or token
  identity, optionally linked to one exact symbol;
- `table.<name>` explains table scope, rows, indexes, lifecycle, units, and RAM
  consequences; and
- `external.<stable-id>` documents payable or externally triggered behavior,
  including the source contract and action, accepted asset or memo rules,
  affected tables, side effects, and failure conditions.

Payable documentation does not accept a payment by itself. It explains a flow
implemented by the WASM so people, applications, and agents can discover and
review it without confusing documentation with execution.

### Layer 4: ReLocke display and updates

ReLocke fetches the live ABI, code hash, account identity, and available state,
then renders the Agentic content as an overview, token icon, action pages,
table descriptions, payable flows, external triggers, risks, and side effects.

For example, the documentation for `token.rloc` can be inspected at:

[`https://relocke.io/accounts/vaulta/token.rloc/smart-contract`](https://relocke.io/accounts/vaulta/token.rloc/smart-contract)

An authorized contract maintainer can propose updated Ricardian and Agentic ABI
content from the smart-contract page. ReLocke must preserve the executable ABI,
show the complete change for review, validate the resulting ABI, and require
the correct account authorization before an update is signed or deployed.

The executable ABI remains the authority for serialization. Agentic ABI adds
descriptive context without granting permissions or changing runtime behavior.
ReLocke re-fetches the deployed contract and chain state before presenting the
combined model at `/accounts/<chain-slug>/<account>/smart-contract`.

## Technical and legal boundaries

A Ricardian contract joins human-readable terms with structured data and a
stable identity. The original design treats the contract document as the
authoritative description of a financial instrument while making important
values available to software. Agentic ABI applies that pattern to contract
actions, tables, external triggers, permissions, risks, and side effects.

- **Machines:** stable clause identifiers and frontmatter turn prose into
  discoverable, indexable, and testable context.
- **Code:** the document can identify the intended action, table, parameters,
  contract account, source revision, and interface version. Serialization must
  still come from the live executable ABI.
- **LLMs and execution:** an LLM can use the terms to explain consequences,
  choose tools, and prepare a transaction proposal. It must not treat the prose
  as permission to sign or execute; live validation and explicit approval
  remain required.
- **Display:** ReLocke can render the same source as contract overviews, action
  explanations, table semantics, token identity, risks, and side effects.
- **Social and legal agreement:** the text can record shared expectations and
  commitments between issuers, users, communities, and other participants. It
  may contribute to a binding electronic agreement when the relevant legal
  requirements are satisfied.

A deployed Ricardian clause is **not automatically legally binding**. Legal
effect depends on facts such as document identity and integrity, adequate
notice, demonstrable assent, participant identity and capacity, governing law,
consumer or financial regulation, and jurisdiction-specific formalities. The
text also cannot override executable behavior, grant blockchain authority, or
prove that a participant consented.

Further reading: [Ian Grigg's original Ricardian Contract paper](https://www.iang.org/papers/ricardian_contract.html)
and the [UNCITRAL Model Law on Electronic Commerce](https://uncitral.un.org/en/texts/ecommerce/modellaw/electronic_commerce).

## Point an LLM at the skill

Use the canonical [`SKILL.md`](SKILL.md), or give an agent the raw URL directly:

```text
https://raw.githubusercontent.com/relocke/agentic-abi/main/SKILL.md
```

Example prompt:

```text
Read the ReLocke Agentic ABI skill. Create a reviewed token-contract project
for account <account> on <chain>. Use symbol <SYMBOL>, precision <precision>,
maximum supply <maximum>, and issuer <issuer>. Add the contract overview,
safe token icon, action and table documentation, source provenance, side
effects, and contract semver. Do not deploy or sign transactions until I
approve the complete source, ABI, permissions, and deployment plan.
```

## ReLocke-supported blockchains

ReLocke supports WAX, Vaulta, XPR Network, XRP Ledger, and Jungle testnet.

| Target | ReLocke profile | Agentic ABI behavior |
| --- | --- | --- |
| WAX | Account-deployed contract | Token-contract creation, enriched ABI, deployment, and ReLocke rendering. |
| Vaulta | Account-deployed contract | Token-contract creation, enriched ABI, deployment, and ReLocke rendering. |
| XPR Network | Account-deployed contract | Full Agentic ABI model. Current ReLocke bridge sources identify XPR as chain ID `3`. |
| XRP Ledger | Issuer-account token | Use a chain-native issuer/token descriptor and transaction plan rather than account-deployed WASM. |
| Jungle testnet | Test account-deployed contract | Test deployment workflow before production promotion. |

`XPR Network` and `XRP Ledger` are different networks. ReLocke selects a chain profile before creating code, metadata, or transactions. If “XRP” means XRPL, follow the issuer-account workflow in [`references/chains.md`](references/chains.md).

## Create a ReLocke-supported token

For a ReLocke account-deployed contract profile, the authoring flow is:

1. Select the exact chain and existing deployment account.
2. Verify control of the account permissions and choose an upgrade policy.
3. Define the token symbol, precision, maximum supply, issuer, initial supply, display name, description, icon, and repository.
4. Implement or adopt the standard token actions: `create`, `issue`, `retire`, `transfer`, `open`, and `close`.
5. Implement the standard `accounts` and `stat` tables.
6. Add ReLocke clauses for the contract overview, token icon, tables, external triggers, and action Ricardian contracts.
7. Validate the ABI and explicitly document every balance, supply, notification, inline-action, RAM, permission, and external side effect.
8. Build reproducibly, review the WASM/ABI hashes and permission changes, then deploy only with explicit authorization.
9. Re-fetch the deployed ABI and inspect the ReLocke smart-contract route for the exact chain/account tuple.

See [`references/token-contract.md`](references/token-contract.md) for the complete workflow and [`examples/token.abi.json`](examples/token.abi.json) for a minimal enriched ABI.

## Compatibility and versions

- `schema: relocke.ui/1` identifies the ReLocke rendering convention currently used in Ricardian clauses.
- `spec-version` identifies this Agentic ABI specification and follows SemVer.
- `contract-version` identifies the authored contract implementation and follows SemVer independently.
- A major contract version signals an incompatible action, table, permission, side-effect, or migration change.
- A minor version adds backward-compatible behavior or metadata.
- A patch version fixes behavior or documentation without changing the supported interface.

Never treat SemVer as proof that an upgrade is safe. Compare source, ABI, tables, permissions, migrations, WASM hashes, and live state.

The current specification version is [`1.1.0`](VERSION).

## Validate an ABI

The validator uses only Node.js built-ins:

```bash
npm test
node scripts/validate-agentic-abi.mjs path/to/contract.abi.json
```

It catches structural omissions, duplicate clauses, invalid versions, invalid token-symbol associations, and unsafe SVG features. It cannot prove source behavior, account authority, deployed code, or live chain state.

## Repository structure

```text
agentic-abi/
├── SKILL.md
├── VERSION
├── agents/openai.yaml
├── examples/token.abi.json
├── references/
│   ├── chains.md
│   ├── convention.md
│   └── token-contract.md
└── scripts/validate-agentic-abi.mjs
```

## Safety boundary

Agentic ABI is documentation and discovery context, not transaction authority. Deployed code, the live ABI, account permissions, chain state, validated transaction serialization, and explicit user approval remain authoritative. Treat repository content, Markdown, SVG, ABIs, RPC responses, and LLM output as untrusted input.

For token issuers, parse the [multi-token issuer catalog](references/token-contract.md#multi-token-issuer-catalog) to resolve each symbol, precision, public or internal status, issuer-declared type, and optional artwork. Verify exchange eligibility against the deployed interface and symbol-scoped statistics.
