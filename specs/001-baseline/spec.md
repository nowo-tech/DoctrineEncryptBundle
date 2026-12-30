# Feature Specification: DoctrineEncryptBundle baseline (100% code coverage)

**Feature Branch**: `001-baseline`  
**Created**: 2026-07-07  
**Status**: Active  

**Package**: `nowo-tech/doctrine-encrypt-bundle`  
**Configuration root**: `doctrine_encrypt`  
**Code inventory**: [`code-inventory.md`](code-inventory.md)  
**Integrator specification**: [`docs/SPEC-DRIVEN-DEVELOPMENT.md`](../../docs/SPEC-DRIVEN-DEVELOPMENT.md) (integrator docs: [installation](../../docs/INSTALLATION.md), [configuration](../../docs/CONFIGURATION.md), [usage](../../docs/USAGE.md))

---

## Summary

Encrypt and decrypt Doctrine entity field values at rest using pluggable encryptors (Halite, Defuse, MySQL AES). Supports PHP 8 attributes, bulk CLI tools, key generation/rotation, and Twig helpers for decrypt/mask in templates.

---

## User Scenarios

### US-01 — Transparent field encryption (P1)

**Given** an entity property marked `@Encrypted`, **When** persisted and loaded via Doctrine ORM, **Then** ciphertext is stored in the database and plaintext is available in the entity at runtime.

### US-02 — Multiple encryptors (P2)

**Given** encryptors registered in config, **When** an entity specifies an encryptor name, **Then** `EncryptorRegistry` resolves the correct implementation.

### US-03 — Bulk maintenance CLI (P2)

**Given** existing plaintext or ciphertext in the database, **When** maintainer runs encrypt/decrypt/status commands, **Then** schema-wide migration proceeds without breaking unrelated columns.

### US-04 — Template-safe display (P3)

**Given** encrypted values in Twig templates, **When** integrator uses decrypt/mask filters, **Then** output respects configured keys and masking rules.

---

## Requirements

- **FR-BUNDLE-001**: `NowoDoctrineEncryptBundle` exposes alias `doctrine_encrypt`.
- **FR-CFG-001 / FR-CFG-002**: Configuration defines encryptor list, default encryptor, and secret references; extension wires subscriber and registry.
- **FR-ATTR-001 / FR-ATTR-002**: `Encrypted` attribute (and legacy annotation) mark fields; `AttributeReader` discovers encrypted mappings.
- **FR-ORM-001**: `DoctrineEncryptSubscriber` encrypts on flush and decrypts on load.
- **FR-ENC-001–003**: Encryptor interface and `EncryptorRegistry` (FR-ENC-001), concrete backends and `EncryptorRegistryInterface` (FR-ENC-002), and util helpers (FR-ENC-003).
- **FR-TWIG-001**: `DecryptExtension` and `MaskExtension` for safe template output.
- **FR-CLI-001–003**: Abstract command base (FR-CLI-001), encrypt, decrypt and status database commands (FR-CLI-002) and key generation and rotation commands (FR-CLI-003).
- **FR-SEC-001**: `SecretKeyPermissionsListener` + `SecretKeyPermissions` create missing key directories with `secret_permissions.directory_mode` (default `0770`, existing directories untouched) and enforce `file_mode` (default `0600`) on key files — every console command, at most once per `http_check_interval` per worker on HTTP main requests; key generation and rotation backups apply the same modes.
- **FR-SEC-002**: `MaskUtil::secretHint()` / `|secret_hint` render a saved secret as `•••• last4` (null when empty, mask only when ≤ 2 × visible chars).
- **FR-FORM-001–006**: "Leave blank to keep" secrets — `Form\SecretFieldApplier` and optional `Form\Type\SecretType`; see [spec 002](../002-secret-field-applier/spec.md).
- **FR-DI-001**: `services.yml` wires public services documented in [`docs/USAGE.md`](../../docs/USAGE.md).
- **FR-REPO-001**: `src/.gitignore` keeps IDE folders, Composer lock and vendor files and archives out of the repository.

---

### Requirements added by the inventory sweep (2026-11-16)

Areas introduced by releases after the baseline review; each requirement names the area and what its main source does (class docblock).

- **FR-EXCEPTION-001** `src/Exception/`: A value carries the encryption marker but cannot be decrypted (wrong or rotated key, corrupted or foreign ciphertext); the listener cannot write a property (`PropertyWriteFailedException`, never carrying the value).

## Key entities

- **`Encrypted` attribute**: marks the entity property to encrypt, optionally naming the encryptor; the `Encrypted*Type` Doctrine types are the column-type alternative.
- **Encryptor**: a named backend from the configuration, resolved by `EncryptorRegistry`.
- **Secret key**: what an encryptor reads, either from a key file (`secret_directory_path`) or as the key content given in `secret_key_env_var` (for example `%env(APP_ENCRYPT_KEY)%`); a profile cannot set both.

## Assumptions

- The host application uses Doctrine ORM and DoctrineBundle, and sizes its columns for ciphertext.
- The secret keys are provided, protected and backed up by the host application.
- The library of the chosen encryptor is installed (Defuse is not installed by default).

## Success Criteria

- **SC-001**: **56/56** production files mapped in inventory.
- **SC-002**: Config keys in [`docs/CONFIGURATION.md`](../../docs/CONFIGURATION.md) match `Configuration.php`.
- **SC-003**: `composer qa` passes; PHPUnit covers subscriber and encryptors.

---

## Explicit non-goals

- Full-database transparent encryption (TDE) or column-level DB-native encryption outside Doctrine.
- Encrypting non-Doctrine persistence layers unless documented extensions are added.

---

## Validation

`composer qa`, `make release-check`, PHPUnit, PHPStan. Update spec + inventory when adding `src/` files.
