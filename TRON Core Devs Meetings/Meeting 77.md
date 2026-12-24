
# Core Devs Community Call 77

### Meeting Date/Time: December 23rd, 2026, 7:00-8:00 UTC

### Meeting Duration: 60 Mins

### [GitHub Agenda Page](https://github.com/tronprotocol/pm/issues/254)

### Agenda

- v4.8.3 Upgrade Progress [[Issue](https://github.com/tronprotocol/java-tron/issues/6957)] [[↓](#en-topic1)]
- wallet-cli v5.0.0 Release [[Release](https://github.com/tronprotocol/wallet-cli/releases/tag/wallet-cli-5.0.0)] [[↓](#en-topic2)]
- TronWalletAdapter v1.3.5 Release [[Release](https://github.com/tronweb3/tronwallet-adapter/releases/tag/v1.3.5)] [[↓](#en-topic3)]
- Solidity Compiler [v0.8.33](https://github.com/tronprotocol/solidity/releases/tag/tv_0.8.33) and [v0.8.34](https://github.com/tronprotocol/solidity/releases/tag/tv_0.8.34) Releases [[↓](#en-topic4)]
- TRC-950: TRON Chain ID Definition [[Issue](https://github.com/tronprotocol/tips/issues/950)] [[↓](#en-topic5)]
- [Discussion] Restricting ECDSA Recovery in the TVM After Migration to Post-Quantum Signatures (ECRecover / BatchValidateSign) [[Issue](https://github.com/tronprotocol/tips/issues/958)] [[↓](#en-topic6)]

### Detail

- **Murphy**

    Welcome to the 77th TRON Core Devs Community Call. There are six items on today's agenda. Sunny, could you start us off with the latest on the upgrade to v4.8.3?

<span id="en-topic1"></span>
**v4.8.3 Upgrade Progress**

- **Sunny**

    Sure, Murphy. [v4.8.3](https://github.com/tronprotocol/java-tron/releases/tag/GreatVoyage-v4.8.3) was released on December 21. The community has been encouraging Super Representatives (SRs) to upgrade, and some already have. With Christmas and New Year's coming up, the hard fork is expected on January 25. Hopefully, all SRs will have upgraded by then. The plan is to monitor the network for a month after the fork before moving ahead with proposals to activate the changes.

    The current plan is to prioritize two changes. One is to [improve resource handling](https://github.com/tronprotocol/tips/issues/945) in the TVM, and the other is to [tighten ECDSA signature validation](https://github.com/tronprotocol/tips/issues/935).

    The proposals to [phase out Bancor trading](https://github.com/tronprotocol/tips/issues/937) and [improve voting power management](https://github.com/tronprotocol/tips/issues/944) can follow later, depending on usage. That's the current plan.

- **Patrick**

    Now that the release is out, could the proposals be posted for community discussion?

    Are the two changes you just mentioned both related to the TVM? Who's following up on each one?

- **Sunny**

    The two TVM changes cover [voting power management](https://github.com/tronprotocol/tips/issues/944) and [resource handling](https://github.com/tronprotocol/tips/issues/945). The other two are system-level changes to [tighten ECDSA signature validation](https://github.com/tronprotocol/tips/issues/935) and [phase out Bancor trading](https://github.com/tronprotocol/tips/issues/937).

- **Patrick**

    Would the two changes you mentioned as priorities take effect together or separately?

- **Sunny**

    Either should work. That hasn't been decided yet.

- **Patrick**

    Proposals typically need several weeks of community discussion before activation. So if the plan is to go ahead with these changes, the proposal should go up in the TIP repository soon. (**Sunny:** OK.)

    Would there be a single vote on those two changes or two separate votes?

- **Sunny**

    That can be decided after further discussion with the community.

- **Patrick**

    Would you recommend one vote or two in the initial proposal? It might need to go up as early as next week, so it would be good to discuss that first and have a tentative plan.

- **Sunny**

    OK. It would help to look at past proposals to see whether a single vote or separate votes would make more sense here.

- **Murphy**

    I just checked, and all four TIPs for v4.8.3 have been merged. The issues for [#935](https://github.com/tronprotocol/tips/issues/935) and [#937](https://github.com/tronprotocol/tips/issues/937) still appear to be open and marked `Draft`, though. I'd suggest reminding the contributors to update the status on both issues to `Final` as well and close them soon.

- **Sunny**

    OK, thanks.

- **Patrick**

    One more question. Now that v4.8.3 is out, is this a good time to start discussing the next release? Could the next call cover plans for v4.8.4 alongside the v4.8.3 update? For example, could post-quantum support be a major part of v4.8.4?

- **Brown**

    Post-quantum support is still in development, and the design isn't quite mature yet. It's too early to say whether it'll go into the next release or the one after that.

- **Patrick**

    That's fine. The target release for post-quantum support is still open for discussion. I'd suggest people start by proposing the changes they'd like to see in v4.8.4. The community could discuss those and put together a preliminary plan, then adjust it at the next call as needed.

- **Brown**

    Sounds good. A bit more discussion should help clarify the main focus of the next release.

- **Sunny**

    Agreed. It makes sense to start that discussion now and report back at the next call. The post-quantum design is still under evaluation.

- **Murphy**

    Just to add to that, planning for v4.8.4 can proceed at the normal pace. The next call could start with two issues under consideration for v4.8.4. Other topics can go on the agenda as they come up.

- **Sunny**

    Sure. It makes sense to start with the items where there's more certainty.

- **Murphy**

    Thanks for the update, Sunny. Any questions about development or the release plans for v4.8.3 and v4.8.4? If not, Steven, could you walk us through what's new in `wallet-cli`? I understand 5.0.0 is a major release.

<span id="en-topic2"></span>
**wallet-cli v5.0.0 Release**

- **Steven**

    **Moving to a Plugin Architecture**

    That's right. 5.0.0 is a major release. The main reason for the jump from v4 to v5 is the change in architecture.

    The CLI started out as a simple command-line tool with support for TRON. Ethereum support came later, and the tool gradually evolved. By v4, the EVM and TRON interfaces had an agent-first design. The CLI also integrated several DeFi protocols so agents could interact with the blockchain and use applications across the TRON ecosystem through CLI commands.

    The big change in 5.0.0 is the [move to plugins](https://github.com/tronprotocol/wallet-cli/pull/1065). The codebase kept growing as more DeFi protocols were integrated and modules like B.AI's `recharge`, x402, ERC-8004, and GasFree were added to `wallet-cli`. Those modules have now been split out of the core so each can evolve independently as a plugin.

    Like VS Code, `wallet-cli` acts as the host and calls these modules as plugins. The plugin SDK defines the interfaces, and each module implements them. Plugins can use the signing functionality built into `wallet-cli`. The interface returns only the signing result and never passes the private key to the plugin.

    Say you want to swap tokens on SunSwap. That requires sending a transaction to SunSwap. Once the plugin has built the transaction, it asks `wallet-cli` to sign it through the plugin SDK. That keeps the plugin independent of the signing implementation in the core.

    Here's how 4.16.0 compares with 5.0.0. Before the refactor, the core handled blockchain interactions and had six protocols built in for DeFi and other features. Each plugin can now have its own development and release cycle and manage its own dependencies. Say a plugin supports version 1.0.0 of the plugin SDK. If `wallet-cli` gets an update, the plugin doesn't need one as long as the SDK version stays within the compatibility range the plugin declares. It works the other way around, too. A protocol update doesn't require a new release of `wallet-cli`.

    Users can manage their own extensions and install only the plugins they need. The CLI had grown quite a bit, and moving those modules out of the core has also made startup much faster.

    Each CLI command runs in its own process, from startup to exit. Previously, the process had to load all the protocols at startup, run the command, print the result, and exit. In this test, startup took over 500 milliseconds before the refactor. Now that the protocols load dynamically, common commands like looking up a block or sending a transaction start much faster.

    Signing and encryption are also exposed through interfaces. The `wallet-cli` core manages private keys and mnemonic phrases and handles signing, block queries, and network configuration. Plugins access these features through a limited set of interfaces. For example, a plugin can request a signature from `wallet-cli` by calling `signing.sign`. That keeps the implementation separate from the plugin.

    **Command Groups and Plugin Management**

    Take a look at the output of `wallet-cli --help`. GasFree, SunSwap, and SunPump used to be listed under Management Commands. Now that they've moved out, that section mostly lists commands for interacting with the blockchain. For example, there are commands for proposals and an `exchange` group for the old Bancor trading pairs, which are due to be phased out. There are also `stake`, `vote`, and `reward`, along with `chain`, `message`, `typed-data`, and `block`.

    Once a plugin is installed, its commands appear in a separate `Plugin Commands` section in `--help`. New protocols and features can also be added as standalone plugins. The biggest change here is the addition of plugin management.

    Plugin management draws on the plugin architectures of VS Code and Obsidian. It's fairly simple to use. The main command is `plugin install`, which takes the full package name from the npm registry. There's also `plugin list`, `update`, and `uninstall`.

    Running `plugin list` shows the installed plugins. Say I've installed SunSwap and SunPump. The list shows the `version`, `state`, and `source` for each one. Any new plugins I install will show up here too.

    Next are `uninstall` and `update`. Updates follow the tag used at installation. If you installed a plugin with `latest`, for example, it updates to the version that tag points to. You can also install a specific version. In that case, `plugin update` keeps the plugin at that version.

    The main file for managing plugins is `active.json`. During installation, `wallet-cli` verifies the integrity of the downloaded package by computing its SHA-512 hash and comparing it with the `integrity` value from the npm registry.

    An agent might run `install`, `uninstall`, and `update` in separate processes at the same time. To avoid conflicting writes, `wallet-cli` uses a temporary lock file, `plugins.lock`, so each operation waits its turn to write the version information. The design draws on `brew install` and the way VS Code manages extension versions and loads manifests.

    A plugin declares its manifest in `package.json`. Its local installation record is in `active.json`. By default, plugins live under `~/.wallet-cli/plugins/`. SunPump and SunSwap each have their own directory containing `active.json` and a `versions` directory. When you switch versions, the old version stays on disk and `active.json` points to the new one. That's another idea from `brew install`.

    The `active.json` file records the active plugin version and the range of SDK versions it supports. The `groups` field lists the command groups the plugin provides. Take the `sunswap` group, for instance. The `summary` field gives a one-line description, `description` goes into more detail, and `families` lists the supported chain families. There are currently two families, TRON and EVM. This command group supports only TRON.

    The `integrity` field holds the checksum for the plugin package, `entrySha256` is the locally computed hash of the entry file, and `installedAt` is the local installation timestamp. All of this goes into `active.json` to track the state of each plugin.

    **How Plugins Access Core Features**

    Coming back to the [plugin SDK](https://github.com/tronprotocol/wallet-cli/blob/wallet-cli-5.0.0/ts/plugin-sdk/README.md), just as VS Code extensions can use features built into VS Code, `wallet-cli` makes some of its core features available to plugins. For example, `signing` handles signing requests, `tronCalls` handles TRON contract calls, and `contracts` supports contract reads and writes on TRON and EVM chains. Plugins can use `gateways` to query balances. These interfaces cover the ways `wallet-cli` interacts with the blockchain.

    The SDK also provides `broadcastGuard`. If a plugin submits a transaction to its own service, for instance, it first needs to check whether broadcasting is allowed. For transactions sent through the core, `wallet-cli` handles the entire process, from submitting the transaction to waiting for confirmation.

    For example, SunSwap and SunPump may need to monitor a transaction on-chain to see whether it succeeded or expired. Those checks are part of the transaction lifecycle. It's a bit like a database transaction, with checks before and after execution and a way to verify the resulting state.

    That way, `wallet-cli` can interpret and check transaction results from any plugin. Plugins can also use the core's broadcast functionality.

    **Registering and Running Commands**

    Take SunSwap's `index.ts` as an example. It defines `register(host)`. When `wallet-cli` loads the plugin, it calls the plugin's `register` function. Plugin developers are free to choose their own internal architecture and implementation. To build a plugin for `wallet-cli`, you first identify the services you need on `host`, then register the commands. Say the plugin has commands to add liquidity, remove liquidity, collect fees, swap tokens, and list positions. It registers each of them through `host.command`. Those commands are available once you install the plugin.

    The interface for registering commands is `ChainCommand`. It defines several properties. For example, the `path` in `price.ts` corresponds to `sunswap price`.

    The `run` function executes the command's business logic. There's also a `formatText` function because `wallet-cli` supports both text and JSON output. The core wraps the result of `run` in JSON, so the plugin doesn't need to do any extra formatting for JSON output. Text output is for people, while an agent might use the JSON. To keep the text readable, a plugin can use `formatText` to define the output format for each command.

    The design draws mainly on VS Code and Obsidian. That includes how plugins are packaged, how developers get an SDK to build extensions, how plugins register, and when they load. Running a plugin command generally loads only the plugin that provides it.

    As in Obsidian, plugins run in the same process as the `wallet-cli` core. There's no sandbox.

    Take `wallet-cli sunswap price TRX`. First, the CLI checks the manifest to see which plugin provides `sunswap` and loads that module. It then calls `register` to register the commands and executes `run`. This price query doesn't require a signature. For commands that do, the plugin requests a signature from `wallet-cli` during `run`. Finally, `wallet-cli` prints the result. That's the full lifecycle. The architecture is fairly straightforward.

    **Security and Performance**

    As I mentioned, the plugin SDK provides access to core functions only through wrapper interfaces. For signing, a plugin asks `wallet-cli` for a signature through the signing interface. That interface never hands the private key to the plugin. That's the [trust model](https://github.com/tronprotocol/wallet-cli/blob/develop/ts/docs/guide/plugins.md#before-you-install-trust) for `wallet-cli`. At installation time, `wallet-cli` verifies the integrity of the package using SHA-512.

    If a plugin fails to load or register, only that plugin is marked as `broken`. The others still work because they're independent.

    Plugins return raw data. The plugin API specifies that `wallet-cli` handles terminal output. Plugins don't write directly to `stdout` or `stderr`. Before printing the data, `wallet-cli` formats it and handles line breaks and control characters that could pose a security risk.

    The current design has some limitations. For example, developers can publish their own extensions on the VS Code Marketplace for others to download. There's no equivalent marketplace for `wallet-cli` yet. The first goal of the refactor was to separate the modules, simplify the code, and speed up the CLI by loading plugins only when needed.

    If there's demand, a future discussion could cover how to open up plugin development to more external developers and whether their plugins could be added to the allowlist.

    On performance, I mentioned reducing startup time for `wallet-cli` and load times for plugins. There's also the cost of loading dependencies. Each plugin can depend on quite a few external modules and SDKs. When `wallet-cli` starts up, it doesn't load all those dependencies at once. Generally, the plugin and its dependencies load only when the plugin is needed. That shortens startup time. That's it from me.

- **Patrick**

    That was a detailed walkthrough of the architecture changes. Where on GitHub can a developer like me find more information about them?

- **Steven**

    There's a [plugin guide](https://github.com/tronprotocol/wallet-cli/blob/develop/ts/docs/guide/plugins.md) that explains how to use plugins in detail. It's written primarily for users. The focus of this release was to separate the modules from the core, and the existing plugins were all written by `wallet-cli` developers. So the guide covers which plugins to download and how to install them. It doesn't go into as much detail about the architecture as I did today.

- **Patrick**

    OK, one more question. As a community developer, where can I see what's planned for `wallet-cli`? For example, could the features planned for a release be tracked in a GitHub issue, the way they are for java-tron? That would let people see the plans before development starts.

- **Steven**

    Unlike java-tron, `wallet-cli` doesn't currently track the full scope of each release in an issue, but that's a good suggestion. Post-quantum support is one of the next planned changes, so it could be a good opportunity to try discussing the design in an issue first. The community is already discussing the [post-quantum design](https://github.com/tronprotocol/wallet-cli/issues/1070), and `wallet-cli` developers are taking part. The discussion may continue in that issue. Going forward, the aim is to open issues for new requirements and features where possible so people can follow progress.

- **Patrick**

    Right. Since it's an open-source project, I'd suggest taking a look at how java-tron does this. Also, the java-tron documentation on GitHub includes a section on `wallet-cli`. Has there been any thought about making that a separate set of docs?

- **Steven**

    There are no plans for that yet. `wallet-cli` has its own documentation, and after each release the maintainers are also asked to update the relevant parts of the java-tron docs. Whether to move that material out is open for discussion.

- **Patrick**

    `wallet-cli` has quite a few features now, and it's been through several releases. I think it would be worth discussing how to make release planning more transparent and make it easier for community developers to get involved. (**Steven:** Sounds good.)

- **Murphy**

    I have a question. Does anything change for existing CLI users? Do they have to upgrade? Have any commands changed? Some SRs may still use `wallet-cli` to vote after upgrading to v4.8.3. Is there anything in particular they should watch out for?

- **Steven**

    This came up during planning a while back. There are two versions of `wallet-cli`, Java and TypeScript. Very little needed to change in the Java version. The TypeScript version still has an edge case involving voting. A patch is planned to fix it.

- **Murphy**

    So anyone already using the Java version can keep using it, right?

- **Steven**

    Right. There's no impact on existing Java users. There will also be follow-up on the edge cases identified so far.

- **Murphy**

    Thanks, Steven. Any other questions? If not, Gary, could you walk us through the main changes in TronWalletAdapter v1.3.5?

<span id="en-topic3"></span>
**TronWalletAdapter v1.3.5 Release**

- **Gary**

    I'll go over the [main changes](https://github.com/tronweb3/tronwallet-adapter/pull/242) in TronWalletAdapter 1.3.5. There are no major changes in functionality or significant breaking changes. Most of the fixes address unusual edge cases flagged by AI-assisted scans. These features worked as expected in testing. The scans also considered hypothetical scenarios. The fixes are mainly about improving stability and security.

    The first set of fixes covers stability and signing on Ledger hardware wallets. A Ledger device connected to a computer can handle only one request at a time, which can cause problems with concurrent requests. Another case is when the user switches accounts while a signing request is in progress. Both issues have been addressed. The adapter also handles unexpected disconnects, for example if I unplug the device while signing.

    The second set of fixes concerns front-end frameworks. Some of these frameworks use server-side rendering. This update makes adapters safer to use in that environment and helps prevent runtime errors and rendering problems.

    The third set of changes is mainly for the MetaMask-TRON adapter. Community developers also used AI-assisted scans to identify these issues. They involve more complex interactions. For example, I might start connecting a wallet and then try to disconnect before the connection is complete. The AI simulated a range of scenarios, and some of the more serious issues it identified have been fixed. When several requests come in at once, the adapter queues them using promises and processes them one at a time.

    Bitget, FoxWallet, and imToken could sometimes report inconsistent state. For example, the wallet might say it's connected without providing the correct wallet address. With the additional checks in this release, the adapter only enters the connected state once it has a valid address.

    The adapter repository also undergoes regular dependency security scans. Any dependencies flagged as high risk are upgraded.

    [Version 1.3.5](https://github.com/tronweb3/tronwallet-adapter/releases/tag/v1.3.5) updates 13 packages. Most of the changes improve compatibility, with no major breaking changes. That covers the main points of 1.3.5. Any questions?

- **Murphy**

    So this release is mostly security fixes, right? There haven't been any major changes to functionality. I remember a recent discussion about the wallet Provider API specification. That hasn't changed in this release either, has it?

- **Gary**

    Right. That specification is mainly for wallet developers. It has little direct bearing on the adapters.

- **Patrick**

    I remember a compatibility issue that came up earlier. If you follow a deep link from an external browser into a wallet app and the wallet doesn't inject a TRON provider into the page, the DApp can't connect to the wallet. Does Wallet Adapter have any procedures or guidelines that wallet developers could refer to? If so, it would be useful to share those with them.

- **Gary**

    There's a process for reporting problems now. If you run into an issue with a wallet, you can [open an issue on GitHub](https://github.com/tronweb3/tronwallet-adapter/issues). The corresponding adapter can also be temporarily disabled through remote configuration. If the problem is in the wallet itself, it needs to be raised with the wallet developers so they can fix it.

    If the problem is on the wallet side and the adapter code isn't involved, it's hard to fix it in the adapter.

- **Patrick**

    I was wondering whether Wallet Adapter has any guidelines or a process for handling this. For instance, when an issue comes up with a wallet, is there a process for contacting its developers and explaining which requirements they need to meet? If the same problem recurs, could the adapter be removed?

    I'd like to draw wallet developers' attention to this issue. Could they include the adapter checklist in their release process? That could help reduce regressions with each release.

- **Gary**

    There is a process for that. There are already guidelines for when to mark a wallet adapter as `deprecated`. If an issue with a wallet goes unresolved for a certain period, [removing the adapter](https://github.com/tronweb3/tronwallet-adapter/blob/v1.3.5/packages/deprecated/README.md) is an option. Wallet developers may not have had a detailed explanation of these guidelines yet. They could be shared through existing partner channels.

- **Murphy**

    Thanks, Gary. If there are no other questions, David, could you tell us about the two new Solidity compiler releases?

<span id="en-topic4"></span>
**Solidity Compiler v0.8.33 and v0.8.34 Releases**

- **David**

    The first of the two compiler releases is [0.8.33](https://github.com/tronprotocol/solidity/releases/tag/tv_0.8.33). Compared with TRON Solidity 0.8.31, it incorporates the upstream changes from Ethereum Solidity 0.8.32 and 0.8.33. The main fixes address internal compiler errors when accessing getters for constants and when emitting events through module member access. The compiler now also treats error and event selectors as compile-time constants, along with calls to `string.concat` and `bytes.concat` when all arguments are constant.

    There are [two TRON-specific fixes](https://github.com/tronprotocol/solidity/pull/158). First, the legacy pipeline now correctly cleans and converts narrow token IDs before `transferToken` validates them. Second, both compiler pipelines now decode user-defined value types based on `address` the same way. They still accept 21-byte TRON addresses as input and keep only the low 160 bits after decoding.

    You may have noticed that the TRON compiler skipped 0.8.32. That upstream release introduced a [bug involving getters for constants](https://www.soliditylang.org/blog/2025/12/18/solidity-0.8.32-0.8.33-release-announcement/) that prevented some valid code from compiling. The upstream developers quickly released 0.8.33 to fix it. That's why the TRON compiler went straight to 0.8.33 without a 0.8.32 release.

    Next is the recent [0.8.34 release](https://github.com/tronprotocol/solidity/releases/tag/tv_0.8.34). It incorporates the simpler default Yul optimization sequence from upstream, along with several TRON-specific fixes.

    This release includes four security fixes for TRON address cleanup and ABI decoding across the legacy and via-IR pipelines. The first fix covers Solidity's `block.coinbase`. The second covers the addresses returned by `CREATE` and `CREATE2` after successful contract creation, as well as the address returned by `ecrecover`. In both pipelines, the generated code strips the network prefix from the 21-byte address returned by the TVM at runtime. That leaves the 20-byte address.

    The other two fixes concern ABI decoding. When reading an address from an array element or struct field in `calldata`, the generated code now validates the input and keeps only the low 160 bits. This prevents the network prefix from being written to storage. The last fix is specific to the legacy pipeline with ABI coder v2. Copying certain arrays from `calldata` to memory could skip validation and cleanup. That's been fixed. I'd recommend upgrading the compiler as needed.

    Those are the main changes in the two recent compiler releases.

- **Murphy**

    OK, any questions about either release?

- **Brown**

    Both Solidity compiler releases are labeled for java-tron 4.8.2.4. Does upgrading to 4.8.3 also require a compiler update?

- **David**

    No. These are both routine releases. There's no corresponding compiler update for 4.8.3. (**Brown:** Got it.)

- **Murphy**

    OK. If there are no other questions, David, could you take us through TRC-950 next?

<span id="en-topic5"></span>
**TRC-950: TRON Chain ID Definition**

- **David**

    Sure. [TRC-950](https://github.com/tronprotocol/tips/issues/950) defines the TRON Chain ID. Why does it need a separate TRC? Earlier specifications such as [TIP-174](https://github.com/tronprotocol/tips/blob/master/tip-174.md) and [TIP-474](https://github.com/tronprotocol/tips/blob/master/tip-474.md) focused on the behavior of the `CHAINID` opcode. The ecosystem has lacked a standalone specification for network identifiers.

    TRC-950 spells out how to derive the Chain ID. Take the last four bytes of the genesis block ID and interpret them as an unsigned big-endian integer. That's the Chain ID for that network. The key point is to list the standard Chain IDs for Mainnet, Shasta, and Nile consistently in decimal so wallets, SDKs, and documentation all use the same values.

    Most of the community feedback has been incorporated into the text of the TRC. Please take a look. If there are no further objections, the next step is to merge it into the repository and update its status.

    The Chain ID for Mainnet is `728126428`. On the testnets, Shasta's Chain ID is `2494104990` and Nile's is `3448148188`. These match the values in TIP-474. The point here is to present and use them consistently in decimal.

- **Patrick**

    If there are no other issues, could the status change to `Final` at the next call?

- **David**

    The TRC should be merged after this call and then enter [`Last Call`](https://github.com/tronprotocol/tips/blob/master/README.md). There's still time to raise questions and discuss them during that period. The next call will be a chance to review any questions or comments that come up. If `Last Call` has ended by then and there have been no substantive changes, the TRC should be ready to move to `Final`.

- **Patrick**

    This change may also affect the documentation. Before the next call, could you check which documents need updating?

- **David**

    Sure, I'll take a look.

- **Sunny**

    A quick question. This Chain ID looks different from the ID in the java-tron configuration. How are the two related?

- **David**

    Which ID in java-tron do you mean? The one in the config file? That ID should be unrelated to the Chain ID. The Chain ID depends only on the genesis block ID.

- **Sunny**

    Oh, the genesis block ID.

- **Brown**

    Could the table in the document also show the hexadecimal values for easy comparison? The number returned by the JSON-RPC method [`eth_chainId`](https://developers.tron.network/reference/eth_chainid) should match the value in the TVM.

- **David**

    Do you mean adding a column for the hexadecimal values? I'd suggest keeping the table as it is. The point of this TRC is to list the Chain IDs consistently in decimal. TIP-474 already spells out the hexadecimal values.

- **Patrick**

    So TRC-950 lists the Chain IDs in decimal, and developers can convert them to whatever format they need. Is that right?

- **Brown**

    Under the JSON-RPC specification, `eth_chainId` should return a hexadecimal string.

- **David**

    This TRC defines the Chain ID. The JSON-RPC specification determines how the API returns that value.

- **Murphy**

    OK, any other questions? If not, on to the last topic. There's a proposal under discussion to restrict ECDSA address recovery in the TVM for accounts that have migrated to post-quantum signatures. David, could you walk us through it?

<span id="en-topic6"></span>
**[Discussion] Restricting ECDSA Recovery in the TVM After Migration to Post-Quantum Signatures (ECRecover / BatchValidateSign)**

- **David**

    Sure. This discussion is still at an early stage. Design and implementation work on post-quantum support is underway in java-tron. Several proposals already cover transaction signatures, block signing by validators, and related changes.

    Many DeFi contracts, including some multisig contracts, call the TVM's `ECRecover` precompile at `0x01`. Other uses of ECDSA, such as `permit`, Permit2, and some off-chain signatures based on [TIP-712](https://github.com/tronprotocol/tips/blob/master/tip-712.md), may also rely on this precompile to verify signatures by recovering the signer's address.

    Here's the concern in a post-quantum setting. If an attacker could derive your private key from a public key exposed on-chain, they could forge off-chain signatures. For example, if the necessary approvals were already in place, they could move assets through Permit2. That's why I think the migration would be incomplete without corresponding restrictions on the `ECRecover` precompile.

    Take the [TIP-899](https://github.com/tronprotocol/tips/issues/899) design discussed earlier. Once an account migrates to post-quantum signatures, its old ECDSA permissions can be removed at the protocol level. Contracts can still call `ECRecover` to recover a signer's address or TRON's `BatchValidateSign` to verify signatures in batches. Neither precompile checks account permissions. So even after an account migrates, applications that use these two precompiles may still accept signatures made with the old key.

    This discussion draws mainly on Ethereum's [EIP-8151](https://eips.ethereum.org/EIPS/eip-8151). Three options are on the table, and the discussion so far favors starting with [Option A](https://github.com/tronprotocol/tips/issues/958#issuecomment-7941133606). Under Option A, an account can opt in by setting a flag. After recovering an address from a signature, the precompile checks [the flag on the recovered signer's account](https://github.com/tronprotocol/tips/issues/958#issuecomment-7941134782) to decide whether to allow recovery. This could limit the impact on existing multisig arrangements and on-chain voting.

    That's the background and the proposed approach. One focus of the next discussion could be how this would work with [another draft TIP](https://github.com/Federico2014/tips/issues/4) that Federico posted a few days ago. That draft proposes using network governance to disable ECDSA for block signatures, transaction signatures, and specific TVM precompiles. There are also [compatibility questions for contract-based multisig](https://github.com/tronprotocol/tips/issues/958#issuecomment-7977853187). If you're interested, you can read [the original issue and discussion](https://github.com/tronprotocol/tips/issues/958) on GitHub. All of this is still at an early stage.

- **Murphy**

    Thanks, David. Could you keep following this topic? For example, if there's progress in the discussion, could you give an update at the next call or a later one?

- **David**

    Sure. I'll see how the discussion develops and when it makes sense to revisit it on a call.

- **Murphy**

    OK. Feel free to continue the discussion on GitHub. If there are no other questions, that's it for today. Thanks for joining this Core Devs Community Call. See you next time!

### Attendance

* 0xbigapple
* Patrick
* Brown
* Cathy
* Federico
* Hermit
* Jeremy
* Mia
* Gary
* Sunny
* Steven
* Gordon
* Leem
* Sam
* Vivian
* David
* Murphy
* Erica
