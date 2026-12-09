[0.2.7]

- Base image cloudron/base 6.0.2 (Ubuntu security updates).
- Upstream EpicGames/lore 0.14.0 to 0.15.0. Security items confirmed in upstream's notes: a stack overflow in OIDC discovery is fixed (RUSTSEC-2026-0592); presigned redeem tokens are no longer recorded in traces; repository lookups and deletes no longer reveal whether a repository exists. This package ships without `[server.auth]`, so the first applies only if you added it. Upstream's notes state no migration. New in the server: branch scopes (`lore scope ...`, `lore branch create --scope`, which needs this server version). Scope data is stored under two new key types that an older server does not read, so before going back to 0.2.6, restore the backup taken before the update rather than keeping a store in which scopes were created.
- Breaking changes for your `lore` clients: update them with the server, and stop a running Lore service with `lore service stop` after upgrading, because it refuses a client from another build (`Lore service unavailable`, 32). `lore branch list` lists only local branches (`--remote` lists the remote's). `lore link add` refuses a repository URL on another host than the remote, and some second mounts. `lore file dirty --check-dirty` marks only files whose name, size, mode or modified time differ. A merge that involves links is stored in a format older builds refuse while it is open, so finish or abort it before downgrading a client. Programs built against the C API must be rebuilt against the new `lore.h`.
- Server behaviour changes: the branch metadata key `scope` is reserved for branch scopes, so remove or rename any value you stored under it before updating; lock requests naming more than 100 resources fail with `OUT_OF_RANGE` and a resource named twice fails with `INVALID_ARGUMENT`; handler and authorization timeouts answer `DEADLINE_EXCEEDED` instead of `CANCELLED`; changing the `unmergeable` repository metadata key needs `owner` or `admin` (on this package's unauthenticated server every caller holds `write`, which is enough, as for branch protection).
- Not used here: the AWS store changes (no longer reads `~/.aws/config`; connection limits), edge servers in the helm chart, and every new optional server setting (`congestion_algorithm`, `max_lock_batch`, `[server.auth_service_client]`, `max_parallel_background_flushes`, `branch_list_share_window_millis`, `[topology.fixed] self_address`). The seeded `local.toml` keeps its keys and needs no change.
- Going back to 0.2.6: possible until someone creates a branch scope. Scopes add two new kinds of stored record
  that 0.14.0 rejects, so after that only restoring the backup taken before the update goes back.
- Tested before release: a 0.14.0 client and a 0.15.0 client each read what the other wrote through the updated server, so
  older command-line clients keep working against this server; the advice above is about the local Lore service.
- Expected in the log: 0.15.0 prints 14 `ERROR` lines from OpenTelemetry at every start ("Callbacks for this
  ObservableGauge ... will not be invoked"). They are upstream noise and do not affect the server.

[0.2.6]

- Upstream EpicGames/lore 0.13.0 to 0.14.0. No security items are stated in upstream's notes for this release, and they state no change to the on-disk store format. In a local trial a 0.13.0 store opened under 0.14.0, and 0.13.0 and 0.14.0 clients both cloned and pushed against the 0.14.0 server.
- BEFORE UPDATING: the branch metadata keys `archived`, `restored`, `restoring` and `released` are now reserved for archives and restores. Upstream says to remove or rename any values you have stored under them before upgrading.
- Breaking changes for your `lore` clients: an invalid `LORE_AUTH_STORE`, or a user-level `config.toml` that cannot be read or parsed, stops every command; a running Lore service must be ended after upgrading, because it and its clients must come from the same build; refused requests now fail as `NotAuthenticated` (16) or `NotAuthorized` (17); `lore branch create` with an invalid name and a refused `lore repository instance move` exit with 3, and `lore clone --root-file` with a missing file exits with 82. Switching, resetting or pushing to an archived branch leaves it archived: `lore push` restores it, and other clients restore it with a branch create. Programs built against the C API must be rebuilt with the new `lore.h`.
- Server changes: `lore push --fast-forward-merge` no longer stores revisions with mismatched directory hashes; concurrent branch creates, restores, archives and metadata edits no longer undo each other; HTTP range requests on the content and presigned endpoints; QUIC storage request failures are now logged under the `lore_server::quic` target (adjust a custom `RUST_LOG` filter if you set one). A custom mutable store plugin, or a `remote` store (which now checks only payload sizes unless `verify = true`), needs upstream's notes read first.
- New optional server settings, all unset here: `[server.uds]` container sockets (needs `[server.auth]`), `server.upstream_connections`, `client_credentials_scopes`, a separate `token_exchange_issuer` (the server now fetches its keys at start and does not start if it cannot) and `read_replica_selection`.

[0.2.5]

- Upstream EpicGames/lore 0.12.0 to 0.13.0. No security items are stated in upstream's notes for this release. Upstream's notes state no change to the on-disk store format and no migration; a read of the storage-crate changes between the two tags found no change to file headers or layout, but an existing 0.12.0 store has not been run through 0.13.0 here.
- Breaking changes upstream lists: with `user_url` set, the directory there must serve the new `RepositoryRegistryService` (replacing the `UserService` partition calls) before the server is upgraded; changing a partition needs `write`, changing branch protection needs `owner` or `admin`, and presigned URLs need the `presign` action instead of the `is_service_account` claim; server hook `pre_handler` is now async. This package ships without `[server.auth]`, `user_url`, hooks or a presign key, so none of these is active as shipped. One consequence to know: on a server without `[server.auth]` every caller already held every action, and now that includes `presign`, which in 0.12.0 was refused to a caller without the claim. Presigned URLs stay off unless `presigned_url_hmac_key` is set, so do not set it on an unauthenticated server. If you have configured authentication in `/app/data/config/local.toml`, read these before updating.
- Client-side changes in the same release, for your `lore` clients: a `lores://` remote now refuses advertised endpoints that do not authenticate the server, such as `lore://`; ignore and view rules match paths as `.gitignore` does; `.loreignore` applies only to untracked paths; file names Windows reads as something else (`C:`, `file.`, `file::$DATA`) are refused on every platform.
- New optional server settings, unset here: `server.trust_unsigned_identity` (names callers in locks and notifications on a server without auth), `lock_query` forwarding, QUIC `initial_cwnd_bytes` and `num_sockets`. Also faster branch push and BranchList, and replicated store requests that no longer stall during a client refresh.

[0.2.4]

- Upstream EpicGames/lore 0.11.0 to 0.12.0. Security items confirmed in upstream's notes: TLS now rejects certificates chained through compromised eMudhra intermediates (RUSTSEC-2026-0382) and drops the emSign ECC Root CA - G3, Root CA - C1 and ECC Root CA - C3 built-in roots; TLS 1.3 handshake messages at the wrong encryption level abort (RUSTSEC-2026-0285); forced downgrade to classical key exchange is prevented (RUSTSEC-2026-0349); client session debug output no longer contains secrets (RUSTSEC-2026-0346).
- Fixes a cross-process deadlock when several processes run commands on the same repository or shared store; upstream states that all processes using the store must run this version, so update your `lore` clients too. `repository verify` now fails on unreadable parts of the local store, `--dry-run` is side-effect free across the CLI, and expired OIDC access tokens are renewed with the refresh token. Nothing in the notes changes the server configuration or the on-disk format.

[0.2.3]

- Base image cloudron/base 6.0.0 to 6.0.1: Ubuntu security updates, including the removal of the compromised eMudhra emSign ECC Root CA - G3 from the trusted certificates.
- Upstream EpicGames/lore 0.10.1 to 0.11.0. Security items confirmed in upstream's notes: the vendored QUIC library (`quinn-proto`) moves to 0.11.19, fixing CVE-2026-25800 (unauthenticated remote memory exhaustion) and other memory-exhaustion, stream-limit, Retry-token and path MTU issues; the server now refuses `MutableStore` and `MutableCompareAndSwap` writes to repository metadata, branch metadata and branch latest pointers; data fetched from a remote store is verified on receipt.
- Auth, opt-in only: the server refuses to start if `[server.auth] resource_id_template` or `[server.auth.oidc]` `resource_template` or `scope_template` lacks `{id}`, `[server.auth] identity_claim` is removed, and pushing to a protected branch needs the `push-protected` action. This package ships with auth off and its seeded configuration sets none of these, so nothing changes unless you enabled `[server.auth]` in your own `/app/data/config/local.toml`; if you did, check those keys before updating.
[0.2.2]

- Base image cloudron/base 5.1.0 to 6.0.0 (Ubuntu 26.04, glibc 2.43). The package installs no apt packages and ships no ffmpeg, so there is no application change from the OS move; the released binary links cleanly (checked with ldd at build time).
- Upstream EpicGames/lore 0.10.0 to 0.10.1.
- Auth, opt-in only: a `[server.auth]` without `[environment.endpoint] auth_url` (authorising from token claims) now refuses to start unless `[server.auth.oidc]` is present with the provider's public `client_id`. Tier 2 (`resource_claim` set) also needs `resource_template` or `scope_template` there, and Tier 1 must set neither. New optional `[server.auth] jwt_typ` accepts a string or array of JWT `typ` header values; when set, tokens without a matching `typ` are rejected. This package ships with auth off and its seeded configuration is unchanged, so nothing changes unless you enabled `[server.auth]` in your own `/app/data/config/local.toml`; if you did, add the `oidc` table before updating.
- Logs default to `warn` rather than `error`; `RUST_LOG=error` restores the old output.
- Documented: Lore flushes new pushes to disk about every 10 seconds, so a backup taken within a few
  seconds of a push can miss it (measured 2026-10-16: a push 4 s before a backup was not in it, one 35 s
  before was). Scheduled backups are unaffected; wait half a minute after a push before a manual backup.
- New low disk space warning for the local stores (`[server.local_store_monitor]`, 10 GiB threshold, checked every 30 seconds).
- Client-facing changes: the C API and `lore.thin_client.v1` diff messages changed shape (rebuild consumers against the new `lore.h`); several `lore sync`, `lore stage` and `lore push` fixes.

[0.2.1]

- Upstream EpicGames/lore 0.9.0 to 0.10.0.

- Client-facing breaking change: partial-hash revision identifiers are refused as `NotSupported`. Name revisions by their full 64-character hash, `[branch]@<number>`, `[branch]@LATEST` or `<branch>@<hash>`
- Renamed setting: `connection_message_limit` under `[server.quic]` and `[server.quic_internal]` is now `stream_message_limit` and applies per stream. This package does not set it; if you set it in your own configuration, rename it or it is silently ignored
- Auth: authorisation moves to OIDC and OAuth 2.0; `[server.auth]` gains new fields (permission_claim, resource_claim, identity_claim, resource_id_template, resource_wildcard, baseline_access) with `jwt_issuer` now accepting a list. Opt-in only, no action required if auth is not configured
- Config: `lock_service.max_encoding_message_size` moves under `[server.grpc_public_services.lock_service.general]`. No action needed as our local.toml does not customise this key
- Storage: Oodle is refused for new fragments; existing Oodle content still reads with lazy re-encoding to Zstd
- New settings with sensible defaults: `permit_timeout_ms` (default 100ms) under `[server.quic]` and `[server.quic_internal]`, and `connection_inflight_limit`
- Base image cloudron/base 5.0.0 to 5.1.0: the Ubuntu 24.04.4 point release, with its OS security
  updates. Same Ubuntu 24.04 release and glibc 2.39.

[0.2.0]

- Update lore-server 0.8.6 -> 0.9.0
- Security: fixes prevent silent authentication bypass from an unmigrated credential store, credential exposure via the process command line, arbitrary content-type injection and stored XSS on presigned-URL redeems, a JWT verification error oracle, directory traversal in repository path components, unauthorised repository metadata access, denial of service via oversized S3 payloads, and replay of caller-supplied identity-token authorisation results
- Breaking: auth tokens move to tokenstore.toml (re-run lore login); DynamoDB fragment metadata table replaced by fragment state table (full stop/start rollout required); timestamps in lore.model.v1 and lore.thin_client.v1 now Unix epoch milliseconds; C API error codes, enum discriminants and LoreSharedStoreMode updated; replication protocol ExistsBatch replaced by batch Query (peers must roll together); LORE_MAX_THREAD is now an absolute cap; should_cache_query_results renamed to cache_metadata; allow_partial_fragment removed; parent_entry renamed to parent_entry_index; presigned-URL content-type deny-by-default allowlist enforced; lore layer remove now requires --force; authoritative: true makes corrupt mutable-store buckets a hard error
- Other: routine features and fixes across two release chunks
- No packaging changes: auth topology, workspace layout and secrets handling unchanged; base and built images digest-pinned

[0.1.0]

- First release of the Lore Server package.
- Lore Server 0.8.6, fetched from the pinned upstream release and verified by checksum.
- QUIC over UDP 41337 and gRPC over TCP 41337, both presenting the Cloudron-managed certificate for this app's domain, so clients need no manual trust configuration.
- HTTP 41339 serves the health check.
- All three stores pinned inside the app's data directory, so they persist and are backed up. Left unconfigured, Lore writes them into the system temporary directory, which a reboot can clear.
- The data plane ships without authentication, as upstream does. Read the post-installation notes before exposing it.
