### Litebridge 0.5.1 Release Notes

## [0.5.1] - 2026-12-15

Bugfix release.

### Fixed
- ORM:
  - Fix `ValueSpec.hashCode()`, which caused `MERGE INTO` using `VALUES` operations to not be properly cached.
  - Fix alias over-generation when using `Litebridge.saveAll()`.
  - Fix and optimise query plan caching for return type-modifying expressions such as `Fn.count()`.
  - Fix issue with infinite recursion detection when processing DTOs with relationships to previously-processed DTOs.
