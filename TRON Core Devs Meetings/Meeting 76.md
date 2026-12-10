# Core Devs Community Call 76

> [Machine-generated transcript (Chinese)](https://hackmd.io/-R4V_9C9TWerYtbTgim5Og)

### Meeting Date/Time: December 9th, 2026, 7:00-8:00 UTC

### Meeting Duration: 60 Mins

### [GitHub Agenda Page](https://github.com/tronprotocol/pm/issues/251)

### Agenda

- v4.8.3 Upgrade Progress [[Issue](https://github.com/tronprotocol/java-tron/issues/6957)] [[↓](#topic1)]
- TronBox v4.13.0 Release [[Release](https://github.com/tronprotocol/tronbox/releases/tag/v4.13.0)] [[↓](#topic2)]
- tviem v1.0.0-rc.0 Release [[Docs](https://walletadapter.org/tviem/)] [[↓](#topic3)]
- leanSPHINCS Post-Quantum Signature Scheme [[↓](#topic4)]

### Detail

- **Murphy**

    Welcome to the 76th TRON Core Devs Community Call. We have four topics today. Sunny, could you start us off with an update on v4.8.3?

<span id="topic1"></span>
**v4.8.3 Upgrade Progress**

- **Sunny**

    Testing for v4.8.3 is still underway on Nile. If all goes well, the phased rollout on Mainnet should start in the next few days. The release is still expected later this month, around December 21.

- **Murphy**

    OK, so testing is nearly complete and the scope is settled. How many proposals will be needed to enable the changes in v4.8.3?

- **Sunny**

    There are four. One would [phase out Bancor trading](https://github.com/tronprotocol/tips/issues/937), and another would [tighten ECDSA signature validation](https://github.com/tronprotocol/tips/issues/935). The other two concern the TVM. One would [improve how voting power is managed](https://github.com/tronprotocol/tips/issues/944), and the other would [improve resource handling](https://github.com/tronprotocol/tips/issues/945).

- **Murphy**

    Is there a tentative timeline for submitting those proposals?

- **Sunny**

    The timing still needs to be discussed with the community.

- **Murphy**

    Got it. Any other questions about development or the release schedule for v4.8.3? If not, thanks for the update, Sunny.

    Jimmy, could you walk us through what's new in TronBox v4.13.0?

<span id="topic2"></span>
**TronBox v4.13.0 Release**

- **Jimmy**

    TronBox v4.13.0 came out a few days ago. It brings the TVMJS local development node into TronBox. TVMJS implements the TRON Virtual Machine in TypeScript. Running `npx tronbox node` starts an in-memory development node through `@tvmjs/client`. By default, it serves the TRON HTTP API at `http://127.0.0.1:9090`. On startup, it lists the available test accounts. In this run there were 10, each funded with 10,000 test TRX and ready to deploy and call contracts.

    If you use the TronBox Runtime Environment (TRE) to deploy and test contracts locally, you can now use this node for the same workflow. It produces blocks locally and supports the two java-tron contract endpoints these tests use. You can see the `POST /wallet/triggersmartcontract` and `POST /wallet/triggerconstantcontract` requests in the node logs. The logs also show transaction broadcasts and block production, including the height of each new block and the number of transactions in it.

    Once the node is running, you can run `npx tronbox test` from the project directory. TronBox compiles the contracts, deploys them to the `development` network, and runs the tests. In this run, the first test account deployed MetaCoin. The tests included calling a contract function that uses a linked library and sending tokens to another address. The last test waits 10 seconds and checks whether the contract owner can withdraw TRX after the unlock time. All six tests passed in about 10 seconds.

    The other change is that `unbox` is no longer supported. Keeping all the templates compatible took work, and downloading a remote template could pull in a problematic package. Running `npx tronbox unbox` now returns ``ERROR: The `unbox` command is no longer supported.`` For a built-in template, run `tronbox init` to initialize the project. For a remote Box, clone its repository and follow its setup instructions. Any questions?

- **Murphy**

    Thanks, Jimmy. If there are no more questions, feel free to try the new version. Star, could you take us through the changes in tviem v1.0.0-rc.0?

<span id="topic3"></span>
**tviem v1.0.0-rc.0 Release**

- **Star**

    Today I'll cover tviem v1.0.0-rc.0, the release candidate for v1.0.0. The [changelog for this release](https://github.com/tronweb3/tviem/blob/v1.0.0-rc.0/CHANGELOG.md) lists the changes since v1.0.0-beta.1. The main changes are to accounts and signing, client methods (actions), and transactions and receipts. Error handling, the ABI helpers, and the utilities have also changed. There are a few other updates to clients, transports, types, and exports.

    The account module has changed to make integration easier for wallets like TronLink. Previously, you could pass a private key string directly to `account`. To use a local private key now, first turn it into an account object with `privateKeyToAccount`. You can also pass a Base58Check address string directly to `account`. The same distinction applies to `toAccount`. It used to accept a private key as a string. A string now represents an address.

    Take `multiSign` as an example. If you only need a private key for one signing operation, you can pass it through the separate `privateKey` parameter and sign without first creating an account object. Going back to `toAccount`, passing an address string gives you an account with just the address and no private key. You can use it for contract reads and other API calls that don't require signing.

    Account signing methods used to return synchronously. They now support asynchronous returns as well, so you can use `await` to wait for a signature. The return values of `signMessage` and `signTypedData` now follow viem's convention. Previously, they returned an object. Now they return the 65-byte signature as a `0x`-prefixed hex string. If you need `r`, `s`, `v`, or `yParity`, you can extract them with `parseSignature`.

    For read-only methods like `readContract`, `triggerConstantContract`, and `estimateEnergy`, a string passed as the caller's `account` must now be a Base58Check address. When `broadcastTransaction` broadcasts a transaction, it sends the node only the fields it needs. A few parameters have also changed in the methods that build transactions or trigger contracts. DApps that follow the documented interfaces are unlikely to run into these edge cases.

    There's also `waitForTransactionReceipt`, which waits for a transaction to be solidified by default. It polls the node, and the state of the chain can change while it waits. During code review, we found cases where the wait for a receipt could go on indefinitely. Handling those cases in the SDK makes integration easier for DApps. For example, the transaction might never make it into a block, or the block it first appeared in might change. The method now polls for the receipt until it arrives or the wait times out. If you ask for multiple confirmations, it counts confirmations from the block height in the first receipt it sees, using the height of the chain tip on subsequent polls.

    A few internal SDK parameters have changed. This has little impact on developers calling the API directly. Some error objects also have different fields or values. These errors usually surface during development, when you can inspect the object that was thrown.

    The main ABI change is in `getAbiItem`. When an ABI has several overloads with the same name, the arguments determine which one matches. Sometimes two or more match. One idea we discussed was to try encoding the arguments to see which overload accepts them. I thought that was straightforward, and you generally only have to do it once, so the performance cost would be small. For example, a value can match both `bytes` and a fixed-length `bytesN`. In this release, `getAbiItem` first filters the overloads by argument type. If two match and have different function selectors, it throws an ambiguity error. The arguments are encoded only after a function has been selected.

    Two utility functions worth noting are `parseTrx` and `formatTrx`. Both have dropped the `unit` parameter. Pass a value in TRX to `parseTrx` and a value in SUN to `formatTrx`. Cross-chain compatibility was the main reason for including `unit` in the first place.

    The `cacheTime` option for creating a client has been removed, and the package no longer exports `normalizeTronError` from its root. Some exported types have changed as well. One addition is `JsonRpcAccount`, an account with an address and no private key. That's useful when initializing a wallet, for example.

    `parseSignature` is the helper I mentioned earlier. Message signing now returns a 65-byte signature as a hex string, following viem's format. Code that used to work with a signature object can use `parseSignature` to access the individual fields. There's also `parseEventLogs`, which uses an ABI to parse transaction logs. The other type changes and smaller adjustments should have little impact.

    This release also fixes a few edge cases. That's all from me. Any questions?

- **Murphy**

    Which developers are trying out tviem at the moment?

- **Star**

    Mostly DApp developers. They're trying it out and adapting their integrations. We'll use their feedback to make adjustments before the v1.0.0 release.

- **Murphy**

    What advantages does tviem offer developers integrating it into an app?

- **Star**

    For developers who've used viem, tviem should be easy to pick up because it follows the same API design. From what I've seen, viem is a popular SDK in the Ethereum ecosystem. Many new projects use it to connect their frontends to the chain. Its design helps with code quality and long-term maintenance. That's why we wanted a TRON version of viem, and that's where the name tviem comes from. Developers moving over from Ethereum can keep using an interface they know.

    tviem also has fewer legacy constraints, which I think gives it some advantages in design and performance. tviem and TronWeb could coexist for a long time. New projects may lean toward tviem.

- **Murphy**

    Thanks, Star. For our last topic, Federico will walk us through another post-quantum signature scheme.

<span id="topic4"></span>
**leanSPHINCS Post-Quantum Signature Scheme**

- **Federico**

    Today I'd like to build on the earlier discussion of leanXMSS and look at leanSPHINCS, a stateless hash-based signature scheme under study in the Ethereum community.

    What does stateless mean here? ECDSA, which is in use today, is stateless too. The comparison that matters here is with leanXMSS. Each time you sign with leanXMSS, you have to record which leaf you used. With leanSPHINCS, the signer uses a secret seed and the message to generate the signature and doesn't have to remember which one-time key it used last. The verifier uses the message and signature to recover the forest public key, then works up through three layers of Merkle trees to compute a root and check it against the root in the public key. I'll come back to how that works.

    Why does stateless signing matter for a wallet? If the wallet assigns one-time keys in sequence, moving to another device means moving that state as well. If the two devices get out of sync, they may sign different messages at the same leaf position. That exposes more material from the one-time key and increases the risk of a forgery. Keeping the devices in sync also makes the wallet harder to use.

    There's a cost to dropping that state. A leanXMSS signature is about 2,400 bytes. A leanSPHINCS signature is a little over 7,700 bytes, roughly three times as large. In return, leanSPHINCS removes the need to persist the index that tracks one-time key use in leanXMSS.

    What if two signatures use the same position? In leanXMSS, the key at each leaf can sign only once. Reusing it compromises security. In leanSPHINCS, each bottom-layer leaf corresponds to a FORS forest. Two messages can select the same position within the scheme's per-key signing limit. The signature sizes for the parameter sets we're comparing are about 2,400 bytes for leanXMSS and 7,740 bytes for leanSPHINCS.

    The scheme has three layers of Merkle trees with FORS forests underneath. All three layers use WOTS+C, and each bottom-layer leaf corresponds to one FORS forest. WOTS+C is a one-time signature scheme. FORS is a few-time signature scheme. At the top there's one Merkle tree of height 10 with 1,024 leaves. Each leaf corresponds to a middle-layer tree of height 8 with 256 leaves. The bottom-layer trees also have height 8. Each of their leaves corresponds to a FORS forest of 24 small trees, each of height 10.

    ```text
    Top tree (height 10)
    └─ Selected leaf → middle tree (height 8)
       └─ Selected leaf → bottom tree (height 8)
          └─ Selected leaf → one FORS forest
             ├─ Tree 1  → select one leaf
             ├─ ...
             └─ Tree 24 → select one leaf
    ```

    The two main components are FORS and WOTS+C. Let's start with FORS, the forest of 24 Merkle trees. This is what lets the signer dispense with the leaf index. In leanXMSS each leaf can sign only once. With a FORS forest at that position, the signer can sign more than one message there, up to a limit. As long as it stays within the scheme's signing budget, it doesn't need to track which positions it has already used.

    How does that work? Take a forest of three small trees as an example. The message determines which leaf to select in each tree. Each leaf corresponds to a secret value that's part of the private key material. To sign the message, the signer reveals the selected values. If it selects `s1`, for example, it includes `s1` in the signature along with the corresponding Merkle authentication path.

    The idea behind FORS is that the message selects the leaves. With the actual parameters, there are 24 trees and the message selects one leaf in each. First, the message determines a leaf position in the bottom layer of the three-layer structure, which identifies a FORS forest. Then it selects a leaf in each tree in that forest. The signer reveals the corresponding secret values and authentication paths. Those 24 sets of values and paths take up over 4,000 bytes in the FORS signature alone. That's one reason the full signature is large.

    The other component, WOTS+C, uses hash chains. The FORS forests sit at the bottom. The three Merkle tree layers above them use WOTS+C one-time signatures, just as in leanXMSS.

    How do the hash chains give us a Merkle leaf? Take a simplified example with three chains, A, B, and C. Each starts with a secret value, A0, B0, or C0. Hashing three times along each chain gives us the endpoints A3, B3, and C3. Those three values are used to compute the corresponding Merkle leaf.

    To sign, you encode the message as a position on each hash chain. Suppose the positions are 1 on chain A, 2 on B, and 3 on C. The signature reveals the chain values A1, B2, and C3. This relies on the hash being one-way. From a known value it's easy to hash forward along the chain, but hard to work backward. There's one more constraint. In this three-chain example, the selected positions must add up to 6. For A1, B2, and C3, that's 1 + 2 + 3 = 6.

    ```text
    A0 → [A1] →  A2  →  A3
    B0 →  B1  → [B2] →  B3
    C0 →  C1  →  C2  → [C3]
    ```

    The positions for A2, B1, and C3 also meet that constraint because 2 + 1 + 3 also equals 6. Signing two different messages with the same one-time key can expose values at different positions on the chains. Someone could then piece together another valid combination. That's why each key should sign only one message.

    The actual parameters use 64 hash chains. The positions on each chain are 0, 1, 2, and 3, and the 64 selected positions must add up to 128. The WOTS+C signature at each layer is over 1,000 bytes. The full signature includes a FORS signature, three WOTS+C signatures, a randomizer, and the authentication paths for each layer. Together they account for the size of the full signature.

    Putting that together, signing starts by mapping the message to a bottom-layer leaf, which identifies the FORS forest. The signer selects one leaf in each of the 24 trees and provides its secret value and authentication path. That's the FORS signature. The bottom-layer WOTS+C key then signs the forest public key. Each of the two layers above it signs the root of the tree below. In total, that's one FORS signature and three WOTS+C signatures.

    Verification also works from the bottom up. The verifier first parses the public key and signature, then uses the message and the FORS signature to recover the forest public key. From that key and the bottom-layer WOTS+C signature, it computes the corresponding leaf and follows the authentication path to the bottom-layer root. That root is the input to the next layer, and the same process continues to the top. The final check is that the computed Merkle root matches the root in the public key.

    ```text
    FORS forest public key
      │ Bottom-layer WOTS+C signature and 8-level authentication path
      ↓
    Bottom-layer root
      │ Middle-layer WOTS+C signature and 8-level authentication path
      ↓
    Middle-layer root
      │ Top-layer WOTS+C signature and 10-level authentication path
      ↓
    Top-layer root → compare with the root in the long-term public key
    ```

    What if two messages select the same forest? They can still select different leaves in each of its trees. A leanXMSS leaf can only be used once. FORS allows limited reuse of a forest within the signing budget.

    Now for key sizes and performance. The private key is a 32-byte seed from which the three layers of Merkle trees and the FORS forests are derived. The public key is also 32 bytes, with 16 bytes for the top-layer root and 16 bytes of public parameters. With this parameter set, a signature is 7,740 bytes. In the benchmark, key generation took about 19.7 milliseconds, signing about 53 milliseconds, and verification about 195 microseconds.

    One reason this approach is interesting for Ethereum is that a zero-knowledge virtual machine can aggregate proofs of signature verification. Imagine taking all the transaction signatures in a block and generating one proof that they verify. A block verifier can then check the aggregate proof without having to store and verify every original signature for that step. In this benchmark, 530 leanSPHINCS signatures were aggregated into a single 373.6 KiB proof. Each original signature is 7,740 bytes, but the proof works out to just over 700 bytes per signature. That's a much smaller storage cost per signature.

    For a wallet, one advantage over leanXMSS is that devices don't have to stay in sync about which leaf to use next. There is also a difference from ECDSA as used today. leanSPHINCS has an explicit per-key signing budget. With these parameters it's 2³⁰ signatures, about 1.1 billion. Beyond that limit, the security guarantee may weaken. The main risk is that someone could produce other valid signatures without knowing the private key.

    This scheme is tailored to Ethereum, and the parameters are still open. My understanding is that the Ethereum community is considering changes. In the set I've been describing, the three Merkle tree heights add up to 26, giving 2²⁶ possible FORS forest positions at the bottom. Another set reduces the total height to 24, giving 2²⁴ forest positions. With that set, the signature size drops from 7,740 to 6,524 bytes and the signing budget per key drops from 2³⁰ to 2²⁴.

    That's about it from me. The post-quantum approach Ethereum is exploring uses leanXMSS at the consensus layer and leanSPHINCS for user transactions, with aggregate proofs to verify signatures in batches.

- **Murphy**

    Thanks, Federico. Any questions about the scheme?

- **Brown**

    Can signature aggregation run in parallel?

- **Federico**

    Aggregation is recursive. You can picture it as a Merkle tree, with one leaf for each transaction in a batch. First you generate proofs for the signature checks at the leaves. Then you combine two child proofs into a single proof at the next level. You keep combining pairs until you have one proof at the top. Two child proofs at the same level can be generated independently, so that work can be parallelized.

- **Brown**

    Was the recursive aggregation in that timing run in parallel or sequentially? If the timing was for a sequential run, parallel execution could speed it up. Did this benchmark already use parallelism?

- **Federico**

    The figures I showed were from an earlier benchmark. The updated results on the project's website seem to put it at around 0.7 seconds. I also ran it on my own machine today and got about 1 second. That's for a batch of 500 signatures.

    I haven't checked whether that benchmark used parallelism. For a small number of signatures, there isn't much need to parallelize aggregation. With a much larger batch, say 10,000 signatures or more, it would be worth looking at.

- **Brown**

    Is the peak memory figure here the peak during proof generation?

- **Federico**

    Yes, it's the peak memory used by the process generating the proof.

- **Brown**

    For that batch of signatures, does the figure cover just the aggregation process, or does it include other memory overhead as well? It seems quite high.

- **Federico**

    It's the memory needed to generate the proof. The process produces a lot of intermediate data.

- **Brown**

    Got it.

- **Murphy**

    I have a question. A recent news report suggested that advanced AI may have found security issues in some post-quantum schemes. Have those findings been confirmed? Would they affect the two schemes we discussed earlier? My understanding is that the two Ethereum is researching should be unaffected. Is that right? Today's discussion focused on Ethereum's approach. Are there plans to try other post-quantum signature schemes on TRON?

- **Federico**

    As for the two schemes we've been discussing, so far there's no conclusive evidence of a security issue in Falcon (FN-DSA) or ML-DSA. We've also been evaluating the schemes under discussion in the Ethereum community. The choice is still open.

- **Murphy**

    And the discussion continues on [TIP-899](https://github.com/tronprotocol/tips/issues/899), right?

- **Federico**

    Right.

- **Brown**

    One more point. Signatures this large put a lot of pressure on both the network and storage. Whichever post-quantum signature scheme is chosen, networking and storage will need changes as well. We may publish some articles on this. In the meantime, those changes are worth discussing alongside the choice of algorithm.

- **Federico**

    OK.

- **Murphy**

    Any other questions? If not, let's wrap up here. Thanks for joining, and see you next time!

### Attendance

* 0xbigapple
* Federico
* Hermit
* Jeremy
* Mia
* Sunny
* Steven
* Gordon
* Sam
* Star
* Jimmy
* Vivian
* Zeus
* Gary
* Tom
* Patrick
* Wayne
* Boson
* Murphy
* Erica
