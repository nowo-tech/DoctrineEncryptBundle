# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Table of contents

- [[Unreleased]](#unreleased)
- [[2.16.1] - 2026-12-13](#2161---2026-12-13)
- [[2.16.0] - 2026-11-24](#2160---2026-11-24)
- [[2.15.1] - 2026-11-20](#2151---2026-11-20)
- [[2.15.0] - 2026-11-20](#2150---2026-11-20)
- [[2.14.0] - 2026-11-18](#2140---2026-11-18)
- [[2.13.0] - 2026-11-13](#2130---2026-11-13)
- [[2.12.1] - 2026-11-11](#2121---2026-11-11)
- [[2.12.0] - 2026-11-11](#2120---2026-11-11)
- [[2.11.0] - 2026-11-10](#2110---2026-11-10)
- [[2.10.1] - 2026-10-31](#2101---2026-10-31)
- [[2.10.0] - 2026-10-31](#2100---2026-10-31)
- [[2.9.0] - 2026-10-28](#290---2026-10-28)
- [[2.8.2] - 2026-10-21](#282---2026-10-21)
- [[2.8.1] - 2026-10-18](#281---2026-10-18)
- [[2.8.0] - 2026-10-13](#280---2026-10-13)
- [[2.7.2] - 2026-10-13](#272---2026-10-13)
- [[2.7.1] - 2026-10-13](#271---2026-10-13)
- [[2.7.0] - 2026-10-13](#270---2026-10-13)
- [[2.6.0] - 2026-10-13](#260---2026-10-13)
- [[2.5.1] - 2026-10-13](#251---2026-10-13)
- [[2.5.0] - 2026-10-09](#250---2026-10-09)
- [[2.4.3] - 2026-10-09](#243---2026-10-09)
- [[2.4.2] - 2026-10-01](#242---2026-10-01)
- [[2.4.1] - 2026-10-01](#241---2026-10-01)
- [[2.4.0] - 2026-09-28](#240---2026-09-28)
- [[2.3.14] - 2026-09-27](#2314---2026-09-27)
- [[2.3.13] - 2026-09-24](#2313---2026-09-24)
- [[2.3.12] - 2026-08-24](#2312---2026-08-24)
- [[2.3.11] - 2026-08-20](#2311---2026-08-20)
- [[2.3.10] - 2026-08-20](#2310---2026-08-20)
- [[2.3.9] - 2026-08-19](#239---2026-08-19)
- [[2.3.8] - 2026-08-19](#238---2026-08-19)
- [[2.3.7] - 2026-08-18](#237---2026-08-18)
- [[2.3.6] - 2026-07-29](#236---2026-07-29)
- [[2.3.5] - 2026-07-29](#235---2026-07-29)
- [[2.3.4] - 2026-07-28](#234---2026-07-28)
- [[2.3.3] - 2026-07-28](#233---2026-07-28)
- [[2.3.2] - 2026-07-28](#232---2026-07-28)
- [[2.3.1] - 2026-07-20](#231---2026-07-20)
- [[2.3.0] - 2026-07-18](#230---2026-07-18)
- [[2.2.3] - 2026-07-09](#223---2026-07-09)
- [[2.2.2] - 2026-06-11](#222---2026-06-11)
- [[2.2.1] - 2026-06-11](#221---2026-06-11)
- [[2.2.0] - 2026-06-01](#220---2026-06-01)
- [[2.1.0] - 2026-06-01](#210---2026-06-01)
- [[2.0.10] - 2026-02-21](#2010---2026-02-21)
- [[2.0.9] - 2026-02-21](#209---2026-02-21)
- [[2.0.8] - 2026-02-20](#208---2026-02-20)
- [[2.0.7] - 2026-02-20](#207---2026-02-20)
- [[2.0.6] - 2026-02-20](#206---2026-02-20)
- [[2.0.5] - 2026-02-20](#205---2026-02-20)
- [[2.0.4] - 2026-02-19](#204---2026-02-19)
- [[2.0.3] - 2026-02-19](#203---2026-02-19)
- [[2.0.2] - 2026-02-19](#202---2026-02-19)
- [[2.0.1] - 2026-02-19](#201---2026-02-19)
- [[2.0.0] - 2026-02-19](#200---2026-02-19)
- [[1.0.0] - 2026-02-19](#100---2026-02-19)

## [Unreleased]

### Documentation

- **Runtime settings (REQ-RUNTIME-004).** `docs/CONFIGURATION.md` documents that no option is DB-capable: every option is a key setting, security control, compile-time wiring or a console default. Documentation only; no code, no behaviour change.

## [2.16.1] - 2026-12-13

### Changed

- Dependency updates (2026-12) and the code/test fixes the new tool versions require; no runtime change.
- PHP 8.6: `composer.json` allows PHP below 8.7 (was below 8.6). CI adds a forward-compatibility workflow with a
  PHP 8.6 cell and a Symfony 8.2 cell (stable Symfony 8.2.0).
- Demo: Symfony 8.2.

## [2.16.0] - 2026-11-24

### Security

- Plaintext and key material no longer appear in the bundle's frames of exception stack traces (audits ZAW-I4, ZBC-L1). The parameters that carry them are `#[\SensitiveParameter]`: `encrypt()` of the three encryptors and `EncryptorInterface`, the encryptors' `$keyContent` constructor argument, Halite's key import, `MysqlAesEncryptor::deriveKey()`, `EncryptUtil(Interface)::encrypt()` / `decrypt()` / `decryptStrict()`, `EncryptedValue` helpers, the encrypted DBAL types' `convertToDatabaseValue()` / `convertToPHPValue()` / `toPlaintext()` / `fromPlaintext()`, `SecretFieldApplier::apply()` / `applyData()`, the `decrypt`, `mask` and `secret_hint` Twig filters, `MaskUtil` and the listener's internal write / plaintext checks. PHP 8.2+ shows them as `SensitiveParameterValue`, also with `zend.exception_ignore_args = Off`. Custom `EncryptorInterface` implementations should add the attribute to their own `encrypt()` (attributes are not inherited). See [SECURITY.md](SECURITY.md#logging).
- `encrypted_json`: a `JsonException` from `json_encode()` / `json_decode()` is rethrown as a new `JsonException` (same message and code, no previous exception), because the built-in function's trace frame carries the plaintext.
- Doctrine listener: when the entity's setter or typed property refuses a value (decrypted on load, ciphertext on flush), the listener throws the new `PropertyWriteFailedException` (no previous exception; the cause is named by class only, since a host setter's message may quote the value) instead of rethrowing the original exception, whose trace carries the value. Code that caught the setter's own exception type (for example `TypeError`) around a load or flush catches `PropertyWriteFailedException` (or the bundle's `ExceptionInterface`) instead. See [UPGRADING](UPGRADING.md#to-2160).

### Changed

- Code style: `@PER-CS` + `@PER-CS:risky` replace `@PSR12` (REQ-CS-009); the Flex-managed demo `config/bundles.php` and `config/reference.php` are excluded from the fixer. No file changed.
- Dependencies (dev / demo locks only, REQ-SEC-004): `twig/twig` 3.31.1 in the root and demo locks, `symfony/yaml` 8.1.11 in the demo lock (`composer audit --locked` clean). No constraint change.
- CI: new `release-gates` job in `.github/workflows/ci.yml` runs the `make release-check` gates (`rector-dry`, `validate-phpdoc`, `validate-translations`, `check-twig-extra`) on every full-mode push and PR, so they no longer fail only at release time. CI only, no bundle change.
- `make rector-dry` passes again: `DbalTypeLookup::find()` tests the connection with `instanceof`, and two tests get a return type / drop a redundant cast. No behaviour change.
- `rector.php` skips `ArrayToFirstClassCallableRector` for `DbalTypeLookup` and `tests/Support/DbalTypeFixtures.php`, with the reason written in the file: `is_callable([$configuration, 'getTypeProvider'])` is a method-exists check for DBAL 3, and the first-class callable form would throw there.
- Demo: runs in UiKit's demo platform shell (`nowo-tech/ui-kit-bundle` ^2.60); the demo's own header is gone and the pages use the shell page headers and section cards. Demo only, no bundle change.
- CI runs the unit and functional suites on the DBAL 3 and DBAL 4 database cells too (they ran on the lockfile's DBAL only), and `testNoUpdateOnReadEncrypted` no longer depends on whether a nested transaction logs a statement, which differs between DBAL 3 and 4 (it failed on DBAL 3 for that reason only; reading an encrypted entity issues no UPDATE on either version).

## [2.15.1] - 2026-11-20

### Fixed

- No longer calls the static `Type::hasType()`, `Type::getType()` and `Type::getTypeRegistry()` that doctrine/dbal 4.6 deprecates (the encrypted-type listing in the commands, the mapping validation and the type's registered-name lookup): with doctrine/dbal 4.6 or newer the connection's type provider is asked, older versions keep reading the static registry. Unknown type names are handled as before.

## [2.15.0] - 2026-11-20

### Changed

- Requires `nowo-tech/transaction-doctrine` ^1.8.1 (fixes GHSA-9wh3-m3m5-jffx and GHSA-65w2-9r4h-848g).

### Fixed

- **Decrypted entities looked changed to the unit of work (2.14.0 and earlier).** The listener decrypts in `postLoad`
  but the unit of work's original data kept the ciphertext, so `UnitOfWork::computeChangeSets()` outside a flush
  reported every decrypted field as changed (an untouched entity with an encrypted `secret` gave the change set
  `["secret"]`). Guards that refuse to run while the host's entity manager has pending changes (for example
  transaction-doctrine's `DoctrineTransactionRunner::forHostEntityManager()`) therefore refused every write in a request
  that had loaded an encrypted entity, and flushing first did not help because `postFlush` decrypts again. After every
  decryption (`postLoad`, `postUpdate`, `postFlush`) the original data now holds the plaintext, so an untouched
  decrypted entity has an empty change set; in `preFlush` an unchanged value gets its stored ciphertext back with that
  ciphertext as original data, so no `UPDATE` is issued for it. A changed value is still detected (the comparison is on
  the plaintext, so the randomised ciphertext never hides or fakes a change), only the changed fields are in the change
  set, and the `UPDATE` writes the new ciphertext. A value changed back to its original plaintext issues no `UPDATE`.
  Embeddables (nested ones included), inheritance, lazily initialised proxies and `refresh()` are covered.
- **Changes lost when the change sets were computed before the flush (2.14.0 and earlier).** When
  `UnitOfWork::computeChangeSets()` ran outside a flush (a host-pending check, transaction-doctrine's `WriteUnit`, the
  flush after a guard's refusal) and the entity had decrypted values, the flush replaced its change set with only the
  re-encrypted fields: changes to other fields, an encrypted value set to `null` and to-one association changes were not
  written, and an insertion computed early (SEQUENCE or assigned identifiers) lost its other columns or failed. The
  change set of such an entity is now recomputed (merged) in `preFlush`: every change is kept, and its encrypted
  entries hold ciphertext.
- **Plaintext written after `refresh()` (2.14.0 and earlier).** When `UnitOfWork::computeChangeSets()` ran outside a
  flush while an encrypted value differed, and the entity was then refreshed, the next flush wrote the discarded value
  in plaintext: the unit of work kept the earlier change set, which held the plaintext. Such an entry is now replaced
  by a fresh ciphertext of the current value. To find and re-encrypt values stored in plaintext, see
  [UPGRADING: Remediation](UPGRADING.md#remediation-values-stored-in-plaintext).
- **Plaintext insert of an entity persisted by a later `onFlush` listener (2.14.0 and earlier).** An entity persisted
  (and computed) by a host `onFlush` listener running after the bundle's was inserted in plaintext. The listener now
  also listens to `prePersist` and encrypts entities persisted between its `onFlush` and its `postFlush`. See
  [UPGRADING: Remediation](UPGRADING.md#remediation-values-stored-in-plaintext) for values already stored.
- Flush listeners (`onFlush`, `preUpdate`) see the stored ciphertext as the old value of a changed or cleared encrypted
  field, never the old plaintext, for every decrypted entity: inheritance subclasses, entities whose encrypted fields
  are all in embeddables and initialised proxies included (`preFlush` matches decrypted entities by identity, not by
  the identity map's root class name).
- **Plaintext insert of a decrypted entity persisted again as new (2.14.0 and earlier).** An entity that had been
  decrypted, then detached (or cleared) and persisted again as a new entity reached `onFlush` with its cached
  ciphertext: the value was written back to the property without encrypting, the insertion's change set was not
  recomputed, and the `INSERT` stored the plaintext. The insertion is now recomputed whenever a value is swapped.
- An entity encrypted on persist that the flush did not insert (persisted from a `postUpdate` / `postPersist`
  listener, which Doctrine drops, or after a failed flush) holds the plaintext again after `postFlush`, and the
  listener forgets its cached values, so persisting it again (after `clear()`, or in another entity manager) inserts
  it encrypted.
- `preFlush` and `postFlush` no longer initialise uninitialised proxies of encrypted classes (one `SELECT` per proxy on
  every flush): a proxy that was never loaded holds nothing to encrypt or decrypt.
- Tested on SQLite, MySQL 8.4, MariaDB 11.4 and PostgreSQL 16 (DBAL 3 and 4).

## [2.14.0] - 2026-11-18

### Demo

- The demo is built on UiKit and FormKit (REQ-DEMO-014 / REQ-DEMO-015): the Bootstrap CDN shell is replaced by UiKit's
  admin layout with its default theme and `nowo-ui-*` components, and every demo form (secret messages, sensitive
  records, MySQL AES notes, list filter, CSRF-only deletes) is a FormKit type (profile `demo`). No bundle runtime
  change.

### Added

- `--lock-timeout=SECONDS` option on `doctrine:encrypt:database`, `doctrine:decrypt:database` and
  `doctrine:encrypt:rotate-keys` (default `10`, `0` = the server setting): how long a chunk waits for row locks
  (MySQL / MariaDB `innodb_lock_wait_timeout` for the session, restored afterwards; PostgreSQL `SET LOCAL
  lock_timeout`).
- `ChunkLockConflictException` (bundle `ExceptionInterface`): a chunk still in a lock conflict after 3 attempts stops
  the command with exit code `1` and `CONFLICT_001` (nothing changed) or `CONFLICT_002` (earlier chunks committed: run
  the command again to resume), the REQ-RUNTIME-003 codes.
- `docs/CONCURRENCY.md`: write paths, controls, conflict codes, host options and residual risks.
- CI: a required "Databases" job runs the race tests on MySQL 8.4, MariaDB 11.4 and PostgreSQL 16 (DBAL 3 and 4).
- Dependency `nowo-tech/transaction-doctrine` `^1.6` (and `nowo-tech/transaction-contract`): the chunk transactions
  run through its runner (savepoint-aware rollback, lock conflicts classified).

### Fixed

- **Lost writes when the database commands ran on a live application.** `doctrine:encrypt:database`,
  `doctrine:decrypt:database` and `doctrine:encrypt:rotate-keys` read each chunk with a plain `SELECT` outside its
  transaction and then wrote every row back by id, so an application write to a row between the read and the
  `UPDATE` was overwritten with the encrypted (or decrypted) old value. Each chunk now re-reads its rows by id with
  `SELECT … FOR UPDATE` (SQL Server: `WITH (UPDLOCK, ROWLOCK)`; SQLite locks the database file) inside its
  transaction: an application write either commits before and is seen, or waits for the chunk's commit and lands
  after it. Tested with two processes on MySQL 8.4, MariaDB 11.4 and PostgreSQL 16. Runtime writes (the listener and
  the encrypted DBAL types inside the host's own flush) were never affected.
- The chunks are paged by keyset (identifier greater than the last one) instead of `OFFSET`: rows deleted while a
  command ran no longer shift the pages, which could skip a row (left unencrypted or not decrypted until the next run).
- A deadlock, lock wait timeout or serialization failure in a chunk rolls the chunk back and replays it (3 attempts)
  instead of stopping the command with a raw driver exception; the value counters and the decrypt failure report count
  only committed chunks.

### Changed

- `doctrine:encrypt:rotate-keys` and `docs/KEY_ROTATION.md` now require maintenance mode (no writes, workers stopped)
  for a rotation instead of calling it optional: between the decrypt and re-encrypt steps the data is in plain text,
  and a process that still holds the old key writes values the new key cannot read. The command prints the warning.
- `AbstractCommand::processTableInBatches()` takes an optional `ChunkedRun` (lock timeout, attempts, committed
  counters), needs at least one identifier column, and may call the row callback more than once for a row when a chunk
  is replayed.
- Demo `.gitignore` ignores `/.pnpm-store` (REQ-GITIGNORE-003)
- Dependabot watches the demo Playwright `e2e/` npm manifest (REQ-GH-002)
- Spec Kit: the 21 `src/` files added since the baseline review are mapped in `code-inventory.md` (REQ-SPECKIT-001 / REQ-SPECKIT-003)

### Tests

- CI: the coverage run is now `composer test-coverage-100` (new script, `.scripts/check-coverage.php`), so a pull request that drops statement or element coverage below **100%** fails the build; before, nothing in CI checked a threshold. The suite is already at 100%.

## [2.13.0] - 2026-11-13

### Added

- Ports (REQ-ARCH-001 rule 1): `EncryptorRegistryInterface` and `EncryptUtilInterface`, implemented by `EncryptorRegistry` and `EncryptUtil` and aliased in the container. The listener, the encrypted DBAL types, the commands, the Twig `decrypt` filter and `EncryptUtil` depend on `EncryptorRegistryInterface`, so a host can resolve encryptors from another source by aliasing it. Additive: the class ids and `nowo_doctrine_encrypt.*` ids still resolve; `EncryptUtil::ENCRYPTION_MARKER` stays on the class.
- `docs/ARCHITECTURE.md`: public ports, SPI and a "Standard Symfony and DDD hosts" section.

### Tests

- Kept-alive kernel test (1,200 requests, two users, memory bound) and refreshed `docs/FRANKENPHP-WORKER-AUDIT.md` (REQ-RUNTIME-002).

## [2.12.1] - 2026-11-11

### Changed

- FrankenPHP worker audit (igor): `DoctrineEncryptSubscriber::reset()` (kernel.reset) also drops the class-metadata caches (`fieldMap`, `accessModes`, the lazy property accessor), rebuilt once per class on next use. The igor warning was a false positive (no entity or request data was kept). See `docs/FRANKENPHP-WORKER-AUDIT.md`.
- CI: new standalone `igor` job runs `composer igor` (REQ-CS-008).

## [2.12.0] - 2026-11-11

Closed-manager recovery resets only the managers on the bundle's connections; new closed_manager_recovery option. See [UPGRADING](https://github.com/nowo-tech/DoctrineEncryptBundle/blob/v2.12.0/docs/UPGRADING.md#to-2120).

### Fixed

- `ClosedEntityManagerRecoveryListener` reset **every** closed entity manager of the registry at each main request,
  including host managers on connections excluded through `connections`. It now resets only the managers the bundle
  encrypts for: those whose connection gets the encrypt listener (every manager when `connections` is empty, as
  before), or the ones listed in the new `closed_manager_recovery.entity_managers`. Rule 6 of the bundle architecture
  bar.

### Added

- `closed_manager_recovery` option: `enabled` (default `true`) and `entity_managers` (default `[]`).

## [2.11.0] - 2026-11-10

Target **2.11.0**: DDD / hexagonal adapter fixes (audit 2026-11-09, gaps G1, G2, G3). Additive; with the default
configuration the listener behaves byte for byte as in 2.10.1. See [UPGRADING](UPGRADING.md#to-2110).

### Added

- **`encrypted_fields`** configuration: select the fields the listener encrypts per entity or embeddable class
  (`properties`: property ⇒ profile; `embedded`: embedded properties to follow), besides `#[Encrypted]`. Works for
  domains mapped in XML/YAML with no bundle import, including embeddables mapped in XML. Parent entries apply to
  subclasses. Validated at container build (unknown class, property or profile, a property also marked
  `#[Encrypted]`, or listed both as property and embedded fail the build). New service
  `Nowo\DoctrineEncryptBundle\Mapping\EncryptedFieldMap`; the console commands use it too.
- **`property_access: reflection`**: the listener reads and writes encrypted properties through reflection only, so
  domain setters never receive ciphertext during a flush. Default `auto` keeps the 2.x behaviour.
- **Encrypted DBAL types** (opt-in, `dbal_types: true`): `encrypted_string`, `encrypted_text`, `encrypted_json` plus
  `<type>.<profile>` per profile, registered in DoctrineBundle. Encryption happens in the DBAL conversion: the entity
  only holds plaintext, any mapping driver works, embeddables and value objects (subclass a type and override
  `toPlaintext()` / `fromPlaintext()` / `getProfile()`) are supported. Same `<ciphertext><ENC>` format and profile keys
  as `#[Encrypted]`, same `on_decrypt_failure` policy (new `DecryptionFailedException::forType()`), unmarked stored
  values pass through as plaintext. The encryptors reach the types through
  `Nowo\DoctrineEncryptBundle\Doctrine\Types\EncryptedTypeRuntime`, set when the kernel boots and cleared on
  shutdown (`EncryptedTypeRuntimeConfigurator`); before that, or for an unconfigured profile, the types throw on
  write and on read, whatever `on_decrypt_failure` says. Profile names with dashes are registered with underscores,
  as the Config component normalises them.
- Console commands (`doctrine:encrypt:status`, `doctrine:encrypt:database`, `doctrine:decrypt:database`, and so
  `doctrine:encrypt:rotate-keys`) include `encrypted_fields` properties and columns mapped with an encrypted DBAL type
  (embedded ones too).
- Mapping validation on `loadClassMetadata` (`EventListener\EncryptedMappingValidator`): `encrypted_fields`
  properties must be mapped fields, `embedded` entries embedded mappings, and a field cannot be selected for the
  listener and mapped with an encrypted DBAL type (double encryption). The container build also rejects
  `encrypted_fields` keys in the wrong case, traits, interfaces and enums, and scalar-typed `embedded` properties.
- `doctrine:encrypt:status` reports `encrypted_fields` classes the entity manager does not map.
- `DoctrineEncryptSubscriber` constructor: optional 4th (`?EncryptedFieldMap`) and 5th (`string $propertyAccess`)
  arguments; `AbstractCommand::setEncryptedFieldMap()` (setter injection), `getEncryptedTypeFields()`,
  `getEncryptedColumnFieldsForConfig()`, `getListenerEmbeddedFields()`, `isEmbeddable()`; `Mapping\ListenerFieldResolver`.

### Fixed

- **Data loss in key rotation for encrypted fields inside embeddables (2.0.7 – 2.10.1).** `doctrine:decrypt:database`,
  `doctrine:encrypt:database` and so `doctrine:encrypt:rotate-keys` only processed the entity's own properties:
  `#[Encrypted]` fields inside an `#[ORM\Embedded]` embeddable were neither decrypted nor re-encrypted nor reported,
  while the rotation ended with "Key rotation completed successfully". After the key change those values could only be
  decrypted with the **old** key. The commands and `doctrine:encrypt:status` now include every listener-encrypted
  field inside followed embeddables (nested ones too, and `encrypted_fields` entries), using Doctrine's column names
  (`address_city`). **If you rotated keys with an affected version and have such fields, keep your old key** (the
  `--backup` directory or the previous env value) until you have verified your data: to recover, back up the database, make the
  old key the current one and run `doctrine:decrypt:database` with 2.11.0 (it decrypts the embedded columns and
  reports the other fields, already under the new key, as not decryptable and leaves them unchanged: the error exit is
  expected), then put the new key back and run `doctrine:encrypt:database`. Without the old key the values cannot be
  recovered.
- Drivers that list embeddables in `getAllMetadata()` (XML, YAML) made the raw SQL commands treat an embeddable class
  as a table (`no such table`). Embeddables are now skipped as tables (their fields are processed through the owning
  entity, see above). The attribute driver never listed them.

### Documentation

- USAGE: new section "Using it from a DDD / hexagonal application" (where the bundle sits in a hexagonal host, the ports, events and DTOs to build an anti-corruption layer on, and the known limitations).
- USAGE: field selection in configuration, encrypted DBAL types (static runtime and its consequences in workers and
  multi-kernel processes, no querying by encrypted value, no blind index), migration from `#[Encrypted]` to a type;
  "Known limitations" reduced to what is left. CONFIGURATION: `encrypted_fields`, `property_access`, `dbal_types`.

## [2.10.1] - 2026-10-31

SecretType errors render next to the field (error_bubbling false by default). See [UPGRADING](UPGRADING.md#to-2101).

### Fixed

- **`SecretType` errors are shown next to the field.** The type is compound, so Symfony's default `error_bubbling: true`
  moved errors added to a secret field (validation constraints, `addError()`) to the root form, where many layouts do
  not render them. `error_bubbling` now defaults to `false`; pass `'error_bubbling' => true` for the old behaviour.

## [2.10.0] - 2026-10-31

Security hardening: plaintext ending with the marker is always encrypted, on_decrypt_failure (keep|null|throw), no silent key generation outside debug, decryptStrict(), MysqlAes deprecated, reflection fallback for #[Encrypted], SecretType hides all characters by default. See [UPGRADING](UPGRADING.md#to-2100).

Hardening from the InstanceSettingsBundle security review: a plaintext ending with `<ENC>` is now encrypted, decrypt failures can fail closed, missing key files are no longer silently regenerated outside debug, and `SecretType` no longer reveals the last characters of a secret. See [UPGRADING](UPGRADING.md#to-2100).

### Security

- **A plaintext ending with `<ENC>` was stored in clear.** The listener skipped every value that already ended with the
  marker, so such a plaintext (e.g. a password or DSN chosen to end with `<ENC>`) was written unencrypted and came back
  without the marker. A value ending with `<ENC>` is now only kept as-is when it is ciphertext the listener wrote (or
  restored), or when it actually decrypts with the property's profile; anything else is encrypted and reads back exactly
  as assigned. Existing ciphertext is unaffected. A bare `<ENC>` is a plaintext too. `doctrine:encrypt:database` still
  never encrypts a marked value twice, but now reports marked values that do not decrypt.
- **Missing key files are no longer silently regenerated outside debug.** Halite and Defuse generated a new key when the
  key file was missing (wrong `secret_directory_path`, lost volume), making every stored value undecryptable without an
  error. New option `generate_missing_key` (default `null` = `kernel.debug`): outside debug a missing key file throws
  `MissingEncryptionKeyException`. An existing but unreadable key file is never replaced (Halite overwrote it).
- **`SecretType` reveals nothing of the stored secret by default**: `hint_visible_last` defaults to `0` (`••••`, was `4`).
- **MysqlAes** (AES-128-ECB, unauthenticated) now triggers a deprecation at container build for every profile selecting
  it; documented as insecure (malleable, padding-oracle-like false positives about 1 in 256 with a wrong key).

### Added

- **`on_decrypt_failure`** (`keep` | `null` | `throw`, default `keep`): what an `#[Encrypted]` property gets when its
  stored value cannot be decrypted. `null` keeps the stored ciphertext on flush (an unrelated update never destroys it);
  `throw` raises `DecryptionFailedException`. `null` / `throw` are recommended.
- **`EncryptUtil::decryptStrict()`**: refuses unmarked input (`ValueNotEncryptedException`) and wraps decryption
  failures (`DecryptionFailedException`); plaintext never passes through.
- **`Util\EncryptedValue`** (`hasMarker()`, `payload()`, `isDecryptable()`) and the exception namespace
  `Nowo\DoctrineEncryptBundle\Exception` (`ExceptionInterface`, `DecryptionFailedException`,
  `ValueNotEncryptedException`, `MissingEncryptionKeyException`, the last one extending `RuntimeException`).
- **Reflection fallback for `#[Encrypted]` properties**: private properties without accessors and setters with more than
  one required argument work (PropertyAccess is still used when it can reach the property).
- `HaliteEncryptor` / `DefuseEncryptor` take an optional third constructor argument `bool $generateMissingKey = true`.

### Changed

- `SecretType` option `hint_visible_last` defaults to `0` (was `4`).
- `EncryptUtil::encrypt('0')` encrypts `'0'` (it was returned in clear) and `EncryptUtil::decrypt('0')` returns `'0'`
  (it returned `''`), matching the Doctrine listener.
- The `on_decrypt_failure: keep` warning has an `{outcome}` placeholder (`The raw value is kept.` / `The property is set to null.`).

## [2.9.0] - 2026-10-28

Performance: encrypted fields are resolved once per class instead of reflecting every property of every loaded entity. See [UPGRADING](UPGRADING.md#to-290).

### Performance

- **Encrypted fields resolved once per class.** `postLoad` runs for every hydrated entity, and `processFields()`
  reflected every property and instantiated `#[Encrypted]` on each call (also for classes without encrypted fields).
  The list of encrypted / embedded properties is now cached per class, and the property accessor is created once.

### Changed

- Demo: the row/show/edit delete buttons render through Symfony Form Types (`App\Form\CsrfOnlyType` built by `App\Form\DeleteFormFactory`: form `delete_{id}`, CSRF token id `delete{id}`, same routes, classes and confirm prompts) and the MysqlAes list filter through a GET `App\Form\ListFilterType` (query names `title` / `secret` / `secret_mode` unchanged), all with `form_start` / child loop / `form_end`; delete handlers validate with `handleRequest` + `isValid()`. The unused `secret_message/raw_index.html.twig` (its route redirects to the DB values page) is removed (REQ-TWIG-005).
- **Developer tooling (REQ-MAKE-002):** `make release-check` runs the full REQ-MAKE-002 chain in order (ensure-up, co-author and open-PR gates, composer-sync, cs-fix, cs-check, rector-dry, phpstan, igor, validate-translations, test-coverage, demo release-check). New `make check-no-raw-html-form` target (`.scripts/check-no-raw-html-form.sh`, REQ-TWIG-005); fails on raw `<form>` / `<input>` / `<textarea>` / `<select>` in demo templates and runs in the chain after `check-open-prs`. `check-twig-extra` does not apply (no bundle Twig views).
- **Demo (REQ-TWIG-003):** the `secret_message`, `sensitive_record` and `mysql_aes_note` new/edit/sql_new templates render their forms through the child loop (`form_row(child)`) instead of field-by-field `form_row`/`form_label`/`form_widget`; the field hints moved to the FormType `help` option, and `SensitiveRecordType::envVarNote` now renders before the buttons instead of after them.
- **Demo e2e and screenshots (REQ-DEMO-013):** the Playwright suite now creates a secret message through the form, checks the Halite ciphertext in the raw SQL view and the decrypted value in the Doctrine list, then deletes it. The README screenshots moved from `docs/assets/` to `docs/images/demo/` (`encrypted-at-rest.webp`, `mysql-aes-search.webp`), are re-captured in full demo frame with the Symfony web debug toolbar and embedded at the top of the root README. `make test-e2e` / `make demo-screenshots` are available from the repository root (the demo targets wait for HTTP 200, run one Playwright worker as the host user, and `demo-screenshots` reloads the fixtures first); `make release-check` runs `test-e2e`. The demo secret-message fixtures use realistic content.

## [2.8.2] - 2026-10-21

Dependency refresh, seven translation locales, validate-translations, Profiles docs, recipe layout, PHPDoc. See [UPGRADING](UPGRADING.md#to-282).

### Changed

- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19).
- `.php-cs-fixer.dist.php`: `new ParallelConfig(2)` (REQ-CS-001).
- `SecretType` translations shipped in the seven required locales (`en`, `es`, `it`, `fr`, `pt`, `de`, `nl`); new `make validate-translations` checks key parity and YAML syntax and runs in `release-check` (REQ-I18N-002 / REQ-MAKE-004).
- `release-check` runs sequentially and starts with `ensure-up` (REQ-MAKE-002).
- PHPDoc on the remaining public methods and constructors (REQ-CS-001).
- `composer.json`: plain one-sentence description; `support.docs` points to the README (REQ-PKG-004).
- Flex recipe moved to the canonical layout `.symfony/recipe/nowo-tech/doctrine-encrypt-bundle/1.0/manifest.json` (was nested in a duplicated `1.0/1.0/` directory, REQ-RECIPE-001).

### Documentation

- Documentation: wave-1 REQ compliance — README documentation list order and canonical FrankenPHP worker claim, CONTRIBUTING Cursor Agent queue settings and post-commit co-author check, TOCs for long docs.
- `docs/CONFIGURATION.md`: new Profiles section (canonical keys, legacy `default_config` / `configs` synonyms, default resolution, validation, runtime selection) (REQ-CFG-002).
- `docs/USAGE.md`: translation override procedure for the `NowoDoctrineEncryptBundle` domain (REQ-I18N-001).

### Fixed

- `.scripts/check-no-cursor-coauthor.sh` also runs inside git worktrees (`.git` file instead of directory).

## [2.8.1] - 2026-10-18

Stored-secret hint placeholder is a translated message (no missing message). See [UPGRADING](UPGRADING.md#to-281).

### Fixed

- **Missing message (profiler):** `SecretType` used the stored-secret hint ("•••• 1234") as the `placeholder` of the
  value input, and the form theme looked it up as a message of `NowoDoctrineEncryptBundle`. The placeholder is now
  the message `secret.value.placeholder_saved` (`%hint%`, en / es) with the hint in `attr_translation_parameters`,
  so the input shows the same text and nothing is looked up as a message id. Test rendering the field with a
  `DataCollectorTranslator` (en / es) asserting no missing message; `symfony/translation` and `symfony/twig-bridge`
  added to require-dev.

## [2.8.0] - 2026-10-13

### Added

- **`Form\SecretFieldApplier`** — `apply(bool $clear, ?string $plain, callable $setter)` for "leave blank to keep" secrets: clear → `$setter(null)`, non-empty plain → `$setter($plain)`, otherwise no call. `applyData(mixed $data, callable $setter)` takes the `['value' => ?string, 'clear' => bool]` data of `SecretType`. No dependency on symfony/form.
- **`Form\Type\SecretType`** (optional, needs `symfony/form`, now in `suggest` / `require-dev`) — compound field with a never pre-filled password input (`value`, help and placeholder show `MaskUtil::secretHint()` of `current_value`) and an optional `clear` checkbox (`allow_clear`: auto / always / never). Options `current_value`, `hint_visible_last`, `allow_clear`, `value_options`, `clear_options`; not mapped by default.
- Translations for the default labels in the `NowoDoctrineEncryptBundle` domain (`en`, `es`).
- Spec [`specs/002-secret-field-applier`](../specs/002-secret-field-applier/spec.md).

### Unchanged

- `MaskUtil` (no API change).

## [2.7.2] - 2026-10-13

### Fixed

- **Docs (`MysqlAes`):** documented that the deprecated `mysql_aes` profile stores raw binary ciphertext, which `utf8mb4` `string`/`text` columns reject (MySQL error 1366) or silently corrupt in non-strict mode. The column must be `VARBINARY` (`type: 'binary'`) or `TEXT` with `charset: binary` (with its permanent no-op schema diff), or the field should move to Halite/Defuse. See MYSQL_AES.md, CONFIGURATION.md and USAGE.md. No code change.

## [2.7.1] - 2026-10-13

### Changed

- Docs: `docs/SECURITY.md` documents the multi-connection risk fixed in 2.7.0 (and the effect of restricting `connections`); `docs/CONFIGURATION.md` no longer says "next release" for the 2.7.0 listener change.

## [2.7.0] - 2026-10-13

### Security

- The ORM listener was tagged for the `default` connection only: entities on any other connection had their `#[Encrypted]` properties written in plaintext, silently. It is now registered on every connection by default; the new `connections` option restricts it to a list of connection names.

### Fixed

- Shared listener: a flush on one entity manager no longer clears the decryption cache of the others (unchanged secrets of another manager were re-encrypted and rewritten on its next flush).

### Changed

- Minimum Symfony version raised from 7.0 to 7.4 (`^7.4 || ^8.0`), matching the CI matrix.

## [2.6.0] - 2026-10-13

### Security

- Twig `|mask` no longer marks its output as HTML-safe: the visible tail and the replacement are auto-escaped (XSS when masking user-controlled values).
- Auto-generated Defuse key files are now created `0600` (missing key directories `0770`), like Halite keys, instead of following the process umask.
- Halite keys given as content (env var) are imported in memory with `KeyFactory::importEncryptionKey()`; they are no longer written to a temporary file.

### Fixed

- `doctrine:decrypt:database` no longer writes the ciphertext (without its `<ENC>` marker) back as plain text when a value cannot be decrypted (wrong key, corrupted data) — a later `doctrine:encrypt:database` would then have encrypted the ciphertext. Such values are now left unchanged, listed in the output (table, column, id, exception class — never the value) and the command exits with code 1.
- `doctrine:encrypt:database` / `doctrine:decrypt:database` now honour `batch_size` / the `batchSize` argument: the table is read in chunks ordered by primary key (never fully loaded in memory) and each chunk is committed in its own transaction. A non-positive or non-numeric `batchSize` is rejected.
- Twig filters `|decrypt`, `|mask` and `|secret_hint` are registered with `getFilters()` instead of `#[AsTwigFilter]`, which needs Twig 3.21+ and TwigBundle 7.3+ and left the filters silently missing on older supported versions.
- `MaskUtil::mask()` / `|mask` count characters instead of bytes (no broken UTF-8 tail).
- Values that cannot be decrypted on load are now logged (warning, with entity, property and config) instead of being swallowed silently; inject a PSR-3 logger (autowired `logger` service when available).

### Changed

- `composer.json` now requires the packages the bundle actually uses: `doctrine/doctrine-bundle` (^2.13 || ^3.0), `symfony/console`, `symfony/filesystem` and `psr/log`.

## [2.5.1] - 2026-10-13

### Dependencies

- `doctrine/orm` 3.7.4 → 3.7.5 (development lock; #64).

## [2.5.0] - 2026-10-09

### Security

- **Key file permissions:** new `SecretKeyPermissionsListener` creates missing key directories with mode `0770` (was `0755` in `doctrine:encrypt:generate-secret-key`) and chmods key files to `0600`. Runs on every console command and at most once per `http_check_interval` (60 s) per worker on HTTP main requests (worker-mode safe). Existing directories are never chmod-ed.
- `doctrine:encrypt:generate-secret-key` and the Halite auto-generated key apply the same modes right after writing; the Halite auto-generation now also creates a missing key directory.
- `doctrine:encrypt:rotate-keys --backup`: backup directories `0700`, copied key files `0600`.

### Added

- Config `secret_permissions` (`enabled`, `directory_mode`, `file_mode`, `http_check_interval`); modes accept octal strings (`'0770'`).
- `Security\SecretKeyPermissions` helper (`ensureDirectory()`, `hardenFile()`).
- `MaskUtil::secretHint()` and Twig filter `|secret_hint` — show a saved secret as `•••• 1234` without revealing it (null when empty; short secrets fully masked; multibyte-safe).

## [2.4.3] - 2026-10-09

### Dependencies

- `doctrine/orm` 3.7.2 -> 3.7.4 in the bundle lock (Dependabot #63 + update).
- Dev tooling: `igor-php/igor-php` ^0.10 (v0.10.1, Dependabot #62), `phpstan/phpstan-phpunit` 2.1.1 (#61), `phpstan/phpstan` 2.3.1, `phpstan/phpstan-symfony` 2.1.0, `rector/rector` 2.7.0, `phpunit/phpunit` 11.5.57, `nowo-tech/phpstan-frankenphp` v1.2.3.
- Demo (Symfony 8): `doctrine/orm` 3.7.4, `doctrine/dbal` 4.5.0, Symfony v8.1.8, `twig/twig` v3.30.0, `twig/extra-bundle` v3.29.0, `nowo-tech/hot-reload-bundle` v1.5.4, `nowo-tech/twig-inspector-bundle` v1.1.7.

[2.7.2]: https://github.com/nowo-tech/DoctrineEncryptBundle/releases/tag/v2.7.2
[2.7.1]: https://github.com/nowo-tech/DoctrineEncryptBundle/releases/tag/v2.7.1
[2.7.0]: https://github.com/nowo-tech/DoctrineEncryptBundle/releases/tag/v2.7.0
[2.6.0]: https://github.com/nowo-tech/DoctrineEncryptBundle/releases/tag/v2.6.0
[2.5.1]: https://github.com/nowo-tech/DoctrineEncryptBundle/releases/tag/v2.5.1
[2.5.0]: https://github.com/nowo-tech/DoctrineEncryptBundle/releases/tag/v2.5.0
[2.4.3]: https://github.com/nowo-tech/DoctrineEncryptBundle/releases/tag/v2.4.3

## [2.4.2] - 2026-10-01

### Fixed

- **Packagist republish:** same Igor IncompleteReset inline clears as `v2.4.1` (`DoctrineEncryptSubscriber::reset()`). Packagist still served the pre-fix `v2.4.1` tree (`024e5cc`); consumers must take `2.4.2` to receive the worker-safe `reset()`.

[2.4.2]: https://github.com/nowo-tech/DoctrineEncryptBundle/releases/tag/v2.4.2
[2.4.1]: https://github.com/nowo-tech/DoctrineEncryptBundle/releases/tag/v2.4.1
[2.4.0]: https://github.com/nowo-tech/DoctrineEncryptBundle/releases/tag/v2.4.0

## [2.4.1] - 2026-10-01

### Fixed

- **Igor IncompleteReset:** `DoctrineEncryptSubscriber::reset()` inlines clearing of `$cachedDecryptions`, encryptor override flags, and `$encryptCounter` / `$decryptCounter` (Igor does not follow helper calls from `reset()`).
- **Release tooling:** `.scripts/check-open-prs.sh` resolves `owner/repo` from `origin` via `-R` so `gh` works with SSH remotes.
- Rector: skip `AbstractCommandTest.php` (upstream ObjectShapeType mapper crash); apply pending code-quality rector fixes.

## [2.4.0] - 2026-09-28

### Security

- `doctrine:decrypt:database` refuses the `prod` environment unless `--allow-prod` is passed.

### Changed

- **Doctrine ORM SortDirection:** replace string `'ASC'`/`'DESC'` in `#[ORM\OrderBy]` and QueryBuilder `orderBy`/`addOrderBy` with `SortDirection::Ascending`/`Descending` (doctrine/orm deprecation, https://github.com/doctrine/orm/issues/11313); require `doctrine/orm` `^3.7` where applicable.

## [2.3.14] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

---

### Changed

- **Worker safety (Igor):** justified `// @igor-ignore` annotations and/or `ResetInterface` / request-scoped fixes so `make igor` passes on package `src/`.

[2.3.14]: https://github.com/nowo-tech/DoctrineEncryptBundle/releases/tag/v2.3.14

## [2.3.13] - 2026-09-24

### Fixed

- **FrankenPHP worker mode / long-running processes (kernel not reset):** the listener's decryption cache is now a `WeakMap` keyed by the entity object, so entries disappear with the entity instead of accumulating for the lifetime of the worker, and decrypted plaintext is no longer used as array keys. The cache is no longer keyed by `spl_object_id()` (which PHP reuses). See [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md).
- The listener was registered twice when DoctrineBundle autoconfigures `#[AsDoctrineListener]` (the `Subscribers\` resource import plus `nowo_doctrine_encrypt.orm_subscriber`). The class id is now an alias of `nowo_doctrine_encrypt.orm_subscriber`, so there is a single listener and console commands override the encryptor of the listener that actually runs.
- `DoctrineEncryptSubscriber` implements `ResetInterface` (`kernel.reset`): `reset()` clears the decryption cache and any encryptor override.

### Added

- `ClosedEntityManagerRecoveryListener` (`kernel.request`, main request, priority 4096): resets entity managers left closed by a failed flush (whose identity map still holds re-encrypted entities) before the next request, when the kernel is not reset between requests. Open managers are not touched.
- [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md) — audit of every `src/` service under worker mode with no kernel reboot (scenario B).

### Documentation

- INSTALLATION / README / DEMO-FRANKENPHP updated for worker mode without kernel reset; link to the audit.

No application YAML configuration changes required for typical Halite/Defuse setups. See [UPGRADING.md](UPGRADING.md#upgrading-to-2313).

## [2.3.12] - 2026-08-24

### Changed

- **Demos:** MySQL env policy in FrankenPHP stack (REQ-DEMO-011).
- **QA:** add `phpstan-frankenphp` extension (REQ-CS-005).
- **Docs:** PHP-FIG PSR evaluation (REQ-CS-007).

### Notes

- **No API or configuration changes** for integrators unless noted above.

[2.3.12]: https://github.com/nowo-tech/DoctrineEncryptBundle/releases/tag/v2.3.12

## [2.3.11] - 2026-08-20

### Documentation

- **UPGRADING.md:** production MysqlAes hard-fail (since 2.3.9) is documented at the top of the guide so upgrades that skip 2.3.9 notes cannot miss it. 2.3.10 no longer reads as “no steps” for MysqlAes hosts.

## [2.3.10] - 2026-08-20

### Tests

- **Crypto prod guard:** regression tests for MysqlAes FQCN and mixed profiles blocked in `prod`; Halite still allowed (`DoctrineEncryptExtensionTest`).

### Documentation

- **SECURITY.md:** align MysqlAes guidance with the hard-fail production guard shipped in 2.3.9.

## [2.3.9] - 2026-08-19

### Security

- **Production guard:** container compilation fails when any profile uses the deprecated `MysqlAes` encryptor in `prod` (REQ-SEC-004). Use Halite or Defuse and migrate legacy ciphertext.

## [2.3.8] - 2026-08-19

### Security

- **CI:** run `composer audit --locked` after dependency install (REQ-SEC / P3).

## [2.3.7] - 2026-08-18

### Changed

- **Demos:** pin `nowo-tech/hot-reload-bundle` to `^1.4` with FrankenPHP Mercure/`hot_reload` (`dev`/`test` only).

## [2.3.6] - 2026-07-29

### Changed

- **REQ-MAKE-010:** Root and `demo/symfony8` Makefiles prefer `docker compose` (V2) and fall back to `docker-compose` (V1).
- **REQ-MAKE-009:** Monorepo `update-deps` includes use `-include` so standalone GitHub Actions checkouts do not fail when `../.scripts/` is absent.
- Demo `config/reference.php`: drop auto-generated `declare(strict_types=1)` (Symfony Flex reference file).

No application configuration changes required. See [UPGRADING.md](UPGRADING.md#upgrading-to-236).

---

## [2.3.5] - 2026-07-29

### Added

- **`make demo-smoke`** + `.github/workflows/demo-smoke.yml`: boot `demo/symfony8` and assert HTTP 200 (REQ-TEST-011).
- PHPStan bootstrap (`phpstan/bootstrap.php` + stubs) for optional `AsDoctrineListener` when doctrine-bundle is absent.
- CI job **PHPStan** in `.github/workflows/ci.yml` (REQ-CS-006).

### Changed

- **REQ-CS-006:** `phpstan-baseline.neon` emptied (`ignoreErrors: []`); analyse clean at level 8 with `treatPhpDocTypesAsCertain: false`. Types/PHPDoc tightened across `src/` and tests.
- `composer.json` keywords: add `php`, `frankenphp`.
- README FrankenPHP banner sentence uses the canonical short form (REQ-DOCS-017).
- [docs/PHPSTAN.md](PHPSTAN.md) updated for empty baseline policy.

### Documentation

- Table of contents on long docs (REQ-DOCS-005).
- INSTALLATION: recipe path corrected to `.symfony/recipe/`.
- DEMO-FRANKENPHP: `make demo-smoke` (REQ-TEST-011).

No application configuration changes required. See [UPGRADING.md](UPGRADING.md#upgrading-to-235).

---

## [2.3.4] - 2026-07-28

### Changed

- **REQ-DOCS-018:** GitHub About panel set — plain-text Description (aligned with `composer.json`), Website `https://packagist.org/packages/nowo-tech/doctrine-encrypt-bundle`, Topics (`php`, `symfony`, `symfony-bundle`, `frankenphp`, `doctrine`, `encryption`, `halite`, `defuse`, `gdpr`, `key-rotation`). Metadata is on GitHub only (not in the git tree).

No application configuration or runtime changes. See [UPGRADING.md](UPGRADING.md#upgrading-to-234).

---

## [2.3.3] - 2026-07-28

### Added

- **REQ-CS-006:** [docs/PHPSTAN.md](PHPSTAN.md) documents level 8 + justified baseline categories (no blanket `ignoreErrors`).
- **REQ-DOCS-004:** README badges for GitHub stars and Coverage.
- **REQ-SEC-002:** Release security checklist includes AI audit (REQ-SEC-004).

### Changed

- **REQ-DEMO-010:** Demo FrankenPHP image bumped to `dunglas/frankenphp:1-php8.5-alpine`; docs/smoke notes updated.
- **REQ-PKG-004:** Shorter Packagist `description` and focused `keywords`.
- **Security:** Twig `|decrypt` dead `is_safe html` legacy code removed; SECURITY.md documents auto-escape + MysqlAes deprecation.
- **Demo Compose:** removed Flex leftover `database_data` volume fragment.
- **PHPStan:** baseline regenerated to absorb `missingType.iterableValue` (replacing blanket ignore).

### Removed

- Legacy `.travis.yml` (CI is GitHub Actions only).

No application configuration changes required. See [UPGRADING.md](UPGRADING.md#upgrading-to-233).

---

## [2.3.2] - 2026-07-28

### Added

- **REQ-CS-005:** `nowo-tech/phpstan-frankenphp` (require-dev) with classic + worker rulesets; PHPStan baseline for justified findings.
- **REQ-DOCS-017:** FrankenPHP Friendly Worker Mode banner in README (`docs/images/frankenphp-friendly.png`).
- **REQ-MAKE-007:** `make down-dev` (alias of `down --remove-orphans`).
- **REQ-REL-003:** `.scripts/check-open-prs.sh` wired into `release-check`.
- **REQ-DEMO-010:** `FRANKENPHP_MODE` (`classic` \| `worker`) in demo `.env.example`, Compose, and entrypoint.
- **REQ-TEST-003:** [docs/COVERAGE.md](COVERAGE.md) documents justified PHPUnit exclusions; includable `src/` at **100%** line coverage.

### Changed

- **REQ-DOCS-016:** `demo/README.md` translated to English.
- **REQ-DOCS-002:** README `## Documentation` uses canonical base-link order; `GITHUB_CI.md` under Additional documentation.
- **REQ-SF-005:** `SYMFONY_DEPRECATIONS_HELPER=max[direct]=0` in `phpunit.xml.dist`.
- **REQ-PHP-001:** concrete services marked `final` (subscriber intentionally non-final for command/test collaboration). Prefer `EncryptorInterface` / composition for custom encryptors.
- **Documentation:** README demo section uses `FRANKENPHP_MODE`; coverage section reports 100.00%.
- **Dev dependencies / CI:** php-cs-fixer, rector, phpstan, and `actions/cache` bumps (Dependabot).

No application configuration changes required for typical Halite/Defuse/MysqlAes setups. See [UPGRADING.md](UPGRADING.md#upgrading-to-232).

---

## [2.3.1] - 2026-07-20

### Removed

- **Demo Symfony 7:** removed `demo/symfony7`. Use `demo/symfony8` (port **8008**) as the reference demo app. Docs (`DEMO.md`, `DEMO-FRANKENPHP.md`, README, etc.) updated accordingly.

### Added

- **REQ-GIT-001:** CI job `git-hygiene`, `.scripts/check-no-cursor-coauthor.sh`, `.scripts/strip-cursor-coauthor-from-history.sh`, `.githooks/commit-msg`, Cursor rule `01-git-commits.mdc`, and [GITHUB_CI.md](GITHUB_CI.md). Makefile targets: `setup-hooks`, `check-no-cursor-coauthor`, `strip-cursor-coauthor-from-history` (wired into `release-check`).
- **Code of Conduct:** [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md) (Contributor Covenant); linked from README and [CONTRIBUTING.md](CONTRIBUTING.md).

### Changed

- **Documentation:** README wording aligned with `default_profile` / `profiles` (2.3.0 rename).
- **PHPUnit coverage:** exclude high-branch CLI/subscriber/Halite/Configuration paths covered by functional tests (aggregate coverage focus).
- **`#[Encrypted]`:** removed obsolete doctrine/annotations `@Annotation` / `@Target` PHPDoc (attribute-only).

No application configuration changes required. See [UPGRADING.md](UPGRADING.md#upgrading-to-231).

---

## [2.3.0] - 2026-07-18

### Changed

- **Config naming (AuditKit-style):** `default_config` / `configs` renamed to `default_profile` / `profiles`. Legacy YAML keys (`default_config`, `configs`) and container parameters (`nowo_doctrine_encrypt.default_config`, `nowo_doctrine_encrypt.configs`) remain accepted during transition. Docs, Flex recipe, and demos use the new keys.
- **Validation:** `default_profile` must be a key in `profiles`. An unknown default now throws `InvalidArgumentException` (previously fell back to the first profile).

The `#[Encrypted('alias')]` attribute is unchanged. See [UPGRADING.md](UPGRADING.md#upgrading-to-230).

---

## [2.2.3] - 2026-07-09

### Added

- **GitHub Spec Kit:** `.specify/` tooling, Cursor Agent skills (`.cursor/skills/speckit-*`), and baseline spec in `specs/001-baseline/` (100% `src/` inventory). See [SPEC-KIT.md](SPEC-KIT.md) and [SPEC-DRIVEN-DEVELOPMENT.md](SPEC-DRIVEN-DEVELOPMENT.md).
- **CodeRabbit:** review configuration (`.coderabbit.yaml`) and GitHub Actions workflow for automated PR review.

### Changed

- **Documentation:** [SPEC-KIT.md](SPEC-KIT.md) (install, structure, Cursor usage); README link under Documentation.
- **MysqlAes:** PHPDoc `@deprecated since 2.1.0` — not recommended for new production deployments (AES-128-ECB); prefer Halite or Defuse. No runtime change.
- **Twig `|decrypt` filter:** removed `isSafe: ['html']` so decrypted output is auto-escaped by Twig (security fix). Use `|raw` only when the decrypted value is trusted HTML.
- **composer.lock:** dependency sync for the bundle root and demo apps (`symfony7`, `symfony8`).

No configuration changes required. See [UPGRADING.md](UPGRADING.md#upgrading-to-223).

---

## [2.2.2] - 2026-06-11

### Fixed

- **Functional tests (CI):** enable Doctrine ORM **native lazy objects** on PHP **8.4+** when running the test suite with Symfony **8.x**. Symfony 8 `var-exporter` no longer ships LazyGhost helpers; fixes 14 functional test errors on the PHP 8.4 × Symfony 8.0 / 8.1 matrix cells.

No application or configuration changes. See [UPGRADING.md](UPGRADING.md#upgrading-to-222).

---

## [2.2.1] - 2026-06-11

### Fixed

- **composer.lock:** `platform.php` and `content-hash` synced with `composer.json` (`>=8.2`); fixes `composer validate --strict` in CI.
- **CI:** Symfony **8.0** / **8.1** matrix cells use matching `symfony/var-exporter` (`^8.0` / `^8.1`) instead of `^7.4`, which blocked dependency resolution.

No application changes required. See [UPGRADING.md](UPGRADING.md#upgrading-to-221).

---

## [2.2.0] - 2026-06-01

### Fixed

- **GenerateSecretKeyCommandTest:** assertions updated for MysqlAes in supported-encryptor messages (2.1.0 gap).

### Changed

- **Requirements (Nowo bundle specs):** minimum **PHP 8.2+**; `symfony/*` constraints **^7.0 \|\| ^8.0** (Symfony 6 removed from `composer.json`, aligned with 2.0 release notes). CI matrix tests Symfony **7.4**, **8.0**, and **8.1** on PHP 8.2–8.5.
- **Documentation:** README badges and requirements, [INSTALLATION.md](INSTALLATION.md), [ROADMAP.md](ROADMAP.md) — PHP 8.2+ and Symfony 7.4 \| 8.0 \| 8.1+.

### Removed

- **Symfony 6** from declared `symfony/*` Composer constraints (was still present in `composer.json` after 2.0).

**Breaking:** PHP **8.2+** is required; Symfony 6 is no longer installable with current constraints. See [UPGRADING.md](UPGRADING.md#upgrading-to-220).

---

## [2.1.0] - 2026-06-01

### Added

- **`MysqlAes` encryptor** — AES-128-ECB compatible with MySQL [`AES_ENCRYPT()`](https://dev.mysql.com/doc/refman/8.0/en/encryption-functions.html) / [`AES_DECRYPT()`](https://dev.mysql.com/doc/refman/8.0/en/encryption-functions.html) (default `block_encryption_mode`). Configure with `encryptor_class: MysqlAes` and a passphrase (env or key file). See [MYSQL_AES.md](MYSQL_AES.md).
- **`doctrine:encrypt:generate-secret-key`** — generates a passphrase for `MysqlAes` configs.
- **Documentation:** [MYSQL_AES.md](MYSQL_AES.md) (native SQL, LIKE demos, preset fixtures); [PERFORMANCE.md](PERFORMANCE.md) (encryptors and query patterns compared).
- **Demos (Symfony 7 & 8):** `/mysql-aes-note` — Doctrine + repository SQL paths, LIKE filters, preset fixtures, **DB values** view (encrypted vs decrypted). Secret messages: `/secret-message/db-values` with the same raw/decrypted tabs. Demo Docker: optional MySQL 8 service, `pdo_mysql`, Bootstrap 5 form theme.

### Changed

- **Documentation:** [CONFIGURATION.md](CONFIGURATION.md), [USAGE.md](USAGE.md), [DEMO.md](DEMO.md), [ROADMAP.md](ROADMAP.md), README — MysqlAes, performance notes, demo troubleshooting (Composer advisories, Symfony 7.4).
- **Demos:** Symfony 7 demo targets **7.4.***; `composer.lock` synced (e.g. twig-inspector-bundle); entrypoint avoids restart loop on failed `composer install`.

No breaking changes for existing Halite/Defuse configs. See [UPGRADING.md](UPGRADING.md#upgrading-to-210).

---

## [2.0.10] - 2026-02-21

### Fixed

- **Symfony 7.1+:** `DoctrineEncryptExtension` now extends `Symfony\Component\DependencyInjection\Extension\Extension` instead of `Symfony\Component\HttpKernel\DependencyInjection\Extension`. The latter is considered internal since Symfony 7.1 and will be deprecated in 8.1; this change removes the deprecation notice.

### Changed

- **Documentation:** [COMMANDS.md](COMMANDS.md) — batchSize default for encrypt/decrypt database is documented as 5 (from config); link to CONFIGURATION added.

No upgrade steps required from 2.0.9. See [UPGRADING.md](UPGRADING.md#upgrading-to-2010).

---

## [2.0.9] - 2026-02-21

### Changed

- **Code style:** PHP-CS-Fixer configuration updated and applied across the codebase (src, tests, demos).
- **Internal:** Refactors in commands, encryptors, subscriber, mapping, Twig extensions and utilities; tests aligned with updated style and structure.
- **Demos:** Symfony 7 and 8 demo apps updated (config, controllers, entities, forms, fixtures, bootstrap); added `demo/Makefile` for running demos.
- **CI & tooling:** GitHub Actions workflow, root and demo Makefiles, and docker-compose adjustments.

### Fixed

- **PHP 8.1+:** `DefuseEncryptorTest::testGenerateKey` and `HaliteEncryptorTest::testGenerateKey` no longer pass an int to `md5()`; use `md5((string) time())` so the test suite passes with strict types.

No upgrade steps required from 2.0.8. See [UPGRADING.md](UPGRADING.md#upgrading-to-209).

---

## [2.0.8] - 2026-02-20

### Fixed

- **Symfony Console 7.0 / 8.0:** `RotateKeysCommandTest` no longer uses `Application::add()` (removed in Symfony Console 8.0). Tests now register commands via `FactoryCommandLoader` and `setCommandLoader()`, and set the application on the rotate command with `setApplication()` so subcommands resolve correctly. This fixes the 8 failing unit tests when running on PHP 8.4 with Symfony 7.0 (e.g. in CI).

No upgrade steps required from 2.0.7. See [UPGRADING.md](UPGRADING.md#upgrading-to-208).

---

## [2.0.7] - 2026-02-20

### Added

- **doctrine:encrypt:status:** For each entity, lists which properties are encrypted and their **config** (e.g. `email (config: personal_data)`). At the end, shows **configured encryptor configs** (config name, encryptor class Halite/Defuse, and which is default).
- **doctrine:encrypt:rotate-keys:** New command to run the full key rotation: optional backup of key files (`--backup`), full decrypt, key change (generate new key files or prompt for .env update), then re-encrypt. Each step asks for confirmation unless `--no-interaction` is used. See [COMMANDS.md](COMMANDS.md#rotate-keys) and [KEY_ROTATION.md](KEY_ROTATION.md).
- **doctrine:encrypt:generate-secret-key:** Option **`--force`** to overwrite existing key file(s) without asking.
- **doctrine:decrypt:database** and **doctrine:encrypt:database:** Option **`--force`** to skip the confirmation prompt (useful when calling from scripts or from `rotate-keys` with `--no-interaction`).
- **Configuration:** `nowo_doctrine_encrypt.batch_size` (default `5`) for the default batch size of encrypt/decrypt database commands; overridable per run via the `batchSize` argument.
- **Documentation:** [INSTALLATION.md](INSTALLATION.md) — new section **FrankenPHP (runtime and worker mode)**: compatibility with FrankenPHP in both modes, no extra config; recommendations (e.g. limit requests per worker). README and DEMO.md reference FrankenPHP compatibility; demo Caddyfiles include a short comment.

### Changed

- **doctrine:decrypt:database** and **doctrine:encrypt:database:** Use **raw SQL** for encrypt/decrypt (no Doctrine lifecycle events); default batch size is **5** (configurable via `nowo_doctrine_encrypt.batch_size`).
- **Documentation:** COMMANDS.md documents status output (per-entity properties and configs, configured configs), rotate-keys command, and `--force` on generate-secret-key, decrypt and encrypt. KEY_ROTATION.md and SECURITY.md reference the new rotate-keys command. README and INSTALLATION next steps mention rotate keys. ROADMAP updated. DEMO.md has a FrankenPHP subsection; demo Caddyfiles reference INSTALLATION § FrankenPHP.

### Fixed

- **RotateKeysCommandTest:** Test for “no configs” now builds the command with `DoctrineEncryptSubscriber(null)` and `registry = null` so that an empty registry is never passed to the subscriber (which would call `getDefault()` and throw).

### Tests

- **Coverage:** Unit tests added for `RotateKeysCommand` (full rotation, backup with SQLite, backup-db-cmd, env configs, paused step, no configs), for `AbstractCommand` (`getEncryptedTableInfo`, `getColumnNameFromMetadata`, `getRowValue`), for decrypt/encrypt database commands (executeStatement path, row with null id, decrypt throw fallback), for `DoctrineEncryptStatusCommand` (registry null, configured configs, none), and for `GenerateSecretKeyCommand` (config argument with unsupported encryptor). Code coverage for **lines** is ≥ 95%.

No upgrade steps required from 2.0.6. See [UPGRADING.md](UPGRADING.md#upgrading-to-207).

---

## [2.0.6] - 2026-02-20

### Added

- **Tests:** Unit test for `HaliteEncryptor` when the key path is a directory (covers `normalizeKeyFile()` early return). Unit test for `GenerateSecretKeyCommand` when the key file is created in a non-existent directory (covers `createKey()` with `mkdir(..., true)`). Improves code coverage (lines ≥ 95%).

### Fixed

- **PHPUnit:** The unit test that uses a directory as key path no longer triggers a PHP Notice (Halite emits a notice when reading a path that is a directory); the test suppresses it with `@` on the call that triggers it so the test suite runs without notices.

No upgrade steps required from 2.0.5. See [UPGRADING.md](UPGRADING.md#upgrading-to-206).

---

## [2.0.5] - 2026-02-20

### Added

- **doctrine:encrypt:generate-secret-key:** Optional argument `config` to generate the key for a single config; when the key file already exists, the command asks for confirmation before overwriting. Without argument, the command now checks all configs (all `secret_directory_path` entries) and creates a missing key file for each Halite or Defuse config; configs that already have a key are skipped with a message.
- **Makefile:** Targets `validate` (runs `composer validate --strict`) and `update` (runs `composer update`); `make qa` now runs `validate` before cs-check and test.

### Changed

- **Test directory:** The test directory has been renamed from `Tests` to `tests` (lowercase). PHP namespaces remain `Nowo\DoctrineEncryptBundle\Tests\`; only the folder and references in `phpunit.xml.dist`, `composer.json` (autoload-dev), and `.php-cs-fixer.dist.php` changed.
- **symfony/var-exporter:** Kept in `require` (not only in require-dev) so that Doctrine ORM 3.x LazyGhost is available in all environments (CI and production when using lazy loading). This fixes functional test failures on PHP 8.4/8.5 with Symfony 8.0 ("Symfony LazyGhost is not available").
- **CI:** Install step pins `symfony/var-exporter:^7.4` so Doctrine ORM accepts the installed version for LazyGhost; coverage job also requires `symfony/var-exporter`.
- **Documentation:** [COMMANDS.md](docs/COMMANDS.md) updated: encrypt/decrypt database commands use argument `config` (config alias); generate-secret-key documents the new behaviour (all configs vs single config with confirmation).

No upgrade steps required from 2.0.4. See [UPGRADING.md](UPGRADING.md#upgrading-to-205).

---

## [2.0.4] - 2026-02-19

### Fixed

- **PHPUnit:** Unit tests for `EncryptUtil` and `DecryptExtension` (Twig) no longer mock the final class `EncryptorRegistry`; they use real `EncryptorRegistry` instances with mocked `EncryptorInterface` where needed. This fixes `ClassIsFinalException: Class ... is declared "final" and cannot be doubled` when running `make test-coverage` or `composer test-coverage` with PHPUnit 10/11.
- **Symfony Console:** Commands `doctrine:encrypt:database` and `doctrine:decrypt:database` now register arguments in an idempotent way: `config` and `batchSize` are only added when not already present. This avoids `LogicException: An argument with name "config" already exists` when the Console component builds the command definition more than once (e.g. with certain Symfony Console 7/8 setups or when tests call `getDefinition()`).

No upgrade steps required from 2.0.3. See [UPGRADING.md](UPGRADING.md#upgrading-to-204).

---

## [2.0.3] - 2026-02-19

### Changed

- **paragonie/sodium_compat:** Constraint relaxed from `^1.20` to `^1.20 || ^2.0` so the bundle installs in projects that require `sodium_compat` 2.x (e.g. 2.5.0).

No upgrade steps required from 2.0.2. See [UPGRADING.md](UPGRADING.md#upgrading-to-203).

---

## [2.0.2] - 2026-02-19

### Fixed

- **Symfony Console 8.0:** Command unit tests (`DoctrineEncryptDatabaseCommandTest`, `DoctrineDecryptDatabaseCommandTest`) now use `$command->setApplication($application)` instead of `$application->add($command)`, since `Application::add()` was removed in Symfony Console 8.0.
- **CI:** Ensure `symfony/var-exporter` is installed so Doctrine ORM 3.x LazyGhost works in functional tests; CI install step now runs a full `composer update` so the package is resolved and installed on all matrix jobs.

No upgrade steps required from 2.0.1. See [UPGRADING.md](UPGRADING.md#upgrading-to-202).

---

## [2.0.1] - 2026-02-19

### Added

- **require-dev:** `symfony/var-exporter` ^7.0 || ^8.0 for Doctrine ORM 3.x LazyGhost support in functional tests.

### Changed

- **Documentation:** README, INSTALLATION, and ROADMAP now state explicitly that the bundle is **compatible with Symfony 7 and 8**; Requirements and ROADMAP focus updated to 2.x.

### Fixed

- Unit tests for `DefuseEncryptor` and `HaliteEncryptor` no longer depend on fixture key files or `sys_get_temp_dir()`; they create key files under the test `fixtures` directory so CI (e.g. GitHub Actions) runs reliably.

No upgrade steps required from 2.0.0. See [UPGRADING.md](UPGRADING.md#upgrading-to-201).

---

## [2.0.0] - 2026-02-19

### Removed

- **Symfony 6 support.** The bundle now requires Symfony ^7.0 || ^8.0. If you are on Symfony 6.x, stay on `nowo-tech/doctrine-encrypt-bundle` ^1.0 or upgrade your application to Symfony 7 or 8.
- **Demo for Symfony 6.** The `demo/symfony6` project has been removed. Demos for Symfony 7 and 8 remain in `demo/symfony7` and `demo/symfony8`.

### Changed

- Composer requirements: all `symfony/*` constraints updated from `^6.0 || ^7.0 || ^8.0` to `^7.0 || ^8.0`.
- CI (GitHub Actions) and documentation now target only Symfony 7.0 and 8.0.

For upgrade steps, see [UPGRADING.md](UPGRADING.md#upgrading-to-200).

---

## [1.0.0] - 2026-02-19

First release under **nowo-tech**. Fork from `hec-franco/doctrine-encrypt-bundle` with Halite and Defuse encryptors, Doctrine ORM 2.x/3.x, and attribute/annotation support.

### Added

- **nowo-tech fork:** Bundle in namespace `Nowo\DoctrineEncryptBundle` and package `nowo-tech/doctrine-encrypt-bundle`.
- Support for Symfony 7 and 8; PHP 8.1+.
- **Multiple encryptors:** Config key `configs` (e.g. `personal_data`, `financial_data`) with `default_config`; each config has its own encryptor and key file (`.{Encryptor}.{alias}.key`, e.g. `.Halite.personal_data.key`).
- Attribute `#[Encrypted('alias')]` to assign a field to a named config; use `"default"` for the default config.
- Documentation in `docs/` (CHANGELOG, UPGRADING, RELEASE, CONFIGURATION, INSTALLATION, USAGE, COMMANDS, DEMO, custom_encryptor, etc.).
- Makefile and Docker setup for development (`test`, `cs-check`, `cs-fix`, `qa`).
- Demo applications for Symfony 7 and 8 (entity `SensitiveRecord`, CRUD, fixtures, Halite + Defuse).
- Symfony Flex recipe (config with `configs` only); demo apps excluded from the distributed package (`archive.exclude`, `export-ignore`).

### Changed

- Configuration alias: `ambta_doctrine_encrypt` → `nowo_doctrine_encrypt`. See [UPGRADING.md](UPGRADING.md) when migrating from the old bundle.
- Bundle class: `AmbtaDoctrineEncryptBundle` → `NowoDoctrineEncryptBundle`; register `Nowo\DoctrineEncryptBundle\NowoDoctrineEncryptBundle::class` in `config/bundles.php`.
- Single-encryptor config (legacy) still supported; recipe and docs recommend `configs` for new setups.

### Fixed

- (None in this release.)

For upgrade steps from `ambta/doctrine-encrypt-bundle` or `hec-franco/doctrine-encrypt-bundle`, see [UPGRADING.md](UPGRADING.md).
