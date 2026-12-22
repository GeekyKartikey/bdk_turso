<div align="center">

<h1>bdk_turso</h1>

<p>An experimental persistence backend for <code>bdk_wallet</code> that stores wallet state in Turso.</p>

<p>
<a href="https://crates.io/crates/bdk_turso"><img src="https://img.shields.io/crates/v/bdk_turso.svg" alt="Crate Info"></a>
<a href="https://docs.rs/bdk_turso"><img src="https://img.shields.io/badge/docs.rs-bdk_turso-green" alt="Wallet API Docs"></a>
<a href="https://github.com/emma31-dev/bdk_turso/actions?query=workflow:CI"><img src="https://github.com/emma31-dev/bdk_turso/workflows/CI/badge.svg" alt="CI Status"></a>
<a href="#license"><img src="https://img.shields.io/badge/license-MIT%2FApache--2.0-blue.svg" alt="MIT or Apache-2.0 Licensed"></a>
</p>

</div>

> This is the detailed crate reference, also published on crates.io and docs.rs. For a quick overview, see the [project README](https://github.com/emma31-dev/bdk_turso).

## Contents

- [What is bdk_turso?](#what-is-bdk_turso)
- [Project status](#project-status)
- [Why Turso?](#why-turso)
  - [Native async persistence](#native-async-persistence)
  - [SQLite compatibility](#sqlite-compatibility)
- [Installation](#installation)
- [Feature flags](#feature-flags)
- [Usage](#usage)
  - [Blocking persistence](#blocking-persistence)
- [Options and encryption](#options-and-encryption)
  - [Encryption](#encryption)
  - [Transaction behavior](#transaction-behavior)
  - [Busy timeout](#busy-timeout)
  - [Remote cache options](#remote-cache-options)
- [Remote Turso](#remote-turso)
- [PSBT persistence](#psbt-persistence)
- [Persistence conflict behavior](#persistence-conflict-behavior)
  - [Network immutability](#network-immutability)
- [Wiping stored data](#wiping-stored-data)
- [Benchmarks](#benchmarks)
- [Examples](#examples)
- [Minimum Supported Rust Version (MSRV)](#minimum-supported-rust-version-msrv)
- [Security](#security)
- [License](#license)
- [Contribution](#contribution)
- [Disclaimer and attribution](#disclaimer-and-attribution)

## What is bdk_turso?

`bdk_turso` is a standalone persistence backend for [`bdk_wallet`](https://docs.rs/bdk_wallet), storing wallet state in [Turso](https://turso.tech/), an in-process, SQLite-compatible database written in Rust. It implements the `AsyncWalletPersister` trait behind the `wallet` feature and `WalletPersister` trait behind `blocking`, without changes to `bdk_wallet` or `bdk_persist`.

`bdk_turso` is forked from [`bdk_sqlite`](https://docs.rs/bdk_sqlite), with its persistence implementation adapted for Turso's async-first API. Its persistence tests are adapted from the test suite in [`bdk_redb`](https://docs.rs/bdk_redb).

### Project status

`bdk_turso` is early-stage and experimental. Its API may change. It supports async and blocking wallet persistence, PSBT storage, remote sync, wiping stored data (`wipe`) and migration between stores (`migrate_to`). `bdk_turso` was built in response to a request for Turso support in bdk_wallet.

### Why Turso?

#### Native async persistence

Turso's async-first design allows `bdk_turso` to implement `AsyncWalletPersister` natively rather than wrapping blocking database operations in `spawn_blocking`. Turso is designed to support concurrent write scaling. By default, connections wait up to five seconds for a contended write lock. Use [`Options::with_busy_timeout`](#busy-timeout) to change the timeout. Reproducible comparisons with `bdk_sqlite` and `bdk_redb` are published in [BENCHMARK.md](https://github.com/emma31-dev/bdk_turso/blob/main/BENCHMARK.md); results are workload- and machine-dependent and do not imply that one backend is best for every use case.

#### SQLite compatibility

`bdk_turso` stays within Turso's SQLite-compatible feature subset and avoids Turso-only extensions. Unencrypted database files can be read by `bdk_sqlite`; Turso-encrypted files require Turso to open. Do not call `bdk_sqlite::Store::migrate()` on a `bdk_turso` database: it has no SQLx migration history, so `bdk_sqlite` runs migrations containing `DROP TABLE IF EXISTS` statements and erases the existing wallet state.

## Installation

`bdk_turso` requires Rust 1.88.0 or newer and an async runtime; the examples and persistence calls use `tokio`. The `turso` dependency is compiled from source as a pure-Rust crate, so no separate database server is needed.

Add the crate with the features you need:

```sh
cargo add bdk_turso                 # wallet persistence, the default feature
cargo add bdk_turso --features psbt # plus PSBT storage
cargo add bdk_turso --features remote
```

Or declare it directly in `Cargo.toml`:

```toml
[dependencies]
bdk_turso = { version = "0.3", features = ["wallet", "psbt"] }
```

Open a store and call `Store::migrate()` before reading or writing; tables for disabled features are not created. See [Feature flags](#feature-flags) for the full list.

## Feature flags

`Store::migrate()` always creates the core block and transaction tables. Wallet-specific and PSBT tables are created only when their respective features are enabled. The default schema also creates B-tree indexes for `block(hash)`, `txout(script)`, `anchor(txid)`, and `anchor(block_hash)`; the `wallet` schema adds `keychain_script_pubkey(script)`.

| Feature | Description |
| --- | --- |
| `wallet` | Enables wallet-specific tables, the `AsyncWalletPersister` implementation, and (through `blocking`) the blocking `WalletPersister`. |
| `blocking` | Implements the blocking `WalletPersister` for `Store`. Enabled by default by `wallet`. |
| `psbt` | Enables the PSBT table and the `write_psbt`/`read_psbt` storage methods; independent of `wallet`. |
| `remote` | Enables Turso Cloud sync with a local cache. |

## Usage

With the `wallet` feature enabled, `Store` implements BDK's async wallet persistence API. Replace the descriptor strings below with valid descriptors for your wallet.

```rust,no_run
use bdk_turso::Store;
use bdk_wallet::{bitcoin::Network, KeychainKind, Wallet};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let external_descriptor = "wpkh(...)";
    let internal_descriptor = "wpkh(...)";
    let mut store = Store::new("wallet.sqlite").await?;
    store.migrate().await?;

    let mut wallet = match Wallet::load()
        .descriptor(KeychainKind::External, Some(external_descriptor))
        .descriptor(KeychainKind::Internal, Some(internal_descriptor))
        .check_network(Network::Regtest)
        .load_wallet_async(&mut store)
        .await?
    {
        Some(wallet) => wallet,
        None => Wallet::create(external_descriptor, internal_descriptor)
            .network(Network::Regtest)
            .create_wallet_async(&mut store)
            .await?,
    };

    let address = wallet.reveal_next_address(KeychainKind::External);
    wallet.persist_async(&mut store).await?;
    println!("Receive address: {}", address.address);
    Ok(())
}
```

### Blocking persistence

`wallet` enables the `blocking` feature by default, so `Store` also implements BDK's blocking `WalletPersister` and the non-async `load_wallet` and `create_wallet` APIs work too:

```rust,no_run
use bdk_turso::Store;
use bdk_wallet::{bitcoin::Network, KeychainKind, Wallet};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut store = Store::new("wallet.sqlite").await?;
    let _wallet = Wallet::load()
        .descriptor(KeychainKind::External, Some("wpkh(...)"))
        .check_network(Network::Regtest)
        .load_wallet(&mut store)?;
    Ok(())
}
```

Each blocking call runs on a dedicated thread with its own Tokio runtime, so it is safe to call from inside an async runtime. It still blocks the calling thread until the operation finishes, so prefer the async persister on async hot paths.

## Options and encryption

`Options::new()` leaves every optional setting disabled. Build the options before opening the store and pass them to `Store::new_with_options`, `Store::new_memory_with_options`, or `Store::new_remote_with_options`; the settings apply while Turso opens the database and cannot be changed on an open store.

### Encryption

Local at-rest encryption is the main option. It is configured with the publicly re-exported `EncryptionOpts` and `Options::with_encryption`; no separate Cargo feature is required. Supply a 32-byte key as hexadecimal through a secret manager or environment variable, never a committed literal. Keep the same cipher and key to reopen the database; losing the key makes its data inaccessible.

`generate_encryption_opts()` builds options for a new database: it sets `cipher` to `aes256gcm` and fills `hexkey` with a random 32-byte key. Store that hex key safely before opening the database and reuse it to reopen it.

```rust,no_run
use bdk_turso::{EncryptionOpts, Options, Store};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let options = Options::new().with_encryption(EncryptionOpts {
        cipher: "aes256gcm".to_owned(),
        hexkey: std::env::var("TURSO_ENCRYPTION_HEXKEY")?,
    });
    let store = Store::new_with_options("wallet-encrypted.sqlite", options).await?;
    store.migrate().await?;
    Ok(())
}
```

Local encryption is not supported for remote sync stores, and Turso Cloud encryption does not encrypt the local cache; see [Remote Turso](#remote-turso).

### Transaction behavior

`Options` only exposes settings the crate acts on. Turso engine capabilities that affect only application SQL, such as `ATTACH DATABASE`, `VACUUM`, generated columns, `WITHOUT ROWID`, and alternative index methods, are not exposed. Open your own Turso database or run the corresponding SQL if an application needs them.

`with_transaction_behavior` selects the `BEGIN` mode for every transaction the store opens:

| Behavior | What it changes | When to use it | Engine flags |
| --- | --- | --- | --- |
| `Deferred` (default) | Starts the transaction on first read or write | General use; avoids taking a write lock until a statement needs it | Multi-process WAL for file-backed local databases |
| `Immediate` | Acquires the write lock at `BEGIN` | Writes that should acquire the lock before doing any work | Multi-process WAL for file-backed local databases |
| `Exclusive` | Prevents other connections from reading while the transaction is open | Short operations that must block other readers | Multi-process WAL for file-backed local databases |
| `Concurrent` | Allows parallel writers with conflicts detected at commit; switches local databases to MVCC journal mode | Multi-writer workloads on local stores | MVCC passive checkpointing |

To enforce [network immutability](#network-immutability), `write_network` and `write_changeset` with a network use `Immediate` in place of `Deferred` or `Concurrent`. This keeps the network check and insert under the same write lock. A configured `Exclusive` stays in effect.

`migrate()` uses `Deferred` for schema changes. `migrate_to()` uses `Deferred` on the source and `Immediate` on the destination.

The four behaviors are mutually exclusive because Turso stores one behavior per connection. Calling `with_transaction_behavior` again replaces the previous value; the last call wins. `Concurrent` is rejected by remote sync stores, which always use multi-process WAL for the local cache. The engine flags in the last column are enabled automatically; they are not separate builders.

```rust,no_run
use bdk_turso::{Options, Store, TransactionBehavior};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let options = Options::new()
        .with_transaction_behavior(TransactionBehavior::Immediate);
    let store = Store::new_with_options("wallet.sqlite", options).await?;
    store.migrate().await?;
    Ok(())
}
```

Local at-rest encryption is rejected by remote sync stores with an error, as is `TransactionBehavior::Concurrent`. `with_remote_encryption` is the only encryption option available to them; see [Remote Turso](#remote-turso).

### Busy timeout

`Options::with_busy_timeout` controls how long a connection waits for a contended database lock before returning `Busy`. The default is **5 seconds**, matching the default used by `sqlx`'s SQLite driver. With the default, a writer waits out a short-lived lock instead of failing immediately; pass `Duration::ZERO` to fail as soon as the lock is contended.

The timeout applies to every connection the store opens, including the local cache of a remote sync store.

```rust,no_run
use std::time::Duration;
use bdk_turso::{Options, Store};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let options = Options::new().with_busy_timeout(Duration::from_secs(10));
    let store = Store::new_with_options("wallet.sqlite", options).await?;
    store.migrate().await?;
    Ok(())
}
```

### Remote cache options

With the `remote` feature, `Options` also configures the local sync cache. These builders only apply to remote stores; passing them to `Store::new_with_options` or `Store::new_memory_with_options` returns `Error::UnsupportedOption`.

| Builder | What it changes | When to use it |
| --- | --- | --- |
| `with_bootstrap_if_empty(bool)` | Whether an empty cache downloads the remote schema and data. Defaults to `true`, matching Turso. | Deferred bootstrap, or when the application pre-seeds the cache. |
| `with_long_poll_timeout(Duration)` | How long the sync engine waits for remote changes before returning. | Tuning request frequency against refresh latency. |
| `with_client_name(impl Into<String>)` | The client name reported to the sync engine. Defaults to `turso-sync-rust`. | Stable server-side telemetry and tracing. |
| `with_auth_token_fn(...)` | An async callback that returns a fresh token before every sync request. Overrides the static token passed to the constructor. | Rotating credentials from a secret manager or OAuth flow. |
| `with_partial_sync_opts_experimental(PartialSyncOpts)` | Experimental partial synchronization, which downloads only a segment of the remote database. | Bounding cache size for large remote databases. |
| `with_logical_mvcc_pull(bool)` | Forces logical-MVCC (`true`) or page-stream (`false`) pulls instead of auto-detection. | Tests or unusual deployments; normal operation should leave it unset. |

`PartialSyncOpts` and `PartialBootstrapStrategy` are re-exported from `bdk_turso`.

## Remote Turso

Enable `remote` to connect to Turso Cloud through a local sync cache. Reads pull changes into the cache. Writes commit locally before uploading.

| Operation | Remote store | Local store |
| --- | --- | --- |
| `pull()` | Download changes and report whether any were applied | `Ok(false)` |
| `push()` | Upload pending writes without pulling | No-op |
| `checkpoint()` | Reclaim space in the cache write-ahead log (WAL) | No-op |
| `flush_cache()` | Push, then checkpoint if the push succeeds | No-op |
| `cache_stats()` | Return `CacheStats` with WAL sizes, sync times, last applied revision, network bytes and change-data-capture operations | `None` |
| `cache_path()` | Return the cache file path | `None` |

**Retry a failed upload.** `Error::RemotePush` means the write is already in the cache. Retry `push()` without reapplying the changeset. This example requires `wallet` and `remote` and propagates any error from the retry.

```rust,no_run
# #[cfg(all(feature = "wallet", feature = "remote"))]
async fn persist(
    store: &bdk_turso::Store,
    changeset: &bdk_wallet::ChangeSet,
) -> Result<(), bdk_turso::Error> {
    match store.write_changeset(changeset).await {
        Err(bdk_turso::Error::RemotePush(_)) => store.push().await,
        result => result,
    }
}
```

**Refresh and flush the cache.** Pull before inspecting incoming changes. Flush after a large batch of writes to upload pending changes and reclaim WAL space.

```rust,no_run
# #[cfg(feature = "remote")]
async fn sync(path: &str, url: &str, token: &str) -> Result<(), bdk_turso::Error> {
    let store = bdk_turso::Store::new_remote(path, url, token).await?;
    store.migrate().await?;
    let updated = store.pull().await?;
    println!("Remote changes applied: {updated}");
    store.flush_cache().await?;
    let _stats = store.cache_stats().await?;
    Ok(())
}
```

**Remote store restrictions**

- `Options::with_remote_encryption` protects the cloud database only. Protect the local cache separately. The sync builder rejects local at-rest encryption.
- The cache uses multi-process WAL. The builder rejects `TransactionBehavior::Concurrent`, which requires MVCC passive checkpointing.

**Integration test.** Set `BDK_TURSO_REMOTE_URL` and `BDK_TURSO_AUTH_TOKEN` for a disposable Turso Cloud database or a local Turso sync server. Run the ignored test explicitly:

```sh
cargo test --features remote --test persistence remote_store_syncs_changesets_between_local_caches -- --ignored
```

## PSBT persistence

Enable `psbt` to store partially signed transactions independently of the `wallet` feature. With `psbt` enabled, `Store::migrate()` creates the `psbt` table.

- **Encryption.** Local stores require `Options::with_encryption`. Both methods return `Error::PsbtRequiresEncryption` for unencrypted local stores and stores opened with `Store::from_database`, whose encryption settings are unknown. Remote sync stores support PSBTs. Turso Cloud encryption covers the cloud database when configured. Protect the local cache separately.
- **Write.** `write_psbt` stores the full PSBT, including signing metadata, and returns the txid of the unsigned transaction.
- **Replace.** Saving the signed version under the same txid replaces the unsigned version. See [Persistence conflict behavior](#persistence-conflict-behavior).
- **Read.** `read_psbt` returns `Ok(None)` for an unknown txid.

```rust,no_run
# #[cfg(feature = "psbt")]
async fn round_trip(
    store: &bdk_turso::Store,
    psbt: &bdk_chain::bitcoin::Psbt,
) -> Result<(), bdk_turso::Error> {
    let txid = store.write_psbt(psbt).await?;
    let stored = store.read_psbt(txid).await?;
    assert_eq!(stored.as_ref(), Some(psbt));
    Ok(())
}
```

See the [transaction example](#examples) for the full signing and broadcast flow.

## Persistence conflict behavior

- **Keyed writes.** The last write wins for component and wallet changesets and PSBTs, with one exception for the [wallet network](#network-immutability). For example, a new block hash at an existing height replaces the previous hash.
- **Deletions.** Explicit deletion entries remove the corresponding rows.
- **Ordering.** The store does not decide which value is newer or correct. Turso sync determines the order of writes from independent remote clients.

### Network immutability

The first network write sets the wallet network. Repeating the same network is safe. Use a separate database to switch networks.

- `write_network` and `write_changeset` return `Error::NetworkMismatch` before committing if the supplied network differs from the stored network.
- `migrate_to` returns the same error if the source and destination contain different networks.

## Wiping stored data

Use `Store::wipe()` to clear managed data and reuse the open store.

```rust,no_run
async fn clear(store: &bdk_turso::Store) -> Result<(), bdk_turso::Error> {
    store.wipe().await
}
```

- **Cleared.** All rows in `block`, `tx`, `txout`, `anchor`, wallet tables and `psbt`, including tables created by earlier builds with other features enabled. An unmigrated store has nothing to clear.
- **Kept.** The schema, indexes, options and encryption settings remain available.
- **Before commit.** All deletes share one transaction. A failure leaves the previous data intact.
- **Remote stores.** The store pulls first, commits the deletion locally, then pushes. If it returns `Error::RemotePush`, the deletion of managed rows has already committed. Retry the upload with `store.push().await`.

**Secure erasure.** A logical wipe can leave bytes in WAL files, free pages, filesystem snapshots or SSD storage due to wear leveling. For stronger erasure, destroy the encryption key or securely erase the database files.

## Benchmarks

The repository includes a reproducible benchmark suite in [`benches/backends.rs`](https://github.com/emma31-dev/bdk_turso/blob/main/benches/backends.rs) that runs the same generated wallet changesets through `bdk_turso`, `bdk_sqlite`, and `bdk_redb`. It measures changeset read and write speed, concurrent writes at several writer counts, opening an existing database, and on-disk storage size. Run it with:

```sh
cargo bench --bench backends
```

Sample counts, batch sizes, writer counts, dataset shape, Turso options, and the included backends can be set in an optional `benches/config.toml`; copy `benches/example.toml` to that path and edit it, or pass `-- --config path/to/config.toml`. Without a config file the defaults are used.

Detailed results, environment details, methodology, and limitations are in [BENCHMARK.md](https://github.com/emma31-dev/bdk_turso/blob/main/BENCHMARK.md). Results are kept for each measured release and are not CI performance thresholds.

## Examples

Both examples read `examples/config.toml`. Copy the committed template and edit the local copy:

```sh
cp examples/example.toml examples/config.toml
```

Git ignores `examples/config.toml`. Keep credentials in that local file. Both examples report missing or invalid settings at startup.

| Setting | Required for | Value |
| --- | --- | --- |
| `database_path`, `network` | Both | Database file and Bitcoin network |
| `[rpc]` | Both | Bitcoin Core `url`, `user` and `password` |
| `[descriptors]` | Both | `external` and `internal` descriptors. Replace the sample keys outside regtest. |
| `encryption_hexkey` | Transaction, optional for wallet | 64 hexadecimal characters. Set it before creating the database because an unencrypted file cannot later be opened with a key. |
| `recipient_address` | Sending a payment | Address on the configured network |

**Wallet.** Create or load the wallet, reveal a receive address and sync with the local Bitcoin Core regtest node.

```sh
cargo run --example wallet
```

**Transaction.** Sync the regtest wallet, store and reload an unsigned PSBT, verify it, sign it, broadcast it and persist the wallet changeset. If there are no spendable funds, fund the printed address, mine 101 blocks and rerun the command.

```sh
cargo run --features psbt --example transaction
```

## Minimum Supported Rust Version (MSRV)

The MSRV is 1.88.0, based on the current resolved dependency graph.

## Security

Report vulnerabilities privately through [GitHub Security Advisories](https://github.com/emma31-dev/bdk_turso/security/advisories/new); do not open a public issue. See [SECURITY.md](https://github.com/emma31-dev/bdk_turso/blob/main/SECURITY.md) for the response process, dependency and supply-chain policy, and how advisories and time-limited exceptions are triaged. CI runs `cargo-deny` so a new advisory or unreviewed license fails the build.

## License

Licensed under either of [MIT](https://github.com/emma31-dev/bdk_turso/blob/main/LICENSE-MIT) or [Apache License, Version 2.0](https://github.com/emma31-dev/bdk_turso/blob/main/LICENSE-APACHE), at your option.

## Contribution

Contributions are welcome. Please read the [contribution guide](https://github.com/emma31-dev/bdk_turso/blob/main/CONTRIBUTING.md), the [BDK contributing guidelines](https://github.com/bitcoindevkit/bdk/blob/master/CONTRIBUTING.md), and the [BDK community standards](https://github.com/bitcoindevkit/bdk/community). Maintainers should follow [RELEASING.md](https://github.com/emma31-dev/bdk_turso/blob/main/RELEASING.md) when publishing a release.

## Disclaimer and attribution

`bdk_turso` is experimental software provided under the [MIT](https://github.com/emma31-dev/bdk_turso/blob/main/LICENSE-MIT) or [Apache License, Version 2.0](https://github.com/emma31-dev/bdk_turso/blob/main/LICENSE-APACHE), at your option. It is provided "as is", without warranty of any kind, and you use it at your own risk. The license texts contain the full warranty disclaimer and limitation of liability; this section does not replace, modify, or expand them.

**Back up your data.** Manually changing database tables, rows, WAL files, or sync-cache files outside the APIs documented here can corrupt the database or cause irreversible wallet data loss. Keep backups, test recovery, and avoid editing the database directly unless you understand the consequences.

**Attribution and modified forks.** `bdk_turso` is forked from [`bdk_sqlite`](https://docs.rs/bdk_sqlite), with persistence tests adapted from [`bdk_redb`](https://docs.rs/bdk_redb). Copyright and license notices are in `LICENSE-MIT` and `LICENSE-APACHE`. If you redistribute this project or a modified version, keep those notices, identify the changes you made, and do not imply that the original authors or the BDK project endorse your fork. Mark modified builds as unofficial or use a distinct name so users do not confuse them with this project. These are project expectations, not additional license terms; nothing here restricts uses permitted by the licenses or grants trademark rights.

The project does not add use restrictions beyond the licenses. This section is project documentation, not legal advice. If you redistribute or modify `bdk_turso`, review the license and any applicable attribution requirements with qualified counsel.
